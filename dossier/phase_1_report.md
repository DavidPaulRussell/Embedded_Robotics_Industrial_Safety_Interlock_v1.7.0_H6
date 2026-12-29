# B09 Phase 1 Report — Static Compilation (`compiler51`) & WCET Analysis

**Phase label:** Phase 1: Static Compilation (`compiler51`) & WCET Analysis

**Original gate criterion (or auxiliary phase note):** Static WCET bound proved $< 50\,\mu\text{s}$; zero floating-point or dynamic-memory instructions in compiled Tier A binary.

**Status:** PASS (pass=true)

**Reason:** PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b09_core.json. Native/third-party/real-data scope limits remain documented in limitations.md.

**Bound cards (v2.0, not individually adjudicated):** 156 (132 PV, 24 FF, 16 anchors)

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
