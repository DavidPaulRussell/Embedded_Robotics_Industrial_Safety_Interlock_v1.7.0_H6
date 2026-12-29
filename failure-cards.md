# B09 — Failure Cards

Each environment gap or unmet quantitative target from the probe is recorded below. PRODUCTION HOLD remains until native/real-data/audit gaps are closed.

## FC-B09-01 — Unmet / blocked target

- **Status:** OPEN (honest gap, not worked around with a substitute claim)
- **Description:** static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler)
- **Evidence:** `qualification/b09_core.json`, `limitations.md`, `validation/phase_*.json`
- **Next action:** See `next-iteration-plan.md`; acquire the required native toolchain/hardware/real dataset/auditor and rerun with direct evidence.

## FC-B09-02 — Unmet / blocked target

- **Status:** OPEN (honest gap, not worked around with a substitute claim)
- **Description:** 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig
- **Evidence:** `qualification/b09_core.json`, `limitations.md`, `validation/phase_*.json`
- **Next action:** See `next-iteration-plan.md`; acquire the required native toolchain/hardware/real dataset/auditor and rerun with direct evidence.

## FC-B09-99 — Production hold

- **Status:** OPEN
- **Description:** PRODUCTION HOLD remains; not all G00/SQG gates are green and no external audit/certification was performed.
- **Evidence:** results.md, preflight/report.json, validation/phase_*.json
- **Next action:** Complete next-iteration-plan and obtain explicit operator approve under RFC-UMF-SI-001.
