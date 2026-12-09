# 香山 ZhuJiang（珠江）21 停靠点 CHI 双向环互连与一致性微架构深度解析

本文档系统整理了开源香山 **ZhuJiang（珠江）** 片上互连架构中 **21 停靠点（21-Stop）对称交错双向环拓扑** 的核心原理，涵盖拓扑构成与 PPA 权衡、AMBA 5 CHI 协议与一致性目录机制、伪共享与硬件原子指令实现，以及面向 RTL/FPGA 的性能实测方法论。

---

## 一、 21 停靠点双向环拓扑与核心概念辨析

### 1.1 物理版图视图（双行跑道结构）
在芯片物理实现（Floorplan）中，双向环被拉平为**南北两条平行主干道 + 东西两条短折返边**的跑道（Racetrack）结构：

```text
  (左) --------------------------------------------------------------------> (右)
上链 (hfpId=0): HF(0,0) - CC0 - HF(1,0) - CC1 - HF(2,0) - CC2 - HF(3,0) - CC3
                 ^                                                         |
                 P - M                                                RI - HI
                 |                                                         v
下链 (hfpId=1): CC7 - HF(0,1) - CC6 - HF(1,1) - CC5 - S(mem_0) - HF(2,1) - CC4 - HF(3,1)
  (左) <-------------------------------------------------------------------- (右)
```

### 1.2 21-Stop 的精确构成
21 个停靠点由 `8 CC + 4 × 2 HFP + P + M + S + RI + HI = 21` 组成：

| 拓扑符号 | CHI 协议角色 | 逻辑模块与端口构成 | 占用 Stop 数 | 核心职责 |
| :--- | :--- | :--- | :---: | :--- |
| **`CC0` ～ `CC7`** | `RN-F` | 8 个 CPU Cluster（默认 1 CC = 1 Core = 1 Hart） | **8** | 具备硬件一致性私有 L1/L2 Cache 的处理器核 |
| **`HF(0..3, 0..1)`** | `HN-F` | 4 个逻辑 `HN-F`（DongJiang）$\times$ 2 个环口（`hfpId = 0/1`） | **8** | 分布式共享 LLC、一致性目录（Snoop Filter）与序列化点（PoS） |
| **`P`** | 非协议节点 | 1 个 Pipeline Stop（打拍站） | **1** | 纯寄存器切分西侧折返长走线，保障主频时序收敛（+1 拍延迟） |
| **`M`** | `MN` | 1 个 Misc Node（杂项节点） | **1** | 负责 DVM（跨核 TLB / ICache 失效）广播 |
| **`S(mem_0)`** | `SN-F` | 1 个主存从节点（`outstanding = 128`） | **1** | 对接片外主存控制器（DDR PHY）的 CHI 桥接端口 |
| **`RI`** | `RN-I` | 1 个 I/O 请求节点 | **1** | 供 PCIe/DMA 等无缓存外设发起 I/O 一致性访存 |
| **`HI`** | `HN-I` | 1 个 I/O 主节点 | **1** | 供 CPU 访问非缓存（Non-Cacheable / Device）MMIO 外设 |
| **合计** | — | — | **21** | $8 + 8 + 1 + 1 + 1 + 1 + 1 = 21$ |

### 1.3 易混淆概念的层级辨析
* **`RN-F` vs. `CC`**：`RN-F` 是 AMBA 5 CHI **协议层**定义的抽象角色（所有带一致性私有缓存的请求节点，包括 CPU、一致性 NPU/GPU、CXL 桥）；`CC`（CPU Cluster）是具体芯片**微架构/物理层**实现 `RN-F` 接口的硬件实体（在扩展配置中，1 个 `CC` 也可在簇内挂载 2～4 个物理核共享 1 个 `RN-F` 环口）。
* **`HN-F` vs. `HFP`（`hfpId`）**：`hfp` 全称为 **HN-F Port**。在 ZhuJiang 中，1 个逻辑 `HN-F`（DongJiang 实例）拆出 `hfpId = 0`（北链）和 `hfpId = 1`（南链）两个独立 CHI 环口，各占 1 个 Ring Stop，以实现单 `HN-F` 环网吞吐翻倍并消除单侧热点。
* **`HF` vs. `CHI Stop`**：两者是**协议业务层（DongJiang）**与**网络传输层（XiJiang Ring Stop）**的解耦挂载关系。`CHI Stop` 仅解析 `TgtID`/`SrcID` 与流控信号执行路由直通、注入与弹出；`HF` 负责完整的缓存一致性协议、查目录与 LLC 读写。

---

## 二、 拓扑结构与工程权衡（PPA）

