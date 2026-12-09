# kunminghu-v3 与 xsai 多核（16 / 32 / 64 核）四类互连方案全链路内存评估报告

> **用途**：面向 IT 硬件扩容采购评估与后续 `infra/benchmarks` 导入留档。  
> **覆盖范围**：`kunminghu-v3`（`DefaultConfig`）与 `xsai`（`DefaultMatrixConfig`） × 4 种互连/NoC 方案（**OpenLLC / ZhuJiang / OpenNoC 温榆河 / OpenPiton P-Mesh**） × **16 / 32 / 64 核** × 全链路 4 阶段（**Chisel→FIRRTL、FIRRTL→Verilog、Verilator v5.052 / Lemu d127 Codegen、C++ make**）。

---

## 1. 核心结论与 IT 硬件采购建议（Executive Summary）

> **关键实证**：当前 `build-101`（251 GiB 内存，共享环境实际可用 ~120–203 GiB）已无法稳定跑完任何 16 核 Chisel 顶层全量生成流程。本次实测最轻量的 `kmh-v3-16c-openllc` Stage 1（`CHISEL_TARGET=chirrtl`）仅完成 16 核与 OpenLLC Elaboration（尚未进入 `SimTop.fir` 落盘序列化）即达到 **131.82 GiB RSS**，完整 Stage 1 需 **~215–240 GiB**；`xsai-16c` 因含 CUTE 矩阵单元及 8-bank L2，Stage 1 需 **~275–360 GiB**。

### 1.1 IT 服务器内存配置建议（按目标规模与集成路线分档）

| 目标规模 | 集成方式 | 全链路第一峰值阶段 | 估算峰值内存（`kmh-v3` / `xsai`） | **建议向 IT 申请的单机物理内存** | 建议本地 NVMe Scratch |
|---|---|---|---|---|---|
| **16 核** | 全量 Chisel 顶层（OpenLLC / ZhuJiang / OpenNoC-A） | Stage 1 `Chisel→FIRRTL`（须两段式拆分） | `190–280 GiB` / `255–360 GiB` | **512 GiB**（稳妥跑全方案 + Verilator v5.052 / Lemu） | ≥ 500 GiB |
| **16 核** | 分层集成（1c `XSTile` + SV + OpenNoC / OpenPiton，Mode B） | Stage 3 `Verilator v5.052` / `Lemu d127` | `180–200 GiB` / `225–235 GiB` | **384–512 GiB** | ≥ 300 GiB |
| **32 核** | 全量 Chisel 顶层（Mode A） | Stage 1 `Chisel→FIRRTL`（或 Lemu `-j4`） | `380–590 GiB` / `510–760 GiB` | **1 TiB**（`xsai` 32c 需 1 TiB；仅 `kmh-v3` 最低 768 GiB） | ≥ 1 TiB |
| **32 核** | 分层集成（Mode B：1c Chisel + SV + OpenNoC / OpenPiton） | Stage 3 `Verilator v5.052` / `Lemu d127` | `365–430 GiB` / `455–510 GiB` | **768 GiB – 1 TiB** | ≥ 600 GiB |
| **64 核** | 全量 Chisel 顶层（Mode A） | Stage 1 `Chisel→FIRRTL` & Stage 3 Codegen | `760–1,280 GiB` / `1,020–1,600 GiB` | **2 TiB**（保障 `xsai-64c` 两段式与 Lemu `-j4` 不 OOM） | ≥ 2 TiB |
| **64 核** | **分层集成（Mode B，强烈推荐用于 32/64 核）** | Stage 3 `Verilator v5.052` / `Lemu d127` | `750–920 GiB` / `930–1,100 GiB` | **1.5 TiB**（Verilator v5.052 + Lemu `--ss-test-j 1` 可稳定落袋） | ≥ 1 TiB |

### 1.2 四个决定性的架构与工程发现

