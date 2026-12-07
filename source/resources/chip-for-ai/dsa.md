---
title: "DSA (Domain-specific Architecture)"
description: "面向 AI 工作负载的专用加速器、模型专用芯片和存算一体架构。"
---

## Domain-specific Accelerators

- [Atik](https://github.com/AhmedZeer/atik)（2026） — 开源 Rocket Chip RoCC 加速器，用共享定点 MAC mesh 执行矩阵乘和流式在线 softmax 注意力，在 FireSim 周期仿真中通过其基准测试，并单独报告 Sky130 版图面积。 [论文](https://arxiv.org/abs/2611.09522)
- [AWS Trainium3SR](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)（2026） — 将 Trainium3 与新 SRAM 芯片配合用于低延迟推理，结合 Ergo 模型展示模型–硬件协同设计；12 月 1 日进入有限预览，更多容量与模型适配仍在后续计划中。
- [Cross-Domain Matrix Engine](https://arxiv.org/abs/2611.03503)（2026） — 让脉动阵列按操作重构为张量式归约，兼顾小规模信号处理矩阵和大规模 DNN 矩阵乘；结构在 Zynq-7020 FPGA 与 ASAP 7 nm 综合中验证。
- [EdgeALM](https://arxiv.org/abs/2611.30216)（2026） — 联合音频语言模型量化、词表裁剪、卷积/矩阵计算分离和粗粒度 ISA，以 agent 递归优化软硬件，并在 Alveo U50 上验证音频到文本及流式音频推理。
- [Etched](https://www.etched.com/) — 围绕大模型推理协同设计芯片、机架、互联和软件，介绍低电压推理与集群级内存方案。
- [FIGFLEX](https://arxiv.org/abs/2610.30480)（2026） — 联合设计低比特混合精度量化与 FP-INT GEMM 数据通路，通过 radix-4 移位加法和按精度调整的部分积归约，把权重位宽降低转成计算吞吐收益。
- [Gemmini](https://github.com/ucb-bar/gemmini)（2019/2021） — 可参数化脉动阵列加速器生成器，将 RTL、RISC-V 主机、内存系统及软件栈联合用于 DNN 全系统评估。 [论文](https://arxiv.org/abs/1911.09925)
- [Jalapeño](https://openai.com/index/jalapeno-first-results/)（2026） — OpenAI 的芯片、内存、网络和推理软件协同设计案例，同时介绍 AI 在硬件设计与 kernel 优化中的使用。
- [Mutable Inference / LWS](https://arxiv.org/abs/2611.18523)（2026） — 面向推理期学习，利用空闲 MAC 时隙交错执行预测与权重更新，通过分层权重版本、可恢复归约和专用梯度单元设计 NPU；结果来自架构评估与 RTL 面积综合。
- [NAMSI](https://arxiv.org/abs/2611.31986)（2026） — 联合建模数值格式、网络精度与综合后 MAC 面积延迟积，通过拓扑感知代价模型和可逆格搜索选择神经网络推理数据通路。
- [PENSA](https://arxiv.org/abs/2611.10648)（2026-11-07，补录） — 在 AMD Alveo U50 上用 HBM 供给的双三值矩阵引擎及双流交错流水线实现 BitNet b1.58 2B4T 推理，将注意力、序列控制和词表投影保留在 FPGA。
- [Taalas HC1](https://taalas.com/the-path-to-ubiquitous-ai/)（2026） — 将特定模型直接固化进硅芯片；HC1 技术演示运行 Llama 3.1 8B，官方介绍其架构和推理方式。
- [TranSAGE](https://github.com/sjtu-zhao-lab/TranSAGE)（2026） — 联合搜索 Transformer 算子聚合、流水线与数据流，通过图划分和 MLIR lowering 自动生成空间加速器；公开实现名为 AccelGen。 [论文](https://arxiv.org/abs/2610.32279)

## CIM (Compute-in-Memory)

- [3D-NAND-CIM](https://arxiv.org/abs/2611.27479)（2026） — 将 14 nm 逻辑芯片与 3D NAND 晶圆混合键合，以电流控制振荡器 ADC 和电荷保持实现模拟矩阵向量乘；芯片测量覆盖多存储层，CNN 验证将其余算子放在软件执行。
- [AccelForge / HWComponents](https://github.com/Accelergy-Project/accelforge) — 承接 CiMLoop 的架构与组件模型，联合评估存算一体等加速器的映射、面积、能耗和时延；CiMLoop 原仓库已停止维护。 [组件模型](https://github.com/Accelergy-Project/hwcomponents) [CiMLoop 原仓库](https://github.com/mit-emze/cimloop) [CiMLoop 论文](https://arxiv.org/abs/2405.07259)
- [CAMP](https://arxiv.org/abs/2611.07707)（2026） — 按架构、网络和推理上下文建立冲突矩阵，为 3D 存算阵列安排 LLM 权重映射，并用 profiling 反馈收窄搜索。
- [CrossSim](https://github.com/sandialabs/cross-sim) — 评估模拟交叉阵列的器件误差、漂移、噪声和 ADC 等非理想性对算法精度的影响，支持硬件感知训练。
- [Diffusion Language Models on AIMC](https://arxiv.org/abs/2611.32223)（2026） — 研究延迟 token 确认和去噪步数对存算权重噪声的鲁棒性，在硅测量校准仿真及 16 芯片 28 nm eFlash 集群验证；板上执行线性矩阵运算，其余计算在数字域完成。
- [DNN+NeuroSim](https://github.com/neurosim/NeuroSim) — 将器件、电路与 DNN 计算结合建模，用于存算一体加速器的精度、性能、能耗和面积评估。
- [IBM AIHWKit / AIHWKit-Lightning](https://github.com/IBM/aihwkit) — 在 PyTorch 中建模模拟存算一体硬件的噪声和非理想性，支持硬件感知训练。 [AIHWKit-Lightning](https://github.com/IBM/aihwkit-lightning)
- [Isobar](https://arxiv.org/abs/2611.08399)（2026） — 仿真模拟存算的分解、异构执行和互连拓扑，用硅测量与周期级仿真校验代价，再搜索影响通信和端到端延迟的权重映射。
- [Retraining-Free Analog CIM](https://arxiv.org/abs/2611.08693)（2026） — 用输入中心化与面向阵列的 Hadamard 旋转做共享校准，使预训练模型在 PCM 和 ReRAM 存算阵列上无需重训练权重即可恢复推理精度。
