---
title: "Awesome AI4Chip"
description: "Papers, open-source projects, products, tutorials and executable environments for AI for Chip and Chip / Infra Co-design."
updated: "2026-12-07"
---

![AI4Chip research map](/assets/ai4chip-architecture.png)

We will continue building Awesome AI4Chip into **the most comprehensive source of AI for Chip news and resources**, collecting papers, open-source projects, datasets, benchmarks, tools, products, and technical articles. The goal is to help readers from different backgrounds **quickly understand the field**: identify key problems and technical approaches, find learning material and reproducible projects, and follow research and industry developments.

## Where to Start

| Background / Goal | Start with | Continue with |
| --- | --- | --- |
| New to chip design; want to understand the flow and common software | [EDA 101](/en/resources/eda/eda-101): design stages, tool interfaces, and key artifacts | Choose a path in the [Guide](#guide) |
| Familiar with LLMs; interested in RTL generation, domain post-training, or evaluation | [LLMs for EDA: A Survey](https://arxiv.org/abs/2501.09655): tasks, model adaptation, data, and evaluation | [AI Model](#ai-model): VerilogEval → CodeV-R1 |
| RTL / EDA experience; want to build design agents | [The Dawn of Agentic EDA](https://arxiv.org/abs/2512.23189): agent architectures, tool calls, and design feedback | [AI EDA](#ai-eda): OpenROAD flow → coding agent integration |
| Circuit fundamentals; interested in analog design and automation | [JKU Analog Circuit Design](https://iic-jku.github.io/analog-circuit-design/aicd.html): circuit design, simulation, and sizing | [Analog / Mixed-Signal](#analog--mixed-signal): ngspice batch simulation and parameter search |
| ML or computer architecture background; interested in model–accelerator co-design | [MIT 6.5940](https://hanlab.mit.edu/courses/2026-fall-65940): efficient models and hardware deployment | [Chip for AI](#chip-for-ai): Timeloop / Accelergy → Gemmini |

## Latest

- **2026-12-04** · [AION](https://github.com/esl-epfl/aion_framework) — Agents write IHP SG13G2 standard-cell generators; host-run DRC, LVS, routability, and benefit checks gate inclusion in the RTL-to-GDS flow.
- **2026-12-04** · [LeanHardware](https://arxiv.org/abs/2612.05355v2) — Clarifies intent through executable LeanSpec and designer feedback, then translates Verilog to LeanRTL for refinement proofs between specification and implementation.
- **2026-12-03** · [AWS Trainium Agentic Circuit Optimization](https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted) — Details a circuit optimization loop with parallel agent experiments, formal verification, and EDA power evaluation, plus hardware quantization for Trainium4 planned for H2 2027.
- **2026-12-03** · [KACoBench](https://arxiv.org/abs/2612.05286) — Evaluates algorithm–kernel co-optimization on 203 model, module, and local-operation cases, constraining approximation by task quality or numerical error.
- **2026-12-02** · [TSUMIKI](https://keio-csg.github.io/tsumiki/) — Local models emit Python layout intent for compilation, routing, and independent GDS verification; releases fine-tuned models, code, and SKY130 evaluations and studies commercial-PDK transfer.
- **2026-12-02** · [CUTLASS 4.9](https://github.com/NVIDIA/cutlass/releases/tag/v4.9.0) — Extends Rubin synchronization and Blackwell low-precision grouped GEMM with Python profiling; dynamic TMA descriptor race fixes require explicit updates in affected callers.
- **2026-12-01** · [Synopsys × NVIDIA](https://news.synopsys.com/2026-12-01-Synopsys-Showcases-Engineering-and-Design-Achievements-on-Anniversary-of-Strategic-Partnership-with-NVIDIA) — Showcases a post-trained Nemotron verification agent and AMS test improvements; vendor-reported token efficiency, UVM coverage pass rates, and simulation speedups measure different outcomes.
- **2026-12-01** · [AWS Trainium3SR](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) — Enters limited preview, pairing Trainium3 with a new SRAM chip for Ergo inference; additional models and capacity remain planned.

## Directory

- [Guide](#guide)
- AI Model
  - [Data](/en/resources/ai-model/data)
  - [Benchmark](/en/resources/ai-model/benchmark)
  - [Training](/en/resources/ai-model/training)
  - [Harbor Environment Example](/en/resources/ai-model/harbor-examples)
- EDA
  - [EDA 101](/en/resources/eda/eda-101)
  - [Open Source](/en/resources/eda/open-source)
  - [Closed Source](/en/resources/eda/closed-source)
  - [AI EDA](/en/resources/eda/ai-eda)
  - [EDA Optimization](/en/resources/eda/optimization)
- Chip for AI
  - [Hardware-aware ML](/en/resources/chip-for-ai/hardware-aware-ml)
  - [DSE (Design Space Exploration)](/en/resources/chip-for-ai/dse)
  - [DSA (Domain-specific Architecture)](/en/resources/chip-for-ai/dsa)
  - [Kernel Optimization](/en/resources/chip-for-ai/kernel-optimization)
- [Surveys & Articles](/en/resources/articles)

## Guide

### AI Model

For readers familiar with LLMs who want to research RTL generation, domain post-training, or evaluation.

1. [LLMs for EDA: A Survey](https://arxiv.org/abs/2501.09655) — Covers EDA tasks, models, data, and evaluation, offering a quick overview of key directions at the intersection of LLMs and EDA.
2. [VerilogEval](https://github.com/NVlabs/verilog-eval) — Follow the README's `spec-to-rtl` workflow to understand evaluation from specifications through Verilog to simulation results.
3. [CodeV-R1](https://github.com/IPRC-DIP/CodeV-R1) — Use this Verilog post-training project to explore the training configurations in `sft/`, then the RL workflow and testbench reward in `verl/`. Compare these with the released data to understand how reasoning distillation and simulation feedback enter training.

If reading simple RTL is still difficult, begin with combinational and sequential logic exercises in [HDLBits](https://hdlbits.01xz.net/wiki/Main_Page), then [cocotb First Steps](https://docs.cocotb.org/en/stable/first_steps.html) to connect Python testbenches with clocks, reset, assertions, and waveforms. Continue through [Data](/en/resources/ai-model/data), [Benchmark](/en/resources/ai-model/benchmark), or [Training](/en/resources/ai-model/training) for your research question.

### AI EDA

For readers with RTL / EDA experience who want to build design agents or automated optimization flows.

1. [The Dawn of Agentic EDA](https://arxiv.org/abs/2512.23189) — Start with section 2 on agent architectures, then choose section 3 on RTL / Verification or section 4 on Physical Design.
2. [OpenROAD Flow Scripts Tutorial](https://openroad-flow-scripts.readthedocs.io/en/latest/tutorials/FlowTutorial.html) — Use the Ibex / SKY130 example to understand the complete RTL-to-GDS flow.
3. [OpenROAD — Running Claude Code in Docker](https://openroad-flow-scripts.readthedocs.io/en/latest/user/ClaudeCode.html) — Connect a coding agent to a container with EDA tools and see how it accesses a project, builds, and runs tests.

For synthesis optimization, continue with [Yosys Synthesis Starter](https://yosyshq.readthedocs.io/projects/yosys/en/latest/getting_started/example_synth.html) to follow a FIFO from RTL to a netlist. For verification, use [SymbiYosys Getting Started](https://symbiyosys.readthedocs.io/en/latest/quickstart.html) to learn assertions, bounded checks, proofs, and counterexamples. Find projects in [AI EDA](/en/resources/eda/ai-eda) and [EDA Optimization](/en/resources/eda/optimization).

#### Analog / Mixed-Signal

Readers with circuit fundamentals who want an analog design and optimization environment can follow [JKU Analog Circuit Design](https://iic-jku.github.io/analog-circuit-design/aicd.html): chapters 1 and 2 introduce Xschem, ngspice, and an open PDK; chapter 3 covers gm/ID sizing; chapter 8 develops OTA simulation, PVT, and Monte Carlo analysis. The course includes circuit files and Python notebooks.

To connect simulation to parameter search or agents, continue with the looping, parameter modification, and data export sections of the [ngspice Control Language Tutorial](https://ngspice.sourceforge.io/ngspice-control-language-tutorial.html).

### Chip for AI

For readers with machine learning or computer architecture foundations who want to study model–accelerator co-design.

1. [MIT 6.5940 — TinyML and Efficient AI Computing](https://hanlab.mit.edu/courses/2026-fall-65940) — A foundation for studying hardware-aware ML.
2. [Timeloop / Accelergy v4](https://timeloop.csail.mit.edu/v4) and its [exercises](https://github.com/Accelergy-Project/timeloop-accelergy-exercises) — Learn DSE without first implementing an RTL accelerator.

To study an accelerator's hardware and software together, continue with [Gemmini Quick Start](https://github.com/ucb-bar/gemmini#quick-start): start with matrix multiplication in the simulator, then read Architecture for the systolic array, scratchpad, accumulator, and dataflow. Explore [Hardware-aware ML](/en/resources/chip-for-ai/hardware-aware-ml), [DSE](/en/resources/chip-for-ai/dse), [DSA](/en/resources/chip-for-ai/dsa), or [Kernel Optimization](/en/resources/chip-for-ai/kernel-optimization) for further work.

## Contributors

Thanks to everyone helping maintain this directory. Contributions of new work, corrections to links and descriptions, and executable environments are welcome.

[![Contributors](https://contrib.rocks/image?repo=tapeo-ai/awesome-ai4chip&max=100)](https://github.com/tapeo-ai/awesome-ai4chip/graphs/contributors)

## Community & Contact

Star the repository, share it with colleagues, or [open a pull request](https://github.com/tapeo-ai/awesome-ai4chip/pulls) to add work and improve the content. Suggestions are also welcome through [Issues](https://github.com/tapeo-ai/awesome-ai4chip/issues).

- Email: [dengjiaji@foxnmail.com](mailto:dengjiaji@foxnmail.com)
- Personal GitHub: [Dengjiaji](https://github.com/Dengjiaji)
- WeChat: `dengjiajicarl`. Please include your institution, name, and reason for connecting.

Scan the code to join the AI4CHIP WeChat group and discuss research and engineering practice.

<p align="center"><img src="/assets/ai4chip-qrcode.jpg" width="300" alt="AI4CHIP WeChat community QR code" /></p>
