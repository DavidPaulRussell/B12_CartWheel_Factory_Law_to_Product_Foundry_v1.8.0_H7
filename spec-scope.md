# B12 — Spec Scope & Non-Claims

## Source identity
- Master prompt/workflow: `attachment_extracted/01_Modular_Master_Prompts_001_041/12_CartWheel_Factory_Law_to_Product_Foundry_Master_Prompt_Workflow.md`
- Computed SHA-256: `696ed65c3e14f6bc446c364a2851901fcccfa800883626114de6b4d3755fe6fe` (manifest: `696ed65c3e14f6bc446c364a2851901fcccfa800883626114de6b4d3755fe6fe`; match=True)
- Document ID: `MPW-UMF-8S-012` · bytes: 9586 · paired package: `deliverables\UMF8S_SI_Vault_Build_Portfolio_v2.0\02_Builds\B12 - CartWheel_Factory_Law_to_Product_Foundry`
- Source excerpt (first lines, context only):

```text
# MASTER PROMPT & WORKFLOW SERIES 12: CartWheel-Factory (Automated Law-to-Product Foundry)

| Field | Specification |
| :--- | :--- |
| **Document ID** | `MPW-UMF-8S-012` |
| **Build Option** | Option 12 — CartWheel-Factory: Automated Law-to-Product Foundry (`Helios` + `AFTERMARKvault` + `URF v2.0.20` + 4 KB Cartridges + Swarm + Paper Auditor) |
| **Atlas Grounding** | `ATLAS-UMF-8S-SI-001` (All 5 Planes), Composes `MPW-UMF-8S-003` (Helios Sidecar), `MPW-UMF-8S-007` (4 KB Cartridges), `MPW-UMF-8S-008` (Swarm Orchestrator), `MPW-UMF-8S-010` (8S Paper Auditor) |
| **Target Domains** | Bulk ingestion and qualification of research PDFs, technical specs, and repository workflows into executable, signed `PNRG1` micro-tool cartridges |
| **Hardware Envelope** | Windows x64 / Linux x86-64, 14-core CPU, 32 GiB RAM, no CUDA GPU; C#/.NET Helios host + C11 Tier A foundry kernel |
| **Release Status** | `RESEARCH FOUNDRY ARCHITECTURE / PRODUCTION HOLD` (requires `SCA 73` parser fuzzing, `SCA 74` crash durability, and `K_human` sign-off on promoted catalog releases) |
| **Normative Terms** | `MUST`, `SHALL`, `SHOULD`, `MAY` |

---

```

## Build scope
CartWheel law-to-product factory: fail-closed direct PRODUCTION_SIGNED write rejection, 14-thread deterministic classification parity, cartridge forging, promotion RCP1 chain and typed adversarial rejects.

## Phase / gate criteria (from v2.0 phase_crosswalk.csv)
| Phase | Short title | Status | Criterion / auxiliary note |
|---:|---|---|---|
| 0 | `URF v2.0.20` Bulk Harvester & Staging Vault Isolation | PASS | 100% of test runs fail closed ($\mathcal{E}_{\mathrm{auth}}$) if an ingestion worker attempts direct writes to `PRODUCTION_SIGNED`. |
| 1 | `MACF` Swarm Audit & 8S Four-Rail Qualification | PASS | 100% deterministic classification parity (`QG1`) across 14 parallel worker threads; zero `T14` leaks into the forge queue. |
| 2 | Automated `PNRG1` Cartridge Forge & `OVPP_{\alpha^*}` Parity Lock | PARTIAL | 100% of forged cartridges $\le 4{,}096$ B, passing `QG1–QG4`, and mounting in $< 5\,\mu\text{s}$ inside `runner_c11`. |
| 3 | CartWheel UI Foundry Dashboard & `K_human` Promotion Gate | PASS | Operator promotes 10+ cartridges from `STAGING_VERIFIED` to `PRODUCTION_SIGNED` with full `RCP1` chain traceability. |
| 4 | Poisoned-Corpus Red-Team Stress Test | PASS | 20/20 adversarial inputs rejected or quarantined cleanly with typed $\Theta$ diagnostics. |
| 5 | Continuous Vault Indexing & Longitudinal Regression | OPEN | Auxiliary phase from v2.0 phase crosswalk (no G00 original gate criterion): summary/production-hold phase; PRODUCTION HOLD remains. |

## Non-claims
- No native C11/C#/ARM64/Linux/TPM/HSM/QEMU/FPGA/GPU/wasm/browser/TeX/certified audit evidence is claimed from Python substitutes.
- All numeric workloads are synthetic fixtures unless a probe explicitly states otherwise.
- No paired card is claimed individually satisfied; archive-reported Finished Future verdicts are context only.
- PRODUCTION HOLD remains; no production readiness, legal, financial, medical, nuclear licensing, or investment claim is made.
