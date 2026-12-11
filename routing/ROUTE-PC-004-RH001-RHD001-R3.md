# PC-004 → RELEASE_DESIGN / RHD-001 — RH-01 R3 Targeted Documentary Correction

project: YU3DOH Carder
assignment: PC-004-RH001-RHD001-DES-R3
source: PROJECT_CONTROL / PC-004
target: RELEASE_DESIGN / RHD-001 (existing role and chat)
authority: PC-004-RH001-AUTHREQ-001 — OWNER GRANTED — BOUNDED
source_control_predecessor: 88ef68c1bdf37f3ba1362187da14bc0767d48b0e
source_product: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
source_R2_design: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md @ 0f59cc17cda72382b408d2a93f20ee2a57546fd1
QA_R2_result: REVISE / R2-Q01 HIGH and R2-Q02 MEDIUM
rh02: BLOCKED
mode: STRICT READ-ONLY / TARGETED DOCUMENTARY REVISION / ORIGINAL RETURN ONLY
status: READY FOR RHD-001 ACTIVATION / NOT STARTED

## Source recovery

At exact new CONTROL SHA supplied by PC-004, retrieve:
- `validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R2.md`, original independent RQA R2, 19,718 bytes, SHA256 16976a714568001d14c768778dd3231947ffd807f19e76b2a52739faf91cd6e5, Git blob c4367a09b7957c2ac1690a509b77524e1720ffe7;
- `runs/PC-004_RH001_RQA001_R2_REVISE_DISPOSITION.md`, official R2 REVISE disposition;
- `control/PC-004_RH001_RHD001_R3_FOCUSED_CORRECTION_ORDER.md`, binding correction order with precise positive and negative oracles;
- original frozen R2 contract and previous R1 contract; Owner grant, RH-01 scope and QA gate;
- exact code source P, particularly token state, per-role DTO, preferred variant service and Carder bridge prepare/write-back/grant registry.

## Task

Return a NEW complete original `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R3.md` that changes ONLY R2-Q01 and R2-Q02, preserving unchallenged R2 material, all 31 test IDs/severities and D01–D12. Correct role-slot token-aware equality on U14-V-confirm and correct adopted Carder grant g0 attribution and replay evidence in U02/U03. Identify each changed line/section and closure evidence, with R2→R3 delta matrix and PASS limitations. No self-issued RH-01 PASS.

Return via Library original or attached Markdown to PC-004 with exact byte count, SHA-256, source reference/blobs and READY FOR INDEPENDENT R3 QA / REVISE. PC-004 will verify and freeze before authorizing independent re-QA.

## STOP

Do not modify GitHub or any branch, run tests, create real grants, execute no-op replay, open browser/network validation, alter product, credentials, permissions, perform releases or contact provider. If the current product or original source differs, STOP and report; no silent moving-ref fallback. RH-02 stays BLOCKED.