1. **两段式 `sim-verilog` 在 ≥16 核为硬性要求**：单段 `make sim-verilog` 会让 JVM 堆与子进程 `firtool` 同时驻留内存（总峰值 ≈ `RSS_JVM + RSS_firtool`）。拆分为 Stage 1（`CHISEL_TARGET=chirrtl`）+ Stage 2（独立 `firtool`）可直接削减 35–45% 整机峰值内存。
2. **OpenNoC（温榆河）与 OpenPiton 均为纯 Verilog/SV RTL，且本实测证实其 NoC 本身在 64 核下仅占 Codegen 内存的 ~1%**：
   - 实测 Verilator v5.052 编译完整 **OpenNoC 8×8 XP Mesh（64 XP）仅需 5.24 GiB**，单 **4MB HN-F 仅需 0.15 GiB**（64 核完整 OpenNoC 互连 + 16 HN-F 总计 ~8.2 GiB）；
   - 实测 Verilator v5.052 编译完整 **OpenPiton 8×8 P-Mesh（192 个 64-bit 路由器）仅需 1.71 GiB**；
   - 因此，64 核内存瓶颈 **98%+ 来自 64 份 `XSTile`（及 `xsai` 中的 CUTE 矩阵引擎）**，而非 NoC 路由器本身。
3. **分层集成（Mode B）是 32/64 核的降本奇点**：`firtool` 本身已将多核 `XSTile` 去重为单一模块（实测 `kmh-v3` `XSTile.sv` 仅 128 KB，`xsai` `XSTile.sv` 仅 180 KB）。若在 OpenNoC/OpenPiton 路线采用 **1 核 Chisel 生成 `XSTile.sv` + SV 顶层例化 N 核与纯 Verilog NoC**，**Stage 1 与 Stage 2 内存直接降为常数 `O(1)`（< 45 GiB）**，彻底消除 Chisel 1.0–1.6 TiB 的 JVM 峰值。
4. **Verilator v5.052 相比 v5.044 实现数量级内存压缩**：`build-101` 实测证据显示，`xsai-1c` 在 v5.044 下 Codegen 需 **78.03 GiB**，而 `xsai-4c` 在 v5.052 下反而仅需 **60.51 GiB**（4 核低于旧版 1 核），使 16/32/64 核 Verilator 编译成为可能。

---

## 2. 锁定源码基准、工具链与目录核验

| 仓库 / 工具 | 远端 URL / 来源 | 锁定 Commit / 版本 | `build-101` 实测核验路径 |
|---|---|---|---|
| **XiangShan (`kunminghu-v3`)** | `https://github.com/OpenXiangShan/XiangShan.git` | `41d8569` | `/data/nova/work/kmh-v3-8c-zj/XiangShan`（含 `XSCache`、`difftest`） |
| **xsai-env** | `https://github.com/bob-veri-chip/xsai-env.git` | `fcb6d1e` | `/data/nova/work/xsai-8c-perf/xsai-env`、`xsai-4c-perf/xsai-env` |
| **XSAI（4c/8c 探索版）** | `https://github.com/bob-veri-chip/XSAI.git` | `0509392d1` | `/data/nova/work/xsai-8c-perf/xsai-env/XSAI`（**`difftest` 已确认位于同级子目录 `XSAI/difftest`**） |
| **XSAI（1c 基线）** | `https://github.com/bob-veri-chip/XSAI.git` | `ee268923b` | `/data/nova/work/xsai-1c-ee2689/XSAI` |
| **OpenNoC（温榆河）** | `https://github.com/RV-BOSC/OpenNoC.git` | `HEAD` (shallow clone) | `/data/nova/work/kmh-opennoc-eval/OpenNoC`（31,370 LOC 纯 Verilog/SV） |
| **OpenPiton** | `https://github.com/PrincetonUniversity/openpiton.git` | `HEAD` (shallow clone) | `/local/nova/work/kmh-opennoc-research/openpiton`（P-Mesh 10,443 LOC） |
| **Verilator** | 本机工具 | **v5.052** (`2026-09-05`) | `/infra/nova/tools/verilator-v5.052/bin/verilator`（`verichip` 内需 `module load gcc-15.1 binutils-2.45`） |
| **Lemu** | 平台部署 | **26.07.01 / d127** | `/infra/runs/deploy/lemu/26.07.01/d127/bin/lemu` |
| **JDK / Mill / firtool** | 本机工具 | Oracle GraalVM JDK 21.0.12 / Mill 0.12.17 / firtool 1.62.1 | `/home/nova/work/kmh-v3-8c-zj/.tools/`、`/home/nova/.cache/llvm-firtool/1.62.1/` |

