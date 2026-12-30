# B12 — Task Evidence & Card Traceability (RG4)

**Portfolio cards bound to B12:** 1091 total (947 Prompt Vault + 144 Finished Future) from 27 paired locations (15 PV + 12 FF).
**Anchors:** 81 · **Spine:** 247 · **Core:** 560 · **Context:** 203.

## Phase execution evidence

| Phase | Gate result | Evidence files | Key observed metrics |
|---:|---|---|---|
| 0 | PASS | validation/phase_0.json, validation/phase_0_report.md, qualification/b12_core.json | probe ok=True; target_misses=2 |
| 1 | PASS | validation/phase_1.json, validation/phase_1_report.md, qualification/b12_core.json | probe ok=True; target_misses=2 |
| 2 | PARTIAL | validation/phase_2.json, validation/phase_2_report.md, qualification/b12_core.json | probe ok=True; target_misses=2 |
| 3 | PASS | validation/phase_3.json, validation/phase_3_report.md, qualification/b12_core.json | probe ok=True; target_misses=2 |
| 4 | PASS | validation/phase_4.json, validation/phase_4_report.md, qualification/b12_core.json | probe ok=True; target_misses=2 |
| 5 | OPEN | validation/phase_5.json, validation/phase_5_report.md, qualification/b12_core.json | probe ok=True; target_misses=2 |

## Card compliance status (honest accounting)

- **0 of 1091 bound cards are claimed individually satisfied in this pass.** Execution validates B12 pipeline mechanics on synthetic fixtures, not the domain-specific acceptance checks of paired cards.
- **All 81 anchors** are listed below with phase/stage/RG binding. Keyword pre-screen only: 64 have a generic-control keyword hit and 17 do not. **Pre-screen is a triage aid, not evidence.** All 81 anchors remain OPEN — not individually adjudicated.
- **Spine rows (247)**: Prompt-Vault universal SHEP controls repeated across locations plus Finished Future lifecycle controls. Their intent is reflected at RG-gate level; individual card compliance remains OPEN.
- **Core/Context cards (763)** remain registered in v2.0 `registry/cards.csv`; not individually adjudicated.
- **External locators** inside cards (URLs/raw paths) were not dereferenced: `PRIMARY_SOURCE_UNVERIFIED`.

Keyword pre-screen summary by phase (triage aid only):

| Phase | Anchors | Generic-control keyword hit (not compliance) | No keyword hit |
|---:|---:|---:|---:|
| 0 | 11 | 9 | 2 |
| 1 | 18 | 7 | 11 |
| 2 | 29 | 28 | 1 |
| 3 | 1 | 1 | 0 |
| 4 | 12 | 12 | 0 |
| 5 | 10 | 7 | 3 |

### Anchor disposition appendix (all OPEN - not individually adjudicated)

