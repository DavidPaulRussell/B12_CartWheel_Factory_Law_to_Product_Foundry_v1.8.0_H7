# B12 — Results

**Status line:** P0:PASS / P1:PASS / P2:PARTIAL / P3:PASS / P4:PASS / P5:OPEN
**Gate tally (G00 gate phases):** PASS=4, PARTIAL=1, BLOCKED=0, OPEN=0 (total 5; auxiliary phases are OPEN). **PRODUCTION HOLD remains.**

## Phase results
| Phase | Short title | Status | Reason (see validation/phase_N.json for full text) |
|---:|---|---|---|
| 0 | `URF v2.0.20` Bulk Harvester & Staging Vault Isolation | **PASS** | PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b12_core.json. Native/third-party/real-data scope limits remain documented in limitations.md. |
| 1 | `MACF` Swarm Audit & 8S Four-Rail Qualification | **PASS** | PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b12_core.json. Native/third-party/real-data scope limits remain documented in limitations.md. |
| 2 | Automated `PNRG1` Cartridge Forge & `OVPP_{\alpha^*}` Parity Lock | **PARTIAL** | PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b12_core.json, but the full original criterion is not met. Blocking/partial gaps: native runner_c11 mount latency < 5 us NOT measured (no C11 compiler); classification is a synthetic 3-class toy pipeline; no full 8S/14-class source code analysis |
| 3 | CartWheel UI Foundry Dashboard & `K_human` Promotion Gate | **PASS** | PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b12_core.json. Native/third-party/real-data scope limits remain documented in limitations.md. |
| 4 | Poisoned-Corpus Red-Team Stress Test | **PASS** | PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b12_core.json. Native/third-party/real-data scope limits remain documented in limitations.md. |
| 5 | Continuous Vault Indexing & Longitudinal Regression | **OPEN** | Auxiliary phase from v2.0 phase crosswalk (no G00 original gate criterion): summary/production-hold phase; PRODUCTION HOLD remains. |

## Probe summary
- Probe: `b12_core` · ok: `True`
- Notes: CartWheel law-to-product factory boundary, threaded parity, cartridge forging, promotion chain and adversarial rejects.
- Target misses / environment blockers (2):
  - native runner_c11 mount latency < 5 us NOT measured (no C11 compiler)
  - classification is a synthetic 3-class toy pipeline; no full 8S/14-class source code analysis

## Observed metrics (Python reference, full precision)
```json
{
  "adversarial_inputs_rejected": 20,
  "classification_parity_14_threads": true,
  "direct_write_attempts_rejected": 1,
  "forged_cartridges": 12,
  "max_cartridge_bytes": 117,
  "promoted_cartridges": 12,
  "rcp1_chain_ok": true,
  "rcp1_chain_records": 24,
  "t14_leaks_to_forge": 0
}
```

## Verification results
- **Replay digest:** `cb4e72b7b2048ff259afa2915428b4e4536b09e8a0870e98196c0b80b41facf4`
- **Cold replays:** PASS (["cb4e72b7b2048ff259afa2915428b4e4536b09e8a0870e98196c0b80b41facf4", "cb4e72b7b2048ff259afa2915428b4e4536b09e8a0870e98196c0b80b41facf4", "cb4e72b7b2048ff259afa2915428b4e4536b09e8a0870e98196c0b80b41facf4"])
- **Pytest:** PASS — 10 passed, 0 failed (`logs/pytest.log`)
- **Preflight:** PASS — required 17/17; informational failures: ['c11_compiler_available', 'tex_toolchain_available', 'verilator_iverilog_available', 'tpm_or_hsm_available', 'linux_target_available', 'cuda_gpu_available'] (`preflight/report.json`)

## Honest interpretation
The Python reference demonstrates the local mechanics and fail-closed predicates recorded in the probe metrics on synthetic fixtures. PASS statuses are limited to directly exercised local predicates. Native, cross-OS, hardware, real-data, and third-party audit portions remain PARTIAL/BLOCKED/OPEN as listed in `limitations.md` and `failure-cards.md`. No card compliance is claimed.
