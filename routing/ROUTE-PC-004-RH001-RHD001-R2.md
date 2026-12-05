# PC-004 -> RELEASE_DESIGN / RHD-001 — RH-01 R2 Correction Transfer

assignment: PC-004-RH001-RHD001-DES-R2
authority: PC-004-RH001-AUTHREQ-001 — GRANTED BOUNDED
source: PROJECT_CONTROL / PC-004
target: RELEASE_DESIGN / RHD-001 (same role/instance as R1)
repository: KhaosMagnus/YU3DOH-Carder
source_control_predecessor: d15bbb62546ffaf50636469f89d85dbc58811f24
product: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
mode: STRICT READ-ONLY / ORIGINAL DOCUMENTARY R2 / RETURN ONLY
qa_disposition: REVISE — D03,D05,D07
rh02_status: BLOCKED
status: READY FOR RHD-001 TRANSFER / R2 NOT STARTED

Recover all sources from the exact NEW published CONTROL SHA supplied by PC-004:
- `validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R1.md` (original 22,906 bytes, SHA-256 1db3ee2ede5d16c4fb9ae9cde7e26a9d265d31b1cf17f721e4ea8cd85cd20c32, blob dcbd96ef2925a805818b6f41dabde14077cbc157);
- `runs/PC-004_RH001_RQA001_R1_REVISE_DISPOSITION.md` (PC official REVISE);
- `control/PC-004_RH001_RHD001_R2_FOCUSED_REMEDIATION_ORDER.md` (binding H01–H04 checklist);
- frozen R1 `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md` blob f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2;
- original Owner grant/scope/independent QA gate and frozen P code.

Prepare `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md` as original candidate, keeping 31 test IDs and D01–D12 traceability. Supply H01–H04 closure, impacts per ID, test method and detailed oracles, source hashes, byte count, SHA-256 and disposition READY FOR INDEPENDENT R2 QA or REVISE. Return source to PC-004, do not publish GitHub or self-QA. Any source mismatch => STOP, no moving-ref fallback.

Forbidden: builds/tests, browser/network operations, code/branch changes, new permissions, real data, deployment, main, PP-002 experiments, provider contact. RH-02 BLOCKED.