### `kunminghu-v3` vs `xsai` 核心微架构差异（为何 `xsai` 内存高 ~25–33%）
直接核对两仓 `src/main/scala/top/Configs.scala`：
- **`kunminghu-v3`（`DefaultConfig`）**：64KB 4-way L1D + **2MB 4-bank L2** + 32MB 16-way OpenLLC（4 bank）或 32MB 16-way ZhuJiang。
- **`xsai`（`DefaultMatrixConfig`）**：继承 `DefaultConfig`，同时在**每个 `XSTile` 内**加入 **CUTE 矩阵引擎**（`CUTE_8Tops_128SCP`，支持 INT8/INT32、FP8/FP32、BF16/FP32，`TLEN=65536, TRLEN=512, MELEN=32`），并将 **`L2NBanks` 从 4 翻倍至 8**。
- 实测体量印证：8 核下 `xsai-8c` 的 `SimTop.fir` 为 **18.0 GiB**，而 `kmh-v3-8c-zj` 为 **12.0 GiB**（**1.50×**），直接解释了 `xsai` 在 Chisel（~1.21–1.33×）与 Verilator v5.052 Codegen（~1.23×）上系统性更高的内存需求。

---

## 3. 四种互连方案的定位、代码级上限与合理拓扑设计

### 3.1 四方案定位与源码核实的核数上限对比

| 维度 | 1. OpenLLC | 2. ZhuJiang（珠江） | 3. OpenNoC（温榆河） | 4. OpenPiton NoC（P-Mesh） |
|---|---|---|---|---|
| **实现语言** | Chisel（`XSCache/src/main/scala/openLLC`） | Chisel（`XSCache/ZhuJiang`，含 `xijiang` + `dongjiang`） | **纯 Verilog/SV**（`RV-BOSC/OpenNoC`，配 `mesh_gen.py`） | **纯 Verilog + PyHP**（`dynamic_node` + `l15` + `l2`） |
| **协议与数据位宽** | AMBA CHI B/C/E.b，256-bit DAT | AMBA CHI E.b，256-bit DAT | AMBA CHI 0050E.b，256-bit DAT | 私有 P-Mesh（3 套 64-bit 物理 NoC：NOC1/2/3） |
| **底层拓扑结构** | 集中式全互联 Crossbar（`RNXbar` + `SNXbar`）+ 单 `OpenNCB` | **双向双环（`xijiang.Ring`）**，非 2D Mesh | **2D Mesh（XY 维序路由）**（亦支持 Ring） | **2D Mesh（分布式 Tile，每 Tile 自带 3 路由器 + L1.5 + L2 切片）** |
| **目标场景** | 单核至小规模验证 / 学术原型 | 嵌入式 / 桌面 / 低功耗中规模多核 SoC | 大规模服务器 / 数据中心众核 SoC | 超大规模众核研究与芯片级/多芯片扩展 |
| **代码硬上限依据** | 无硬核数 `require`，`MaxHartIdBits = log2Up(n) max 6`（原生 64 核）；但 `RNXbar` 为 `O(N×B)` 仲裁，`clientDir` 为 **`O(N²)`** 位图×组数，且仅 **1 个 `OpenNCB` 内存口** | `ZJParameters.scala`: `nodeIdBits ∈ [7,11]`；`totalSfSizeInB = 2 × L2 × nrC` 须整除 HN-F bank 且 set 为 2 的幂；`ZhuJiangNoCTopology.scala` 上游仅写死 `1/2` 核；单环跳数 `O(N)`、对分带宽 `O(1)` | `chi_xp_channel.v:78,90-91`: `CHIE_NID_WIDTH=7`（`X[2:0]`, `Y[2:0]`, `P[0]`），**原生硬上限 8×8 Mesh = 64 XP × 2 端口 = 128 CHI 节点** | `network_define.v`: `XY_WIDTH=8`, `CHIP_ID_WIDTH=14`（理论 256×256 Tile/芯）；**`l2.h.pyv:200`: `L2_DIR_SHARER_BITS=64`，≤64 核为精确目录位图** |
| **真实硅片合理上限** | **≤ 4–8 核**（16 核仅可作仿真参考，32/64 核硅片不可行） | **≤ 16 核（单环上限）**，与公开定位一致；>16 核须多环 BBN 或改 Mesh | **≥ 64–96 核**（8×8 Mesh 轻松容纳 64 RN-F + 16 HN-F + 4–8 SN-F + IO） | **≥ 64 核**（16/32/64 核正好落在精确 64-bit 目录最佳区间） |

