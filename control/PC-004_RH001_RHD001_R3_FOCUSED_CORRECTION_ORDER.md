# PC-004 — RH-001 RHD-001 R3 Targeted Correction Order

artifact_id: PC-004-RH001-RHD001-R3-ORDER-001
source_qa: validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R2.md @ blob c4367a09b7957c2ac1690a509b77524e1720ffe7
source_disposition: runs/PC-004_RH001_RQA001_R2_REVISE_DISPOSITION.md
owner_authority: PC-004-RH001-AUTHREQ-001 — GRANTED BOUNDED
base_design: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md @ blob 0f59cc17cda72382b408d2a93f20ee2a57546fd1
product: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
mode: STRICT READ-ONLY / FOCUSED DOCUMENTARY CORRECTION / NO TECHNICAL EXECUTION
rh02: BLOCKED

## Mandatory R3 correction, only two residual QA findings

Produce a NEW standalone `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R3.md` (do not overwrite R2). Preserve the complete prior R2 contract with only tightly bounded fixes to the affected oracles/receipts; retain 31 top-level test IDs and severities, D01–D12, H01/H02/H04 closures, source inventory, environment and STOP protections. New artifacts are NOT_TESTED. Identify changed R2 paragraphs/test subcases, source proof and a minimal R2→R3 delta matrix.

### R2-Q01 · HIGH · U14-V-confirm · D03/D07 · token-aware positive readback

Source-backed behavior: the preferred-variant confirmation from 321 to 322 changes the asset state token; `AssetStateTokens.current()` includes preference state. `LibraryAssetService` attaches current token to every role slot, serialized as `variants[*].roles.{BS,BG,OF}.expected_state_token`. Consequently role objects are legitimately not byte-identical even if assets/bindings are unchanged.

Fix the U14-V-confirm oracle to:
- In one QUIET runtime, seal t0 from pre-confirm GET and obtain t1 after successful POST and follow-up GET. Require t1 != t0, including `expected_state_token` in the root and every BS/BG/OF slot of every returned variant, including empty roles; prohibit stale t0 in those fields.
- Compare other variant/role slot fields strictly by stable variant ID and role: active asset, candidates, slot_state, issues, bindings, readiness and relevant identities; distinguish permitted token-only changes from forbidden domain changes.
- Confirm Preferred 321→322 and expected revisions, absence of unplanned asset/file/binding changes, and controls. No broad waiver of the role comparator.
- For U14-V-cancel expect t0 retained with no preference change. For other cards in the same workspace, account explicitly for global token propagation without misclassifying unchanged domain data; after runtime restart do not demand opaque token equality (new HMAC key), instead compare durable domain state.
- Preserve independent synthetic fixture, request/GET evidence, timestamps, exact comparison key lists and failure classification. No real test now.

### R2-Q02 · MEDIUM · U02/U03 · D03/D07 · grant provenance

Two PREPARE calls may occur for the same card, EN and revision: Library prepares, then Carder startup prepares independently and adopts a distinct scoped write grant. Merely choosing the first response in time is not a valid g0 identity.

Fix the U02/U03 oracle/receipt to:
- Label `gL` for Library preparatory grant; label `g0` only for the specific grant from the Carder document's prepare response that Carder actually adopts and submits in the original POST. Correlate request/response IDs, tab/document/invocation, Carder startup, scope, revision, and digest/opaque alias; explicitly require equality between adopted g0 and the original POST grant.
- For U02 after successful save, identify new g1 from server's write-back response and the session's new grant; do not infer grant rotation from timestamp order alone.
- In separate U03-no-op fixture, a first 200 uses g0 and returns g1 while leaving revision stable; the single already-specified **instrumental** replay must reuse exactly consumed g0 and its original no-op payload in same runtime before expiry, without extra prepare, restart or eviction. Expect 403 only if evidence proves replay of the consumed g0; do not misclassify a still-valid gL as a replay failure.
- In U03-conflict ensure the stale Carder grant is the grant actually consumed by that tab, preserved independently from the later Library winner's preparation and writes; expect 409 with winner snapshots, no replacement grant or domain mutation from rejected POST.
- Preserve secure evidence handling: hashes/aliases only in public record, raw grants private, no credential/grant disclosure. Distinguish protocol 403/409 from test attribution failure (BLOCKED/INCONCLUSIVE), do not run any live replay as part of R3.

## Handoff and quality gate

RHD-001 must submit a complete R3 artifact preserving the unaffected R2 material plus explicit R2-Q01/Q02 closure matrix, changed test-ID references, size, SHA256, immutable source path/blob inventory and READY FOR INDEPENDENT R3 QA / REVISE. PC-004 independently freezes original bytes. RQA-001 then rechecks D03/D07 against exact new source and verifies other PASS controls were not regressed by the change. Neither author nor coordinator may grant QA PASS unilaterally.

No GitHub mutation by author, no new branch, product code, installation, network/browser execution, permissions, test replay, deployment, main integration or PP-002 experiment. RH-02 BLOCKED.
