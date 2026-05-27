# Free5GC Hybrid eBPF UPF Experiment Manual

本文整理目前實驗脈絡、設計決策與操作流程。目標是在 free5GC UPF data plane 中加入 QoS-aware CPU/queue 分流能力，讓 SMF 下發的 QoS policy 能在 UPF 轉換成 eBPF map、XDP CPU 分流、Linux qdisc queue/class 分流與後續 DSCP/TC marking。

## 1. 實驗目標

本實驗要驗證：

- SMF 根據 5QI/QFI 決定 QoS class。
- UPF control plane 從 PFCP QER/PDR 取出 QoS 資訊。
- UPF 將 QoS 資訊 flatten 成 eBPF maps。
- XDP 在 packet early path 做 QoS lookup。
- XDP 根據 QoS class 將封包 redirect 到不同 CPU pool。
- 後續可接 Linux qdisc，例如 HTB、fq_codel、mqprio，做 queue/class scheduling。

整體資料流：

```text
SMF policy
  -> PFCP QER/PDR
  -> go-upf control plane
  -> eBPF QoS maps
  -> XDP parser / QoS lookup
  -> CPUMAP CPU redirect
  -> TC / qdisc / NIC queue scheduling
```

## 2. 核心設計結論

### 2.1 5QI 不直接對應 80 多個 queue

5QI 有很多標準值，但不應建立 80 多個 queue。應由 SMF 或 UPF policy 將 5QI 聚合成少數幾個 QoS class。

目前建議先使用 3 類：

```text
1 = latency-sensitive
2 = standard
3 = background
```

後續可以擴充成 4 到 8 類，但不建議一開始就讓每個 5QI 都有獨立 queue。

### 2.2 QER 承載 QoS flow policy

QER 適合承載 QoS flow 的 policy 結果：

- QFI
- QoS class / scheduling priority
- MBR / GBR
- optional DSCP / DL Flow Level Marking

UPF 不必完整理解 5QI table。比較合理的分工是：

```text
SMF: 5QI -> QoS class / DSCP / QFI
UPF: 執行 QER 中已經決定好的 QoS policy
```

### 2.3 FAR 不負責本機排程

FAR 管 forwarding 行為：

- FORW / DROP / BUFF
- TEID
- peer address
- outer header creation
- optional outer transport marking

FAR 的 `tosTc` 比較像 outer IP DSCP/ToS，不是本機 queue scheduling 的必要條件。

### 2.4 `skb->priority` 與 DSCP 不同

`skb->priority`：

- Linux kernel 內部 metadata。
- 給本機 qdisc 做 class/queue selection。
- 封包離開主機後不會保留。

DSCP / ToS：

- IPv4/IPv6 header 欄位。
- 封包離開 UPF 後仍存在。
- 給 N3 transport network、router、switch、gNB 參考。

建議：

```text
5QI/QER policy
  -> local scheduling class / skb->priority
  -> outer DSCP / ToS
```

不要直接把 `skb->priority` 當成 DSCP 值。若 SMF 給的是 DSCP value，例如 EF=46，寫入 IPv4 ToS 時要：

```c
tos = dscp << 2;
```

## 3. 目前 repo 與檔案

XT-UPF repo：

```text
/home/rs-lab/workspace/XT-UPF
```

主要檔案：

```text
free5gc_hybrid_ebpf_upf_tasklist.md
go-upf/README.md
go-upf/config/upfcfg.yaml
go-upf/ebpf/maps.h
go-upf/ebpf/xdp_prog.c
go-upf/internal/forwarder/qos.go
go-upf/internal/forwarder/xdp_qos.go
go-upf/internal/pfcp/qos.go
go-upf/testtools/xdpstats/main.go
```

相關 gtp5g repo：

```text
/home/rs-lab/workspace/gtp5g
```

主要觀察：gtp5g 目前沒有自己的多 queue scheduler。DL 封包最後走 `udp_tunnel_xmit_skb()`，真正排隊點在 Linux qdisc / NIC queue。

## 4. 已落地的 QoS class 定義

`go-upf/internal/forwarder/qos.go` 定義：

