# Free5GC Hybrid eBPF UPF (XDP + TC) 開發任務清單

## Phase 1: 共享記憶體定義 (Shared State / eBPF Maps)
> **目標**：定義 Go (User Space) 與 C (Kernel Space) 都能理解的資料結構。

- [ ] **定義 eBPF Maps 類型與大小**：
  - 決定 PDR, FAR, QER Maps 要使用 `BPF_MAP_TYPE_HASH` 還是 `BPF_MAP_TYPE_ARRAY`。
- [ ] **撰寫 C 語言 Struct (`maps.h`)**：
  - [ ] `pdr_info`: 定義 PDR 結構 (Key: TEID 或 UE IP; Value: 對應的 FAR_ID 與 QER_ID)。
  - [ ] `far_info`: 定義 FAR 結構 (包含 Action Type, Destination Interface, GTP Encap 參數)。
  - [ ] `qer_info`: 定義 QER 結構 (包含 QFI, MBR 上下限, 對應的 TC Class ID 標記)。
- [ ] **使用 `cilium/ebpf/cmd/bpf2go`**：
  - [ ] 撰寫 `go:generate` 腳本，讓 Go 專案能自動從 C 標頭檔生成對應的 Go Struct 與 Map 操作綁定。

## Phase 2: 資料平面實作 (Kernel Space / C Language)
> **目標**：完成封包在 XDP (極速) 與 TC (慢車道) 的解析與處理邏輯。

### 模組 2.1: XDP Fast Path (`xdp_prog.c`)
- [ ] **實作 Packet Parser**：
  - 安全地解析 Ethernet -> IPv4 -> UDP -> GTP-U 標頭 (需注意邊界檢查，通過 Verifier)。
- [ ] **實作 PDR Lookup 邏輯**：
  - 提取 TEID (Uplink) 或 IP (Downlink)，去 PDR Map 查表。
- [ ] **實作分流決策 (Action Routing)**：
  - [ ] **非法封包**：查無合法 PDR，回傳 `XDP_DROP`。
  - [ ] **Downlink / 需 QoS (Encap)**：發現需要加上 GTP 標頭或限速，回傳 `XDP_PASS` 交給 TC。
  - [ ] **Uplink (Decap & Forward)**：使用 `bpf_xdp_adjust_head` 剝除 GTP 標頭，查 FAR Map 後回傳 `XDP_REDIRECT`。

### 模組 2.2: TC QoS Path (`tc_prog.c`)
- [ ] **實作 GTP Encap (Downlink)**：
  - 使用 `bpf_skb_adjust_room` 增加空間，並寫入新的 Ethernet, IP, UDP, GTP 標頭。
  - 重新計算 IPv4 與 UDP Checksum。
- [ ] **實作 QoS 標記 (Marking)**：
  - 查詢 QER Map，獲取對應的優先級與速率等級。
  - 將等級寫入 `skb->mark` 或 `skb->priority`，以便後續 Linux Qdisc 識別。
- [ ] **回傳代碼**：完成修改後回傳 `TC_ACT_OK`。

## Phase 3: 控制平面實作 (User Space / Go Language)
> **目標**：攔截 Free5GC 的 PFCP 信令，並動態操作 eBPF Maps。

- [ ] **實作 eBPF Loader 模組**：
  - 使用 `cilium/ebpf` 在 UPF 啟動時，將編譯好的 `xdp_prog.o` 掛載到實體網卡。
  - 將 `tc_prog.o` 掛載到同一張網卡的 TC Ingress/Egress hook。
- [ ] **實作 Map Manager 介面**：
  - 撰寫 Go 函數 `AddPDR()`, `UpdateFAR()`, `DeleteQER()` 等，封裝底層的 Map 操作。
- [ ] **替換 Free5GC 原有邏輯 (`pfcp_handler.go`)**：
  - 追蹤 PFCP Session Establishment / Modification 流程。
  - 將原本呼叫 `gtp5g` 模組 (Netlink) 的程式碼，替換為呼叫上述的 Map Manager 介面。

## Phase 4: 系統整合與測試 (Integration & Testing)
> **目標**：驗證功能正確性與 QoS 排程能力。

- [ ] **環境建置**：
  - 準備具備新版 Linux Kernel (建議 5.15+) 的測試節點。
  - 設定實體網卡的 TC Qdisc (例如 `tc qdisc add dev eth0 root handle 1: htb`)。
- [ ] **功能驗證 (Functional Test)**：
  - 啟動 Free5GC，讓 UE 完成註冊與 PDU Session 建立。
  - 確認 eBPF Maps 內有正確寫入規則。
  - 使用 `ping` 測試 Uplink/Downlink 連通性。
- [ ] **QoS 與效能驗證 (Performance Test)**：
  - 使用 `iperf3` 產生大流量，驗證 TC HTB 是否成功依照 `skb->mark` 限制頻寬 (MBR)。
  - [進階] 觀察 CPU 使用率，確認 XDP Fast Path 發揮卸載 (Offload) 效果。