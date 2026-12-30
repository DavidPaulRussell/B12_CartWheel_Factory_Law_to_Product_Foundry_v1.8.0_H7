# B12 Phase 2 Report — Automated `PNRG1` Cartridge Forge & `OVPP_{\alpha^*}` Parity Lock

**Phase label:** Phase 2: Automated `PNRG1` Cartridge Forge & `OVPP_{\alpha^*}` Parity Lock

**Original gate criterion (or auxiliary phase note):** 100% of forged cartridges $\le 4{,}096$ B, passing `QG1–QG4`, and mounting in $< 5\,\mu\text{s}$ inside `runner_c11`.

**Status:** PARTIAL (pass=false)

**Reason:** PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b12_core.json, but the full original criterion is not met. Blocking/partial gaps: native runner_c11 mount latency < 5 us NOT measured (no C11 compiler); classification is a synthetic 3-class toy pipeline; no full 8S/14-class source code analysis

**Bound cards (v2.0, not individually adjudicated):** 263 (251 PV, 12 FF, 29 anchors)

**Probe:** `b12_core` ok=True

**Probe scope notes:** CartWheel law-to-product factory boundary, threaded parity, cartridge forging, promotion chain and adversarial rejects.

## Observed metrics (Python reference, synthetic fixtures)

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

## Target misses / environment blockers

- native runner_c11 mount latency < 5 us NOT measured (no C11 compiler)
- classification is a synthetic 3-class toy pipeline; no full 8S/14-class source code analysis

## Honesty notes

- PASS applies only where the probe directly exercised the local predicate; native/C11/C#/Linux/TPM/QEMU/browser/TeX/third-party scope is never claimed from Python substitutes.
- Synthetic fixtures are used; no card compliance is claimed from this phase evidence.
- PRODUCTION HOLD remains for the build.
