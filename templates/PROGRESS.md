# Shikhar SoC — Progress Log

Maintained by Let's Code India. Newest phase at the bottom. **Append only**: corrections are new entries, never silent edits.
Rules: no secrets, passwords, tokens, or personal contact data. Every number carries a label (SPECIFIED, SIMULATED, ESTIMATED, PROJECTED, ASSUMED). See the project's reporting policy.

## Index

| Phase | Name | Status | Closed on | Report |
|---|---|---|---|---|
| 0 | Documentation and planning | Complete (pending manager confirmation in the Project) | 2026-12-11 | n/a |
| 1 | Repository, CI, verification framework | Not started | | |
| 2 | Performance and memory-bandwidth model | Not started | | |
| 3 | NPU: MAC and number formats | Not started | | |
| 4 | NPU: systolic array, buffers, control | Not started | | |
| 5 | CPU: core integration and compliance | Not started | | |
| 6 | CPU: clusters and caches | Not started | | |
| 7 | GPU: compute core | Not started | | |
| 8 | GPU: slice, scheduler, scratchpad, DMA | Not started | | |
| 9 | Network-on-chip | Not started | | |
| 10 | System-level cache and coherence | Not started | | |
| 11 | Unified memory controller (LPDDR5X) | Not started | | |
| 12 | HBM interface and tiered memory | Not started | | |
| 13 | MMU, IOMMU, unified virtual addressing | Not started | | |
| 14 | Power management | Not started | | |
| 15 | Safety block | Not started | | |
| 16 | Security block | Not started | | |
| 17 | I/O fabric, pins, package, reference platform, boot | Not started | | |
| 18 | GPU graphics I | Not started | | |
| 19 | GPU graphics II and driver plan | Not started | | |
| 20 | Mini-SoC integration (Dev size) | Not started | | |
| 21 | Software stack and AI demonstrations | Not started | | |
| 22 | Physical estimates (public research kit) | Not started | | |
| 23 | Reference-scale elaboration and optional FPGA | Not started | | |
| 24 | Full regression and benchmarks | Not started | | |
| 25 | Whitepaper and v1.0 release | Not started | | |

---

## Phase 0 — Documentation and planning

### Phase 0 entry — 2026-12-11
**What was done:**
- Defined the project: an open, parametric RISC-V CPU + GPU + NPU system-on-chip with one large unified memory, design-only (no fabrication).
- Chose the name Shikhar SoC, created the public repository under the Let's Code India organization, released under the MIT license with credit and copyright to the organization.
- Wrote the 25-document knowledge pack (charter, workflow, product requirements, architecture, verification, repository and CI standards, licensing, reporting policy, and 17 phase playbooks).
- Settled the main design decisions (see the decision log in the charter): goals, 30–60 W power class, 32 CPU + 64 GPU reference size with parametric scaling, LPDDR5X and HBM memory options, INT4/INT8/FP8/BF16 formats, GPU for both AI compute and graphics, safety and security scope without certification claims.
- Added hardware-integration scope: pin list, package and ball budget, external-memory attach options, reference platform, boot straps.

**Files added or changed:** `README.md`, `third_party/NOTICES.md`, `LICENSE` (MIT, created on GitHub), this file.

**Results (labeled):** none yet. No performance, power, or area claims exist at this stage.

**Problems met and how they were solved:**

| # | Problem (what we saw) | Root cause | Fix | How we prevent it again |
|---|---|---|---|---|
| 1 | First idea was to publish a "3 nm GDSII" | Foundry 3 nm process kits are not public, and a GDSII is process-specific | Publish technology-independent RTL, specs, tests, and labeled estimates from public research kits | Reporting policy forbids any "3 nm result"; labels on every number |
| 2 | A custom license was considered, then MIT was chosen | Need to get credit while staying easy for companies to adopt | MIT with a non-binding credit request, copyright to the organization; documents may later use CC-BY-4.0 | Licensing policy; lawyer review before commercial talks |
| 3 | The first plan covered silicon only; pins, package, and board were missing | Focus on the chip internals | Added decision D-014, pin list as single source of truth, package and ball budget, external-memory options, reference platform (Phase 17) | Product requirements FR-PKG-01..06; pin checker in CI |
| 4 | The first phase table put the product requirements and architecture as phases | They were produced up front instead | Those became the knowledge pack (Phase 0); coding phases start at Phase 1 | Phase map in the charter |
| 5 | Some candidate IP choices were not suitable as first listed | One candidate core is 32-bit only | Documented that it is for management/safety/boot roles, not application cores | IP evaluation checklist before any reuse |

**Decisions taken:** D-001 to D-015 (charter, section 6).
**Open issues / risks:** memory width drives a very large package; single-edge memory placement is unproven; availability of an open high-performance CPU core is uncertain; all tool and license facts must be re-verified at use `[VERIFY]`.
**Third-party material added:** none.
**Next:** Phase 1, milestone M0 (written plan for repository, CI, and verification framework).
