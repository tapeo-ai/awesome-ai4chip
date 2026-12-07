---
title: "Open Source"
description: "Digital design, analog simulation, physical implementation tools, and open PDKs."
---

Tools for executing designs, generating feedback, and reproducing experiments, including conventional EDA tools and open process environments.

## Digital Design and Verification

- [ABC](https://github.com/berkeley-abc/abc) — An open logic synthesis and formal verification system, widely used as an execution backend for learning-based synthesis optimization.
- [cocotb](https://github.com/cocotb/cocotb) — Runs Python testbenches with HDL simulators, supporting executable tasks and verification feedback.
- [GEM](https://github.com/NVlabs/GEM) (2025) — NVIDIA synthesizes RTL into AIGs and maps them to GPU Boolean computation structures to accelerate logic simulation.
- [Icarus Verilog](https://github.com/steveicarus/iverilog) — An open-source Verilog compiler and simulator used as the execution backend for multiple RTL generation benchmarks.
- [InFormal](https://github.com/mayurkubavat/informal) (2026) — Rust formal-property verifier lowering SystemVerilog/SVA through svlang to Btor2 with an IC3/BMC engine portfolio; explicitly rejects unmodeled constructs and rechecks in-house bit-level verdicts on fresh encodings of the original model, with Tcl, GUI, and MCP interfaces. [Paper](https://arxiv.org/abs/2612.05161)
- [INSTA](https://github.com/NVlabs/INSTA) (2025) — NVIDIA's GPU statistical static timing analysis tool provides differentiable timing gradients for gate sizing and other physical design optimization. [Paper](https://research.nvidia.com/labs/electronic-design-automation/papers/yichen_INSTA_dac25.pdf)
- [LibreLane](https://github.com/librelane/librelane) — An extensible Python RTL-to-GDS flow derived from OpenLane 2 that preserves per-step configuration and design state; 3.0.17 adds a manual installation guide and version manifest and backports a Magic fix. [3.0.17 release](https://github.com/librelane/librelane/releases/tag/3.0.17)
- [OpenROAD / OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD) — Open physical design tools and RTL-to-GDS flows that provide execution environments and PPA feedback for agents. [Flows and Examples](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts)
- [OpenSTA](https://github.com/parallaxsw/OpenSTA) — Reads gate-level netlists, Liberty libraries, SDC constraints, and parasitics to perform static timing analysis and produce timing reports.
- [SymbiYosys](https://github.com/YosysHQ/sby) — Organizes bounded and unbounded property checking, coverage, and liveness verification for Yosys formal verification flows.
- [Verilator](https://www.veripool.org/verilator/) — Compiles Verilog/SystemVerilog into C++/SystemC simulation models, providing lint, simulation, and coverage feedback. Release 5.054 separates branch coverage from line coverage and extends covergroup and constrained-random support. [5.054 changes](https://www.veripool.org/guide/latest/changes.html)
- [Yosys](https://github.com/YosysHQ/yosys) — An open RTL synthesis framework for synthesizability checks, netlist generation, and synthesis feedback for agents; 0.71 adds reproducible design reordering and synthesis improvements, with string-storage changes requiring plugin adaptation. [0.71 release notes](https://github.com/YosysHQ/yosys/releases/tag/v0.71)

## Analog Simulation and Layout

- [ALIGN](https://github.com/ALIGN-analoglayout/ALIGN-public) — Converts SPICE netlists and analog layout constraints into hierarchical layouts and GDSII.
- [GLayout](https://github.com/ReaLLMASIC/gLayout) (2024) — Provides Python interfaces for circuit and layout generation across PDKs, with natural-language-to-layout and verification workflows.
- [KLayout](https://www.klayout.de/) — Provides layout viewing, scripted generation, and DRC/LVS checks, connecting design artifacts with geometric verification.
- [Magic](https://github.com/RTimothyEdwards/magic) — A VLSI layout editor with design rule checking, netlist extraction, and parasitic extraction.
- [MAGICAL](https://github.com/magical-eda/MAGICAL) — Automatically generates constraints, placement, and routing from analog netlists to produce GDSII.
- [Netgen](https://opencircuitdesign.com/netgen/) — Compares layout-extracted and schematic netlists for LVS, checking devices, connectivity, and parameters.
- [ngspice](https://ngspice.sourceforge.io/) — A scriptable SPICE and mixed-signal simulator that supplies electrical feedback for circuit generation and sizing.
- [Xschem](https://xschem.sourceforge.io/stefan/index.html) — A hierarchical schematic editor and netlister that generates SPICE, Verilog, and VHDL netlists for circuit simulation workflows.

## Integrated Environments and PDKs

- [GF180MCU](https://github.com/google/gf180mcu-pdk) (2022) — An open PDK for GlobalFoundries' 180nm MCU process, supporting analog and digital toolchains. This original Google repository is archived.
- [IHP Open PDK / SG13G2 / SG13CMOS5L](https://github.com/IHP-GmbH/IHP-Open-PDK) — Open 130 nm process environments for analog, mixed-signal, and RF design; 0.4.0 expands devices, guard-ring generators, parasitic corners, and RF MOS LVS, and corrects HBT mismatch and resistor global-variation models. [0.4.0 release](https://github.com/IHP-GmbH/IHP-Open-PDK/releases/tag/v.0.4.0)
- [IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS) — Packages open-source analog and digital EDA tools and multiple open PDKs in a Docker environment.
- [SKY130](https://github.com/google/skywater-pdk) — An open SkyWater 130nm process design kit with device models and technology data for analog and digital experiments.
