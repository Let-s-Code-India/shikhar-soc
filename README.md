# Shikhar SoC

> An open RISC-V CPU + GPU + NPU system-on-chip architecture built around one large unified memory, for laptops, engineering tablets, and local AI.

**Status: Phase 0 — documentation and planning.**
This is a design-only project. No silicon has been manufactured. No performance claims are made until they are backed by published, reproducible reports.

## Contents

1. [Vision](#1-vision)
2. [Goals](#2-goals)
3. [Target use](#3-target-use)
4. [Architecture at a glance](#4-architecture-at-a-glance)
5. [Configurations](#5-configurations)
6. [Unified memory](#6-unified-memory)
7. [AI compute](#7-ai-compute)
8. [GPU: compute and graphics](#8-gpu-compute-and-graphics)
9. [Safety and security](#9-safety-and-security)
10. [Software](#10-software)
11. [Technology target](#11-technology-target)
12. [Verification and public reports](#12-verification-and-public-reports)
13. [Roadmap](#13-roadmap)
14. [Repository layout](#14-repository-layout)
15. [Contributing](#15-contributing)
16. [License and credit](#16-license-and-credit)
17. [Disclaimer](#17-disclaimer)

---

## 1. Vision

*Shikhar* means "peak" in Hindi. The aim is a complete, openly published reference architecture in which the CPU, GPU, and AI accelerator (NPU) share **one large memory**. Big AI models then run on a single chip without copying data between separate memories.

Everything is public: specifications, hardware description code (RTL), tests, automated test logs, and reports. Any developer or company may study the design, build on it, and manufacture it.

## 2. Goals

1. **Very large AI models on one chip.** Capacity-first design around unified memory.
2. **High performance per watt.** Efficiency cores, fine-grained power control, and a low-power NPU.
3. **More memory for the price.** A unified pool instead of separate CPU and GPU memories.
4. **Fully open.** Anyone can read, test, reproduce, and build on every part.

## 3. Target use

- Laptops and engineering tablets, with local AI.
- Power class: **30 to 60 W**.

## 4. Architecture at a glance

| Block | Role |
|-------|------|
| CPU complex | RISC-V cores in two kinds, high-performance and high-efficiency, arranged in clusters |
| GPU | Parallel cores in slices, for both AI compute and graphics, with local fast memory and a hardware scheduler |
| NPU | Systolic-array AI accelerator for efficient inference |
| Unified memory subsystem | One address space shared by all blocks; LPDDR5X and HBM interface options |
| System-level cache | Shared cache with a coherence directory so every block sees consistent data |
| Network-on-chip (NoC) | The on-chip "road network" connecting every block to memory |
| Safety block | Error correction, lockstep checking, watchdogs, fault isolation |
| Security block | Secure boot and memory encryption |
| I/O fabric | Standard interfaces for storage, networking, and peripherals |
| Power management | Voltage and clock scaling, power gating per block |

## 5. Configurations

Core counts are **parameters**, not fixed numbers. The design is verified small first, then scaled by changing the parameters.

| Configuration | Purpose | Example size |
|---------------|---------|--------------|
| Dev | Fast simulation and day-to-day testing | A few CPU and GPU cores, a small NPU array |
| Reference (headline) | The fully verified design | 32 CPU cores (16 high-performance + 16 efficiency), 64 GPU cores (4 slices of 16), full NPU |
| Scaled | Larger variants, same design | Larger core counts (for example 64 CPU cores) by parameter only |

## 6. Unified memory

- One shared address space for CPU, GPU, and NPU, with no copying between them.
- The main memory sits **outside** the chip as DRAM. The chip contains the memory controllers and physical interfaces.
- **Two interface options:** LPDDR5X (capacity and efficiency) and HBM (bandwidth). A combined, tiered mode is under evaluation.
- Capacity target: up to 128 GB in the LPDDR5X configuration.

## 7. AI compute

- Supported number formats: **INT4, INT8, FP8, BF16**.
- Large models are limited mostly by how fast memory can feed the compute units. A published performance model will state every assumption (bandwidth, model size, number format), so every claim can be checked.
- Techniques under study: weight streaming, weight reuse in on-chip buffers, and mixture-of-experts models that read only part of the weights per token.

## 8. GPU: compute and graphics

The GPU serves both AI/parallel math and gaming/graphics. These are developed in order:

1. Compute first (shared hardware that AI and graphics both need).
2. Graphics pipeline next (geometry, rasterization, textures, display).
3. A driver and graphics-API plan (Vulkan-class) as part of the roadmap.

## 9. Safety and security

- **Safety:** ECC-protected memories, lockstep monitoring of critical logic, watchdog timers, fault isolation, and fault-injection testing.
- **Security:** secure boot (hardware root of trust) and memory encryption.
- The design follows safety-oriented practices. **It is not certified** to any standard (such as ISO 26262). Certification of any manufactured product is the responsibility of whoever builds it.

## 10. Software

- Standard open RISC-V toolchain for CPU programs.
- An AI path based on open model formats (ONNX-style), planned for a later phase.

## 11. Technology target

The target is a **3 nm-class** process. The RTL is technology-independent. Foundry 3 nm design kits are not public, so power, speed, and area numbers will come from publicly available research process kits and will be clearly labelled as **estimates**, never as 3 nm measurements.

## 12. Verification and public reports

Every change triggers automated tests (GitHub Actions), and the logs are public.

Verification layers:

1. Unit tests of every small block
2. Randomized tests with coverage measurement
3. Formal checks where practical
4. RISC-V compliance tests
5. Whole-system simulation running real programs

Each phase publishes a report. The reports are kept in `reports/`, and this README keeps the summary below.

| Result | Status | Report |
|--------|--------|--------|
| Specification | Not started | — |
| Unit tests | Not started | — |
| Randomized tests and coverage | Not started | — |
| Compliance tests | Not started | — |
| Performance model | Not started | — |
| Power / area / timing estimates | Not started | — |

Every number will be labelled as *specified*, *simulated*, or *estimated*.

## 13. Roadmap

The project is organised into **25 phases**. Each phase has a defined goal, tests that must pass, and a published report. The roadmap will be published in `docs/` once finalised.

Current phase: **0 — documentation and planning.**

## 14. Repository layout

```
docs/          specifications, design documents, roadmap
rtl/           hardware description source
tb/            testbenches
verif/         verification plans and results
scripts/       automation scripts
reports/       published test and estimate reports
third_party/   other people's code, each with its own license
```

## 15. Contributing

Issues and Discussions are open. Contributions are welcome and are released under the project's MIT license. A full `CONTRIBUTING.md` is coming.

## 16. License and credit

Released under the **MIT License**, see [LICENSE](LICENSE). You may use, modify, distribute, and sell this work. Please keep the copyright notice in all copies.

If this project helps your work, please credit it:

> Based on the Shikhar SoC architecture by Ayush Giri and Let's Code India — https://github.com/Let-s-Code-India/shikhar-soc

This request is a courtesy. The MIT License itself only requires keeping the notice.

## 17. Disclaimer

This is a design and verification project. It has not been manufactured, validated in silicon, or certified for any use, including safety-critical use. All performance, power, and area figures are estimates unless a report explicitly states otherwise.

---

Copyright (c) 2026 Ayush Giri and Let's Code India

<sub>Third-party code and its licenses: [third_party/NOTICES.md](third_party/NOTICES.md)</sub>
