---
title: "DSE (Design Space Exploration)"
description: "通过搜索、仿真与性能建模探索加速器架构、映射和集群配置。"
---

## 搜索与实验框架

- [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)（2025–2026） — 结合 LLM、程序进化与自动验证优化算法，官方披露了 TPU 算术电路、训练 kernel 和数据中心调度案例。 [后续实践](https://deepmind.google/blog/alphaevolve-impact/)
- [ArchGym](https://github.com/srivatsankrishnan/oss-arch-gym)（2023） — 统一搜索算法与架构模拟器接口，用于机器学习驱动的设计空间探索和实验数据收集。 [论文](https://arxiv.org/abs/2306.08888)
- [BOOMerang](https://arxiv.org/abs/2611.25438)（2026） — 用双向 agent 循环把 BOOM RTL 对齐到 gem5 性能模型，再将模拟器中的微架构特性转回 RTL，连接高层探索与周期级实现验证。
- [CHIA](https://github.com/ucb-bar/chia)（2026） — 用工作流图和可扩展运行时组织 AI 驱动的硬件/软件协同设计实验，示例覆盖 RTL、gem5 对齐、微架构实现和关键路径优化。 [论文](https://arxiv.org/abs/2606.27350)
- [CriticNPU](https://github.com/bruno686/CriticNPU)（2026） — 用在线校准的 Roofline critic 在仿真前筛选 NPU 配置、在仿真后解释 prefill/decode 瓶颈，再指导 LLM 架构规划；公开 NeuSim、搜索实现与实验工具。 [论文](https://arxiv.org/abs/2611.24733)
- [Formulaic](https://arxiv.org/abs/2610.39380)（2026） — 由 agent 逐步构造软硬件协同优化问题，求解器搜索、验证器和测量检查结果；以独立的 GB10 实测、Ventus 仿真与证明复用实验研究各环节。
- [IMPACT](https://arxiv.org/abs/2610.39040)（2026） — 以遗传搜索和约束感知修复探索非整除 tiling 的加速器映射，将不可行候选修复为可行映射，覆盖灵活架构与受限 CIM 架构。
- [KD-DSE](https://arxiv.org/abs/2611.22411)（2026-11-17，补录） — 把架构知识检索、瓶颈诊断与五状态受约束 agent 接入 gem5–McPAT，以两阶段策略分配有限微架构仿真预算；代码计划录用后开放。
- [MiracleGro / BLOOM](https://arxiv.org/abs/2611.26517)（2026） — 将 BOOM 微架构修改、周期级 RTL profiling、综合面积与关键路径反馈纳入 agent 循环；最终用 FireSim 验证完整 SPEC CPU2017，并结合 Sky130 综合频率估计执行时间收益。
- [MOSAIC](https://arxiv.org/abs/2611.31733)（2026） — 在不更新语言模型权重的情况下，保存评估经验并交叉组合机制不同的缓存替换策略，以未参与搜索的工作负载检验迁移，并探索预取策略。
- [NEVA](https://arxiv.org/abs/2611.33346)（2026） — 从论文提取架构概念库，演化自然语言微架构规格并用硬件约束与诊断反馈协调策略，在单核和多核未见工作负载上评估。
- [PaFeDSE](https://arxiv.org/abs/2610.34838)（2026） — 利用 Pareto 命中与未命中反馈引导乱序处理器微架构搜索，并过滤反复低优先级候选，减少仿真和候选处理开销。
- [SynerPart](https://arxiv.org/abs/2612.03273)（2026） — 自动建立 RTL 到 gem5 的对应，把物理共布局得到的 die-to-die 延迟反馈到工作负载仿真，再用标签不变的贝叶斯优化联合搜索 chiplet 数量与模块划分。

## 架构与映射评估

- [Accel-Sim](https://accel-sim.github.io/) — 对 GPU 等可编程加速器进行轨迹驱动仿真与实机校验，配合功耗模型研究新架构及 AI workload。
- [Agent-Synthesized DRAM Latency Models](https://arxiv.org/abs/2611.38375)（2026-11-28，补录） — 在 Ramulator 2/ChampSim harness 中让 agent 生成可读的即时响应延迟模型，以周期级 oracle、请求轨迹和合成流量迭代修正；研究跨模拟器与 DRAM 配置迁移，写请求仍是主要误差源。
- [FoldSim](https://arxiv.org/abs/2611.26472)（2026） — 将层次 RTL 实例折叠到共享 FPGA 逻辑，保留独立状态并以静态调度和外部 HBM 扩展容量，在单张 Alveo V80 上进行大规模周期精确仿真。
- [GenZ](https://github.com/abhibambhaniya/GenZ-LLM-Analyzer)（2024） — 分析不同 LLM 推理场景下的算力、存储和通信需求，探索模型特征与平台设计参数的关系。 [论文](https://arxiv.org/abs/2406.01698)
- [LLMCompass](https://github.com/PrincetonUniversity/LLMCompass)（2024） — 用模型执行、硬件映射与面积成本模型评估 LLM 推理平台，支持芯片参数及系统配置探索。 [论文](https://arxiv.org/abs/2312.03134)
- [MAESTRO](https://github.com/maestro-project/maestro) — 以数据流与 tiling 描述分析 DNN 加速器的数据复用、性能和硬件成本。
- [Naviq](https://github.com/UIUC-ChenLab/Naviq)（2026） — 面向 AMD Versal 类 FPGA SoC 的开源周期级模拟器，用 C++ 建模硬化 CPU、内存和 AXI NoC，并通过 Verilator 接入自定义加速器。 [论文](https://arxiv.org/abs/2611.02023)
- [SCALE-Sim v3](https://github.com/scalesim-project/scale-sim-v3)（2025） — 对指定网络和脉动阵列配置进行周期级仿真，输出时序、内存带宽与访存轨迹。 [v3 论文](https://arxiv.org/abs/2504.15377)
- [Timeloop / Accelergy](https://timeloop.csail.mit.edu/) — 用工作负载、架构和映射描述探索张量加速器设计空间，并估计性能、数据搬运、能耗与面积。 [代码](https://github.com/NVlabs/timeloop) [相关代码](https://github.com/Accelergy-Project/accelergy) [格式](https://timeloop.csail.mit.edu/v4/input-formats/design)
- [WaferTetris](https://arxiv.org/abs/2611.18527)（2026） — 将 FPGA 布局布线思路用于晶圆级加速器的自由形状算子映射，结合吞吐模型和受约束路由，在 Cerebras WSE-3 上研究 LLM 解码与 stencil 的布局利用率。
- [Wolfpine](https://github.com/hedgehope/wolfpine)（2026） — 依据公开文档与实机测量编写的 Tenstorrent Tensix 纯 Python 模拟器，支持 Wormhole 和 Blackhole，并可接入 TT-Metal。 [论文](https://arxiv.org/abs/2611.04740)
- [ZigZag](https://github.com/KULeuven-MICAS/zigzag) — 面向 DNN 加速器联合探索存储层次、空间/时间映射及其能耗和延迟，扩展覆盖存算一体。 [论文](https://arxiv.org/abs/2007.11360)

## 集群与工作负载

- [ASTRA-sim](https://github.com/astra-sim/astra-sim) — 联合模拟分布式 AI 的工作负载调度、集合通信与计算/存储/网络架构，支持多层次系统设计探索。 [后续论文](https://arxiv.org/abs/2606.10440)
- [MLCommons Chakra](https://github.com/mlcommons/chakra) — 以开放执行图描述 AI workload 的计算、访存、通信和依赖，并提供 trace 转换、生成及仿真衔接工具。 [格式与工具指南](https://github.com/mlcommons/chakra/blob/main/USER_GUIDE.md) [新版论文](https://arxiv.org/abs/2605.11333)
- [ProtoBridge](https://arxiv.org/abs/2611.30191)（2026） — 在 ns-3 上用操作到数据包及包执行两层抽象建模 LLM 集群协议、争用和依赖，经 H200 NVLink4 与 C500 MetaXLink 测量校验，并构建快速代理模型。
