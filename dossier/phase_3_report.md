# B12 Phase 3 Report — CartWheel UI Foundry Dashboard & `K_human` Promotion Gate

**Phase label:** Phase 3: CartWheel UI Foundry Dashboard & `K_human` Promotion Gate

**Original gate criterion (or auxiliary phase note):** Operator promotes 10+ cartridges from `STAGING_VERIFIED` to `PRODUCTION_SIGNED` with full `RCP1` chain traceability.

**Status:** PASS (pass=true)

**Reason:** PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b12_core.json. Native/third-party/real-data scope limits remain documented in limitations.md.

**Bound cards (v2.0, not individually adjudicated):** 122 (110 PV, 12 FF, 1 anchors)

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
