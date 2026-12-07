---
title: "DSA (Domain-specific Architecture)"
description: "Specialized accelerators, model-specific chips, and compute-in-memory architectures for AI workloads."
---

## Domain-specific Accelerators

- [Atik](https://github.com/AhmedZeer/atik) (2026) — An open-source Rocket Chip RoCC accelerator that executes matrix multiplication and streaming online-softmax attention on one shared fixed-point MAC mesh, passes its FireSim cycle-level tests, and separately reports Sky130 layout area. [Paper](https://arxiv.org/abs/2611.09522)
- [AWS Trainium3SR](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) (2026) — Pairs Trainium3 with a new SRAM chip for low-latency inference, demonstrating model–hardware co-design with Ergo; entered limited preview on December 1, with further capacity and model support planned.
- [Cross-Domain Matrix Engine](https://arxiv.org/abs/2611.03503) (2026) — Reconfigures a systolic array into a tensor-style reduction per operation so one engine can serve small signal-processing matrices and large DNN matrix multiplications; the structure is checked on a Zynq-7020 FPGA and in ASAP 7 nm synthesis.
- [EdgeALM](https://arxiv.org/abs/2611.30216) (2026) — Co-designs audio-model quantization, vocabulary pruning, separate convolution/matrix engines, and a coarse-grained ISA with agent-driven recursive optimization, validating audio-to-text and streaming audio inference on Alveo U50.
- [Etched](https://www.etched.com/) — Co-designs chips, racks, interconnects, and software for large-model inference, with material on low-voltage inference and cluster-level memory.
- [FIGFLEX](https://arxiv.org/abs/2610.30480) (2026) — Co-designs low-bit mixed-precision quantization and an FP-INT GEMM datapath using radix-4 shift-add and precision-flexible partial-product reduction to turn lower weight precision into computation throughput.
- [Gemmini](https://github.com/ucb-bar/gemmini) (2019/2021) — A parameterized systolic-array accelerator generator that combines RTL, a RISC-V host, memory systems, and software for full-system DNN evaluation. [Paper](https://arxiv.org/abs/1911.09925)
- [Jalapeño](https://openai.com/index/jalapeno-first-results/) (2026) — OpenAI's example of co-designing chips, memory, networking, and inference software, also describing the use of AI in hardware design and kernel optimization.
- [Mutable Inference / LWS](https://arxiv.org/abs/2611.18523) (2026) — Supports inference-time learning by interleaving prediction and weight updates in idle MAC slots, with per-layer weight versions, resumable reductions and dedicated gradient units; results use architectural evaluation and RTL area synthesis.
- [NAMSI](https://arxiv.org/abs/2611.31986) (2026) — Jointly models number formats, network accuracy, and post-synthesis MAC area-delay product, using topology-aware cost models and reversible lattice search to select inference datapaths.
- [PENSA](https://arxiv.org/abs/2611.10648) (2026-11-07; backfill) — Implements BitNet b1.58 2B4T inference on AMD Alveo U50 with HBM-fed dual ternary matrix engines and two-stream interleaved scheduling, keeping attention, sequence control and vocabulary projection on the FPGA.
- [Taalas HC1](https://taalas.com/the-path-to-ubiquitous-ai/) (2026) — Hardwires specific models into silicon; the HC1 demonstration runs Llama 3.1 8B, with official material on its architecture and inference approach.
- [TranSAGE](https://github.com/sjtu-zhao-lab/TranSAGE) (2026) — Jointly searches Transformer operation clusters, pipelines, and dataflows, then uses graph partitioning and MLIR lowering to generate spatial accelerators; the released implementation is AccelGen. [Paper](https://arxiv.org/abs/2610.32279)

## CIM (Compute-in-Memory)

- [3D-NAND-CIM](https://arxiv.org/abs/2611.27479) (2026) — Hybrid-bonds 14 nm logic to 3D NAND and combines current-controlled-oscillator ADCs with charge retention for analog matrix-vector multiplication; measurements cover multiple tiers, while CNN validation executes remaining operators in software.
- [AccelForge / HWComponents](https://github.com/Accelergy-Project/accelforge) — Carry forward CiMLoop architecture and component models to evaluate mappings, area, energy, and latency for accelerators including compute-in-memory; the original CiMLoop repository is no longer maintained. [Component Models](https://github.com/Accelergy-Project/hwcomponents) [Original CiMLoop Repository](https://github.com/mit-emze/cimloop) [CiMLoop Paper](https://arxiv.org/abs/2405.07259)
- [CAMP](https://arxiv.org/abs/2611.07707) (2026) — Builds a conflict matrix from architecture, network, and inference context to map LLM weights onto 3D compute-in-memory arrays, then prunes the search with profiling feedback.
- [CrossSim](https://github.com/sandialabs/cross-sim) — Evaluates how analog crossbar nonidealities, including device errors, drift, noise, and ADC effects, affect algorithm accuracy, with hardware-aware training support.
- [Diffusion Language Models on AIMC](https://arxiv.org/abs/2611.32223) (2026) — Studies delayed token commitment and denoising budgets under AIMC weight noise using silicon-calibrated simulation and a 16-chip 28 nm eFlash cluster; linear matrix operations run on-chip while remaining computation stays digital.
- [DNN+NeuroSim](https://github.com/neurosim/NeuroSim) — Combines device, circuit, and DNN models to assess the accuracy, performance, energy, and area of compute-in-memory accelerators.
- [IBM AIHWKit / AIHWKit-Lightning](https://github.com/IBM/aihwkit) — Models analog compute-in-memory noise and nonidealities in PyTorch, supporting hardware-aware training. [AIHWKit-Lightning](https://github.com/IBM/aihwkit-lightning)
- [Isobar](https://arxiv.org/abs/2611.08399) (2026) — Simulates analog compute-in-memory decomposition, heterogeneous execution, and interconnect topology, checks cost estimates against silicon measurements and cycle-accurate simulation, and searches weight mappings that affect communication and end-to-end latency.
- [Retraining-Free Analog CIM](https://arxiv.org/abs/2611.08693) (2026) — Uses input centering and array-oriented Hadamard rotations as shared calibration so pretrained models can recover inference accuracy on PCM and ReRAM compute-in-memory arrays without retraining weights.
