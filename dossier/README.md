# B12 — CartWheel_Factory_Law_to_Product_Foundry

**Title:** CartWheel-Factory: Automated Law-to-Product Foundry (`Helios` + `AFTERMARKvault` + `URF v2.0.20` + 4 KB Cartridges + Swarm + Paper Auditor)
**Doc ID:** `MPW-UMF-8S-012` · **Spec:** `12_CartWheel_Factory_Law_to_Product_Foundry_Master_Prompt_Workflow.md` · **Spec SHA-256:** `696ed65c3e14f6bc446c364a2851901fcccfa800883626114de6b4d3755fe6fe`
**Execution ID:** `B12-refimpl-python-1.0.0` · **Mode:** Python reference implementation on synthetic fixtures (Windows x64, Python 3.15.2)
**Status:** EXECUTED (Python reference scope, honest gate labeling); **PRODUCTION HOLD remains**.

## What this build is
CartWheel law-to-product factory: fail-closed direct PRODUCTION_SIGNED write rejection, 14-thread deterministic classification parity, cartridge forging, promotion RCP1 chain and typed adversarial rejects.

## Phase / gate summary
| Phase | Short title | Gate criterion present | Status | Bound cards |
|---:|---|:---:|---|---:|
| 0 | `URF v2.0.20` Bulk Harvester & Staging Vault Isolation | yes | **PASS** | 156 |
| 1 | `MACF` Swarm Audit & 8S Four-Rail Qualification | yes | **PASS** | 139 |
| 2 | Automated `PNRG1` Cartridge Forge & `OVPP_{\alpha^*}` Parity Lock | yes | **PARTIAL** | 263 |
| 3 | CartWheel UI Foundry Dashboard & `K_human` Promotion Gate | yes | **PASS** | 122 |
| 4 | Poisoned-Corpus Red-Team Stress Test | yes | **PASS** | 288 |
| 5 | Continuous Vault Indexing & Longitudinal Regression | no (auxiliary) | **OPEN** | 123 |

Gate summary (G00 gate phases only): PASS=4, PARTIAL=1, BLOCKED=0, OPEN=0 of 5.
Auxiliary crosswalk phases without G00 criteria are OPEN and do not alter the gate tally.

## Reproduce / verify
- Run pipeline: `python src/run_b12.py` (cwd = build folder)
- Cold replay: `python src/replay_b12.py --out verification/replay/run1/digest.json`
- Preflight: `python src/preflight_b12.py`
- Tests: `python -m pytest tests/test_b12.py -q`
- Reports: `python src/write_reports_b12.py`

## Key evidence
- Timing-stripped replay digest: `cb4e72b7b2048ff259afa2915428b4e4536b09e8a0870e98196c0b80b41facf4` (3 cold replays: PASS)
- Tests: PASS (10 passed, log `logs/pytest.log`)
- Preflight: PASS (17/17 required; informational failures: ['c11_compiler_available', 'tex_toolchain_available', 'verilator_iverilog_available', 'tpm_or_hsm_available', 'linux_target_available', 'cuda_gpu_available'])
- Dossier: `dossier/` (flattened key evidence) · Checksums: `SHA256SUMS.txt`
- Source register: `registry/source-register.md` · Honest accounting: `task-evidence.md` (**0 of 1091 bound cards claimed satisfied**)
- Failure cards: `failure-cards.md` · Limitations: `limitations.md`

## Honesty boundary
Python reference only; native C11/C#/ARM64/Linux/TPM/QEMU/FPGA/browser/TeX/third-party audits are NOT executed unless explicitly shown as local evidence. Timing-stripped digest replays are reproducible; wall-clock figures are single-host indicative. Finished Future archive verdicts are context only and were not used as evidence. PRODUCTION HOLD is not lifted.
