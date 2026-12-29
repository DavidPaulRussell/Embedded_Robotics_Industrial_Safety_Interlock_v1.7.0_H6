# B09 Phase 0 Report — Formal Safety-Envelope Specification & 8S Classification

**Phase label:** Phase 0: Formal Safety-Envelope Specification & 8S Classification

**Original gate criterion (or auxiliary phase note):** Complete safety-barrier specification table with exact rational `Q31` constants and zero unspecified tolerances.

**Status:** PARTIAL (pass=false)

**Reason:** PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b09_core.json, but the full original criterion is not met. Blocking/partial gaps: static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler); 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig

**Bound cards (v2.0, not individually adjudicated):** 156 (108 PV, 48 FF, 19 anchors)

**Probe:** `b09_core` ok=True

**Probe scope notes:** Safety interlock table, 100k fail-closed cycles and 500 log-truncation checks (software e_mono).

## Observed metrics (Python reference, synthetic fixtures)

```json
{
  "all_q31_exact": true,
  "barriers": 3,
  "cycles": 100000,
  "fail_closed_cycles": 100000,
  "power_loss_simulations": 500,
  "truncations_detected": 500
}
```

## Target misses / environment blockers

- static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler)
- 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig

## Honesty notes

- PASS applies only where the probe directly exercised the local predicate; native/C11/C#/Linux/TPM/QEMU/browser/TeX/third-party scope is never claimed from Python substitutes.
- Synthetic fixtures are used; no card compliance is claimed from this phase evidence.
- PRODUCTION HOLD remains for the build.
