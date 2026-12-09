# 香山（kunminghu-v3）与 XSAI 多核互连、全链路内存实测与体系结构讨论纪要

> **文档说明**：本文整理汇总了关于 `kunminghu-v3` 与 `xsai` 多核互连集成（OpenLLC / ZhuJiang / OpenNoC / OpenPiton）、8 核 4-HN-F 均匀交错环全四阶段实测、16/32/64 核内存校准与 IT 硬件采购建议、NoC 理论量化对比，以及相关计算机体系结构基础问题的全部讨论与源码实证结论。  
> **配套前期评估报告**：[kmh-xsai-16-32-64c-memory-report.md](file:///home/nova/work/kmh-opennoc/kmh-xsai-16-32-64c-memory-report.md)

---

## 一、香山与 XSAI 的系统集成、仿真顶层与核心术语

### 1.1 生成 RTL 模块层级与 `SimTop` 的作用
- **完整层级**：
  `SimTop`（仿真壳层，仅暴露 ~13 个顶层控制引脚）→ `XiangShanSim` → `XSTop` → `N × XSTile` + 互连/LLC（`OpenLLC` 或 `ZhuJiang` 模块 `ZCI...` / `ZRING...`）+ 外设子系统。
- **为什么用 `SimTop` 做顶层**：Verilator / Lemu 的 C++ Testbench（`emu`）只例化并驱动一个极简顶层 `VSimTop`（驱动时钟、复位、收集日志/退出码）。真实 SoC 的片外引脚（DDR、UART、Flash、SD、JTAG 等）在 `SimTop` 中被屏蔽并替换为可综合/行为级仿真模型（`SimMMIO`、`AXI4RAMWrapper`、`SimJTAG`）。
- **访存与外设流向**：
  - **片上缓存命中（L1/L2/L3）**：完全在 RTL 内部走电路完成，不触发 DPI-C；
  - **LLC Miss 访问主存**：经 `OpenNCB` 或 ZhuJiang `NodeType.S` 转成 AXI4 到达 `AXI4RAMWrapper`，再经 **DPI-C** 调 C++ 仿真模型；其中 **`ram.cpp`** 负责实际读写数据存储，**`DRAMsim3`** 仅模拟真实的 DDR 颗粒/Bank/Row-Buffer 时序（决定多少拍后把数据放回 RTL）；
  - **外设 MMIO**：经 `NodeType.HI` 转 AXI-Lite/AXI4 访问 `SimMMIO`（`AXI4UART16550`、`AXI4Flash`、`AXI4DummySD`、`AXI4DMAC`、`AXI4IntrGenerator` 等）。

### 1.2 核心术语辨析（源码级对应）

```text
Hart (硬件线程) ⊆ Core (XSCore) ⊆ Tile (XSTile) ⊆ CC (CPU Cluster) ⊆ SoC / CPU
```

- **1 个 `XSTile`（核对 `XSTile.scala`）**：固定包含 **1 个 `XSCore`**（含 L1I/L1D）+ **1 个 `L2Top`（私有 `CoupledL2`）** +（仅 `xsai` 有）**1 个 `XSCute` 矩阵引擎**（通过 TileLink 直连该 Tile 内部 `L2Top`，且 `xsai` 的 `L2NBanks` 从 4 翻倍至 8）。
- **`CC`（CPU Cluster）**：ZhuJiang 环上的 CPU 停靠点抽象。源码允许 `NodeParam(nodeType = CC, cpuNum = k)` 声明一个簇内有 `k` 个核，但香山当前为 `1 CC = 1 XSTile = 1 Core = 1 Hart`。
- **ZhuJiang 中的 `Agent` 与 `aidBits`**：`xijiang/Node.scala:74` 定义 `nodeId = globalId << aidBits`（`Flit.scala:196-197` 中 `nid = UInt(nodeNidBits.W)`，`aid = UInt(nodeAidBits.W)`）。高段 `globalId` 标识环上物理停靠点，低段 `aid`（默认 3-bit，最多 8 个）标识**同一物理停靠点下的不同 CHI 逻辑子端点（Agent）**。
- **`MemoryOutstanding`**：`NodeType.S`（CHI→AXI 内存桥）内部追踪表槽位数，即**同一时刻最多允许多少条已发往 DDR 但尚未返回的读写事务同时在途**。按 Little's Law，若 8 核共享 `MemoryOutstanding=64`，每核仅 8 条在途事务，难以掩盖 150–200 周期的 DDR 往返延迟。

### 1.3 ZhuJiang 的 9 种 `NodeType` 与动态模块命名

| `NodeType` | 简称 / 角色 | 硬件实质与 CHI 通道 |
|---|---|---|
| **`CC`** | `ccn` / CPU Cluster | 挂香山 `XSTile`，完整 RN-F（`REQ/RSP/DAT/SNP`） |
| **`RF`** | `rnf` / Request Full | 通用完全一致性请求节点（`REQ/RSP/DAT/SNP`） |
| **`RI`** | `rni` / Request IO | `axi_to_chi` 桥（接 DMA 等主设备），无 `SNP` |
| **`RH`** | `rnh` / Request High | 高优先级 RN-I，走独立 `HPR` 高优先级请求通道，无 `SNP` |
| **`HF`** | `hnf` / Home Full | DongJiang LLC + Snoop Filter 切片（常配双口 `hfpId=0/1`） |
| **`HI`** | `hni` / Home IO | `chi_to_axi_lite` 桥，承接非缓存 MMIO 外设读写 |
| **`S`** | `sn` / Subordinate Node | `chi_to_axi` 桥，接 DDR 内存控制器 / DRAMsim3 |
| **`M`** | `mn` / Misc Node | 杂项/控制管理节点（全局复位注入、DVM、硬件断言 `hwa`/`DBG`） |
| **`P`** | `pip` / Pipeline Stop | 纯打拍中继点，不挂 CHI 功能设备，仅用于时序打拍/对齐环形状 |

- **模块名动态生成规则（`ZJParameters.scala:236-237`）**：
  `ZCI{nrX}X{nrC}C{nrP}P{nrD}D{nrM}M{nrG}G{cacheSizeInMiB}` 与 `ZRING...`。例如 4 HN-F、8 CC、8 核、1 RI、1 SN、1 HI、32 MiB LLC 生成 **`ZCI4X8C8P1D1M1G32`**。

### 1.4 在单环上接入多核（8c/16c）的三种正统路线
1. **多核共享 L2 Cluster**：2/4 核共享 1 个 L2 对外出 1 路 CHI，占 `N/2` 或 `N/4` 个 `CC`（不用 `aidBits`；大幅缩短环长并减少 Snoop 目标数，但需改造 `XSTile`/`CoupledL2`）。
2. **`1 XSTile = 1 CC` 直挂（当前香山路线）**：改动最小，8c 很舒服，16c 触及单环带宽天花板。
3. **私有 L2 + 本地 CHI Cluster Hub**：2/4 个 `XSTile` 经本地汇聚桥共享 1 个 `CC` 停靠点，**仅此路线在 CPU 侧需要用到 `aidBits` 区分簇内不同 Tile**；虽不改 `XSTile` 但 HN-F 仍需分别 Snoop 各私有 L2，且汇聚口易成瓶颈。

---

## 二、8 核 4-HN-F 均匀交错 ZhuJiang 全四阶段实测

### 2.1 旧 2-HN-F 配置的问题与新 21-stop 参数选型依据
旧 8c 基线（`dualCoreNodeParams ++ Seq.fill(6)(CC)`）存在三大硬伤：① 6 个 CC 挤在环的一侧造成严重局部链路拥塞；② 仅 2 个 HN-F bank（RN-F:HN-F = 4:1）且默认 16 MiB LLC 与 8 核私有 L2 总和（16 MiB）仅 1:1；③ 仅 1 个 `S` 口（`kmh-v3` `outstanding=64`，而 **`xsai/src/main/scala/top/Top.scala` 甚至硬编码了 `IdRange(0, 8)`，8 核全片共享仅 8 个 DRAM outstanding！**）。

本次在 `build-101`（`verichip` 容器内）构建并实测的 **21-stop 对称交错环（`ZCI4X8C8P1D1M1G32`）**：
```text
HF(0,0) - CC0 - HF(1,0) - CC1 - HF(2,0) - CC2 - HF(3,0) - CC3
  - RI - HI -
HF(3,1) - CC4 - HF(2,1) - S(mem_0, outstanding=128) - CC5 - HF(1,1) - CC6 - HF(0,1) - CC7
  - M - P
```
- **4 HN-F bank（8 HF 口）**：RN-F:HN-F 改善为 **2:1**，同 bank 的 `hfpId=0/1` 分列环南北对侧，任意 CC 到最近 HF 仅 1 跳。
- **`cacheSizeInB = 32 MiB`（8 MiB/bank）**：L3:ΣL2 提升至 **2:1**（与 OpenLLC 默认 32 MiB 对齐），`llcSets = 8192 = 2¹³` 满足 `DJParameters` 校验。
- **Snoop Filter 自动 32 MiB（8 MiB/bank）**：`2 × 2 MiB × 8 = 32 MiB`，`sfSets = 8192 = 2¹³`。
- **`hnxOutstanding = 256`（64 PoS/bank）**：保持全局 256 PoS（= 2× 核侧 L2 MSHR 总数），满足 `isPow2(dataBufSizeInByte=2048)` 且避免单 HN-F CAM 面积翻倍。
- **`MemoryOutstanding = 128`**：翻倍每核 DRAM 并发至 16 条，并**同步修复了 `xsai/Top.scala` 动态读取 `NodeType.S` 的 `outstanding`**。

### 2.2 双平台完整四阶段实测结果对比（单位：GiB）

#### `kunminghu-v3`（`DefaultConfig`，8 核）

| 阶段 | 旧 2-HN-F 16 MiB 基线 | **新 4-HN-F 32 MiB 实测** | 内存变化 | 耗时（旧 → 新） | 证据目录 |
|---|---:|---:|---:|---|---|
| **Stage 1: Chisel→FIRRTL** (`GraalVM 21`) | *(单段合并 129.65)* | **135.81 GiB** | — *(两段拆分)* | `25:48`*(合)* → **`16:43`** | `kmh-v3-8c-4hnf/evidence/` |
| **Stage 2: FIRRTL→SV** (`firtool 1.149.0`) | *(同上)* | **50.31 GiB** | — | **`13:10`** | `SimTop.fir` `14G` → SV |
| **Stage 3a: Verilator v5.052** (`--threads 8`) | *(无旧基线)* | **86.39 GiB** | — | **`1:23:29`** | `Exit 0` |
| **Stage 4a: Verilator make** (`Clang 23 -j16`) | *(无旧基线)* | **10.01 GiB** *(单TU)* | — | **`1:53:26`** | `emu` `1,007 MB` |
| **Stage 3b: Lemu d127** (`-j 4`, `noppl`) | 84.90 GiB | **80.74 GiB** | **-4.16 GiB (-4.9%)** | `1:08:40` → **`1:01:46`** | `Exit 0` |
| **Stage 4b: Lemu make** (`Clang 23 -j16`) | 7.20 GiB *(单TU)* | **6.97 GiB** *(单TU)* | **-0.23 GiB** | `7:43` → **`7:22`** | `emu` `899 MB` |

#### `xsai`（`DefaultMatrixConfig`，8 核，含 CUTE + 8-bank L2）

| 阶段 | 旧 2-HN-F 16 MiB 基线 | **新 4-HN-F 32 MiB 实测** | 内存变化 | 耗时（旧 → 新） | 备注 |
|---|---:|---:|---:|---|---|
| **Stage 1: Chisel→FIRRTL** (`GraalVM 21`) | 156.53 GiB | **172.69 GiB** | **+16.16 GiB (+10.3%)** | `29:35` → **`29:01`** | `SimTop.fir` `18G` |
| **Stage 2: FIRRTL→SV** (`firtool 1.62.1`) | 105.90 GiB | **122.63 GiB** | **+16.73 GiB (+15.8%)** | `39:11` → **`35:09`** | `Exit 0` |
| **Stage 3a: Verilator v5.052** (`--threads 8`) | 114.66 GiB | **108.32 GiB** | **-6.34 GiB (-5.5%)** | `2:07:41` → **`1:48:00`** | `Exit 0` |
| **Stage 4a: Verilator make** (`Clang 23 -j16`) | 10.01 GiB *(单TU)* | **9.97 GiB** *(单TU)* | **-0.04 GiB** | `2:09:09` → **`1:55:55`** | `emu` `1,002 MB` *(1 文件 GCC `-O0` 绕过 Clang ICE)* |
| **Stage 3b: Lemu d127** (`-j 4`, `noppl`) | 103.25 GiB | **81.99 GiB** | **-21.26 GiB (-20.6%)** | `1:21:11` → **`48:30`** | `Exit 0` |
| **Stage 4b: Lemu make** (`Clang 23 -j16`) | 20.51 GiB *(-j32)* | **8.71 GiB** *(单TU, -j16)* | — | `28:01` → **`10:45`** | `emu` `971 MB` |

### 2.3 三大实测现象的根因拆解
1. **为何 4-HN-F 下游编译（Verilator & Lemu）内存反而更低、速度更快？**
   保持 `hnxOutstanding=256` 拆为 4 bank 后，单 HN-F 的 `nrPoS`（128→64）、`dataBuf`（4096B→2048B）和 `sfSize`（16→8 MiB）减半，单模块内部交叉仲裁与 CAM 边数呈超线性下降；同时对称交错环减少了图切分的跨分区热点。
2. **为何 `xsai` Stage 1 只涨 27.2%，Stage 2 却暴涨 2.44×（`50.31` → `122.63 GiB`）？**
   `SimTop.fir` 仅增 +28.6%（`14G` → `18G`）。Stage 2 的 2.44× 差距中，**~1.9× 来自 `firtool` 版本代差**：`kmh-v3`（Chisel 7）使用新版 **`firtool 1.149.0`**，而 `xsai`（Chisel 6）锁死旧版 **`firtool 1.62.1`** 并附加 `--repl-seq-mem`。
3. **为何 Verilator 在 `xsai` 比 `kmh-v3` 高 +25.4%（`108.32` vs `86.39 GiB`），而 Lemu 却几乎相同（`81.99` vs `80.74 GiB`）？**
   - 日志实测 **Post-inline（展平后）** `xsai` 变量数多出 **+32.8%**（`15.35M` vs `11.55M`），Verilator 峰值落在前端展平与全局优化阶段，忠实反映了 CUTE + 8-bank L2 的增量；
   - 而 Lemu 峰值落在 **Partitioning 阶段**，进入切分前其 `--prepart-restore-memory` 等优化将 CUTE 的大量规则阵列还原折叠为 `Memory`（unpacked array 从 `7,793` 增至 **`24,054`**），使 **Pre-partition 有效变量数被拉平**（`4.01M` vs `3.82M`，仅差 5%；`comb always` `2.33M` vs `2.41M`，`xsai` 反而更少）。

---

## 三、16/32/64 核内存校准、Mode A/B、IT 采购与 SPEC 仿真成本

### 3.1 Mode A vs Mode B 机制与等价性保障
- **Mode A**：全量多核 Chisel 顶层，Stage 1/2/3 全部随核数 `O(N)` 线性增长。
- **Mode B**：Chisel 仅跑 `1 核` 生成 `XSTile.sv`（及可选的独立纯 NoC / `N` 核中断子系统），再由 SV 顶层例化 `N` 份 `XSTile` 接 NoC。因此 **Stage 1/2 降为常数 `O(1)`（25–48 GiB）**；但因为 Verilator/Lemu 默认仍需展平全部 `N` 个实例，**Stage 3（编译内存 CM）成为 Mode B 下的绝对主导瓶颈**，且同一 `{平台, NoC}` 下 Mode A/B 的 Stage 3/4 内存完全一致。
- **如何确保 Mode B 与 Mode A RTL 等价**：① 按 `N` 核单独生成轻量级 PLIC / CLINT / DebugModule（< 2 GiB）；② 对齐 `XSTile` 内部 `MaxHartIdBits`（≤64c 恒为 6-bit）与 CHI `nodeIdBits`/地址位宽；③ 处理好 `difftest` 多核汇聚与 `coreid`；④ **在 4c/8c 上同时生成 Mode A/B，静态 `diff` `XSTile.sv` + 动态跑多核 Difftest 黄金对拍验证**，通过后再放大到 16/32/64 核。

### 3.2 16 核完整 8 组合峰值内存矩阵（基于 8c 4-HN-F 实测校准，单位：GiB）

| 平台 | 互连方案 | 集成模式 | Stage 1 (Chisel→FIR) | Stage 2 (`firtool`→SV) | Stage 3a (Verilator v5.052) | Stage 3b (Lemu d127) | Stage 4 (make `-j16` 整树/单TU) | **全链路最高峰** | **建议物理机内存** |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| **`kmh-v3`** | **ZhuJiang** | **Mode A** | **265–280** | 98–106 *(1.149)* | 168–178 | 165–178 | 60–90 / 15–20 | **265–280** | **384–512 GiB** |
| **`kmh-v3`** | **ZhuJiang** | **Mode B** | 35–48 | 15–22 *(1.149)* | **168–178** | **165–178** | 60–90 / 15–20 | **168–178** | **256–384 GiB** |
| **`kmh-v3`** | **OpenNoC** | **Mode A** | **225–245** | 80–90 *(1.149)* | 160–170 | 155–170 | 55–85 / 15–19 | **225–245** | **384 GiB** |
| **`kmh-v3`** | **OpenNoC** | **Mode B** | 25–32 | 10–15 *(1.149)* | **160–170** | **155–170** | 55–85 / 15–19 | **160–170** | **256–384 GiB** |
| **`xsai`** | **ZhuJiang** | **Mode A** | **335–355** | 240–258 *(1.62.1)* | 210–222 | 168–185 | 65–95 / 15–20 | **335–355** | **512 GiB** |
| **`xsai`** | **ZhuJiang** | **Mode B** | 35–48 | 32–42 *(1.62.1)* | **210–222** | **168–185** | 65–95 / 15–20 | **210–222** | **384 GiB** |
| **`xsai`** | **OpenNoC** | **Mode A** | **295–315** | 200–220 *(1.62.1)* | 202–214 | 160–178 | 60–90 / 15–19 | **295–315** | **512 GiB** *(384G压线)* |
| **`xsai`** | **OpenNoC** | **Mode B** | 32–42 | 20–28 *(1.62.1)* | **202–214** | **160–178** | 60–90 / 15–19 | **202–214** | **384 GiB** |

### 3.3 关键硬件边界与 IT 采购建议
- **为何 16c 推荐 512 GiB 而非 400 GiB**：`xsai-16c` Mode A Stage 1（335–355 GiB）+ OS/Page Cache（写 ~36 GiB `.fir`）+ 防 OOM 余量，底线在 ~400–420 GiB；物理服务器无 400 GiB 通道对称规格（384 GiB 压线风险高），下一标准档即 **512 GiB**（若确定只走 Mode B 或仅跑 `kmh-v3`，**384 GiB** 足够）。
- **为何 64c 估到 1.5–2 TiB**：实测 Verilator v5.052 在 `xsai` 4c(`60.51G`) → 8c(`114.66G`) 呈严格线性（~14.3 GiB/核），64c 仅 Verilator 展平即达 **~910–960 GiB**（Mode B 需 **1.5 TiB**，仅跑 `kmh-v3` 约 740–780 GiB 可 1 TiB 压线）；若走 Mode A 64c 全量 Chisel（已用 Oracle GraalVM 21.0.12，但存活 IR 图无法压缩且 >32G 后 Compressed OOPs 失效）或 Lemu `-j4`，需 **2 TiB**。
- **NVMe Scratch 与 Swap 边界**：
  - **NVMe Scratch** 为本地直连高速 SSD 临时工作盘（存放数十~上百 GB `.fir` 与海量 `.cpp`/`.o` 编译小文件，避免 NFS 瓶颈；16c 建议 **≥ 2 TiB**）。
  - **NVMe Swap 实用边界**：物理内存缺口 **≤ 1.3–1.5×** 时（配合关闭 `earlyoom` + `-XX:+UseParallelGC` + `zswap`）可用时间换空间硬扛；缺口 **≥ 2–3×** 时 JVM Full GC 全堆随机扫描会触发严重 GC Thrashing 活锁，基本不可行。

### 3.4 在 21-stop（8c 4-HN-F）上跑 SPEC CPU（内存密集型）的成本
- **实测仿真速率锚点**：`build-101` 实测 8c Verilator v5.052 (`--threads 8`) 跑 CoreMark ≈ **`126 Hz`**（运行时内存仅 **1.26 GiB**）；Lemu d127 (`-ss-test 96`) 典型 **`~1.0–1.2 kHz`**。
- **时间成本（必须走 SimPoint 切片，全量 ref 需 >25 年不可行）**：
  - 内存密集型 SPEC（`mcf`/`lbm`/`omnetpp`/`xalancbmk`/`bwaves`/`fotonik3d`）IPC 约 `0.4–0.8`，单切片（20M warmup + 20M 测量 = 40M 指令）≈ `6,000 万 cycles`：
    - **Lemu d127**：单切片 **~14 小时**（占 96 核，单切片调试体验最佳）；跑 6 个内存密集型 SPEC × 4 切片（24 切片）需 1 台 128 核机 **~14 天**（4 台机 **~3.5 天**）；
    - **Verilator v5.052**：单切片 **~5.5 天**，但单路仅占 8 核 + 1.5 GiB RAM，1 台 128 核机可 **16 路并发**，跑 24 切片总墙钟 **~8–11 天**。
  - **运行机成本低**：8c 仿真运行时仅需 ~10–16 GiB RAM/进程（只吃 CPU 核数）；若测 8 核满载 SPECrate 极限内存带宽，建议扩至 **2 个 `S` 口（双通道 DRAMsim3）**。

---

## 四、片上网络（NoC）深度对比、源码纠偏与拓扑演进

### 4.1 OpenNoC（温榆河）如何接入 LLC、主存与外设
`OpenNoC/rtl/src/` 原生提供全套标准 CHI E.b（256-bit）组件，直接挂在 `chi_xp_node` 的 `P0/P1` 端口：
- **LLC**：直接挂 **`hnf/hnf.v`**（自带 L3 Data/Tag/LRU SRAM + Snoop Filter `hnf_sf_sram.v` + MSHR），对接香山需将地址位宽从 44 调至 48 bit 并按核数调 `HNF_MSHR_RNF_NUM_PARAM`；
- **主存（DDR / DRAMsim3）**：挂 **`snf/snf.v`**（CHI→AXI4 桥，对应 ZhuJiang `NodeType.S`），下游直连 `AXI4RAMWrapper`；
- **外设（MMIO）**：挂 **`hni/hni.v`**（CHI→AXI4 非缓存桥，对应 ZhuJiang `NodeType.HI`），下游直连现有 `SimMMIO`；
- **DMA 主设备**：挂 **`rni/rni.v`**（AXI4→CHI 一致性桥，对应 ZhuJiang `NodeType.RI`）。

### 4.2 三大 NoC 方案定位对比
- **OpenNoC vs ZhuJiang**：外围 CHI 组件几乎一一对应，**架构最核心差别在 Router（1D 双向 Ring Stop vs 2D Mesh 6×6 XP）**，工程上还差在 Chisel 深度集成（ZhuJiang）vs 纯 Verilog 独立集成（OpenNoC）。
- **为何放弃 OpenPiton P-Mesh 接香山**：① 协议语义完全不同（256-bit AMBA CHI E.b vs 64-bit 私有 3-Mesh P-Mesh + L1.5），手写协议桥并验证跨协议无死锁工程量极大；② 虽然底层纯路由器 `dynamic_node` 的 `` `DATA_WIDTH `` 参数化可调宽，但 L1.5/L2/编解码器大量硬编码了 64-bit 拆拼包状态机，几乎无法无痛扩成 256-bit；③ 实测 Lemu d127 在 `dynamic_node_top_wrap.v` 触发前端段错误（`Exit 139`）。

### 4.3 ZhuJiang 16c 源码位宽核实（重要纠偏）
核对 `ZJParameters.scala` 与 `Flit.scala`：
- 香山 `ZhuJiangNoCTopology.scala` 设 **`nodeNidBits = 8, nodeAidBits = 3`** → 总位宽 `nodeIdBits = 8 + 3 = 11`，其中 `globalId` 独享完整 **8-bit（最多支持 256 个停靠点）**！因此 `16 CC + 16 HF (8 HN-F 双口) + 2 S + 4 = 38 stop` **在位宽上完全合法**；
- 源码 `ZJParameters.scala:139, 163-167` **原生支持单口 HF（`hfOnePort`）**（`16 CC + 8 单口 HF + 2 S + 4 = 30 stop` 亦原生合法）；
- 4-bit 限制的是单 CI 核数 **`cpuIdBits = clusterIdBits(8) - ciIdBits(4) = 4 bit`**（单环原生支持 `0..15` 共 16 核，16c 恰好合法满载）。
- **结论**：ZhuJiang 16c + 8 HN-F + 2 SN 在源码上是**完全可以拼出来的**（只需 `Top.scala` 补接第 2 路 `ddrIO`）；局限不在源码位宽，而在**物理效率（单环对分带宽恒定 $O(1)$）**。

### 4.4 NoC 理论评估标准与 `4c / 8c / 16c / 32c / 64c` 量化对比表
依据 Dally & Towles 理论，评判 NoC 看五大指标：**零负载延迟** $T_0 = H_{\text{avg}} \cdot t_r + L/B$（Ring $t_r \approx 1$ 拍，2D Mesh $t_r \approx 2$ 拍；且 ZhuJiang 双口 HF 自动选近端使 CC↔HN-F 跳数折半至 $M/8$）、**对分带宽 $B_{\text{bisec}}$ 与单核理想吞吐 $\Theta_{\text{ideal}} = 2 B_{\text{bisec}} / N$**（决定单环上限的核心瓶颈！）、**直径 $H_{\max}$**、**饱和拐点（$\rho \approx 60\%\text{–}70\%$）**、以及 **能耗 $\propto H_{\text{avg}}$**。

| 核数 | 方案与合理拓扑（256-bit = 32 B/拍） | 站点数 | 平均跳数 *(全环/近HF)* | 最坏跳数 | 单程 $T_0$ *(含2拍串行)* | 对分带宽 $B_{\text{bisec}}$ | 单核理想吞吐 $\Theta_{\text{ideal}}$ | 综合评级 |
|---|---|---:|---:|---:|---:|---:|---:|---|
| **4c** | **ZhuJiang**：4 CC + 2 HN-F(4 HF) + 1 SN + 4杂 | 13 stop | `3.25 / 1.6` | `6` | `~5.3` 拍 *(3.6)* | `128 B/c` | **`64 B/c`** | **极佳（甜点）** |
| **4c** | **OpenNoC**：2×2 Mesh (4 XP / 8口) | 4 XP | `1.33` | `2` | `~4.7` 拍 | `128 B/c` | **`64 B/c`** | 极佳 |
| **8c** | **ZhuJiang**：8 CC + 4 HN-F(8 HF) + 1–2 SN + 4杂 | 21–22 stop | `5.25 / 2.6` | `10–11` | `~7.3` 拍 *(4.6)* | `128 B/c` | **`32 B/c`** | **良好（单环上限）** |
| **8c** | **OpenNoC**：3×3 Mesh (9 XP / 18口) | 9 XP | `2.00` | `4` | `~6.0` 拍 | `192 B/c` | **`48 B/c`** | **优秀** |
| **16c** | **ZhuJiang (30/38 stop)**：4或8 HN-F + 2 SN | 30–38 stop | `7.5–9.5 / 3.8–4.8` | `15–19` | `~9.5–11.5` 拍 | `128 B/c` | `16 B/c` | **可用但带宽/能耗受限** |
| **16c** | **OpenNoC**：4×4 Mesh (16 XP / 32口) | 16 XP | **`2.67`** | **`6`** | **`~7.3` 拍** | **`256 B/c`** | **`32 B/c`** | **优秀（Mesh 甜点）** |
| **32c** | **OpenNoC**：6×6 Mesh (36 XP / 72口) | 36 XP | **`4.00`** | **`10`** | **`~10.0` 拍** | **`384 B/c`** | **`24 B/c`** | **良好** *(ZJ 超单环上限)* |
| **64c** | **OpenNoC**：8×8 Mesh (64 XP / 128口) | 64 XP | **`5.33`** | **`14`** | **`~12.7` 拍** | **`512 B/c`** | **`16 B/c`** | **主流可行** *(对标 CMN 8×8)* |

### 4.5 拓扑演进探讨：为什么“单环中间加一道（日字/8字双环）”最终被 2D Mesh 取代？
- **历史上确实用过**：Intel Haswell-EP (18c) / Broadwell-EP (24c) 用过双环 + 跨环缓冲开关（ZhuJiang 源码亦预留 `r2rPos` / 多 CI）。
- **两大硬伤**：
  1. **破坏物理与工程一致性**：中间三出口/跨环大节点面积大、仲裁复杂，破坏后端“铺瓷砖（Tile Abutment）”规整性，拖累主频（时序木桶效应），且引入多环交织的死锁风险；
  2. **咽喉热点与队头阻塞（HOL Blocking）**：半颗芯片的跨区流量全挤在 1–2 个特殊节点上，背压会倒灌阻塞正常环内流量。
- **2D Mesh 的终极优势**：全网 100% 同构十字路口（完美铺瓷砖）、XY 维序路由天然无死锁、跨区提供 $k$ 条并行通道彻底消除独木桥。

---

## 五、处理器微架构延伸笔记（体系结构基础）

1. **为什么香山不做超线程（SMT）？与 CISC/RISC 有关吗？**
   - SMT 挖掘的是 **TLP（线程级并行）** 而非单线程 ILP，本质是用第二线程填补单核后端的流水线气泡。
   - 现代宽发射大核（香山、ARM Neoverse、Apple Silicon、乃至 Intel Lion Cove）不做 SMT，是因为：**验证与状态隔离复杂度翻倍**、**共享 L1/BPU 易引发侧信道安全漏洞**，且在紧凑 RISC 核上**同等面积/功耗直接堆物理核的收益高于 SMT**。
   - 是否做 SMT **取决于场景与微架构而非 CISC vs RISC**：IBM POWER（经典 RISC）面对大型金融随机内存数据库（Pointer Chasing 令预取和 ROB 失效、跨多插槽内存延迟达 300–500 拍），因而造巨型单核配 **SMT-4 / SMT-8** 靠大量线程轮换掩盖内存延迟。
2. **流水线深度、前端/后端利用率与 Hazard 解决时机**
   - Core 产出（IPC）由后端执行单元（“灶台”）决定，提升 Core 利用率 ≈ 把后端塞满。
   - **分支猜错惩罚 = `Fetch → Execute` 级数**（不必等到最后的 Commit 级，Execute 级算完即重定向清空）。流水线越深，猜错一次空等拍数越多；而**更强的分支预测（减少清空）+ 激进硬件预取（提前搬数据）+ 大 ROB 乱序执行（越过阻塞找独立指令）**可由单线程把后端喂饱。
   - 普通数据冒险不必等写回，靠 **Bypass/Forwarding（旁路前递）** 几乎 0 气泡直传。
3. **RISC-V 的 `micro-op (uop)`**
   - RISC-V 同样有 `uop`（如香山把 Store 拆为地址 STA + 数据 STD、把宽 LMUL 向量指令 `UopSplit` 拆多条、把原子指令拆分，并把相邻简单指令做 Macro-Fusion 宏融合）；区别在于 RISC-V 绝大部分标量指令为 1:1 映射，译码器比 x86 轻巧得多。
4. **单核做宽降延迟、DSA 边界与芯片谱系**
   - 单笔串行事务耗时 $= \text{指令数} / (\text{主频} \times \text{IPC})$：多核只能提吞吐，**把单核做宽（超标量）** 才能压低单笔串行延迟。
   - 单笔细粒度交易无法靠拆多核加速（核内旁路 1 拍 vs 跨核一致性通信 40–100+ 拍），编译器也受限于静态指针别名与动态分支。
   - **DSA（FPGA / 矩阵引擎如 CUTE / 硬件加解密）** 擅长规则重计算，但无法替代多变的复杂控制逻辑。最终芯片按场景分化为：**极致单核延迟大核**（金融/桌面）、**紧凑能效核堆核**（云原生数据中心）、**大核 + DSA/GPU**（AI/HPC）、以及 **大小核异构**（移动端）。