```go
const (
    QoSClassLatencySensitive uint32 = 1
    QoSClassStandard         uint32 = 2
    QoSClassBackground       uint32 = 3
)
```

`go-upf/ebpf/maps.h` 對應：

```c
#define QOS_CLASS_LATENCY_SENSITIVE 1
#define QOS_CLASS_STANDARD 2
#define QOS_CLASS_BACKGROUND 3
```

## 5. PFCP / QER QoS Profile

目前 `go-upf/internal/pfcp/qos.go` 使用 vendor-specific IE 表示 SMF 指派的 QoS class：

```text
IE type       = 0x8001
Enterprise ID = 0xfffe
Payload       = [version, qosClass]
Version       = 1
```

QER 必須包含：

- QER ID
- QFI
- XT QoS Profile IE

若 QER 缺少 QFI 或 QoS Profile，UPF 不會把該 QER 寫入 QoS map。

## 6. eBPF maps

目前 `go-upf/ebpf/maps.h` 定義以下 QoS maps。

### 6.1 UL flow QoS map

Key：

```c
struct qos_ul_flow_key {
    __u32 teid;
    __u8 qfi;
    __u8 _pad[3];
};
```

用途：

```text
UL GTP-U packet -> (TEID, QFI) -> QoS class
```

### 6.2 DL exact QoS map

Key：

```c
struct qos_dl_flow_key {
    __u32 ue_ipv4;
    __u32 remote_ipv4;
    __u16 ue_port;
    __u16 remote_port;
    __u8 proto;
    __u8 _pad[3];
};
```

用途：

```text
DL packet with SDF filter -> exact flow key -> QoS class
```

### 6.3 DL default QoS map

Key：

```text
UE IPv4
```

用途：

```text
DL packet without exact SDF flow -> UE IPv4 -> QoS class
```

### 6.4 QoS flow info

Value：

```c
struct qos_flow_info {
    __u8 qfi;
    __u8 _pad[3];
    __u32 qos_class;
};
```

### 6.5 CPU pool map

```c
struct qos_cpu_pool {
    __u32 start_cpu;
    __u32 cpu_count;
};
```

用途：

```text
QoS class -> CPU range
```

### 6.6 CPUMAP

`qos_cpu_map` 是 `BPF_MAP_TYPE_CPUMAP`，用來做：

```text
bpf_redirect_map(&qos_cpu_map, cpu, 0)
```

## 7. XDP path

目前 XDP 程式：

```text
go-upf/ebpf/xdp_prog.c
```

### 7.1 UL path

UL packet：

```text
gNB -> UPF
Outer IP / UDP 2152 / GTP-U / PDU Session Container(QFI) / Inner IP
```

流程：

1. Parse Ethernet / IPv4 / UDP。
2. 確認 UDP dst port 是 2152。
3. Parse GTP-U header。
4. Parse PDU Session Container 取得 QFI。
5. Lookup `ul_flow_qos_map[(TEID, QFI)]`。
6. 命中後取得 QoS class。
7. QoS class 查 `qos_cpu_pool_map`。
8. 根據 flow hash 選 CPU。
9. 使用 CPUMAP redirect。

### 7.2 DL exact path

DL packet 尚未 GTP-U encap 時：

1. Parse IPv4。
2. 若 TCP/UDP，取 port。
3. 建立 `qos_dl_flow_key`。
4. Lookup `dl_exact_qos_map`。
5. 命中後依 QoS class 做 CPU redirect。

### 7.3 DL default path

若 DL exact lookup miss：

1. 以 UE IPv4 查 `dl_default_qos_map`。
2. 命中後依 QoS class 做 CPU redirect。
3. 未命中則 `XDP_PASS`。

## 8. XDP stats

工具：

```text
go-upf/testtools/xdpstats/main.go
```

預設讀取：

```text
/sys/fs/bpf/xdp/globals/xdp_stats_map
```

可用環境變數或參數指定：

```bash
export GO_UPF_EBPF_PIN_PATH=/sys/fs/bpf/xdp/globals
go run ./testtools/xdpstats --interval 1s
```

Counters：