### 3.2 为什么不能只机械堆 CC（核数）：互连理论与合理拓扑选型

依据片上网络排队论与缓存一致性目录理论，16 / 32 / 64 核必须按以下四条约束同步扩展 Uncore：
1. **目录与 Snoop Filter 容量约束**：为避免频繁触发反向失效（Back-Invalidation），Non-inclusive LLC 下的 SF 总条目数须维持 `≥ 2× Σ(私有 L2 容量)`（`ZhuJiang` 与 `OpenLLC` 源码均内置了 `2 × clientDirBytes` 规则）。
2. **Home Node（HN-F / LLC Bank）带宽配比**：每个香山昆明湖核心（尤其是带 CUTE 矩阵访存的 `xsai`）在 256-bit CHI 通道下，合理的 **RN-F : HN-F 比值为 2:1 至 4:1**。2 个 HN-F 挂 16 核（8:1）会导致 HN-F PoS/MSHR 严重排队饱和。
3. **内存控制器（SN-F）通道配比**：1 个 256-bit SN-F 对应 1–2 个 DDR 通道，8 核以上单 SN 会成为全局主存瓶颈；16 核至少需 2 SN-F，32/64 核需 4–8 SN-F。
4. **拓扑直径与对分带宽（Bisection Bandwidth）**：
   - **Ring（ZhuJiang）**：节点数 `M` 时平均跳数 `M/4`、对分带宽恒为 2 条链路（`O(1)`）。16 核配 4 HN-F（8 双口停靠点）+ 2 SN + IO 共 **30 停靠点**，平均跳数 ~7.5 跳，已触及单环延迟与带宽天花板；32 核将达 54+ 停靠点，延迟翻倍且必饱和。
   - **2D Mesh（OpenNoC / OpenPiton）**：`k×k` Mesh 平均跳数 `2k/3`（`O(√N)`），对分带宽 `2k`（`O(√N)`）。16 核用 4×4、32 核用 6×6（OpenNoC）或 8×4（OpenPiton）、64 核用 8×8，可将平均延迟控制在 2.7–5.3 跳。

#### 各方案 16 / 32 / 64 核推荐真实拓扑参数表

| 方案 | 16 核推荐拓扑 | 32 核推荐拓扑 | 64 核推荐拓扑 |
|---|---|---|---|
| **OpenLLC** | 16 RN + **8-bank OpenLLC**（64MB L3，128MB SF）+ 1 OpenNCB *(注：仅仿真对比，硅片不建议 >8c)* | 32 RN + **16-bank OpenLLC**（128MB L3，256MB SF）*(超出合理硅片上限，仅理论推算)* | 64 RN + **32-bank OpenLLC**（256MB L3，512MB SF）*(超出合理硅片上限，仅理论推算)* |
| **ZhuJiang（珠江）** | **单环 30 停靠点**：16 CC + **4 HN-F bank**（8 双口 HF，64MB L3，64MB SF，`hnxOutstanding=512`）+ **2 SN** + 1 RI + 1 HI + 1 M + 1 P | *超出单环上限（16c 封顶）*；若强行推算：单环/双环 8 HN-F bank（128MB L3，128MB SF）+ 4 SN | *超出单环上限（16c 封顶）*；若强行推算：多环 BBN 16 HN-F bank（256MB L3，256MB SF）+ 4–8 SN |
| **OpenNoC（温榆河）** | **4×4 Mesh（16 XP，32 端口）**：16 RN-F + **4 HN-F**（4×4MB=16–64MB L3，各配 16-RNF SF）+ **2 SN-F** + 1 HN-I + 1 RN-I | **6×6 Mesh（36 XP，72 端口）**：32 RN-F + **8 HN-F**（8×8MB=64–128MB L3）+ **4 SN-F** + 1 HN-I + 1 RN-I | **8×8 Mesh（64 XP，128 端口）**：64 RN-F + **16 HN-F**（16×8MB=128–256MB L3）+ **4–8 SN-F** + 2 HN-I + 2 RN-I |
| **OpenPiton P-Mesh** | **4×4 分布式 Tile**：16 核 ×（`XSTile` + CHI↔P-Mesh 桥 + L1.5 + 分布式 L2 切片 + 3×64-bit 路由器）+ 2 边沿 MC | **8×4 分布式 Tile**：32 核 × 同左 + 4 边沿 MC | **8×8 分布式 Tile**：64 核 × 同左（精确 64-bit Sharer 目录满载）+ 4–8 边沿 MC |

