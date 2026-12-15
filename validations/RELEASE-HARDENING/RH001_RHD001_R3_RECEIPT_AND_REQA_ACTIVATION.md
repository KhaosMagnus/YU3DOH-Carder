# PC-004 — RH-001 RHD-001 R3 Source Receipt and Independent QA Intake

artifact_id: PC-004-RH001-RHD001-R3-RECEIPT-001
project: YU3DOH Carder
coordinator: PROJECT_CONTROL / PC-004
source_role: RELEASE_DESIGN / RHD-001
assignment: PC-004-RH001-RHD001-DES-R3
owner_authority: PC-004-RH001-AUTHREQ-001 — GRANTED — BOUNDED
control_parent: 1cd1ad68004e764e749684a5390bf1a3c1d08d03
product_baseline: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
main_reference: 54cc3aad246c89a29f2a18be63c539db68cae041
source_library_id: libfile_bd3554d32df8819187286ebc5f838d5d
candidate_path: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R3.md
candidate_blob_sha1: c58c218c16efd4a55968c261275c606ac36e47b7
candidate_size_bytes: 79960
candidate_sha256: a617087fcb5b9ab0d8e32d2ce41dc310b89c8d2d40504801d9c6338a52e043fd
status: SOURCE INTEGRITY PASS / ACCEPTED FOR INDEPENDENT RH-01 R3 QA / RH-01 REVISE / RH-02 BLOCKED

## Custody and source verification

PC-004 retrieved the **original raw Markdown bytes** from the Owner-forwarded Library record. Exact size 79,960 bytes and SHA-256 a617087fcb5b9ab0d8e32d2ce41dc310b89c8d2d40504801d9c6338a52e043fd match the RHD-001 return. The computed Git blob identity is c58c218c16efd4a55968c261275c606ac36e47b7. The original bytes including final LF are published unchanged at candidate_path. GitHub source and decision checks pinned `meta/project-control` 1cd1ad68004e764e749684a5390bf1a3c1d08d03, `feature/workspace-v0.1` e11579950ef7ed20e4b6eeee88f9c3597c1f074b and `main` 54cc3aad246c89a29f2a18be63c539db68cae041 at intake.

The original R2 remains frozen at `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md`, blob `0f59cc17cda72382b408d2a93f20ee2a57546fd1` in the predecessor control. PC-004's independent line comparison found R2→R3 modifications localized to R3 identity/return, U02/U03 grant correlation (R2-Q02), U14-V-confirm role token/readback comparison (R2-Q01) and associated acceptance/traceability tables. The 31 RH-02 top-level case IDs and their severities (3 A, 8 G, 4 W, 15 U, 1 Z), and D01–D12 all remain present; test execution remains 0.

All 23 explicitly inventoried government/product source paths and blob SHA pairs were matched to immutable complete GitHub trees. This is **source membership and documentary intake evidence**, not an independent technical QA verdict or proof that R3 corrects the open findings.

## QA admission

Intake disposition: ACCEPTED FOR INDEPENDENT R3 QA. Target: `INDEPENDENT_RELEASE_QA / RQA-001`. Assignment: `PC-004-RH001-RQA001-DQA-R3`. Exact route: `routing/ROUTE-PC-004-RH001-RQA001-R3.md`.

The independent reviewer must verify H01/H02/H04 remain closed, R2-Q01/R2-Q02 are technically resolved, and D03/D07 are satisfied without regression of other D criteria. Source fidelity, executable oracles, grant provenance and token propagation must be inspected independently against immutable product P. No assertion of RH-01 PASS by the design author or PC-004 is permitted.

## Blocking gates

RH-01: REVISE pending independent R3 QA.
RH-02: BLOCKED until R3 documentary QA PASS, formal PC-004 RH-01 disposition **and** separate admission of a disposable, safe technical execution environment.
RH-03: NOT STARTED; independent adjudication only after frozen actual RH-02 evidence.
Do not run builds, scripts, browsers, grants or replay as part of R3 QA. No GitHub product edits, permissions, deployment, main release or PP-002 experiments. Unknown write or source discrepancy => STOP/readback/manual review.