| Counter | 意義 |
|---|---|
| rx | XDP 收到封包 |
| pass | XDP_PASS |
| ul_hit | UL `(TEID,QFI)` map 命中 |
| dl_exact_hit | DL exact flow map 命中 |
| dl_default_hit | DL default UE map 命中 |
| qos_miss | QoS map 未命中 |
| cpu_select_fail | QoS class 找不到 CPU pool |
| redirect | CPUMAP redirect 成功 |

## 9. CPU 分流設計

目前 `go-upf/config/upfcfg.yaml` 有：

```yaml
gtpu:
  forwarder: gtp5g
  xdpCpuPolicy:
    reservedPrefixCount: 4
```

`reservedPrefixCount` 表示前 N 顆 CPU 保留給 control plane / OS，不放入 XDP QoS data-plane pool。

目前 `xdp_qos.go` 的 CPU pool 配置：

```text
usable CPUs = total CPUs - reservedPrefixCount
background        = 1 unit
latency-sensitive = 1 unit
standard          = 2 units
remainder priority = standard -> background -> latency-sensitive
```

範例：8 CPUs, reservedPrefixCount=2。

```text
CPU 0-1: reserved
CPU 2-3: background
CPU 4:   latency-sensitive
CPU 5-7: standard
```

注意：HTB 不能分配 CPU。CPU 分流目前靠 XDP CPUMAP。若要將 TX queue 綁 CPU，後續要用 mqprio、XPS、IRQ affinity。

## 10. Linux qdisc 設計

### 10.1 HTB

HTB 適合做 bandwidth shaping：

- `rate`: 保證或基本速率。
- `ceil`: 可借用到的最高速率。
- `prio`: class dequeue priority。

範例：

```bash
tc qdisc replace dev n3 root handle 1: htb default 20

tc class replace dev n3 parent 1: classid 1:10 htb rate 20mbit ceil 100mbit prio 0
tc class replace dev n3 parent 1: classid 1:20 htb rate 50mbit ceil 100mbit prio 1
tc class replace dev n3 parent 1: classid 1:30 htb rate 10mbit ceil 100mbit prio 2
```

### 10.2 fq_codel

`fq_codel` 適合掛在每個 HTB class 底下，做 class 內 fairness 與 queue delay control。

```bash
tc qdisc replace dev n3 parent 1:10 handle 10: fq_codel target 5ms interval 100ms ecn
tc qdisc replace dev n3 parent 1:20 handle 20: fq_codel target 5ms interval 100ms ecn
tc qdisc replace dev n3 parent 1:30 handle 30: fq_codel target 10ms interval 100ms ecn
```

注意：若 qdisc 掛在 N3 介面，封包可能已經是 GTP-U，fq_codel 看到的可能只是：

```text
UPF IP -> gNB IP, UDP 2152
```

不一定能區分 inner UE flow。

### 10.3 mqprio / XPS

若目標是不同 QoS class 使用不同 NIC TX queue，再綁不同 CPU，使用 mqprio + XPS。

```bash
tc qdisc replace dev n3 root mqprio \
  num_tc 3 \
  map 0 1 2 2 2 2 2 2 0 1 2 2 2 2 2 2 \
  queues 1@0 1@1 1@2 \
  hw 0
```

XPS：

```bash
echo 1 | sudo tee /sys/class/net/n3/queues/tx-0/xps_cpus
echo 2 | sudo tee /sys/class/net/n3/queues/tx-1/xps_cpus
echo 4 | sudo tee /sys/class/net/n3/queues/tx-2/xps_cpus
```

CPU mask：

```text
1 = CPU0
2 = CPU1
4 = CPU2
8 = CPU3
```

## 11. Build 與測試

進入 repo：

```bash
cd /home/rs-lab/workspace/XT-UPF/go-upf
```

產生 eBPF Go binding：

```bash
go generate ./internal/forwarder
```

執行重點測試：

```bash
go test ./internal/forwarder ./internal/pfcp
```

全專案測試：

```bash
go test ./...
```

## 12. 操作流程

### 12.1 確認環境