### 2.1 为什么 `HF` 仅分布于南北两链，而不在东西折返边？
1. **$2^n$ 硬件哈希约束**：8 个 `HFP`（$2^3$）允许 RN SAM 仅用 3-bit 组合逻辑或简单 XOR 即可在单拍内完成均匀地址交错，避免昂贵的非 2 次幂取模运算。
2. **版图与边缘 I/O 约束**：`CC` 与 `HF`（含大容量 SRAM）为重型规整模块，适合排布在芯片主体南北直道；东侧折返边放置轻量级的 `RI`/`HI` 便于就近对接芯片边缘 PCIe/外设 I/O；西侧折返边放置 `M` 与纯打拍站 `P` 以缓解数千根顶层环网金属线 180° 转向时的绕线拥塞（Routing Congestion）。
3. **平均跳数最优**：南北两链形成 `HF - CC` 1:1 交错布局，使每个核心左右紧邻两个 `HF`。

### 2.2 `CC : HFP = 1 : 1` 端口配比的理论依据
这里的 `1 : 1` 本质是 **`RN-F` 环口数与 `HN-F` 环口数之比**（8 `CC` : 8 `HFP`）：
* **流量守恒与协议放大**：设全环有 $N$ 个 `CC` 端口、$M$ 个 `HFP` 端口，单 `HFP` 需承接的到达率为：
  $$\lambda_{\text{HFP}} = \frac{N}{M} \cdot \lambda_{\text{CC}} \cdot \alpha \quad (\alpha \ge 1)$$
  由于 `HFP` 侧存在控制面放大（如 DCT 侦听、DMT 转发、I/O 注入），且 `CC` 与 `HFP` 的物理 CHI 链路服务率上限相同（$\mu_{\text{HFP}} = \mu_{\text{CC}}$），若采用 `2 : 1` 会导致 `HFP` 提前饱和并触发 `RetryAck` 风暴；若采用 `1 : 2` 则环网停靠点暴涨、直径恶化。
* **排队论安全区**：排队等待延迟满足 $W_q \propto \frac{\rho}{1 - \rho}$（其中 $\rho = \lambda_{\text{HFP}} / \mu_{\text{HFP}}$）。`1 : 1` 配比将高负载下的 `HFP` 利用率压制在线性安全区内，兼顾低延迟与高吞吐。

### 2.3 单主存通道 `S(mem_0)` 的位置选择与合理性评估
* **局部不对称换取全局流量均衡**：插入唯一 `S(mem_0)` 使原本对称的 20 停靠点变为奇数 21 停靠点，打破了 `HF(2,1)` 与 `CC5` 之间的 1 跳节距。但将其置于**索引 13 处**，恰好将 8 个 `HF` 到 `S(mem_0)` 的最短路径**精确对半切分为 4-CW（顺时针，均值 5.0 跳）与 4-CCW（逆时针，均值 6.0 跳）**，同时在版图上紧邻芯片底部的 DDR PHY。
* **带宽与 `outstanding = 128` 的自洽性**：以 256-bit `DAT` @ 2.0 GHz 为例，单 `SN-F` 环口全双工峰值读/写带宽各为 $32\text{ B/cycle} \times 2.0\text{ GHz} = 64\text{ GB/s}$（可喂饱 1 条 DDR5-6400 通道，8 核均摊 $8\text{ GB/s}$）。在主存延迟 $L \approx 160 \sim 200\text{ cycles}$ 下，由利特尔法则（Little's Law）得打满带宽所需在途事务数：
  $$N = \lambda \times L = 0.5\text{ req/cycle} \times (160 \sim 200)\text{ cycles} = 80 \sim 100\text{ reqs}$$
  配置 `outstanding = 128` 留出了约 25%～35% 的余量吸收 DDR 刷新与行冲突延迟。
* **场景合理性**：对于**学术验证、RTL 仿真、FPGA 原型及中低负载嵌入式 8 核**，单 `S(mem_0)` 合理且节省资源；但对于**高性能桌面/服务器 8 核**，单通道会成为明显带宽瓶颈并在南侧环段形成局部热点，需升级为 **22-stop 双主存拓扑**（北侧对称增加 `S(mem_1)`）。

### 2.4 两级地址译码与内部 Bank 寻址
物理地址由 RN SAM 静态全局哈希映射至 8 个 `HFP`（不按物理距离“就近”路由，以保证全局唯一的一致性点 PoC）。若每个 `HFP` 内部对应 2 个 1RW SRAM Bank（缓解读写冲突），则全片共 16 个 Bank，采用两级译码（以 48-bit 地址、16 MB LLC、16-way、64B 行 为例）：
* `Addr[5:0]`（6 bit）：64B 缓存行内字节偏移。
* `Addr[8:6]`（3 bit）：**第 1 级（RN SAM）**，路由至 8 个 `HFP` 之一（2 bit 选 `HN-F`，1 bit 选 `hfpId`）。
* `Addr[9]`（1 bit）：**第 2 级（`HF` 内部）**，路由至内部 2 个 SRAM Bank 之一。
* `Addr[19:10]`（10 bit）与 `Addr[47:20]`（28 bit）：目标 Bank 内的 Set Index 与 Tag 比对。

