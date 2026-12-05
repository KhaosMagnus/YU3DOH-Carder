# PROJECT_CONTROL / PC-004 -> INDEPENDENT_RELEASE_QA / RQA-001

assignment: PC-004-RH001-RQA001-DQA-001
role: INDEPENDENT_RELEASE_QA
scope: RH-01 INDEPENDENT DOCUMENTARY DESIGN QA — FIRST ROUND
authority: PC-004-RH001-AUTHREQ-001 — OWNER GRANTED BOUNDED
mode: STRICT READ-ONLY / INDEPENDENT ANALYSIS / REPORT ONLY
project: KhaosMagnus/YU3DOH-Carder
publication_predecessor: 01fac747ee298fae1568abf303d7751e7c26f343
product_baseline: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
main_observed: 54cc3aad246c89a29f2a18be63c539db68cae041
frozen_candidate: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md
frozen_candidate_blob: f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2
candidate_bytes: 27469
candidate_sha256: 45b0ef8adc6b41e80a0c7e0fa7dd701c4d022bf27b0c6cada640461fba31e038
candidate_author: RELEASE_DESIGN / RHD-001
qa_source_receipt: validations/RELEASE-HARDENING/RH001_RHD001_RECEIPT_AND_QA_ACTIVATION.md
qa_gate: validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md
status: READY FOR RQA-001 INDEPENDENT READ-ONLY ACTIVATION / NOT YET PERFORMED

## Mandatory sources and independent work

1. Recover activation identity, grant, source receipt and QA gate from GitHub at the exact publication commit supplied by PC-004, not the current default branch. Verify this assignment and candidate Git blobs with fresh read-only source queries.
2. Independently verify candidate integrity, 31 unique test IDs, D01–D12, nine G and 44 P source references at their immutable SHAs; identify source-to-contract contradictions, not merely quote the author's assertions.
3. Evaluate RH-01 design D01–D12 independently, especially: safe local-only substrate and isolation; offline/cache and actual native SQLite install prerequisites; scripts and transitive effects such as `yarn build` regeneration of `public/asset-manifest.json`, `yarn test:library` historical Git dependency, non-destructive compile/build boundaries, verifiable SQLite 8/migrations 001–008, exact UI matrix for Chromium and Firefox, natural versus synthetic warnings, sufficient oracles and preservation of critical source state.
4. Inspect whether the proposed full RH-02 evidence set is feasible with an actual disposable host not yet attested; distinguish a design PASS from execution/environment PASS. Do not conclude RH-02 safe solely because the contract says it is.
5. Issue one self-contained independent QA report with a D01–D12 disposition matrix, finding IDs/severity, reproducible evidence sources, corrections if needed, overall PASS/REVISE/INCONCLUSIVE, and a separate RH-02 admission decision recommendation. Report to PC-004 only. Proposed return path: `validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R1.md` (do not create it on GitHub).

## Limits

No GitHub mutation, code edits, tool execution of product scripts, installs, browser tests, permission changes, branch/PR/issue creation, external provider contact, Owner decision, RHE-001 activation or main integration. The QA reviewer may not alter the original candidate while declaring independent PASS. A material baseline/source mismatch means STOP and report it. Any finding needing RH-02 environment, hands-on execution or a wider experiment is NOT_TESTED, not PASS.

## Return

Send PC-004 the original report bytes or Library file link, SHA-256, byte count, exact source commit and blobs, D01–D12 outcomes and overall disposition. PC-004 independently verifies/fixes custody, accepts or revises RH-01, and determines the next authorized handoff. RH-02 remains BLOCKED until an independent RH-01 PASS and separate physical environment admission.
