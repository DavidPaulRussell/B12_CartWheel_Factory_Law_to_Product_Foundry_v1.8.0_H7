# B12 — Rollback Register

| ID | Mechanism | Evidence | Result |
|---|---|---|---|
| RB-B12-01 | Evidence regeneration rollback: deleting generated evidence and rerunning `src/run_*.py` reproduces baseline digest (timing-stripped) | `validation/replay_baseline.json`, `validation/replay.json` | 3 cold replays identical |
| RB-B12-02 | Probe-level rollback/restore checks (where applicable in probe): CartWheel law-to-product factory boundary, threaded parity, cartridge forging, promotion chain and adversarial rejects. | `qualification/b12_core.json` | Recorded in metrics |
| RB-B12-03 | Production rollback | Not applicable: no production deployment; PRODUCTION HOLD remains | OPEN |

No source vault, deliverable package, or external system is modified by this execution; all writes are confined to `execution/B12_CartWheel_Factory_Law_to_Product_Foundry/`.