```bash
uname -a
clang --version
llc --version
bpftool version
tc -V
go version
ip link
nproc
```

確認 BPF FS：

```bash
mount | grep /sys/fs/bpf
```

若沒有：

```bash
sudo mount -t bpf bpf /sys/fs/bpf
```

### 12.2 Attach XDP

實際 attach 方式依 loader 完成度而定。若手動 attach，可參考：

```bash
ip link set dev n3 xdp obj ./internal/forwarder/xdpsmoke_bpfel.o sec xdp
```

或 generic mode：

```bash
ip link set dev n3 xdpgeneric obj ./internal/forwarder/xdpsmoke_bpfel.o sec xdp
```

卸載：

```bash
ip link set dev n3 xdp off
ip link set dev n3 xdpgeneric off
```

### 12.3 啟動 UPF / free5GC

啟動後確認 PFCP 與 GTP-U port：

```bash
ss -ulpn | grep 8805
ss -ulpn | grep 2152
```

### 12.4 建立 UE / PDU session

確認：

- UE registration success。
- PDU session establishment success。
- SMF 下發 QER/PDR。
- UPF 建立 QoS maps。

### 12.5 檢查 maps

```bash
bpftool map show | grep qos
bpftool map dump pinned /sys/fs/bpf/xdp/globals/ul_flow_qos_map
bpftool map dump pinned /sys/fs/bpf/xdp/globals/dl_exact_qos_map
bpftool map dump pinned /sys/fs/bpf/xdp/globals/dl_default_qos_map
bpftool map dump pinned /sys/fs/bpf/xdp/globals/qos_cpu_pool_map
```

若 pin path 不同：

```bash
echo $GO_UPF_EBPF_PIN_PATH
```

### 12.6 觀察 stats

```bash
cd /home/rs-lab/workspace/XT-UPF/go-upf
go run ./testtools/xdpstats --interval 1s
```

指定 pin dir：

```bash
go run ./testtools/xdpstats --pin-dir /sys/fs/bpf/xdp/globals --interval 1s
```

## 13. 驗證項目

### 13.1 Functional test

通過條件：

- UE 能建立 PDU session。
- QoS maps 有 entry。
- UE ping 或 iperf 流量可通。
- `xdpstats` 的 `rx` 增加。
- 對應方向有 `ul_hit` 或 `dl_*_hit`。
- `redirect` 增加。

### 13.2 QoS class correctness

建立不同 QFI / QER QoS profile：

```text
QFI 7 -> latency-sensitive
QFI 8 -> standard
QFI 9 -> background
```

檢查 map value：

```text
QoSFlowInfo{QFI: x, QoSClass: expected}
```

### 13.3 CPU distribution test

觀察 CPU 分布：

```bash
mpstat -P ALL 1
cat /proc/softirqs
```

通過條件：

- `redirect` 增加。
- `cpu_select_fail` 不持續增加。
- 不同 QoS class 主要落在預期 CPU pool。

### 13.4 HTB bandwidth test

觀察 qdisc/class counter：

```bash
tc -s qdisc show dev n3
tc -s class show dev n3
```

使用 iperf3 產生不同 class 流量，確認 rate/ceil 是否符合設定。

## 14. 常見問題

### 14.1 `qos_miss` 很高

可能原因：

- QER 缺少 QFI。
- QER 缺少 XT QoS Profile IE。
- UL TEID 不一致。
- UL packet 沒有 PDU Session Container QFI。
- DL SDF filter 無法轉成 exact key。
- DL default UE map 未建立。

### 14.2 `cpu_select_fail` 很高

可能原因：

- `qos_cpu_pool_map` 沒寫入。
- QoS class 非法。
- `xdpCpuPolicy.reservedPrefixCount` 設錯。
- 可用 CPU 太少。

### 14.3 `redirect` 不增加

可能原因：

- XDP 沒 attach 到正確 interface。
- QoS map miss。
- CPUMAP 未初始化。
- NIC/driver XDP mode 不支援。

檢查：

```bash
ip -details link show dev n3
bpftool prog show
bpftool map show
```

### 14.4 HTB class counter 不增加

可能原因：