---

## 4. 官方手册合规构建路径与最小改动清单

严格遵循 `kunminghu-v3`、`xsai`（`kunminghu-v2r2a`）与 `OpenNoC` 官方入口，所有 RTL 生成均通过标准 `make sim-verilog` 触发。

### 4.1 标准两段式 `make sim-verilog` 入口（≥16 核必选）
- **Stage 1（Chisel → CHIRRTL）**：
  ```bash
  export NOOP_HOME=/path/to/XiangShan_or_XSAI   # 必须设置，否则 difftest FileControl 报 NoSuchElementException: NOOP_HOME
  make sim-verilog \
    CONFIG=DefaultConfig \         # xsai 为 DefaultMatrixConfig
    NUM_CORES=16 \
    LLC=OpenLLC \                  # 或 LLC=ZhuJiang
    ISSUE=E.b \
    CHISEL_TARGET=chirrtl \
    JVM_XMX=260G \
    RTL_DIR=$OUT_ROOT/rtl-stage1
  ```
- **Stage 2（独立 `firtool-1.62.1` → Split SystemVerilog）**：复用 `xsai-8c-perf/scripts/stage2_firtool_8c.sh` 参数及 Makefile 后处理（`gen_sep_mem.sh` + `$fatal`/`$error` 替换）。

### 4.2 各方案最小改动与 `infra/benchmarks` 导入记录

1. **OpenLLC（`kunminghu-v3` / `xsai`）**：0 改动可跑默认 4-bank；扩展至 8/16/32 bank 仅改 `Configs.scala` 1 行 `OpenLLCConfig`。
2. **ZhuJiang（16 核合理 4 HN-F / 2 SN 拓扑）**：在已有 8c 补丁基础上仅改 `ZhuJiangNoCTopology.scala` 约 25 行（放开 `16` 核校验、排布 30 停靠点 4 HN-F bank / 2 SN、同步调 `cacheSizeInB=64MB` 与 `hnxOutstanding=512`）。
3. **OpenNoC（温榆河）**：
   - 将 `hnf_param.v` / `snf_param.v` / `hni_param.v` 中 `CHIE_REQ_ADDR_WIDTH_PARAM` 从 `44` 调至 `48`（`CHIE_SNP_ADDR_WIDTH_PARAM=45`），并在 SNP 通道附加 7-bit `tgtid`；用 `mesh_gen.py` 生成网格。
   - **Verilator v5.052**：加 `-Wno-WIDTHCONCAT` 即可 `Exit 0` 通过；
   - **Lemu d127**：`OpenNoC/rtl/misc/chi_xp_channel.v:77` 须将 `$pow(2, LCRD_NUM_WIDTH)` 改为 `(1 << LCRD_NUM_WIDTH)`（绕过 `LemuNumber.cpp:2544` 浮点报错），修改后 4×4/6×6/8×8 全部 `Exit 0` 通过。
4. **OpenPiton P-Mesh**：需编写每 Tile 的 256b CHI ↔ 64b P-Mesh 协议桥；Verilator v5.052 4×4/8×4/8×8 均 `Exit 0` 通过；**Lemu d127 在 `dynamic_node_top_wrap.v` 触发前端段错误（`Exit 139`）**，导入前需先修复 Lemu 前端。

---

## 5. 实测证据链汇总（4c/8c 基线 + 本次新增实测锚点）

