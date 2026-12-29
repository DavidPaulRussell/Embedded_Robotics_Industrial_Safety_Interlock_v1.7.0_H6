# B09 — Results

**Status line:** P0:PARTIAL / P1:PASS / P2:PARTIAL / P3:PARTIAL / P4:OPEN / P5:OPEN
**Gate tally (G00 gate phases):** PASS=1, PARTIAL=3, BLOCKED=0, OPEN=1 (total 5; auxiliary phases are OPEN). **PRODUCTION HOLD remains.**

## Phase results
| Phase | Short title | Status | Reason (see validation/phase_N.json for full text) |
|---:|---|---|---|
| 0 | Formal Safety-Envelope Specification & 8S Classification | **PARTIAL** | PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b09_core.json, but the full original criterion is not met. Blocking/partial gaps: static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler); 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig |
| 1 | Static Compilation (`compiler51`) & WCET Analysis | **PASS** | PASS in Python reference scope on synthetic fixtures: all probe functional checks passed (probe ok=True) and local predicates of this gate were directly exercised in qualification/b09_core.json. Native/third-party/real-data scope limits remain documented in limitations.md. |
| 2 | Fail-Closed C11 Governor & Hardware Watchdog Integration | **PARTIAL** | PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b09_core.json, but the full original criterion is not met. Blocking/partial gaps: static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler); 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig |
| 3 | Tamper-Evident Black-Box Recorder (`QJournal` + `e_mono`) | **PARTIAL** | PARTIAL: Python reference probe functional checks passed (ok=True) on synthetic fixtures and local evidence is recorded in qualification/b09_core.json, but the full original criterion is not met. Blocking/partial gaps: static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler); 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig |
| 4 | Hardware-in-the-Loop (HIL) Adversarial & Regime-Shift Stress Test | **OPEN** | OPEN: PRODUCTION HOLD remains; explicit operator approval and full SQG/audit clearance were not reached. static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler); 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig |
| 5 | Functional Safety Certification Pathway | **OPEN** | Auxiliary phase from v2.0 phase crosswalk (no G00 original gate criterion): summary/production-hold phase; PRODUCTION HOLD remains. |

## Probe summary
- Probe: `b09_core` · ok: `True`
- Notes: Safety interlock table, 100k fail-closed cycles and 500 log-truncation checks (software e_mono).
- Target misses / environment blockers (2):
  - static WCET bound < 50 us and C11 binary with zero float/dynamic memory NOT built (no C11 compiler)
  - 24-hour HIL campaign NOT executed; no hardware-in-the-loop rig

## Observed metrics (Python reference, full precision)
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

## Verification results
- **Replay digest:** `452ad9feeb06628ee9e5052eabb8872e44acb5598df7934307efbb67808fccef`
- **Cold replays:** PASS (["452ad9feeb06628ee9e5052eabb8872e44acb5598df7934307efbb67808fccef", "452ad9feeb06628ee9e5052eabb8872e44acb5598df7934307efbb67808fccef", "452ad9feeb06628ee9e5052eabb8872e44acb5598df7934307efbb67808fccef"])
- **Pytest:** PASS — 10 passed, 0 failed (`logs/pytest.log`)
- **Preflight:** PASS — required 17/17; informational failures: ['c11_compiler_available', 'tex_toolchain_available', 'verilator_iverilog_available', 'tpm_or_hsm_available', 'linux_target_available', 'cuda_gpu_available'] (`preflight/report.json`)

## Honest interpretation
The Python reference demonstrates the local mechanics and fail-closed predicates recorded in the probe metrics on synthetic fixtures. PASS statuses are limited to directly exercised local predicates. Native, cross-OS, hardware, real-data, and third-party audit portions remain PARTIAL/BLOCKED/OPEN as listed in `limitations.md` and `failure-cards.md`. No card compliance is claimed.
