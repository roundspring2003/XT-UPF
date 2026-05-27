# Free5GC Hybrid eBPF UPF (XDP + TC) 開發任務清單（落地版）

> 目標：在 **UPF data plane** 採用「XDP 快路徑 + TC QoS 路徑」混合架構，讓封包在資料平面早期完成分類、轉發與 QoS 標記。

## 0. 先決條件（建議先完成）

- Kernel: 建議 `>= 5.15`（至少需確認 `bpf_xdp_adjust_head`, `bpf_skb_adjust_room`, TC BPF helper 可用）
- Toolchain: `clang/llvm`, `bpftool`, `iproute2 (tc)`
- Go 依賴：`github.com/cilium/ebpf` 與 `bpf2go`
- 網卡能力確認：XDP native / generic 模式、是否支援 redirect 目標介面

---

## Phase 1: 共享記憶體定義（Shared State / eBPF Maps）

### 1.1 Map 型別策略（建議）

- `pdr_map`: `BPF_MAP_TYPE_HASH`
  - Key 可能包含 `TEID` 或 `UE IP + direction`，屬動態且 sparse，Hash 較適合。
- `far_map`: `BPF_MAP_TYPE_HASH`
  - Session 建立/修改頻繁，Hash 更新彈性高。
- `qer_map`: `BPF_MAP_TYPE_HASH`（起步）
  - 若後續 QER ID 連續且數量可控，可評估改 `ARRAY` 降低 lookup 成本。

### 1.2 C Struct 規格（`maps.h`）

- `struct pdr_key`:
  - `__u8 direction`（UL/DL）
  - `__u32 teid`（UL）或 `__u32 ue_ipv4`（DL）
- `struct pdr_info`:
  - `__u32 far_id`
  - `__u32 qer_id`
- `struct far_info`:
  - `__u8 action`（FORW/DROP/BUFF）
  - `__u8 dst_if`
  - `__u32 outer_header_creation` 相關欄位（TEID/peer IP/UDP port）
- `struct qer_info`:
  - `__u8 qfi`
  - `__u64 mbr_ul`
  - `__u64 mbr_dl`
  - `__u32 tc_classid`（給 TC qdisc/htb 識別）

### 1.3 `bpf2go` 產生流程

- 加入 `go:generate` 指令：
  - 產生 `*_bpfel.go`, `*_bpfeb.go`, `*.o`
- CI 檢查點：
  - PR 需驗證「執行 go generate 後無差異」

---

## Phase 2: Data Plane（Kernel Space / C）

### 2.1 XDP Fast Path（`xdp_prog.c`）

1. **Parser**：Ethernet -> IPv4 -> UDP -> GTP-U（每層都做 `data_end` 邊界檢查）
2. **PDR 查詢**：
   - UL：以 TEID 為 key
   - DL：以 UE IP 為 key
3. **動作分流**：
   - 查無 PDR：`XDP_DROP`
   - DL 且需 Encap / QoS：`XDP_PASS` 交 TC
   - UL decap + forward：`bpf_xdp_adjust_head` 後 `XDP_REDIRECT`
4. **觀測點**：
   - 用 per-CPU counters 紀錄 DROP/PASS/REDIRECT 原因

### 2.2 TC QoS Path（`tc_prog.c`）

1. **Downlink GTP Encap**：
   - `bpf_skb_adjust_room` 擴展 headroom
   - 填入 ETH/IP/UDP/GTP header
   - 重算 IPv4/UDP checksum
2. **QoS 標記**：
   - 查 `qer_map`
   - 寫入 `skb->priority`（主）或 `skb->mark`（次）
3. **回傳**：
   - 成功 `TC_ACT_OK`
   - 不可恢復錯誤 `TC_ACT_SHOT`

---

## Phase 3: Control Plane（User Space / Go）

### 3.1 eBPF Loader

- UPF 啟動時：
  - 載入 XDP object 並 attach 到 N3/N6 目標網卡
  - 載入 TC object 並 attach ingress/egress
- 啟動失敗策略：
  - 若 XDP attach 失敗，可降級 TC-only（可選）

### 3.2 Map Manager API（建議介面）

- `AddPDR(ctx, key, val)`
- `UpdateFAR(ctx, id, val)`
- `DeleteQER(ctx, id)`
- `BatchSyncSession(ctx, sess)`（降低多次 syscall 開銷）

### 3.3 PFCP Hook（替換 gtp5g 互動）

- Session Establishment：建立 PDR/FAR/QER 到 maps
- Session Modification：增量更新 maps
- Session Deletion：清理 maps
- 保留 rollback：map update 失敗時回退並回 PFCP 錯誤碼

---

## Phase 4: Integration & Testing

### 4.1 環境

- 設定 HTB：
  - `tc qdisc add dev <if> root handle 1: htb default 10`
  - `tc class add dev <if> parent 1: classid 1:10 htb rate ...`

### 4.2 Functional Test

- UE 註冊 + PDU Session
- `bpftool map dump` 驗證規則下發
- `ping` 驗證 UL/DL 通

### 4.3 QoS/Performance Test

- `iperf3` 驗證 MBR 與 class 命中
- 對比三種模式：
  1. 原生 gtp5g
  2. TC-only
  3. XDP + TC hybrid
- 指標：Throughput, p99 latency, jitter, CPU cycles/packet

---

## 風險與對策（建議納入里程碑）

1. **Verifier 拒絕程式**
   - 對策：拆小函式、限制 loop、所有 pointer 運算前做邊界檢查
2. **XDP 與 TC metadata 銜接**
   - 對策：統一以 map key 重建 context，不依賴不穩定 metadata
3. **PFCP 交易一致性**
   - 對策：採兩階段更新（prepare/commit）避免部分成功
4. **Qdisc 規則漂移**
   - 對策：UPF 啟動時自動 reconcile tc class/filter

---

## 建議實作順序（兩週衝刺版）

- Week 1
  - D1-D2: maps.h + bpf2go + loader skeleton
  - D3-D4: XDP parser + PDR lookup + redirect
  - D5: TC mark + class hit 驗證
- Week 2
  - D1-D2: TC GTP encap + checksum
  - D3: PFCP hook（est/mod/del）
  - D4: E2E functional
  - D5: iperf3 + 指標蒐集 + 報告