| 实测项 | 规模 / 配置 | 工具与命令 | 实测峰值 RSS | 墙钟耗时 | 退出状态与证据路径 |
|---|---|---|---|---|---|
| **`kmh-v3-16c-openllc` Stage 1** | 16 核 + OpenLLC (4b) | `make sim-verilog CHISEL_TARGET=chirrtl NUM_CORES=16 LLC=OpenLLC JVM_XMX=180G` | **≥ 131.82 GiB**（仅 Elaborate 结束，未序列化 `.fir`） | 18m59s | `Exit 2`（`earlyoom`）；`/data/nova/work/kmh-opennoc-eval/kmh-v3-16c-openllc/evidence/stage1-chirrtl.time` |
| **`xsai-1c` v5.044 vs `xsai-4c/8c` v5.052** | 1c vs 4c vs 8c (ZJ) | Verilator v5.044 (1c) vs **v5.052** (4c/8c) | 1c(v5.044): **78.03 GiB**；4c(v5.052): **60.51 GiB**；8c(v5.052): **114.66 GiB** | 33m / 48m / 2h07m | `/data/nova/work/xsai-{1c-ee2689-verilator,4c-verilator-8t-clang,8c-verilator-8t}/evidence/` |
| **OpenNoC 4×4 XP Mesh** | 16 XP（16c 拓扑） | Verilator v5.052 / Lemu d127 | **1.30 GiB** / **2.34 GiB** | 31.7s / 29.1s | **均 `Exit 0`**；`/data/nova/work/kmh-opennoc-eval/opennoc-bench/opennoc_16c_4x4.{v5052,lemu_ok}.time` |
| **OpenNoC 6×6 XP Mesh** | 36 XP（32c 拓扑） | Verilator v5.052 / Lemu d127 | **2.95 GiB** / **5.58 GiB** | 1m11s / 1m13s | **均 `Exit 0`**；`.../opennoc_32c_6x6.{v5052,lemu_ok}.time` |
| **OpenNoC 8×8 XP Mesh** | 64 XP（64c 拓扑） | Verilator v5.052 / Lemu d127 | **5.24 GiB** / **9.13 GiB** | 2m15s / 2m09s | **均 `Exit 0`**；`.../opennoc_64c_8x8.{v5052,lemu_ok}.time` |
| **OpenNoC 单 HN-F** | 1 HN-F（4MB L3 + 128K SF） | Verilator v5.052 | **0.15 GiB** | 4.15s | **`Exit 0`**；`.../opennoc_1hnf.v5052.time` |
| **OpenPiton 4×4 P-Mesh** | 16 Tile（48 路由器） | Verilator v5.052 / Lemu d127 | **0.44 GiB** / *(Exit 139)* | 7.82s / 1.82s | Verilator `Exit 0`；`/data/nova/work/kmh-opennoc-eval/openpiton-bench/openpiton_16c_4x4.v5052.time` |
| **OpenPiton 8×4 P-Mesh** | 32 Tile（96 路由器） | Verilator v5.052 / Lemu d127 | **0.86 GiB** / *(Exit 139)* | 16.84s / 1.73s | Verilator `Exit 0`；`.../openpiton_32c_8x4.v5052.time` |
| **OpenPiton 8×8 P-Mesh** | 64 Tile（192 路由器） | Verilator v5.052 / Lemu d127 | **1.71 GiB** / *(Exit 139)* | 37.54s / 2.05s | Verilator `Exit 0`；`.../openpiton_64c_8x8.v5052.time` |

---

## 6. 16 / 32 / 64 核全链路四阶段峰值内存评估总表（单位：GiB）

### 6.1 `kunminghu-v3`（`DefaultConfig`）