---

## 三、 AMBA 5 CHI 协议与一致性微架构

### 3.1 四通道全双工架构与典型事务场景
CHI 环网包含 **`REQ`（请求）、`RSP`（响应）、`SNP`（侦听）、`DAT`（数据）** 四个独立全双工物理通道，配合 **L-Credit（`LCRDV`）** 信用流控消除协议级死锁。典型微架构流转如下：
1. **跨核脏数据直传（DCT, Direct Cache Transfer）**：`CC0` 读缺失 $\rightarrow$ `HF` 查目录发现 `CC3` 独占 $\rightarrow$ `HF` 向 `CC3` 单播 `SnpSharedFwd` $\rightarrow$ `CC3` 直接通过 `DAT` 将 64B 脏数据转发给 `CC0`，压缩为 3 跳三角路由，最后 `CC0` 向 `HF` 发送 `CompAck` 闭环。
2. **主存缺失直传（DMT, Direct Memory Transfer）**：`HF` 查 LLC 与目录双未命中 $\rightarrow$ 向 `S(mem_0)` 转发 `ReadNoSnp`（携带原始请求核 `ReturnNID`）$\rightarrow$ `S(mem_0)` 读出数据后直接通过 `DAT` 发回请求核，跳过 `HF` 二次中转。
3. **I/O 一致性与 DVM 广播**：外设经 `RI` 发 DMA 请求至 `HF`，由 `HF` 代为侦听 `CC` 实现硬件 I/O 一致性；CPU 经 `HI` 访问非缓存 MMIO；跨核 TLB 失效经 `M`（`MN`）向全核广播 `SnpDVMOp`。

### 3.2 一致性目录（Snoop Filter）与 MESI/MOESI 的正交关系
* **MESI / MOESI 是“状态机模型（What）”**：定义核心私有缓存中缓存行的合法权限与迁移规则。CHI 核心侧采用 MOESI 精细化五态：`I`、`SC`（SharedClean）、`SD`（SharedDirty，对应 `O`）、`UC`（UniqueClean，对应 `E`）、`UD`（UniqueDirty，对应 `M`）。
* **一致性目录是“追踪与通信机制（How）”**：位于 `HF` 内，与 Non-Inclusive LLC 数据阵列（`SelfDir`）解耦，采用 **Inclusive（严格包含）** 策略（`ClientDir`）记录持有副本的核心位向量（Bitmask），用于精准点对点单播侦听。
* **脏副本定位原理**：`HF` 目录并不区分核心处于 `UC` 还是 `UD`（`UC` $\rightarrow$ `UD` 为核内静默升级），只要目录标记某核拥有 `Unique` 权限，`HF` 即按最坏情况向其发射 `SnpSharedFwd`；若该核已静默淘汰（`I`），则回复 `SnpResp_I`，由 `HF` 兜底转去访问主存。

### 3.3 缓存淘汰与目录溢出的兜底机制（反向失效）
* **L1/L2 淘汰行为**：**脏行（`UD`/`SD`）淘汰必须发送 `WriteBackFull`**；**干净行（`UC`/`SC`）淘汰可选发送 `Evict`**（仅 `REQ` 无数据，提前释放目录）或**静默淘汰**（省带宽但残留目录假阳性）。
* **目录溢出与反向失效（Back-Invalidation）**：即使目录容量按核心私有缓存总行数的 $1.5\times \sim 2.0\times$ 过量配置，仍可能因组相联冲突导致某组满载。此时 `HF` 挑选牺牲表项 `Addr_V`，向其位向量指向的核心单播 **`SnpCleanInvalid`**，强制驱逐核心私有缓存中的副本（若有脏行则收回写回），收齐响应后方可覆盖目录槽位。

---

## 四、 并发写入、伪共享与硬件原子指令

### 4.1 SWMR 铁律与伪共享（False Sharing）
硬件严格遵守**单写多读不变量（SWMR）**：任意时刻同一 64B 缓存行绝不会在两个核心同时存在脏副本（CHI 下 `SD` 至多 1 个，其余均为 `SC`）。
* **真共享 vs. 伪共享**：由于 MESI 与 CHI 的最小追踪粒度是 **64 Byte 缓存行**，多核并发写入同一行内的**不同字节/位域（伪共享）**与写入**完全相同的地址（真共享）**在底层硬件行为上完全一致——均会由 `HF`（PoS）强行串行化，引发剧烈的 **Cache Line Ping-Pong（缓存行乒乓）**。
* **跨层级代价**：同核 SMT 不触发 MESI 乒乓；同环多核单次写延迟飙升至 $40 \sim 80+$ cycles；跨 Chiplet/Die 达 $120 \sim 200$ cycles；跨 Socket NUMA 可达 $250 \sim 400+$ cycles。软件上需通过 `alignas(64)` 或 C++17 的 `std::hardware_destructive_interference_size` 消除伪共享。

