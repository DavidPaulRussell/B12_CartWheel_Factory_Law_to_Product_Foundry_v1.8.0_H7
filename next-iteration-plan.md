# B12 — Next Iteration Plan

## Current state
- Python reference executed on synthetic fixtures; phases: P0:PASS / P1:PASS / P2:PARTIAL / P3:PASS / P4:PASS / P5:OPEN; 0 of 1091 cards claimed; PRODUCTION HOLD remains.
- Replay digest `cb4e72b7b2048ff259afa2915428b4e4536b09e8a0870e98196c0b80b41facf4` reproduced PASS across 3 cold replays.

## Priority actions to close gaps
1. **Native runtime path:** implement and compile the C11 (and C# where specified) boundary/protocol components on Windows + Linux with static typing and canonical ABI structs; rerun the probe predicates natively and add ASan/UBSan fuzzing.
2. **Hardware / cross-OS:** run the same replay digests on Linux and ARM64 where the spec requires; add QEMU/ring0, TPM/HSM, FPGA/Verilator, or GPU only when the specific build requires them.
3. **Real data & scale:** replace the scaled synthetic fixture with the specified real workload/scale (e.g. real repos/ledgers/streams/sensor logs/OCR PDFs), preserving deterministic replay and exact invariants.
4. **Address every failure card:** close each target miss in `failure-cards.md` with direct evidence; do not convert blockers into claims without measurement.
5. **Third-party audit & operator approval:** schedule independent verification, complete SQG/QG scorecards, and only then request explicit operator approve to lift PRODUCTION HOLD.

## Planned next build in portfolio order
`B13` — B13_Bare_Metal_1Bit_PNRG1_Unikernel_Appliance
