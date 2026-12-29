# B09 — Task Evidence & Card Traceability (RG4)

**Portfolio cards bound to B09:** 1070 total (926 Prompt Vault + 144 Finished Future) from 27 paired locations (15 PV + 12 FF).
**Anchors:** 80 · **Spine:** 247 · **Core:** 704 · **Context:** 39.

## Phase execution evidence

| Phase | Gate result | Evidence files | Key observed metrics |
|---:|---|---|---|
| 0 | PARTIAL | validation/phase_0.json, validation/phase_0_report.md, qualification/b09_core.json | probe ok=True; target_misses=2 |
| 1 | PASS | validation/phase_1.json, validation/phase_1_report.md, qualification/b09_core.json | probe ok=True; target_misses=2 |
| 2 | PARTIAL | validation/phase_2.json, validation/phase_2_report.md, qualification/b09_core.json | probe ok=True; target_misses=2 |
| 3 | PARTIAL | validation/phase_3.json, validation/phase_3_report.md, qualification/b09_core.json | probe ok=True; target_misses=2 |
| 4 | OPEN | validation/phase_4.json, validation/phase_4_report.md, qualification/b09_core.json | probe ok=True; target_misses=2 |
| 5 | OPEN | validation/phase_5.json, validation/phase_5_report.md, qualification/b09_core.json | probe ok=True; target_misses=2 |

## Card compliance status (honest accounting)

- **0 of 1070 bound cards are claimed individually satisfied in this pass.** Execution validates B09 pipeline mechanics on synthetic fixtures, not the domain-specific acceptance checks of paired cards.
- **All 80 anchors** are listed below with phase/stage/RG binding. Keyword pre-screen only: 64 have a generic-control keyword hit and 16 do not. **Pre-screen is a triage aid, not evidence.** All 80 anchors remain OPEN — not individually adjudicated.
- **Spine rows (247)**: Prompt-Vault universal SHEP controls repeated across locations plus Finished Future lifecycle controls. Their intent is reflected at RG-gate level; individual card compliance remains OPEN.
- **Core/Context cards (743)** remain registered in v2.0 `registry/cards.csv`; not individually adjudicated.
- **External locators** inside cards (URLs/raw paths) were not dereferenced: `PRIMARY_SOURCE_UNVERIFIED`.

Keyword pre-screen summary by phase (triage aid only):

| Phase | Anchors | Generic-control keyword hit (not compliance) | No keyword hit |
|---:|---:|---:|---:|
| 0 | 19 | 13 | 6 |
| 1 | 16 | 14 | 2 |
| 2 | 16 | 11 | 5 |
| 3 | 14 | 13 | 1 |
| 4 | 4 | 2 | 2 |
| 5 | 11 | 11 | 0 |

### Anchor disposition appendix (all OPEN - not individually adjudicated)