- qdisc 掛錯 interface。
- filter 沒 match。
- 尚未設定 `skb->priority` / `skb->mark` / DSCP。
- 封包實際沒有走該介面。

檢查：

```bash
tc -s qdisc show dev n3
tc -s class show dev n3
tc filter show dev n3 parent 1:
ip route get <peer-ip>
```

## 15. 後續實作路線

### Phase A: 穩定 XDP CPU 分流

- 確認 QER -> QoS class -> eBPF map 正確。
- 確認 XDP hit/miss/redirect counter 正確。
- 確認 CPU pool 分配合理。

### Phase B: 補 TC/qdisc class marking

目標是讓 qdisc 能根據 QoS class 分 queue/class。

可選方案：

1. 在 gtp5g kernel module 設 `skb->priority`。
2. 在 TC BPF 設 `skb->priority` 或 `skb->mark`。
3. 用 DSCP + tc filter 做 class selection。

建議優先順序：

```text
TC BPF / kernel path 設 skb->priority
DSCP 留給外部 N3 transport network
```

### Phase C: TC GTP-U encap

實作：

- `bpf_skb_adjust_room`
- 寫 Ethernet/IP/UDP/GTP-U header
- 設 DSCP / skb priority
- checksum 更新
- verifier-friendly parser

### Phase D: performance evaluation

比較模式：

1. 原生 gtp5g。
2. gtp5g + qdisc。
3. XDP CPUMAP CPU redirect。
4. XDP + TC marking。
5. XDP + TC + HTB/fq_codel。

指標：

- throughput
- p95 / p99 latency
- jitter
- CPU utilization
- softirq distribution
- drop rate
- map hit ratio
- qdisc class counter

## 16. 實驗資料保存

建議每次實驗建立：

```text
experiments/YYYYMMDD-<scenario>/
```

保存：

```text
kernel.txt
interfaces.txt
upfcfg.yaml
tc.txt
bpftool-prog.txt
bpftool-map.txt
xdpstats.log
iperf3-client.json
iperf3-server.json
mpstat.log
softirqs-before.txt
softirqs-after.txt
notes.md
```

範例：

```bash
mkdir -p experiments/20260527-xdp-cpumap-qos
uname -a > experiments/20260527-xdp-cpumap-qos/kernel.txt
ip -details link > experiments/20260527-xdp-cpumap-qos/interfaces.txt
tc -s qdisc show dev n3 > experiments/20260527-xdp-cpumap-qos/tc.txt
bpftool prog show > experiments/20260527-xdp-cpumap-qos/bpftool-prog.txt
bpftool map show > experiments/20260527-xdp-cpumap-qos/bpftool-map.txt
```

## 17. 最小完成標準

- [ ] `go test ./internal/forwarder ./internal/pfcp` 通過。
- [ ] XDP program 可 attach。
- [ ] pinned maps 存在。
- [ ] UE PDU session 建立後 QoS maps 有 entry。
- [ ] `xdpstats` 可讀 `xdp_stats_map`。
- [ ] `ul_hit` 或 `dl_*_hit` 會隨流量增加。
- [ ] `redirect` 會隨命中流量增加。
- [ ] `cpu_select_fail` 不持續增加。
- [ ] 若測 qdisc，`tc -s class` 有對應 counter。
- [ ] 若測 CPU 分流，`mpstat` 或 `/proc/softirqs` 可觀察分布差異。

## 18. 關鍵結論

- 5QI 應聚合成少數 QoS class，不應一對一建立 80 多個 queue。
- QER 是 QoS flow policy 的合理承載點。
- FAR 的 `tosTc` 是 outer transport marking，不是本機 queue scheduling 的必要條件。
- `skb->priority` 給本機 qdisc；DSCP 給封包離開 UPF 後的網路。
- HTB 做頻寬配置，不做 CPU 分配。
- CPU 分流使用 XDP CPUMAP、mqprio/XPS 或 IRQ affinity。
- 目前 XT-UPF 已有 XDP CPUMAP QoS 分流初版，下一步是補齊 TC/qdisc class marking 與 E2E performance evaluation。