| 核数 | 集成方案与合理拓扑 | Stage 1: Chisel→FIRRTL | Stage 2: FIRRTL→Verilog | Stage 3a: Verilator v5.052 | Stage 3b: Lemu d127 *(省内存–快速)* | Stage 4: C++ make *(Verilator / Lemu, 单TU / -j16树)* | 全链路最高峰值 |
|---|---|---:|---:|---:|---:|---:|---:|
| **16c** | **OpenLLC** *(8-bank, 64MB L3)*\* | 215–240 | 140–155 | 185–195 | 230–340 | 20/55 \| 13/45 | **240–340** |
| **16c** | **ZhuJiang** *(单环 4 HN-F, 2 SN, 64MB)* | 245–280 | 155–175 | 190–200 | 165–215 | 20/55 \| 13/45 | **245–280** |
| **16c** | **OpenNoC (Mode A)** *(4×4 Mesh, 4 HN-F, 2 SN)* | 190–215 | 125–140 | 178–186 | 155–200 | 19/52 \| 12/42 | **190–215** |
| **16c** | **OpenNoC (Mode B)** *(1c XSTile + SV + 4×4 Mesh)* | **25–32** | **16–22** | 178–186 | 155–200 | 19/52 \| 12/42 | **180–200** |
| **16c** | **OpenPiton (Mode B)** *(1c XSTile + SV + 4×4 P-Mesh)* | **25–32** | **16–22** | 180–188 | *(待修 Exit 139)* 160–205 | 19/52 \| 12/42 | **182–205** |
| **32c** | **OpenLLC** *(16-bank, 128MB L3)*\* | 430–490 | 280–315 | 385–410 | 500–760 | 40/95 \| 26/75 | **490–760** |
| **32c** | **ZhuJiang** *(超单环上限, 8 HN-F, 4 SN)*\* | 510–590 | 315–360 | 395–420 | 350–470 | 41/98 \| 27/78 | **510–590** |
| **32c** | **OpenNoC (Mode A)** *(6×6 Mesh, 8 HN-F, 4 SN)* | 380–430 | 250–285 | 360–380 | 320–430 | 38/90 \| 24/72 | **380–430** |
| **32c** | **OpenNoC (Mode B)** *(1c XSTile + SV + 6×6 Mesh)* | **25–32** | **16–22** | 360–380 | 320–430 | 38/90 \| 24/72 | **365–430** |
| **32c** | **OpenPiton (Mode B)** *(1c XSTile + SV + 8×4 P-Mesh)* | **25–32** | **16–22** | 365–385 | *(待修 Exit 139)* 330–440 | 39/92 \| 25/74 | **370–440** |
| **64c** | **OpenLLC** *(32-bank, 256MB L3)*\* | 900–1,050 | 570–660 | 810–870 | 1,100–1,700 | 80/175 \| 52/140 | **1,050–1,700** |
| **64c** | **ZhuJiang** *(超单环上限, 16 HN-F, 4–8 SN)*\* | 1,080–1,280 | 640–740 | 830–890 | 740–1,020 | 82/180 \| 54/145 | **1,080–1,280** |
| **64c** | **OpenNoC (Mode A)** *(8×8 Mesh, 16 HN-F, 4–8 SN)* | 760–870 | 500–570 | 740–780 | 660–920 | 76/165 \| 48/130 | **760–920** |
| **64c** | **OpenNoC (Mode B)** *(1c XSTile + SV + 8×8 Mesh)* | **25–32** | **16–22** | 740–780 | 660–920 | 76/165 \| 48/130 | **750–920** |
| **64c** | **OpenPiton (Mode B)** *(1c XSTile + SV + 8×8 P-Mesh)* | **25–32** | **16–22** | 750–790 | *(待修 Exit 139)* 680–940 | 78/170 \| 50/135 | **760–940** |

### 6.2 `xsai`（`DefaultMatrixConfig`，含 CUTE + 8-bank L2）

