# CASHFLOW AI X — Repository Audit & Architecture Decision
**Date:** 2026-12-02  
**Scope:** Read-only review of connected GitHub repositories and their default-branch README files. No software was installed, no production service was started, and no customer or financial action was taken.

## 1. Verified repository facts

| Repository | Default branch | GitHub-reported size | Evidence reviewed | Preliminary finding |
|---|---:|---:|---|---|
| `Tomixxx88/paperclip` | `master` | 580,116 KB | README | Full business/agent orchestration product; strongest candidate for control plane |
| `Tomixxx88/ruflo` | `main` | 666,869 KB | README | Agent harness for Claude Code/Codex; powerful but overlaps with orchestration and depends on a compatible runtime |
| `Tomixxx88/agency-agents` | `main` | 5,343 KB | README | Agent prompt/persona library with multiple tool integrations; use selectively as role reference, not as runtime |
| `Tomixxx88/skills-IA` | `main` | 2,322 KB | README | Engineering skill library; useful workflow practices, not a company control plane |
| `Tomixxx88/passive-income-autopilot-2026` | `main` | 2 KB before blueprint addition | README and newly committed blueprint | Existing README contains unverified claims about ready-made PDFs and a fully automated live system |

Repository sizes are GitHub metadata, not a code-quality or security assessment. This review did not inspect every source file, dependency, license file, runtime, or deployment.

## 2. Architecture decision record

### ADR-001: Use Paperclip as the candidate company control plane; do not combine multiple orchestrators in v1

**Decision:** Select Paperclip as the first candidate for organization chart, goals, tasks, approvals, agent permissions, routines, run history, and cost governance. Keep the six CASHFLOW AI X roles as the business org chart. Use the smallest compatible agent runtime available for each role. Do not install Ruflo, Paperclip, and other orchestration frameworks simultaneously.

**Why:**
- Paperclip's README describes a company-level control plane: agent org charts, tasks, approvals, budgets, permission boundaries, routines, artifacts, and run history.
- Ruflo's README describes an agent execution harness with swarms, memory, and MCP integration for Claude Code/Codex. It may be valuable later for engineering tasks, but it is a separate execution layer and could duplicate coordination complexity.
- Agency Agents is a reusable prompt library and installer, not a persistent business operating system.
- skills-IA is a source of reusable engineering practices, not an orchestration system.

**Rejected alternative:** Make Ruflo the entire company platform. Rejected for v1 because its README positions it as a coding-agent harness, while the initial business needs broader sales, research, finance, approvals, and operating governance. Reconsider for a bounded engineering department if its runtime requirements and cost are verified.

**Confidence:** Medium. Based on repository README documentation only, not a local installation or security review.

**Reversal evidence:** Paperclip fails installation, security, cost, provider compatibility, or mobile-access tests; or a smaller existing runtime demonstrably provides the required governance with less complexity.

## 3. Initial team mapping

| CASHFLOW AI X role | Control-plane responsibility | Runtime approach |
|---|---|---|
| A0 CEO / Orchestrator | Company goals, prioritization, approvals, decision log | Human-supervised coordinator initially |
| A1 Market Intelligence | Research tasks, source ledger, competitor evidence | Read-only research agent |
| A2 Product Architect | Offer specs, requirements, acceptance criteria | Reasoning agent |
| A3 Growth & Sales | Draft campaigns, content and CRM plans | Draft-only agent; human approval to send/publish |
| A4 Operations Engineer | Code, integration, test and deployment tasks | Coding agent in isolated branch/sandbox |
| A5 Finance, Risk & QA | Unit economics, risk register, independent release checks | Independent reviewer; cannot approve its own implementation |

## 4. Immediate technical gates before installation

1. Inspect Paperclip's license, supported Node version, package lock, install guide, authentication model, database requirements, default network binding, and security advisories.
2. Determine whether a secure always-on host exists. Android/Termux is suitable for a prototype, not the default production host for a business-critical service.
3. Confirm the available model/runtime credentials and their actual limits. Do not assume Claude or Gemini subscriptions are available.
4. Configure a private instance, unique admin credentials, localhost or private-network binding, backups, and spend caps before connecting any agent.
5. Create a test company with synthetic data and one read-only agent. Verify pause/stop, approvals, task audit trail, budget limit, and restart recovery.
6. Only after passing tests add the remaining agents one at a time.

## 5. Business validation gate

