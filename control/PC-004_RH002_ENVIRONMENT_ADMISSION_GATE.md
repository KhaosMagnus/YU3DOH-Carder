# PC-004 — RH-02 Actual Test-Bank Admission Gate (Pre-execution)

artifact_id: PC-004-RH002-ENV-ADMISSION-GATE-001
project: YU3DOH Carder
authority: PC-004-RH001-AUTHREQ-001 — GRANTED — BOUNDED (RH-02 conditional)
coordinator: PROJECT_CONTROL / PC-004
source_contract: handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R3.md @ c58c218c16efd4a55968c261275c606ac36e47b7
source_qa: validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R3.md @ 6433b54f7f8ab2a6835d0b4ab5dd78d82abb8abd
rh01_state: PASS DOCUMENTAL
rh02_state: BLOCKED / ENVIRONMENT NOT ACCREDITED
rh03_state: NOT STARTED
product_frozen: feature/workspace-v0.1 @ e11579950ef7ed20e4b6eeee88f9c3597c1f074b
control_predecessor: 0c985b32bc981e890d0b4e6492c9428f1e5586d3
mode: ENVIRONMENT EVIDENCE PREFLIGHT ONLY / READ-ONLY / NO PRODUCT EXECUTION

## Objective

Collect and independently assess evidence that an actual, named, controllable **disposable** local/VM runner can safely execute the exact R3 hardening matrix later. This is a qualification/admission stage, not execution of A01–Z01, no source modification and not a technical PASS. All actual prerequisites still require observation, not only narrative assurances or a host inventory from a prior run.

The Owner has not identified/provided actual execution substrate, source checkout, caches, browser binaries, private fixture custody or transport to RHE-001 here. Never infer their availability from host memory, a previous project, GitHub Actions, prior PASS or OS labels.

## Admission checklist (each requires evidence and explicit disposition)

E01 — Host and custody: identified local test operator RHE-001, OS build/architecture, CPU/RAM/free disk, ephemeral VM/sandbox and reset strategy, private host identifiers redacted; no production services/credentials/real data. Define where commands may run and whether RHE has effective interactive read access. Host access must be separately made available by Owner; never use Work cloud computer or local desktop access implicitly.

E02 — SHA and Git corpus: Git read-only checkout P with verified HEAD, tree, working-copy clean state, both frozen lockfiles, full Git object `e07140d5a9555a17b7b2306a45625c14adfafc8e` needed by `test:library`/F04-U15, no remote write credentials and no implicit moving ref. At admission time check government/product/main independently. Build outputs may write only within disposable clone; never P branch.

E03 — Egress isolation and positive local control: network deny policy, host firewall/VM network boundary and browser interception for Chromium/Firefox/popup, DNS+IPv4+IPv6, loopback-only binding and proxy/service rules. The Carder HTML includes `https://scripts.simpleanalyticscdn.com/latest.js`; no external request can be transmitted to establish a test. Must have prospective plan for independently verifying blocked attempts and absence of effective egress BEFORE opening any Carder document or fetching dependencies. An unverified deny configuration is NOT PASS. Prove availability of safe log/packet evidence without exposing secrets. Any unintended external traffic => STOP and incident record.

E04 — Runtime and offline dependencies: toolchain versions (Node/Yarn/OS ABI), cached/pinned root+workspace packages, immutable `yarn.lock` content, native `better-sqlite3` build/ABI compatibility, whether a failed install would need external network. Network download is not silently permitted; if dependencies missing, mark BLOCKED and present safely bounded options for separate decision. No `yarn install` during this admission evidence preflight; it belongs to RH-02 after gate.

E05 — Browser/observability: actual Chromium and Firefox engines and versions, 1440×1000/900×1000/390×844 DPR 1, light/dark, keyboard events, DOM/ARIA/contrast/screenshot capture and network attribution. Must show instrumentation capable of correlating `gL`, Carder-adopted `g0`, server `g1`, original POST and replay **without exposing raw grants publicly**. If Carder internal session binding cannot be observed, mark BLOCKED; do not fake provenance.

E06 — Synthetic datasets and storage: isolated Workspace A and canary B; B not reachable by the mutator; synthetic fixture construction and source-state seal plan; SQLite schema 8, format 1, migrations 001–008/no 009. Specify separate write-back, migration, WAL/SHM backup/restore plans, cleanup, restart/recovery and safe after-state oracle, all in disposable media. No use of live NAS, active product workspace or real user data.

E07 — Private evidence chain & RH-03: exact SHA per run, UTC and process identity, unmodified raw logs, structured results, screenshots/DOM/network denial snapshots, hashed aliases of grants, protected raw-grant custody, nonsecret public derivative report and independent RQA-001 access path to originals. If only sanitized narrative is available and true independent source access is lacking, mark BLOCKED/INCONCLUSIVE.

E08 — Technical execution plan: map tests A01–A03, G01–G08, W01–W04, U01–U15, Z01 to approved disposable folders and order, how to guarantee no direct write outside scratch, stop conditions, failure recovery and no auto-retry of uncertain writes; no first test run during admission preflight.

## Decision and evidence rules

Each E01–E08 has `PASS / BLOCKED / FAIL / UNKNOWN`, source/receipt, reviewer and residual risk. E03 and E05 are particularly critical; documentary possibility alone does not establish actual bank safety. Separate independent read-only technical review of the evidence (RQA-001 or another independent reviewer not acting as RHE-001) before PC-004 admits RH-02; reviewer must not execute the tests or alter evidence. PC-004 alone issues explicit ENV-ADMITTED or ENV-BLOCKED decision. Only ENV-ADMITTED plus existing RH-01 PASS releases a later bounded technical RH-02 assignment; acceptance does not authorize `main` or a public deployment.

Until then: RH-02 BLOCKED, RH-03 NOT STARTED, all 31 technical tests NOT_TESTED.

## Authority and prohibitions

This document authorizes only preparation of nonsecret, read-only environmental evidence and a qualification report. Do not create/modify system permissions, hosts, firewall rules, VM configurations, tokens or provider connections. Do not install packages, start browser/Service, perform denied-network probes, execute tests, launch Work/desktop control, alter code/branches/GitHub or claim environment PASS by assumption. If real qualification would require one of those actions, describe the exact required permission and stop until PC-004/Owner determines authorized next step.
