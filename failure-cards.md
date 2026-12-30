# B12 — Failure Cards

Each environment gap or unmet quantitative target from the probe is recorded below. PRODUCTION HOLD remains until native/real-data/audit gaps are closed.

## FC-B12-01 — Unmet / blocked target

- **Status:** OPEN (honest gap, not worked around with a substitute claim)
- **Description:** native runner_c11 mount latency < 5 us NOT measured (no C11 compiler)
- **Evidence:** `qualification/b12_core.json`, `limitations.md`, `validation/phase_*.json`
- **Next action:** See `next-iteration-plan.md`; acquire the required native toolchain/hardware/real dataset/auditor and rerun with direct evidence.

## FC-B12-02 — Unmet / blocked target

- **Status:** OPEN (honest gap, not worked around with a substitute claim)
- **Description:** classification is a synthetic 3-class toy pipeline; no full 8S/14-class source code analysis
- **Evidence:** `qualification/b12_core.json`, `limitations.md`, `validation/phase_*.json`
- **Next action:** See `next-iteration-plan.md`; acquire the required native toolchain/hardware/real dataset/auditor and rerun with direct evidence.

## FC-B12-99 — Production hold

- **Status:** OPEN
- **Description:** PRODUCTION HOLD remains; not all G00/SQG gates are green and no external audit/certification was performed.
- **Evidence:** results.md, preflight/report.json, validation/phase_*.json
- **Next action:** Complete next-iteration-plan and obtain explicit operator approve under RFC-UMF-SI-001.
