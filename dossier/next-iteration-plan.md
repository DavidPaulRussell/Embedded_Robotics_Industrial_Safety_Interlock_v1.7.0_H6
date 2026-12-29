# B09 — Next Iteration Plan

## Current state
- Python reference executed on synthetic fixtures; phases: P0:PARTIAL / P1:PASS / P2:PARTIAL / P3:PARTIAL / P4:OPEN / P5:OPEN; 0 of 1070 cards claimed; PRODUCTION HOLD remains.
- Replay digest `452ad9feeb06628ee9e5052eabb8872e44acb5598df7934307efbb67808fccef` reproduced PASS across 3 cold replays.

## Priority actions to close gaps
1. **Native runtime path:** implement and compile the C11 (and C# where specified) boundary/protocol components on Windows + Linux with static typing and canonical ABI structs; rerun the probe predicates natively and add ASan/UBSan fuzzing.
2. **Hardware / cross-OS:** run the same replay digests on Linux and ARM64 where the spec requires; add QEMU/ring0, TPM/HSM, FPGA/Verilator, or GPU only when the specific build requires them.
3. **Real data & scale:** replace the scaled synthetic fixture with the specified real workload/scale (e.g. real repos/ledgers/streams/sensor logs/OCR PDFs), preserving deterministic replay and exact invariants.
4. **Address every failure card:** close each target miss in `failure-cards.md` with direct evidence; do not convert blockers into claims without measurement.
5. **Third-party audit & operator approval:** schedule independent verification, complete SQG/QG scorecards, and only then request explicit operator approve to lift PRODUCTION HOLD.

## Planned next build in portfolio order
`B10` — B10_Automated_Scientific_Paper_Spec_Auditor
