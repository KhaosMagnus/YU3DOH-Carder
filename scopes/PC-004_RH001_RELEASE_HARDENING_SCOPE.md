# PC-004 RH-001 — Frozen RH-01 Documentary Scope
artifact_id: PC-004-RH001-RH01-SCOPE-001
authority: PC-004-RH001-AUTHREQ-001 — GRANTED BOUNDED
baseline: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
control_predecessor: d43c8095f7889e4c620795dd160ef20ccc9e64d1
status: RH-01 DOCUMENTARY DESIGN ONLY / TECHNICAL NO-GO UNTIL RH-01 PASS

## Evidence and objective
Owner sequencing `control/OWNER_DIRECTION_POST_P6_SEQUENCE.md` (blob 2880cac35091b4b48fe8e087c39bf047035ff47b) orders Roadmap Review, Release Hardening, separate main decision. `runs/RUN-026_CLOSURE_DISPOSITION.md` (blob dfec57cd178e39848951fa8918c9cad6ca50c3ba) establishes product integrated/QA PASS; `validations/RUN-026/DQA-006_EXTERNAL_QA_REPORT.md` (blob 720b92a4f2d3685fe3f71c4f7d4014d7d64b5d43) was independent review of DEV evidence, not fresh full end-to-end tests. `requests/CR-0001-v22.md` and `requests/CR-0002-v3.md` close Roadmap items; older stale backlog entries are not new requirements. Current `main` 54cc3aad246c89a29f2a18be63c539db68cae041, no integration grant.

## RH-01 contract mandatory coverage
D01 immutable SHA/branch/source validity; D02 clean/disposable workspace, synthetic fixtures, Node/Yarn versions, lockfile and egress limitations; D03 exact commands and safety effects; D04 complete critical workflows; D05 browser and accessibility; D06 evidence custody and independent roles; D07 STOP/unknown and release gates.

Command candidates, subject to pre-execution safety review: `yarn install --frozen-lockfile --non-interactive`; `yarn --cwd workspace-server install --frozen-lockfile --non-interactive`; `yarn compile`; `yarn build`; `yarn test:sc`; `yarn test:library`; `yarn --cwd workspace-server compile`; `yarn --cwd workspace-server test`. Root `yarn lint` invokes --fix and MUST NOT run. Do not invoke deploy, build:sentry, publish or network-mutation commands.

Matrix must include: Carder/Workspace bridge, save/reopen, Library search/filter/Grid/List/Batch and selection retention, Link Marker 3×3, Preferred Variant warning, LIGHT/DARK/hydration/state retention, synthetic SQLite schema 8/Workspace format 1/migrations 001–008/no 009, recovery; Chromium and Firefox, 1440/900/390 view widths, keyboard/focus/ARIA/contrast, no unintended cross-app data writes. Clearly label synthetic OVERFRAME-only warning rather than claiming natural Service E2E. Static security/configuration check only, no external active probes or real deployment.

Every test ID must identify execution method, expected result, criticality, artifacts (timestamp, full raw logs, SHA-256, environment inventory, screenshots, browser source attribution) and explicit PASS/FAIL/BLOCKED/UNKNOWN. Critical FAIL or lost provenance STOP. No secrets or private evidence in public branch.

## Role and gate
RHD-001 is documentary contract author; RQA-001 independent documentary QA; PC-004 formal RH-01 gate; RHE-001 distinct RH-02 executor; RQA-001 subsequently independent RH-03 over frozen technical evidence. RH-02 only after RH-01 QA PASS, PC-004 signed disposition and isolated host admission. Defect correction or scope expansion requires fresh Owner decision. No main movement, product edits, permission changes, PP-002 tests or public deploy.

CURRENT: Contract not delivered; RH-01 PASS not issued; RH-02 BLOCKED.