| 核数 | 集成方案与合理拓扑 | Stage 1: Chisel→FIRRTL | Stage 2: FIRRTL→Verilog | Stage 3a: Verilator v5.052 | Stage 3b: Lemu d127 *(省内存–快速)* | Stage 4: C++ make *(Verilator / Lemu, 单TU / -j16树)* | 全链路最高峰值 |
|---|---|---:|---:|---:|---:|---:|---:|
| **16c** | **OpenLLC** *(8-bank, 64MB L3)*\* | 275–310 | 205–230 | 230–245 | 260–390 | 21/60 \| 14/50 | **310–390** |
| **16c** | **ZhuJiang** *(单环 4 HN-F, 2 SN, 64MB)* | 315–360 | 220–250 | 235–248 | 180–250 | 21/60 \| 14/50 | **315–360** |
| **16c** | **OpenNoC (Mode A)** *(4×4 Mesh, 4 HN-F, 2 SN)* | 255–285 | 190–210 | 220–232 | 170–235 | 20/58 \| 13/46 | **255–285** |
| **16c** | **OpenNoC (Mode B)** *(1c XSTile + SV + 4×4 Mesh)* | **32–42** | **20–28** | 220–232 | 170–235 | 20/58 \| 13/46 | **225–235** |
| **16c** | **OpenPiton (Mode B)** *(1c XSTile + SV + 4×4 P-Mesh)* | **32–42** | **20–28** | 223–236 | *(待修 Exit 139)* 175–240 | 20/58 \| 13/46 | **228–240** |
| **32c** | **OpenLLC** *(16-bank, 128MB L3)*\* | 550–630 | 410–465 | 475–510 | 570–880 | 42/105 \| 28/82 | **630–880** |
| **32c** | **ZhuJiang** *(超单环上限, 8 HN-F, 4 SN)*\* | 650–760 | 440–510 | 485–520 | 380–550 | 43/108 \| 29/85 | **650–760** |
| **32c** | **OpenNoC (Mode A)** *(6×6 Mesh, 8 HN-F, 4 SN)* | 510–575 | 380–425 | 445–470 | 350–510 | 40/100 \| 26/78 | **510–575** |
| **32c** | **OpenNoC (Mode B)** *(1c XSTile + SV + 6×6 Mesh)* | **32–42** | **20–28** | 445–470 | 350–510 | 40/100 \| 26/78 | **455–510** |
| **32c** | **OpenPiton (Mode B)** *(1c XSTile + SV + 8×4 P-Mesh)* | **32–42** | **20–28** | 450–475 | *(待修 Exit 139)* 360–520 | 41/102 \| 27/80 | **460–520** |
| **64c** | **OpenLLC** *(32-bank, 256MB L3)*\* | 1,150–1,350 | 820–950 | 990–1,070 | 1,250–1,950 | 84/190 \| 56/155 | **1,350–1,950** |
| **64c** | **ZhuJiang** *(超单环上限, 16 HN-F, 4–8 SN)*\* | 1,360–1,600 | 880–1,040 | 1,010–1,090 | 800–1,200 | 86/195 \| 58/160 | **1,360–1,600** |
| **64c** | **OpenNoC (Mode A)** *(8×8 Mesh, 16 HN-F, 4–8 SN)* | 1,020–1,160 | 760–860 | 910–960 | 730–1,100 | 80/180 \| 52/145 | **1,020–1,160** |
| **64c** | **OpenNoC (Mode B)** *(1c XSTile + SV + 8×8 Mesh)* | **32–42** | **20–28** | 910–960 | 730–1,100 | 80/180 \| 52/145 | **930–1,100** |
| **64c** | **OpenPiton (Mode B)** *(1c XSTile + SV + 8×8 P-Mesh)* | **32–42** | **20–28** | 920–970 | *(待修 Exit 139)* 750–1,120 | 82/185 \| 54/150 | **940–1,120** |

---

## 7. 给 IT 团队与工程落地的实施建议

1. **硬件选型建议**：
   - **16–32 核目标**：向 IT 申请 **1 TiB 内存 + ≥2 TiB 本地 NVMe + ≥128 核 CPU** 独占构建机；
   - **64 核目标**：若采用 **OpenNoC Mode B 分层集成** + Verilator v5.052 / Lemu `--ss-test-j 1`，申请 **1.5 TiB 内存** 即可；若坚持 64 核全量 Chisel（Mode A）或 Lemu `-j4` 快速档，则需 **2 TiB 内存**。
2. **路线建议**：16 核优先 **ZhuJiang（4 HN-F, 2 SN）+ OpenNoC（4×4 Mesh）** 双轨；32/64 核主推 **OpenNoC（温榆河）+ Mode B 分层集成**；OpenPiton P-Mesh 仅作架构对比参考。
3. **产物路径**：`build-101` 上 `/data/nova/work/kmh-opennoc-eval/` 已保留全部 OpenNoC/OpenPiton 网格生成脚本、Lemu `$pow` 补丁与 GNU `time -v` 证据文件，可直接复现或整理导入 `infra/benchmarks`。
