# PC-004 → INDEPENDENT_RELEASE_QA / RQA-001 — RH-01 R3 Re-QA

project: YU3DOH Carder
assignment: PC-004-RH001-RQA001-DQA-R3
source: PROJECT_CONTROL / PC-004
target: INDEPENDENT_RELEASE_QA / RQA-001 (existing independent reviewer, separate from RHD-001 and RHE-001)
authority: PC-004-RH001-AUTHREQ-001 — OWNER GRANTED — BOUNDED
mode: STRICT READ-ONLY / INDEPENDENT DOCUMENTARY QA / REPORT ONLY
control_predecessor: 1cd1ad68004e764e749684a5390bf1a3c1d08d03
source_product: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
source_main: 54cc3aad246c89a29f2a18be63c539db68cae041
candidate: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R3.md
candidate_git_blob: c58c218c16efd4a55968c261275c606ac36e47b7
candidate_bytes: 79960
candidate_sha256: a617087fcb5b9ab0d8e32d2ce41dc310b89c8d2d40504801d9c6338a52e043fd
custody_receipt: validations/RELEASE-HARDENING/RH001_RHD001_R3_RECEIPT_AND_REQA_ACTIVATION.md
r2_design: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md @ 0f59cc17cda72382b408d2a93f20ee2a57546fd1
r2_QA: validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R2.md @ c4367a09b7957c2ac1690a509b77524e1720ffe7
r3_correction_order: control/PC-004_RH001_RHD001_R3_FOCUSED_CORRECTION_ORDER.md @ 65775018580a24e47223566d8fc96bdf72b8665f
current_disposition: RH-01 REVISE / RH-02 BLOCKED / RH-03 NOT STARTED

## Primary mission

Recover this route, the frozen R3 original and receipt, the binding R3 correction order, the R2 QA original, prior R2 and R1 artifacts and the frozen P code, all at the exact publication CONTROL SHA provided by PC-004. Independently review D03/D07, R2-Q01 HIGH and R2-Q02 MEDIUM, including no regression in H01/H02/H04 and D01/D02/D04/D05/D06/D08/D09/D10/D11/D12.

### Required specific checks

- R2-Q01 / U14-V-confirm: show token t0→t1 where appropriate in root and every BS/BG/OF role slot (including empty roles and unaffected control cards); compare all remaining identity/domain/asset/candidate/readiness fields strictly. Check cancel and restart semantics (new runtime token not equated byte-for-byte across HMAC keys), and verify no unrelated durable mutation. Cross-check `workspace-server/src/asset-mutation/state.ts`, `workspace-server/src/library/asset-service.ts`, `workspace-server/src/library/asset-dto.ts`, `workspace-server/src/variant-lifecycle/service.ts`.
- R2-Q02 / U02/U03: distinguish Library gL from adopted Carder g0 via originating PREPARE, document/tab/request, protected digest/alias, original POST equality and response g1. Prove conditions for consumed-grant no-op instrumental replay → 403; rejected conflict → 409; distinguish attribution failure from product failure. Verify no simulated replay counted as actually executed. Cross-check `src/service/workspace-bridge/fetch-prepare.ts`, `src/service/workspace-bridge/write-back.ts`, `workspace-server/src/carder/prepare-service.ts` and `workspace-server/src/carder/write-grants.ts`.
- Check R3→R2 differences are bounded; 31 top-level case IDs/severities and all D01–D12 preserved. Identify if any revision changes a previously passed safety or acceptance clause, including no-egress protection for Carder analytics.

## Output and independence

Return ONE original report `validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R3.md` (candidate return only; RQA-001 does NOT publish GitHub) with exact byte count, SHA-256, CONTROL/product/source blob identities, D01–D12 outcomes, residual finding IDs, explicit closure for R2-Q01/R2-Q02, no-regression table and overall PASS/REVISE/INCONCLUSIVE, plus whether RH-02 admission should remain BLOCKED (even if design passes, actual environment admission remains a separate PC-004 gate).

No changes to GitHub, code, branches, source files, credentials, grants, permissions, external networks or runtime execution. Do not run commands or browsers and do not self-issue PC-004 RH-01 acceptance. All 31 RH-02 cases remain NOT_TESTED.

STOP and report any mismatch in candidate blob, source or authority, without moving ref fallback.
