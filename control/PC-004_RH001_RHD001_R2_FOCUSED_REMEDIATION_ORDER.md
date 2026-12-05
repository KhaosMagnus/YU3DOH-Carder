# PC-004 — RH-001 RHD-001 Focused R2 Remediation Order

artifact_id: PC-004-RH001-RHD001-R2-ORDER-001
authority: PC-004-RH001-AUTHREQ-001 — OWNER GRANTED BOUNDED
source_qa: validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R1.md @ blob dcbd96ef2925a805818b6f41dabde14077cbc157
original_R1: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md @ blob f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2
product_baseline: e11579950ef7ed20e4b6eeee88f9c3597c1f074b
mode: DOCUMENTARY CORRECTION / READ-ONLY / REPORT ONLY
rh02: BLOCKED

## Binding outcome

Correct only D03/D05/D07 findings H01–H04 in a NEW R2 Markdown candidate `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md`. R1 remains frozen. Preserve all 31 original top-level test IDs and 12 D01–D12 criteria, or explicitly map added subcases to unchanged IDs. Do not claim runtime results, change code or broaden the roadmap.

### H01 HIGH — external analytics script / D05
The frozen Carder `index.html` includes `https://scripts.simpleanalyticscdn.com/latest.js`. This is a P code observation, NOT observed network traffic. For A02/G04/U01/U02/U03/U08/Z01 and any other applicable case, define an exact pre-open egress-denial gate (including DNS, IPv4/IPv6, routing, loopback policy), host/network and browser observations, expected blocked attempt evidence, preservation of build identity, and functional UI behavior despite the denial. Distinguish attempted but prevented outbound requests from effective egress and from deliberate local U04 HTTP 503. Without verified block/no-egress and functioning UI the technical case must STOP/BLOCK; R2 only designs this gate and does NOT run it. Do not edit Carder code.

### H02 HIGH — localization, ordering and Preferred warning oracles / D03,D07
For A03/U04 specify fixture card IDs, missing translation, two names changing localized order, exact total/membership, pagination, tie-break by card_id and before/after output; missing preferred translation does NOT exclude a card. Separate empty Library, no-match filter and deliberate local 503. For U10/U11 set selected variant = Preferred and explicit natural STANDARD/OVERFRAME readiness expected warnings: (0,0) both unavailable; (1,0) OVERFRAME unavailable; (1,1) no unavailability warning (informational Preferred label may remain). (0,1) remains a LABELED SYNTHETIC formatter/presentation-only state with STANDARD unavailable; it cannot count as naturally reachable Service E2E. Require source response and rendered DOM oracle, not ambiguous prose.

### H03 HIGH — transactional state/change permissions / D03,D07
For U02/U03 define the precise editable field, initial block status/revision, explicit recognition of confirmed content transition to DRAFT if applicable, authorized changes in revision, grant and provenance, durable save and independent Library/Service readback plus unchanged-card control. U14 MUST split independent subcases: Variant Lifecycle PREFERRED operation and Block Review/Confirm. Specify preconditions, variant/block IDs, valid DRAFT/no-active-edit state, separate calls/receipts, allowed commits, cancel result and after-state readbacks. Cancelling review cannot undo a prior completed save. One modal's success cannot substitute for the other's result.

### H04 HIGH — Detail Drawer and interaction realism / D03,D07
For U05/U07/U08/U12 define engine × viewport 1440/900/390 × initial/final theme and storage/OS preference where applicable. Theme and Grid/List controls are outside the Detail Drawer (`destroyOnClose`), with dirty-state discard confirmation. Establish whether ordinary keyboard/mouse interaction is reachable with Drawer open, including at 390px. If inaccessible, separate a clearly labeled INTERNAL/INSTRUMENTAL state probe from real-user close/reopen navigation: neither falsely counts as the other. Preserve same card/draft ID, revision, errors, Batch and filters across the correct window, and verify real attribute/selection transition. U12 keyboard/focus accessibility must use genuine UI events; no DOM-forced click as user-access proof. Prove no unintended domain changes or characterize BLOCKED.

## R2 return/acceptance

New R2 must include H01–H04 closure matrix, before/after R1 change matrix, per-test-ID expected state and method, truthful limitations, full source identities, byte size, SHA-256 and overall READY FOR INDEPENDENT R2 QA or REVISE. RHD-001 must not self-issue PASS; RQA independent follow-up requires a separately frozen R2 and route by PC-004. No GitHub writing by RHD-001, no technical execution, no provider contact, no product/main changes. Any out-of-scope deviation => STOP and separate Owner decision.