| Card | Src | Programme/Location | Title | Phase | Stage / RG | Status | Pre-screen signal |
|---|---|---|---|---:|---|---|---|
| `SHEP:07123/C031` | PV | P12393 World models for robot learning | Real-time control loop | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:07123/C033` | PV | P12393 World models for robot learning | Low-level action controller | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:07123/C070` | PV | P12393 World models for robot learning | Safe-state transition | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:05525/C031` | PV | P09640 Robot Learning | Real-time control loop | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:05525/C033` | PV | P09640 Robot Learning | Low-level action controller | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:05525/C070` | PV | P09640 Robot Learning | Safe-state transition | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:06810/C011` | PV | P11979 Video pretraining for robot manipulation | Robot or environment state model | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:06810/C031` | PV | P11979 Video pretraining for robot manipulation | Real-time control loop | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:06810/C064` | PV | P11979 Video pretraining for robot manipulation | Clip overlap controller | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03962/C011` | PV | P06626 Mobile ALOHA | Robot or environment state model | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03962/C031` | PV | P06626 Mobile ALOHA | Real-time control loop | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03962/C070` | PV | P06626 Mobile ALOHA | Safe-state transition | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03833/C031` | PV | P06446 MiniCPM-Robot | Real-time control loop | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03833/C033` | PV | P06446 MiniCPM-Robot | Low-level action controller | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:03833/C070` | PV | P06446 MiniCPM-Robot | Safe-state transition | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:06197/C031` | PV | P10894 Surgical Robot Transformer | Real-time control loop | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:06197/C033` | PV | P10894 Surgical Robot Transformer | Low-level action controller | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:06197/C070` | PV | P10894 Surgical Robot Transformer | Safe-state transition | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04730/C011` | PV | P07948 Path planning | Robot or environment state model | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04730/C031` | PV | P07948 Path planning | Real-time control loop | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04730/C070` | PV | P07948 Path planning | Safe-state transition | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04258/C011` | PV | P07090 Neural radiance fields for robotics | Robot or environment state model | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04258/C031` | PV | P07090 Neural radiance fields for robotics | Real-time control loop | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04258/C070` | PV | P07090 Neural radiance fields for robotics | Safe-state transition | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T23-C084-S11` | PV | P01198 Boundary constraint enforcement | Challenge the result | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T23-C084-S12` | PV | P01198 Boundary constraint enforcement | Validate independently | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T23-C084-S16` | PV | P01198 Boundary constraint enforcement | Review and close the component | 5 | S10_HANDOFF / RG8 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T45-C053-S01` | PV | P01969 Continuous control task | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T45-C053-S02` | PV | P01969 Continuous control task | Prepare the prerequisite case | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T45-C053-S11` | PV | P01969 Continuous control task | Challenge the result | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T45-C060-S01` | PV | P06065 Manipulation success metric | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T45-C060-S02` | PV | P06065 Manipulation success metric | Prepare the prerequisite case | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T45-C060-S11` | PV | P06065 Manipulation success metric | Challenge the result | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T45-C051-S01` | PV | P00205 Adroit Hand Manipulation | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T45-C051-S02` | PV | P00205 Adroit Hand Manipulation | Prepare the prerequisite case | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T45-C051-S11` | PV | P00205 Adroit Hand Manipulation | Challenge the result | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `COMP:P0289-01` | PV | P05519 Learning Geometric Reasoning Networks For Robot Task And Motion Planning | Feasibility prediction from inverse kinematics | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `COMP:P0289-02` | PV | P05519 Learning Geometric Reasoning Networks For Robot Task And Motion Planning | Estimation of grasp obstruction | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `COMP:C0631-01` | PV | P00032 A3C power control | Actor-learners | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `COMP:C0631-02` | PV | P00032 A3C power control | Parallel threads | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `COMP:C0631-03` | PV | P00032 A3C power control | RMSProp | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `PORT:C0197.001.T05` | PV | P01718 Collision avoidance | Exercise failure and recovery behavior | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `PORT:C0197.002.T05` | PV | P01718 Collision avoidance | Exercise failure and recovery behavior | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `PORT:C0197.003.T05` | PV | P01718 Collision avoidance | Exercise failure and recovery behavior | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00244/C007` | FF | D00244 Carbon-sovereign operation in embodied robot policies — Agent World Model x Active perception | Pareto frontier fitting and uncertainty | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `D00244/C009` | FF | D00244 Carbon-sovereign operation in embodied robot policies — Agent World Model x Active perception | Degenerate-regime detection | 3 | S7_INTEGRATE / RG5 | OPEN | no keyword hit |
| `D00244/C011` | FF | D00244 Carbon-sovereign operation in embodied robot policies — Agent World Model x Active perception | Operating-point recommendation | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'reject' (NOT compliance evidence) |
| `D00258/C002` | FF | D00258 Hard real-time streaming in embodied robot policies — AI for science x Agent World Model | Formal model and assumption ledger | 0 | S2_SOURCE / RG1 | OPEN | no keyword hit |
| `D00258/C005` | FF | D00258 Hard real-time streaming in embodied robot policies — AI for science x Agent World Model | Estimator construction and identifiability | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `D00258/C007` | FF | D00258 Hard real-time streaming in embodied robot policies — AI for science x Agent World Model | Prediction registration and measurement plan | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `D00245/C003` | FF | D00245 Cross-modal transfer in embodied robot policies — Active perception x 3D Diffusion Policy | Active perception→3D Diffusion Policy composition seam specification | 0 | S3_BOUNDARY / RG2 | OPEN | no keyword hit |
| `D00245/C006` | FF | D00245 Cross-modal transfer in embodied robot policies — Active perception x 3D Diffusion Policy | Control-flow and scheduling semantics | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `D00245/C007` | FF | D00245 Cross-modal transfer in embodied robot policies — Active perception x 3D Diffusion Policy | Resource and latency budget composition | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `D00249/C001` | FF | D00249 Heterogeneous-hardware portability in embodied robot policies — Agent World Model x Active perception | Threat model and adversary capability envelope | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `D00249/C004` | FF | D00249 Heterogeneous-hardware portability in embodied robot policies — Agent World Model x Active perception | Defence mechanism specification (3D Diffusion Policy) | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'audit' (NOT compliance evidence) |
| `D00249/C005` | FF | D00249 Heterogeneous-hardware portability in embodied robot policies — Agent World Model x Active perception | Instrumented arena and isolation | 0 | S4_PREP / RG3 | OPEN | no keyword hit |
| `D00252/C005` | FF | D00252 Sim-to-real transfer contract in embodied robot policies — AI for software engineering x AI for science | Measurement apparatus: latency, throughput, energy | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `D00252/C007` | FF | D00252 Sim-to-real transfer contract in embodied robot policies — AI for software engineering x AI for science | Pareto frontier fitting and uncertainty | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `D00252/C010` | FF | D00252 Sim-to-real transfer contract in embodied robot policies — AI for software engineering x AI for science | Portability across hardware and stack | 4 | S8_VERIFY / RG6 | OPEN | no keyword hit |
| `D00250/C001` | FF | D00250 Federated privacy-preserving operation in embodied robot policies — Active perception x 3D Diffusion Policy | Claim decomposition into registered predictions | 0 | S1_SCOPE / RG0 | OPEN | no keyword hit |
| `D00250/C002` | FF | D00250 Federated privacy-preserving operation in embodied robot policies — Active perception x 3D Diffusion Policy | Formal model and assumption ledger | 0 | S2_SOURCE / RG1 | OPEN | no keyword hit |
| `D00250/C007` | FF | D00250 Federated privacy-preserving operation in embodied robot policies — Active perception x 3D Diffusion Policy | Prediction registration and measurement plan | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `D00253/C003` | FF | D00253 Million-step persistence in embodied robot policies — AI for science x Agent World Model | AI for science→Agent World Model composition seam specification | 0 | S3_BOUNDARY / RG2 | OPEN | no keyword hit |
| `D00253/C006` | FF | D00253 Million-step persistence in embodied robot policies — AI for science x Agent World Model | Control-flow and scheduling semantics | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `D00253/C007` | FF | D00253 Million-step persistence in embodied robot policies — AI for science x Agent World Model | Resource and latency budget composition | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `D00248/C004` | FF | D00248 Interpretability-native design in embodied robot policies — AI for science x Agent World Model | Rung 2: serving runtime and kernels | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'test' (NOT compliance evidence) |
| `D00248/C005` | FF | D00248 Interpretability-native design in embodied robot policies — AI for science x Agent World Model | Rung 3: evaluation and feedback loop | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00248/C012` | FF | D00248 Interpretability-native design in embodied robot policies — AI for science x Agent World Model | Programme acceptance and operating model | 5 | S10_HANDOFF / RG8 | OPEN | keyword pre-screen hit: 'monitor' (NOT compliance evidence) |
| `D00255/C005` | FF | D00255 Self-healing operation in embodied robot policies — Active perception x 3D Diffusion Policy | Scoring function and judge validation | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00255/C006` | FF | D00255 Self-healing operation in embodied robot policies — Active perception x 3D Diffusion Policy | Statistical design: power, multiplicity, intervals | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00255/C008` | FF | D00255 Self-healing operation in embodied robot policies — Active perception x 3D Diffusion Policy | Cost accounting and equal-budget enforcement | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'audit' (NOT compliance evidence) |
| `D00260/C005` | FF | D00260 Open-ended benchmark generation in embodied robot policies — Active perception x 3D Diffusion Policy | Measurement apparatus: latency, throughput, energy | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `D00260/C007` | FF | D00260 Open-ended benchmark generation in embodied robot policies — Active perception x 3D Diffusion Policy | Pareto frontier fitting and uncertainty | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `D00260/C010` | FF | D00260 Open-ended benchmark generation in embodied robot policies — Active perception x 3D Diffusion Policy | Portability across hardware and stack | 4 | S8_VERIFY / RG6 | OPEN | no keyword hit |
| `D00246/C004` | FF | D00246 Forgetting-resistant lifelong adaptation in embodied robot policies — 3D Diffusion Policy x AI for software engineering | 3D Diffusion Policy instantiated in AI for software engineering: reference implementation | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00246/C006` | FF | D00246 Forgetting-resistant lifelong adaptation in embodied robot policies — 3D Diffusion Policy x AI for software engineering | Guarantee re-derivation under shift | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'check' (NOT compliance evidence) |
| `D00246/C007` | FF | D00246 Forgetting-resistant lifelong adaptation in embodied robot policies — 3D Diffusion Policy x AI for software engineering | Target-domain baseline reconstruction | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `D00247/C005` | FF | D00247 Co-evolutionary hardening in embodied robot policies — AI for software engineering x AI for science | Scoring function and judge validation | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00247/C006` | FF | D00247 Co-evolutionary hardening in embodied robot policies — AI for software engineering x AI for science | Statistical design: power, multiplicity, intervals | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00247/C008` | FF | D00247 Co-evolutionary hardening in embodied robot policies — AI for software engineering x AI for science | Cost accounting and equal-budget enforcement | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'audit' (NOT compliance evidence) |
