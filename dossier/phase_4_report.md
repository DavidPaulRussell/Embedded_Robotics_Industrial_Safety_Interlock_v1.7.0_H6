# B09 Phase 4 Report — Hardware-in-the-Loop (HIL) Adversarial & Regime-Shift Stress Test

**Phase label:** Phase 4: Hardware-in-the-Loop (HIL) Adversarial & Regime-Shift Stress Test

**Original gate criterion (or auxiliary phase note):** Zero barrier breaches across 24-hour HIL campaign; max observed latency strictly below static WCET bound.

**Status:** OPEN (pass=false)

**Reason:** OPEN: PRODUCTION HOLD remains; explicit operator approval and full SQG/audit clearance were not reached. static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler); 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig

**Bound cards (v2.0, not individually adjudicated):** 239 (215 PV, 24 FF, 4 anchors)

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