### 4.2 硬件原子指令的三种微架构实现
现代处理器实现 `mutex` 与 `std::atomic` 底层极少使用全局总线锁（Bus Lock），而是深度复用 MESI/CHI 机制：

| 实现机制 | 代表指令 / 协议 | 核心原理与 MESI/CHI 交互 | 优缺点与适用场景 |
| :--- | :--- | :--- | :--- |
| **缓存行锁定（Near Atomics）** | x86 `LOCK`、RISC-V `AMO`、ARM LSE | 通过 MESI 夺取 `M`/`UD` 独占权 $\rightarrow$ 临时挂起（Defer）该行外部 Snoop $\rightarrow$ 本地 L1 完成 RMW $\rightarrow$ 解锁放行 Snoop | 低竞争延迟极低（数拍）；高竞争引发严重缓存行乒乓 |
| **LL/SC（乐观并发）** | RISC-V `LR`/`SC`、ARM `LDXR`/`STXR` | 每 Hart 私有 **1 个保留寄存器**记录地址；监听外部 MESI 失效侦听，一旦命中则清零保留位，导致 `SC` 失败重试 | 不阻塞 Snoop、组合灵活；高竞争易活锁。单核嵌套直接覆盖，上下文切换自动清空，永不“溢出” |
| **网内远端原子（Far Atomics）** | AMBA 5 CHI `AtomicLoad/Store/Swap/Compare` | 核心不拉取 64B 行，直接发送 4B/8B 操作数至 `HF`；由 `HF` 回收副本并在内部 ALU 串行完成 RMW | **彻底消除高竞争跨核乒乓**；低竞争时单次跨环延迟高于 L1 命中 |

### 4.3 Far Atomics 的软件控制与 RISC-V 编译器选型
* **Far Atomics 控制**：用户态 ISA 不允许逐条指令硬编码 Near/Far，但可通过三种方式控制：① 特权级系统寄存器（如 ARM Neoverse 的 `CPUECTLR_EL1` / `CPUACTLR2_EL1`）；② 页表内存属性（Non-Cacheable / Device 内存强制走 Far）；③ 指令选型（仅单条 RMW 指令如 `AMO`/LSE 可卸载为 Far，`LR`/`SC` 绝对不能）。
* **RISC-V 编译器决策**：GCC/LLVM 优先生成 `amoadd.w` 等单条 `Zaamo` 指令（避免活锁、代码紧凑、可享 Far Atomics 红利）；仅在缺少原生 AMO 对应时（如无 `Zacas` 扩展时的 `CAS`，或无 `Zabha` 扩展时的 8/16-bit 算术原子加——因位运算无进位仍可用 `amoor.w`，但算术加会跨字节进位污染）才回退为 `lr.w`/`sc.w` 循环。

---

## 五、 拓扑性能评估与实测方法论

### 5.1 为什么不能用 CoreMark 评估 21-stop vs. 22-stop？
CoreMark 单核默认数据集仅约 **2 KB**（含代码 $\le 32\text{ KB}$），在 8 核现代乱序处理器上 99.9%+ 的访存直接命中私有 L1/L2 Cache，几乎不产生环网 CHI 流量与主存缺失，因此会得出“增加第二个主存通道 `S(mem_1)` 毫无收益（$\text{ROI} \approx 0$）”的错误结论。

### 5.2 推荐测试负载与关键监控指标（Metrics）
* **推荐负载**：
  * **RTL 仿真首选**：Standalone NoC **CHI 流量发生器（Traffic Generator）**，扫参绘制“吞吐-延迟曲棍球棒曲线（Hockey-Stick Curve）”。
  * **FPGA / 硅片实测**：**STREAM**（大数组流式读写压测主存带宽上限）、**Pointer Chasing**（满载访存延迟与 P99 长尾延迟）、**SPEC CPU2017** 内存密集型子项（`lbm`、`mcf`、`bwaves`）。
* **核心微架构指标**：
  1. **各环段链路利用率（Link Utilization）**：检查 21-stop 中 `S(mem_0)` 两侧环段是否出现 85%+ 的局部热点。
  2. **L-Credit 饥饿率（Credit Stall Cycles）**：直接量化环网反压强度。
  3. **`S(mem_0)` 的 Outstanding 槽位占用率**：若 128 槽位长期满载，说明瓶颈在主存并发度，升级 22-stop 的 ROI 极高。
  4. **`HF` 的 `RetryAck` 重试率**：衡量目标 `HF` 拥塞与 MSHR 冲突的直接信号。