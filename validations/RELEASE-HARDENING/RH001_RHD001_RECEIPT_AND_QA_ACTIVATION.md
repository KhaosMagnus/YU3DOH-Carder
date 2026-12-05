# PC-004 — RH-001 RHD-001 Original Candidate Custody and Independent QA Intake

artifact_id: PC-004-RH001-RHD001-RECEIPT-001
authority: PC-004-RH001-AUTHREQ-001 — OWNER GRANTED — BOUNDED
coordinator: PROJECT_CONTROL / PC-004
source_role: RELEASE_DESIGN / RHD-001
assignment: PC-004-RH001-RHD001-DES-001
control_predecessor: 01fac747ee298fae1568abf303d7751e7c26f343
product_baseline: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
main_observed: 54cc3aad246c89a29f2a18be63c539db68cae041
candidate_path: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md
candidate_blob_sha1: f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2
candidate_size_bytes: 27469
candidate_sha256: 45b0ef8adc6b41e80a0c7e0fa7dd701c4d022bf27b0c6cada640461fba31e038
status: CANDIDATE SOURCE ACCEPTED FOR INDEPENDENT RH-01 QA / NO TECHNICAL PASS

## Source reception

The original R1 was received through the Owner-mediated Library file
`libfile_c17230e8b1e48191a8df3c1b8468c59f`, as RHD-001's single documented return on 2026-12-05. PC-004 recovered the actual raw file bytes independently. 27,469 bytes and SHA-256 match the author's transfer declaration. The exact bytes, including terminal LF, are deposited at the candidate_path as Git blob f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2; no content correction was applied.

The source includes exactly 31 uniquely keyed RH-02 proposed test IDs (A01–A03, G01–G08, W01–W04, U01–U15, Z01), 12 independent RH-01 QA checks D01–D12 and an original source inventory. Source-level preflight reconciled nine government and 44 product file/blob citations against the complete nontruncated trees of G and P without mismatches. The three branch heads G/P/M were independently read and matched the return.

## Intake disposition

INTEGRITY PASS / SOURCE MEMBERSHIP PASS / DOCUMENTARY CANDIDATE ACCEPTED FOR INDEPENDENT REVIEW.

This is NOT RH-01 DESIGN PASS, RH-02 execution admission, RH-03 evidence QA, product readiness or authorization for `main`. PC-004 is not independently grading its own QA contract. RQA-001 must review source semantics and actual source-script feasibility, including auto-generated build manifest, required historical Git object for F04-U15, offline dependency availability, isolation and test observability, severity and expected effects.

QA assignment: `routing/ROUTE-PC-004-RH001-RQA001.md`. RQA-001 must consume exact GitHub candidate blob at the publication commit conveyed by PC-004, not an altered Library copy, memory summary or mutable default branch. Any mismatch in candidate SHA, file bytes or source refs => STOP and report. Source G in the author original refers to the pre-publication baseline; the actual additive publication control is the exact commit supplied on activation. Do not treat expected subsequent control advancement as an error or silently replace G in the original.

## Gates

RQA-001 documentary QA required before PC-004 RH-01 disposition. Only independent RH-01 PASS plus environment admission can start RH-02. RHE-001 must be separate from RQA-001; RH-03 must examine frozen RH-02 evidence. No product/ref/permission changes, external contacts, release actions or PP-002 experiments under this receipt.
