# PROJECT_CONTROL / PC-004 -> INDEPENDENT_RELEASE_QA / RQA-001 — RH-01 R2 Independent Re-QA

assignment: PC-004-RH001-RQA001-DQA-R2
source: PROJECT_CONTROL / PC-004
target: INDEPENDENT_RELEASE_QA / RQA-001
project: KhaosMagnus/YU3DOH-Carder
authority: PC-004-RH001-AUTHREQ-001 — OWNER GRANTED BOUNDED
mode: STRICT READ-ONLY / INDEPENDENT DOCUMENTARY QA / SINGLE ORIGINAL RETURN / NO TECHNICAL EXECUTION
control_predecessor: ebabfd6bd50823c5a28fc9f7b10dcdf78f6ecf94
product_baseline: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
main_reference: 54cc3aad246c89a29f2a18be63c539db68cae041
candidate: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md
candidate_git_blob: 0f59cc17cda72382b408d2a93f20ee2a57546fd1
candidate_size_bytes: 71620
candidate_sha256: cefc9e9e30d5acdc0b62a05f1e9dc9ebceec10b96985e7451fbeaeea400ae71f
candidate_author: RELEASE_DESIGN / RHD-001
candidate_custody: validations/RELEASE-HARDENING/RH001_RHD001_R2_RECEIPT_AND_QA_ACTIVATION.md
prior_QA: validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R1.md @ blob dcbd96ef2925a805818b6f41dabde14077cbc157
prior_disposition: runs/PC-004_RH001_RQA001_R1_REVISE_DISPOSITION.md
focused_order: control/PC-004_RH001_RHD001_R2_FOCUSED_REMEDIATION_ORDER.md
status: INDEPENDENT R2 QA ASSIGNED / NOT YET EXECUTED / RH-02 BLOCKED

## Mandatory source recovery

Use the exact NEW publication control SHA supplied by PC-004 when activating this task. Retrieve this route, the frozen R2 file and its custody receipt at that immutable commit. Verify Git blob, SHA-256 and length. Compare the source and provenance to frozen R1, RQA-001 R1, official REVISE and exact H01–H04 remediation order. The R2 original correctly names its previous F snapshot; do not mistake a later additive publication commit for a silent source ref fallback. Re-check actual product source via exact P, never moving `main` or default branch.

## Required independent review

1. Review **all D01–D12**; independent result per criterion PASS/REVISE/INCONCLUSIVE with supported reasons and immutable sources. Do not automatically carry forward PASS from R1.
2. Review **H01**: whether pre-Carder denials of third-party analytics egress are falsifiable, applied before any access and independently observable at network/host/browser layers; assess DNS/IPv4/IPv6, control requests, local 503 distinction, exit/STOP behavior and evidence attribution.
3. Review **H02**: validate explicit 53-ID fixture math, translation fallback, sorting, page membership and all naturally reachable Preferred readiness states, with synthetic (0,1) labeled correctly. Distinguish testable expected outputs from internal assumptions that the actual P code does not guarantee.
4. Review **H03**: check U02/U03 and U14 initial state/revisions, TEXT:EN status and grant/provenance, separate Variant Lifecycle vs Block Review/Confirm transactions, cancellation semantics and independent readbacks; verify exact source API behavior and rollback/nonrollback claims.
5. Review **H04**: check real reachability when Detail Drawer is open, keyboard and mouse in 390px and other widths, `destroyOnClose`, meaningful draft preservation, instrumentation-vs-user results, browser matrix and real accessibility oracles. A DOM-forced action does not prove ordinary user accessibility.
6. Inspect all 31 proposed RH-02 tests for new inconsistencies/regressions introduced by R2, safety, feasibility, source mapping, unauthorized external network/real data use, and correct NOT_TESTED labels. If a real host or runtime observation is required, mark it NOT_TESTED / pre-RH-02 admission, not PASS merely from documentation.

## Required return

One independent Markdown report, proposed original path:
`validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R2.md`
Report original byte count, SHA-256, exact source SHAs and file/blob, complete D01–D12 matrix, H01–H04 closure verdicts, finding IDs with severity and impact, exact corrections if necessary, unresolved execution/host gates, and overall PASS/REVISE/INCONCLUSIVE. Return the original to PC-004 for independent custody/publication and formal disposition. RQA-001 may not alter R2 or self-activate RH-02; no separate publication authorization for the target.

## Strict constraints

No GitHub mutations, no source/code changes, no build/test/installation/browser execution, no test environment creation, no permission/credential changes, no new branch/ref/PR, no external provider contact, no release/main promotion and no PP-002 experiments. RQA-001 cannot serve as RHE-001 executor. Material baseline mismatch => STOP with exact expected and observed values. RH-01 remains REVISE and RH-02 BLOCKED pending PC-004 disposition.