Initial offer remains a hypothesis: Lead Intake & Follow-up Assistant for a narrowly selected small-business vertical in the Netherlands.

Before building a customer-facing production integration:
- Collect lawful customer discovery evidence.
- Agree the customer baseline and success measure.
- Confirm the customer's lawful basis, privacy notice, processor terms, retention, and data access.
- Demonstrate a sandbox workflow with synthetic data.
- Secure explicit customer agreement and owner approval for a pilot.
- Calculate delivery time, software/API cost, support cost, and contribution margin.

No outbound outreach, paid advertising, purchases, production deployment, or handling of live customer data is authorized by this audit.

## 6. Next read-only work queue

- P0: Inspect Paperclip package manifests, install documentation, security model, and configuration defaults.
- P0: Inspect the contents and actual artifact inventory of passive-income-autopilot-2026; reconcile its README claims with files that exist.
- P1: Inspect agency-agents runbooks and select only the minimum specialist prompts required.
- P1: Inspect skills-IA relevant test-driven development, code review, and specification skills.
- P2: Evaluate Ruflo as an optional engineering harness only after a supported coding runtime is available.

## 7. Approval boundary

Human approval remains mandatory for spending, subscriptions, sending messages, publishing, customer data access, contracts, payments/refunds, DNS/domain changes, production deployments, destructive actions, and permission/credential changes.

**Truth rule:** repository existence is not a running service; README claims are not runtime evidence; a successful install is not a secure deployment; a pilot is not product-market fit; revenue is not profit.


## 8. Paperclip-specific deployment note (verified from repository files)

The inspected root `package.json` identifies Paperclip as a private ESM workspace and exposes build, typecheck, test, database migration, backup, and rollback-related scripts. Its README says:
- The app is a Node.js server and React UI.
- `pnpm test` runs the default Vitest suite and does **not** run Playwright browser suites.
- Browser/E2E suites are separate.
- Anonymous usage telemetry is enabled by default and can be disabled with `PAPERCLIP_TELEMETRY_DISABLED=1`, `DO_NOT_TRACK=1`, or `telemetry.enabled: false`.

**Required configuration before any deployment:** explicitly disable telemetry unless the owner makes an informed decision otherwise; bind the service to localhost/private network; configure authentication and backup/restore; inspect environment defaults and secret handling; run typecheck, unit tests, and relevant E2E/security checks. A successful unit test run alone is not a production readiness signal.

Paperclip's checked-in `LICENSE` is MIT. This is a license observation only, not a security or operational approval.

## 9. Current execution status

- [x] Read-only GitHub inventory of the five candidate repositories.
- [x] Read root README for agency-agents, Ruflo, Paperclip, and skills-IA.
- [x] Read Paperclip root package manifest and LICENSE.
- [x] Create and verify CASHFLOW AI X operating blueprint.
- [x] Create and verify this architecture decision record.
- [ ] Inspect Paperclip deployment/security docs and relevant configuration defaults.
- [ ] Inspect passive-income repository tree and verify whether claimed product artifacts exist.
- [ ] Inspect selected agent runbooks and skill files.
- [ ] Choose and test the actual hosting/runtime environment.
- [ ] Launch one synthetic-data test company and prove approval, pause, budget, audit and recovery controls.

No runtime installation or deployment has been performed in this phase.


## 10. Paperclip local development prerequisites and network exposure

The checked-in `doc/DEVELOPING.md` states local development prerequisites of **Node.js 24.11+** and **pnpm 9+**. It documents the API on `localhost:3100`, a health endpoint, local state isolation via `--data-dir`, and managed start/stop commands.

Important exposure warning: the documented mobile preview mode binds `0.0.0.0` and accepts any Host. Do not start that mode on a public or untrusted network until authentication, firewalling, TLS/tunnel policy, and mutation protections have been reviewed and tested. A phone-friendly preview is not automatically a secure production deployment.

The repository README states telemetry is enabled by default; disable it explicitly before any test instance unless the owner chooses otherwise. The root manifest includes extensive test and typecheck scripts, but no tests have been run in this review because no runtime was installed or executed.

## 11. Revised status
- [x] Read Paperclip local development guide and confirm Node/pnpm prerequisites.
- [x] Identify mobile preview's broad network bind as a deployment caution.
- [ ] Verify authentication, authorization, secret storage, and network defaults from the relevant subsystem documentation and source code.