| Card | Src | Programme/Location | Title | Phase | Stage / RG | Status | Pre-screen signal |
|---|---|---|---|---:|---|---|---|
| `SHEP:04254/C035` | PV | P07080 Neural code generation | Compiler diagnostic parser | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04254/C036` | PV | P07080 Neural code generation | Runtime error parser | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04254/C050` | PV | P07080 Neural code generation | Reviewer evidence bundle | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:05400/C035` | PV | P09379 Repository generation | Compiler diagnostic parser | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:05400/C036` | PV | P09379 Repository generation | Runtime error parser | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:05400/C050` | PV | P09379 Repository generation | Reviewer evidence bundle | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00541/C025` | PV | P00834 Automated Kaggle problem solving | Patch generation module | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00541/C035` | PV | P00834 Automated Kaggle problem solving | Compiler diagnostic parser | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00541/C036` | PV | P00834 Automated Kaggle problem solving | Runtime error parser | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00994/C035` | PV | P01680 Coding-agent visual generation | Compiler diagnostic parser | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00994/C036` | PV | P01680 Coding-agent visual generation | Runtime error parser | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00994/C050` | PV | P01680 Coding-agent visual generation | Reviewer evidence bundle | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04964/C012` | PV | P08635 project repo | Prompt parser | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04964/C019` | PV | P08635 project repo | Denoising or synthesis operator | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:04964/C071` | PV | P08635 project repo | Generation edit history | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00546/C014` | PV | P00841 Automated research-idea generation | Text extraction stage | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00546/C061` | PV | P00841 Automated research-idea generation | Source authority tags | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00546/C062` | PV | P00841 Automated research-idea generation | Evidence freshness tags | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00351/C025` | PV | P00532 AlphaCode | Patch generation module | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00351/C035` | PV | P00532 AlphaCode | Compiler diagnostic parser | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00351/C036` | PV | P00532 AlphaCode | Runtime error parser | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00969/C025` | PV | P01655 CodeChain | Patch generation module | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00969/C035` | PV | P01655 CodeChain | Compiler diagnostic parser | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `SHEP:00969/C036` | PV | P01655 CodeChain | Runtime error parser | 5 | S9_HARDEN / RG7 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `TOPIC:T32-C080-S01` | PV | P04398 Hardware-specific code generation | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T32-C080-S04` | PV | P04398 Hardware-specific code generation | Carry out the topic-specific work | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T32-C080-S15` | PV | P04398 Hardware-specific code generation | Package the evidence | 5 | S10_HANDOFF / RG8 | OPEN | keyword pre-screen hit: 'invariant' (NOT compliance evidence) |
| `TOPIC:T28-C007-S01` | PV | P08624 Program-synthesis system | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T28-C007-S02` | PV | P08624 Program-synthesis system | Prepare the prerequisite case | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T28-C007-S03` | PV | P08624 Program-synthesis system | Write acceptance criteria first | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'invariant' (NOT compliance evidence) |
| `TOPIC:T34-C008-S01` | PV | P02579 Diagnostic pipeline | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T34-C008-S02` | PV | P02579 Diagnostic pipeline | Prepare the prerequisite case | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T34-C008-S10` | PV | P02579 Diagnostic pipeline | Resolve this component's technical detail | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'invariant' (NOT compliance evidence) |
| `TOPIC:T28-C010-S01` | PV | P00832 Automated experimentation system | Confirm the exact meaning | 0 | S1_SCOPE / RG0 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T28-C010-S02` | PV | P00832 Automated experimentation system | Prepare the prerequisite case | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'proof' (NOT compliance evidence) |
| `TOPIC:T28-C010-S10` | PV | P00832 Automated experimentation system | Resolve this component's technical detail | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'invariant' (NOT compliance evidence) |
| `COMP:P0555-01` | PV | P02006 ConvCodeWorld: Benchmarking Conversational Code Generation in Reproducible Feedback Environments | Interactive code-generation environment | 2 | S6_BUILD / RG4 | OPEN | no keyword hit |
| `COMP:P0555-03` | PV | P02006 ConvCodeWorld: Benchmarking Conversational Code Generation in Reproducible Feedback Environments | Pregenerated feedback logs | 3 | S7_INTEGRATE / RG5 | OPEN | keyword pre-screen hit: 'bound' (NOT compliance evidence) |
| `COMP:P0555-04` | PV | P02006 ConvCodeWorld: Benchmarking Conversational Code Generation in Reproducible Feedback Environments | Feedback-quality measurements | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `COMP:C0008-01` | PV | P09383 Repository-level coding | Defect reproduction | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `COMP:C0008-02` | PV | P09383 Repository-level coding | Bug isolation | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `COMP:C0008-03` | PV | P09383 Repository-level coding | Code repair | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `PORT:C1313.001.T01` | PV | P10989 Systems engineering | Specify the contract | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `PORT:C1313.001.T03` | PV | P10989 Systems engineering | Implement the scoped behavior | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `PORT:C1313.001.T06` | PV | P10989 Systems engineering | Run the component-specific acceptance check | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00324/C004` | FF | D00324 Carbon-sovereign operation in proof-search systems — Physics of Language Models x AlphaMath Almost Zero | Rung 2: serving runtime and kernels | 1 | S5_MECHANISM / RG4 | OPEN | keyword pre-screen hit: 'test' (NOT compliance evidence) |
| `D00324/C006` | FF | D00324 Carbon-sovereign operation in proof-search systems — Physics of Language Models x AlphaMath Almost Zero | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00324/C007` | FF | D00324 Carbon-sovereign operation in proof-search systems — Physics of Language Models x AlphaMath Almost Zero | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00261/C006` | FF | D00261 Audited autonomy escalation in corpus pipelines — apple/DCLM-7B-8k x Autodata | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00261/C007` | FF | D00261 Audited autonomy escalation in corpus pipelines — apple/DCLM-7B-8k x Autodata | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00261/C011` | FF | D00261 Audited autonomy escalation in corpus pipelines — apple/DCLM-7B-8k x Autodata | End-to-end replay | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00421/C006` | FF | D00421 Audited autonomy escalation in alignment training stacks — Adapters x Agent Distillation | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00421/C007` | FF | D00421 Audited autonomy escalation in alignment training stacks — Adapters x Agent Distillation | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00421/C011` | FF | D00421 Audited autonomy escalation in alignment training stacks — Adapters x Agent Distillation | End-to-end replay | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00311/C006` | FF | D00311 Neurosymbolic specification mining in scientific agent workflows — Argus x AREX-Skill | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00311/C007` | FF | D00311 Neurosymbolic specification mining in scientific agent workflows — Argus x AREX-Skill | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00311/C011` | FF | D00311 Neurosymbolic specification mining in scientific agent workflows — Argus x AREX-Skill | End-to-end replay | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00251/C006` | FF | D00251 Neurosymbolic specification mining in embodied robot policies — 3D Diffusion Policy x AI for software engineering | Interface and dependency graph | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00251/C008` | FF | D00251 Neurosymbolic specification mining in embodied robot policies — 3D Diffusion Policy x AI for software engineering | Evidence pipeline and artifact promotion | 5 | S9_HARDEN / RG7 | OPEN | no keyword hit |
| `D00251/C011` | FF | D00251 Neurosymbolic specification mining in embodied robot policies — 3D Diffusion Policy x AI for software engineering | Milestone review and gate board | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `D00471/C006` | FF | D00471 Neurosymbolic specification mining in image generation pipelines — BrushNet x BrushEdit | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00471/C007` | FF | D00471 Neurosymbolic specification mining in image generation pipelines — BrushNet x BrushEdit | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00471/C011` | FF | D00471 Neurosymbolic specification mining in image generation pipelines — BrushNet x BrushEdit | End-to-end replay | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00331/C002` | FF | D00331 Neurosymbolic specification mining in proof-search systems — Automated Proof Generation for Rust x Step-by-Step Reasoning for Math | Contender specification: Automated Proof Generation for Rust, Step-by-Step Reasoning for Math, and ablations | 0 | S2_SOURCE / RG1 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00331/C003` | FF | D00331 Neurosymbolic specification mining in proof-search systems — Automated Proof Generation for Rust x Step-by-Step Reasoning for Math | Task and dataset sampling frame | 0 | S3_BOUNDARY / RG2 | OPEN | no keyword hit |
| `D00331/C005` | FF | D00331 Neurosymbolic specification mining in proof-search systems — Automated Proof Generation for Rust x Step-by-Step Reasoning for Math | Scoring function and judge validation | 0 | S4_PREP / RG3 | OPEN | keyword pre-screen hit: 'fail' (NOT compliance evidence) |
| `D00256/C006` | FF | D00256 Regulatory-grade auditability in embodied robot policies — 3D Diffusion Policy x AI for software engineering | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00256/C007` | FF | D00256 Regulatory-grade auditability in embodied robot policies — 3D Diffusion Policy x AI for software engineering | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00256/C011` | FF | D00256 Regulatory-grade auditability in embodied robot policies — 3D Diffusion Policy x AI for software engineering | End-to-end replay | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00264/C006` | FF | D00264 Carbon-sovereign operation in corpus pipelines — BigScience ROOTS Corpus x BeyondWeb | Interface and dependency graph | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00264/C008` | FF | D00264 Carbon-sovereign operation in corpus pipelines — BigScience ROOTS Corpus x BeyondWeb | Evidence pipeline and artifact promotion | 5 | S9_HARDEN / RG7 | OPEN | no keyword hit |
| `D00264/C011` | FF | D00264 Carbon-sovereign operation in corpus pipelines — BigScience ROOTS Corpus x BeyondWeb | Milestone review and gate board | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'gate' (NOT compliance evidence) |
| `D00319/C006` | FF | D00319 Forgetting-safe personalisation in scientific agent workflows — AI-Build-AI x Accelerating life sciences research | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00319/C007` | FF | D00319 Forgetting-safe personalisation in scientific agent workflows — AI-Build-AI x Accelerating life sciences research | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00319/C011` | FF | D00319 Forgetting-safe personalisation in scientific agent workflows — AI-Build-AI x Accelerating life sciences research | End-to-end replay | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00164/C006` | FF | D00164 Carbon-sovereign operation in language-model architectures — ABQ-LLM x Agent-Attention | Inter-rung artifact registry and versioning | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00164/C007` | FF | D00164 Carbon-sovereign operation in language-model architectures — ABQ-LLM x Agent-Attention | Promotion gates and rollback | 2 | S6_BUILD / RG4 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00164/C011` | FF | D00164 Carbon-sovereign operation in language-model architectures — ABQ-LLM x Agent-Attention | End-to-end replay | 4 | S8_VERIFY / RG6 | OPEN | keyword pre-screen hit: 'verif' (NOT compliance evidence) |
| `D00398/C001` | FF | D00398 Hard real-time streaming in training and serving frameworks — AdaLoRA x AI-Infra-Auto-Driven-SKILLS | Programme charter and collection synthesis | 0 | S1_SCOPE / RG0 | OPEN | no keyword hit |
| `D00398/C006` | FF | D00398 Hard real-time streaming in training and serving frameworks — AdaLoRA x AI-Infra-Auto-Driven-SKILLS | Interface and dependency graph | 1 | S5_MECHANISM / RG4 | OPEN | no keyword hit |
| `D00398/C008` | FF | D00398 Hard real-time streaming in training and serving frameworks — AdaLoRA x AI-Infra-Auto-Driven-SKILLS | Evidence pipeline and artifact promotion | 5 | S9_HARDEN / RG7 | OPEN | no keyword hit |
