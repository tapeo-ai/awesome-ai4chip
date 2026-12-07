---
title: "EDA Optimization"
description: "电路表示与性能预测、RTL 与逻辑优化、物理设计和模拟电路设计。"
---

覆盖电路表示与性能预测、RTL 与逻辑优化、物理设计和模拟电路设计，方法包括表示学习、强化学习、搜索与可微优化。

## Circuit Representation & Performance Prediction

- [Clock-Mesh GNN Surrogate](https://arxiv.org/abs/2611.01473)（2026） — 用图网络代理 SPICE，预测时钟网格在片上变异下的延迟、slew、skew 和功耗，并据此搜索缓冲方案。
- [DeepGate4](https://github.com/zyzheng17/DeepGate4-ICLR-25)（2025） — 结合 GNN 编码器和稀疏图 Transformer，以门级和图级多任务监督学习大规模 AIG 的功能与结构表示。 [论文](https://arxiv.org/abs/2502.01681)
- [L2P](https://arxiv.org/abs/2611.38565)（2026-11-28，补录） — 先从版图与寄生提取数据学习实现图和物理量，再用少量带 testbench 的版图后仿真标签对齐电路 QoR，减少模拟版图质量预测的昂贵监督需求。
- [Multimodal Thermal Solver for 3DICs](https://doi.org/10.1109/MLCAD65511.2025.11189201)（2025） — UMD 与 Synopsys 结合分块热响应学习、多模态映射和线性叠加，预测不同芯片尺寸与功率分布下的热场。 [技术演讲](https://www.ieee-edps.com/archives/2025/c/0400chang.pdf)
- [Pieceformer](https://arxiv.org/abs/2506.15907)（2025） — Georgia Tech 与 Cadence 结合消息传递、分区图 Transformer 和对比自监督学习，衡量网表相似性并复用设计划分经验。
- [TRACE](https://github.com/zyzheng17/TRACE_DAC26)（2026） — 用按逻辑层级计算的 Transformer 编码 RTL 和网表，通过功能偏移预测与对比学习获得电路表示。 [论文](https://arxiv.org/abs/2509.21886) [数据](https://huggingface.co/datasets/zyzheng23/TRACE_dataset)

## RTL & Logic Optimization

- [ASPEN](https://research.nvidia.com/labs/electronic-design-automation/publication/deng2025aspen/)（2025） — Cornell、NVIDIA 与 UMD 让 LLM 提议和选择 e-graph 重写规则，再用 PPA 反馈搜索功能等价的 RTL 数据通路。 [论文](https://www.csl.cornell.edu/~zhiruz/pdfs/aspen-mlcad2025.pdf)
- [Beyond Equivalence](https://arxiv.org/abs/2612.01783)（2026） — 将逐周期等价契约放宽为任务输入输出正确性，让 agent 搜索调度、访存顺序与架构；在固定工作负载上分别优化面积–运行时间、能耗与数据搬运代价。
- [DiffScope](https://arxiv.org/abs/2611.27035)（2026） — 将候选的在线面积轨迹与基准 RTL 的完整综合轨迹配对，以校准下界提前停止无竞争力的综合运行，减少 agent RTL 搜索的评估开销而无需训练预测器。
- [LLM-Assisted RTL Clock Gating](https://arxiv.org/abs/2611.29461)（2026-11-22，补录） — 按用户选择的 Idle、Typical 或 Peak 工作负载定位低效门控寄存器，由四类 agent 改写 RTL，仅接受等价且满足面积、时序约束的综合后降功耗改动。
- [PRISM](https://arxiv.org/abs/2611.11051)（2026-11-08，补录） — 用综合结果训练成对排序奖励模型，结合不确定性与候选多样性分配 Design Compiler 调用预算，以编译和仿真筛选 LLM 改写并维护 PPA Pareto 档案。
- [RTL–Synthesis Co-Optimization](https://arxiv.org/abs/2611.29582)（2026） — 用区域图表示和 PPA 反馈训练高斯过程，以贝叶斯优化和 LLM 路由器选择修改 RTL 或综合算法，再将区域改动整合到设计。
- [SynAct](https://arxiv.org/abs/2608.12751)（2026） — 读取实时综合报告和工具知识，闭环选择命令并优化时序及 PPA。

## Physical Design Optimization

- [AgentDRC](https://arxiv.org/abs/2611.31876v2)（2026） — 用多模态几何特征和结构化空间关系过滤无关图形，协调四类 agent 修复 DRC，并以几何与语义约束复核；代码和任务计划在录用后开放。
- [AION](https://github.com/esl-epfl/aion_framework)（2026） — 让 agent 用受约束 Python 原语生成 IHP SG13G2 定制标准单元，仅由宿主执行的 DRC、LVS、可布线性与收益检查决定是否扩充单元库，再进入 RTL-to-GDS 流程；论文报告流片设计的实现结果。 [论文](https://arxiv.org/abs/2612.07261)
- [AlphaChip / Circuit Training](https://github.com/google-research/circuit_training) — 用分布式深度强化学习进行芯片宏单元布局，公开训练框架与 checkpoint。
- [C3PO](https://research.nvidia.com/labs/electronic-design-automation/publication/lu2026aspdac/)（2026） — NVIDIA 以 GPU 可微优化联合处理时序、可布线性与线长，并在布局迭代中调整多目标权重。 [论文](https://hhsiao30.github.io/papers/yichen_apsdac26__Camera_Ready_eXpress.pdf)
- [CROP](https://arxiv.org/abs/2507.02128)（2025） — Duke 与 Synopsys 将 RTL 分层摘要转成设计向量，检索相似电路的参数经验，再用 RAG 与 LLM 引导 EDA 流程调参。
- [CU-3D](https://arxiv.org/abs/2611.11475)（2026） — 基于商业 EDA 与 ASAP7 模型构建面对面混合键合 3D IC 的 RTL-to-GDS 流程，联合分配数据、时钟与电源键合点并协调分区、布局、CTS 和布线。
- [DiversePlace](https://github.com/William030422/NIPS2026-DiversePlace)（2026） — 以逐步扩展布局时域的 PPO 和质量门控多样性奖励，保留多种 HPWL 有竞争力的宏布局供后续选择；公开 ISPD2005 训练配置与实现。 [论文](https://arxiv.org/abs/2611.34472)
- [DREAMPlace](https://github.com/limbo018/DREAMPlace) — 借用深度学习计算框架和 GPU 加速全局及详细布局，为学习型物理设计提供基础。
- [E-Layout](https://arxiv.org/abs/2610.26432)（2026） — 通过 e-graph 等价饱和、图检索增强生成与设计级时序反馈 RL，联合选择布局后子电路的逻辑变换和物理实现。
- [EGGPlacer](https://arxiv.org/abs/2610.33099)（2026） — 在反向扩散中注入解析布局与可微热模型反馈，联合考虑标准单元分布、全网表线长和温度，引导宏单元布局。
- [Flow-Matching Global Routing](https://arxiv.org/abs/2611.02304)（2026-11-02，补录） — 用 flow matching 预测全局布线代价图，再以受约束 A* 连接多端网络，研究线长、过孔与拥塞约束下的搜索和跨规模泛化。
- [GRADPlace](https://arxiv.org/abs/2611.27287)（2026-11-20，补录） — 把概率加权候选布线表示为随单元移动的线段，将静电布线目标的梯度传回单元坐标，以布线反馈改善可布通性。
- [LEGO-Size](https://research.nvidia.com/labs/electronic-design-automation/publication/lu2025ispd/)（2025） — NVIDIA 对库单元序列进行专用 Transformer 自监督预训练和监督学习，再用 GPU 可微时序分析优化门尺寸。 [论文](https://research.nvidia.com/labs/electronic-design-automation/papers/yichen_LEGO_ispd25.pdf)
- [OpenROAD AutoTuner](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts/tree/master/tools/AutoTuner) — 通过分布式超参数搜索自动调节 RTL-to-GDS 流程参数，并收集 PPA 指标。
- [Physics-Grounded Graph Agents for DRC](https://github.com/RainsunYe/DRC-Agent)（2026） — 用依赖图界定跨区域修复范围，检索验证过的成功与失败经验，再从兼容图选择联合修复组合；LLM 规划与确定性几何执行分离，提交前做全版图联合验证。 [论文](https://arxiv.org/abs/2612.05220)
- [PILOT-Agent](https://arxiv.org/abs/2611.37032)（2026） — 把物理设计阶段配置前缀构成蒙特卡洛搜索树，由 LLM 提议、代理模型筛选和 Pareto 档案分配全流程执行预算，搜索干净且可行的多目标方案。
- [qLevelPlace](https://arxiv.org/abs/2611.04019)（2026） — 将 RSFQ 电路的逻辑门与 splitter 分阶段布局，用时序感知的二次代价惩罚长互连；在基准电路上相对 qPlace 平均达到 2.65 倍时钟频率，并减少 51% 面积。
- [Reverse Seam-Carving](https://github.com/ABKGroup/ReverseSeamcarving)（2026-11-21，补录） — 在固定芯片面积与利用率下预置贯穿核心的低密度空白带，以单次参考运行校准 SeamGain 参数选择，并在 OpenROAD/ASAP7 中评估布线后线长。 [论文](https://arxiv.org/abs/2611.28511)
- [TAPCO-G](https://arxiv.org/abs/2611.13931)（2026） — 由外层 agent 调整或改写时序修复策略，内层以 STA 锚定图模型和分级功耗估计筛选候选，再用实际物理实现反馈优化布局后功耗与时序。

## Analog Circuit Design

- [AnalogGenie](https://github.com/xz-group/AnalogGenie)（2025） — 把电路转换成器件引脚序列，从头训练约 12M 参数的自回归 Transformer，生成模拟电路拓扑。 [论文](https://openreview.net/forum?id=jCPak79Kev) [数据](https://huggingface.co/datasets/JianGao666/AnalogGenie)
- [AnalogScout](https://arxiv.org/abs/2610.37319)（2026） — 复用已验证设计，以 gm/Id 查找表做局部尺寸计算，再结合全局搜索和全角 SPICE 验证，在固定仿真预算下优化 SKY130 OTA。
- [APPlace](https://github.com/bingyang1132/applace)（2026） — 以可微目标联合优化模拟器件位置与端口接入点，再通过保持结构的合法化改善布线条件；提供 Rust 实现和无需 PDK 的抽象算例。 [论文](https://arxiv.org/abs/2610.39515)
- [AstRL](https://arxiv.org/abs/2602.12402)（2026） — 以图神经网络作为晶体管拓扑策略，结合专家行为克隆、PPO 和仿真反馈生成模拟与混合信号电路。
- [CleanRoute](https://arxiv.org/abs/2611.20047v2)（2026-11-15，补录） — 通过分层 DRC 规则执行、按电流镜关系构建供电树和器件金属边缘对齐的布线网格，兼顾商业 40 nm OTA 的规则合规、LVS 与版图后性能。
- [LAMP](https://arxiv.org/abs/2610.39882)（2026） — 让 LLM 根据多模态布局检查点组合约束、布局、合法化和轻量评估工具，并重组层次；在两个 SMIC 180 nm 电路上评估版图后性能。
- [PVTSizing 2.0](https://arxiv.org/abs/2611.22328)（2026） — 以损失引导的更新和 critic 引导的局部细化优化跨 PVT 尺寸；独立数值优化器可由 agent 调用，并可选用 LLM 提供参数关系指导搜索。
- [Route-Aware EM Surrogate](https://arxiv.org/abs/2611.00409)（2026） — 为同一工艺节点的走线训练可跨匹配网络复用的电磁导纳代理，在商用 65 nm CMOS 上对 LC 匹配网络做版图后无源微调，并以全版图电磁仿真验收。
