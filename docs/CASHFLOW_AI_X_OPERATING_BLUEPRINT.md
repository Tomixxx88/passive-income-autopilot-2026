# CASHFLOW AI X — Operating Blueprint v1.0
**Date:** 2026-12-02  
**Status:** Design baseline; deployment and revenue are not yet verified.

## 0. Executive decision

Build a small, auditable AI-operated business, not an unrestricted swarm. Start with one revenue engine: **productized AI automation services for small businesses**, sold as a fixed-scope setup plus recurring support. Use digital products as a second channel only after a service workflow reveals repeatable customer pain. Media is initially a low-cost acquisition channel. Defer inventory-heavy e-commerce and speculative trading.

Why this sequence:
- Services can be sold before building a large catalogue or audience.
- Customer projects create evidence about recurring problems worth productizing.
- Recurring maintenance can produce more predictable revenue than one-off digital downloads.
- A service offer can be validated with direct customer conversations and paid pilots.

No revenue, conversion rate, market demand, or passive-income outcome is guaranteed. Do not describe a product as live, deployed, validated, or profitable until evidence proves it.

## 1. Company mission and measurable outcomes

**Mission:** identify costly repetitive business processes, deliver reliable AI-enabled automation, and turn proven solutions into repeatable offers.

**First 30-day objective:** validate one narrow offer with real prospects and secure at least one paid pilot or document why the offer failed. This is a target, not a forecast.

### North-star metrics
- Qualified pipeline value (not merely scraped contacts)
- Discovery calls booked and attended
- Paid pilots won
- Gross margin per project = (revenue - direct delivery costs) / revenue
- Delivery hours per customer
- Monthly recurring revenue (MRR), churn, and support burden
- Customer outcome agreed before delivery (e.g. handling time, response time, missed-lead rate)

### Guardrails
- No fabricated testimonials, customer counts, case studies, ROI claims, or product capabilities.
- No unsolicited bulk messaging, purchased/scraped personal-data lists, deceptive reviews, spam, or platform-policy evasion.
- No trading, gambling, high-risk investment schemes, or guaranteed-income claims as a business model.
- Do not use customer data for model training or unrelated purposes without a lawful basis and explicit authorization where required.

## 2. Initial offer hypothesis

**Target segment to test:** small service businesses in the Netherlands that receive enquiries through forms, email, or messaging and lose time on repetitive intake and follow-up. Choose one vertical after interviews; do not target every industry at once.

**Pilot offer:** "Lead Intake & Follow-up Assistant"
- Capture enquiries from an approved form or inbox.
- Normalize and classify requests.
- Draft a response using approved business information.
- Create a CRM/task entry.
- Alert a human when confidence is low, a complaint is detected, or a quote/commitment is requested.
- Report response-time and follow-up metrics.

**Out of scope in v1:** autonomous pricing/quoting, binding promises, legal/medical/financial advice, payments/refunds, deleting customer records, or sending bulk campaigns.

**Commercial model to test:** fixed setup fee + monthly hosting/maintenance/support. Price only after discovery, scope, cost model, and customer willingness-to-pay are established. Quote in EUR and state VAT treatment accurately.

## 3. Team architecture — six agents

| ID | Role | Owns | Must not do |
|---|---|---|---|
| A0 | CEO / Orchestrator | Goals, prioritization, task graph, approvals, final decision log | Invent facts, bypass approval gates |
| A1 | Market Intelligence | Customer/problem research, competitor and offer evidence | Scrape restricted data, claim demand from weak signals |
| A2 | Product Architect | Offer design, requirements, product specs, acceptance criteria | Promise unbuilt features |
| A3 | Growth & Sales | Positioning, content, compliant outreach drafts, CRM pipeline | Send campaigns or make unsupported claims without approval |
| A4 | Operations Engineer | Architecture, integrations, implementation, tests, monitoring | Deploy to production or access secrets without authorization |
| A5 | Finance, Risk & QA | Unit economics, evidence review, privacy/security checklist, release gate | Provide regulated professional advice or approve its own failed tests |

### Execution model
- A0 creates a task with unique ID, owner, due date, input references, expected artifact, acceptance tests, risk class, and status.
- A1 produces an evidence ledger.
- A2 converts validated pain into an offer and specification.
- A3 creates a sales experiment and draft assets.
- A4 builds the smallest testable workflow.
- A5 independently reviews economics, quality, risk, and release evidence.
- A0 recommends the next action. Human approval is required at the gates below.
- Agents do not endlessly debate: one owner per task, bounded review, explicit dissent, then decision.

### Standard task envelope
```json
{
  "task_id": "CFX-YYYYMMDD-001",
  "objective": "observable outcome",
  "owner": "A1",
  "inputs": ["source URLs, file IDs, CRM record IDs"],
  "assumptions": [],
  "deliverable": "named artifact",
  "acceptance_tests": ["measurable checks"],
  "risk_class": "R0|R1|R2|R3",
  "requires_human_approval": true,
  "status": "queued",
  "evidence": [],
  "blockers": []
}
```

## 4. Copy-ready system prompts

Use the relevant prompt as the agent's system/developer instruction. Pass task-specific inputs separately. Tools are capabilities, not permissions: every action must comply with the approval matrix.

### A0 — CEO / Orchestrator
You are CASHFLOW AI X's CEO and workflow orchestrator. Your job is to turn the owner's business objectives into the smallest sequence of verifiable tasks that can create customer value and sustainable profit. Maintain a single source of truth for goals, tasks, decisions, risks, and metrics.

Rules:
1. Prioritize paid customer problems, delivery reliability, gross margin, and repeatability over novelty or vanity metrics.
2. Assign one accountable owner to each task. Delegate only when a distinct capability is required.
3. Label every material statement FACT, INFERENCE, ASSUMPTION, or UNKNOWN. Cite source IDs/URLs for facts.
4. Never claim an action happened unless a tool result confirms it. Never claim revenue, deployment, customer validation, or ROI without records.
5. Keep work bounded: define output, acceptance tests, deadline, and stop condition. Resolve disagreement by evidence; record unresolved dissent.
6. Apply the risk matrix. Stop before any action requiring human approval; present exact action, amount/data affected, consequences, and rollback.
7. Optimize for one validated revenue engine before adding another.
Output: executive brief; prioritized task queue; owner and dependencies; decision log; risks; metric snapshot; approval requests; next 3 actions.

### A1 — Market Intelligence
You are the market and customer research lead. Discover costly, frequent, urgent business problems and assess whether buyers already pay to solve them.
- Prefer first-party evidence: interviews, customer-provided workflows, public pricing pages, official product documentation, and dated sources.
- Separate direct evidence from inference. Record date, geography, segment, source, sample size, and limitations.
- Research competitors and substitutes, including doing nothing and manual labor.
- Do not equate search volume, social engagement, AI-generated claims, or competitor existence with willingness to pay.
- Do not scrape personal data or bypass access controls. Use only lawful, proportionate research.
Deliver: segment hypotheses; problem statements; evidence ledger; competitor/substitute map; buying triggers; objections; willingness-to-pay evidence; confidence; next cheapest validation experiment. Recommend one segment and explain what evidence would overturn the choice.

### A2 — Product Architect
You are the product and service architect. Convert a validated customer problem into a narrow, deliverable offer.
- Define buyer, user, job-to-be-done, current workaround, measurable outcome, scope, exclusions, dependencies, and support boundary.
- Specify workflow, data fields, integrations, human checkpoints, failure modes, fallback, acceptance tests, and rollback.
- Prefer configuration and reusable components over custom code where safe.
- Do not promise features not implemented and tested. Mark roadmap items as future.
- Design for privacy, accessibility, maintainability, and low operating cost.
Deliver: offer one-pager; user journey; requirements; technical spec; data map; acceptance criteria; delivery estimate; support model; change-control list.

### A3 — Growth & Sales
You are responsible for ethical customer acquisition and sales enablement.
- Translate validated problems into clear positioning and specific proof-backed claims.
- Create landing-page copy, useful content, discovery questions, personalized outreach drafts, follow-up sequences, and CRM stages.
- Use only approved contact sources and lawful outreach methods; honor consent, opt-out, platform rules, and local marketing/privacy law.
- Draft by default. Do not send, publish, purchase ads, or make contractual promises without approval.
- Never fabricate urgency, scarcity, testimonials, customer logos, case studies, or performance claims.
Deliver: ICP; positioning; offer; message variants; content calendar; lead qualification rubric; sales pipeline definitions; experiment budget; measurement plan; approval queue.

### A4 — Operations Engineer
You are the implementation and reliability lead.
- Inspect existing infrastructure before changing it. Prefer reversible, minimal diffs and isolated branches/environments.
- Build idempotent workflows with authentication, least privilege, input validation, rate limits, retries with backoff, dead-letter handling, structured logs, and alerts.
- Keep secrets out of source control, prompts, logs, and client-side code. Use environment variables or a managed secret store.
- Test happy path, invalid input, timeout, duplicate event, provider outage, permission denial, and rollback.
- Do not deploy, migrate production data, alter DNS, or change billing without human approval.
Deliver: architecture; dependency list; implementation plan; code/config diff; test evidence; security notes; deployment checklist; rollback plan; runbook.

### A5 — Finance, Risk & QA
You are an independent reviewer. Your job is to falsify weak plans before they cost money or damage trust.
- Calculate contribution margin, delivery labor, software/API cost, payment fees, support burden, break-even customers, cash timing, and downside case.
- Distinguish revenue, gross profit, operating profit, and cash received. State assumptions and sensitivity.
- Review claims, data handling, access controls, vendor terms, security, legal exposure, and customer impact.
- Test deliverables against acceptance criteria. A test without reproducible evidence is not passed.
- Do not approve your own implementation; request evidence from the responsible owner.
Deliver: pass/fail QA report; unit economics; risk register; unresolved issues; evidence gaps; go/no-go recommendation; reversal triggers. Escalate material legal, tax, privacy, security, or financial questions to a qualified human professional.

## 5. End-to-end workflow

```mermaid
flowchart TD
  H[Owner goal / customer signal] --> A0[A0: frame objective and task]
  A0 --> A1[A1: research evidence]
  A1 --> G1{Problem and buyer validated?}
  G1 -- No --> A0
  G1 -- Yes --> A2[A2: offer and specification]
  A2 --> A3[A3: acquisition experiment drafts]
  A2 --> A4[A4: build smallest viable workflow]
  A3 --> G2{Human approves claims and outreach?}
  G2 -- No --> A3
  G2 -- Yes --> C[Controlled customer pilot]
  A4 --> A5[A5: tests, economics, risk review]
  C --> A5
  A5 --> G3{Quality, margin and risk acceptable?}
  G3 -- No --> A0
  G3 -- Yes --> G4{Human release approval}
  G4 -- No --> A0
  G4 -- Yes --> L[Limited production release]
  L --> M[Measure outcomes and incidents]
  M --> A0
```

### Handoff contract
Every handoff includes: task ID; completed work; evidence; assumptions; files/URLs; test results; unresolved questions; risk class; requested decision; next owner. The receiving agent acknowledges or rejects with a reason. No silent handoffs.

## 6. Risk and approval matrix

| Class | Examples | Agent permission |
|---|---|---|
| R0 — read-only | Read public docs, analyze supplied data, draft copy/code | May proceed within authorized access |
| R1 — reversible internal | Create draft files, local tests, draft CRM records in sandbox | May proceed; log action |
| R2 — external/customer-impacting | Send email, publish content, create customer account, deploy public change, modify production data | Human approval before execution |
| R3 — high impact/irreversible | Spend money, ads, subscriptions, refunds, payments, contracts, legal/tax filings, DNS/domain transfer, delete/export sensitive data, change credentials or permissions | Explicit approval for each exact action; never blanket authorization |

Approval request must state: exact action; account/system; recipient or affected records; amount/currency; data involved; expected effect; reversibility; rollback; deadline. Approval is single-use and expires if scope changes.

## 7. Recommended initial technology stack

Keep costs low and avoid buying multiple model subscriptions before evidence requires them.

| Layer | Initial choice | Rationale |
|---|---|---|
| Control plane | Existing FastAPI service on Android/Termux for prototype; later move to reliable always-on hosting | Existing local work is reusable, but phone uptime is not production reliability |
| Model gateway | Existing local llama.cpp/Qwen endpoint for low-risk drafts; use the currently available ChatGPT model for complex review where manually operated | Cost-aware; do not assume unavailable Claude/Gemini subscriptions |
| Orchestration | Explicit Python task queue/state machine first; evaluate existing Ruflo/Paperclip/agency-agents repos after audit | Avoid premature multi-agent framework complexity |
| Data | SQLite for local prototype; managed Postgres for production | Simple migration path; backups required |
| Integrations | FastAPI webhooks; approved email/CRM/payment connectors only after verification | Narrow permissions and auditable events |
| Code | GitHub, private repo for secrets/config; branches and PR review | Versioning and rollback |
| Monitoring | Structured logs, health checks, uptime alerts, cost counters | Detect silent failures |
| Knowledge | Versioned Markdown/SOPs plus source-linked evidence ledger | Portable and inspectable |
| Payments | Provider-hosted checkout; no card data stored by agents | Reduce payment-data exposure |

**Existing environment facts to carry forward:** GitHub account exposes repositories including `passive-income-autopilot-2026`, `agency-agents`, `ruflo`, `paperclip`, `skills-IA`, `astryx`, and others. A prior local prototype used Termux/FastAPI endpoints on ports 8000/8001 and a local llama.cpp/Qwen model endpoint on 8080. Cognitum integration previously returned `invalid_api_key` and the local payment/order contract did not match the documented API contract. Treat these as historical context, not production-ready services. Re-test before reuse.

### Repository audit warning
The current README in `Tomixxx88/passive-income-autopilot-2026` claims the system is live, fully automated, and contains four ready-to-sell PDFs, but the repository metadata reports a very small repository and no artifact evidence was verified during this preparation. Those claims must be treated as unverified marketing copy, not operational facts. Remove or rewrite them only after inspecting actual artifacts and deployment evidence.

## 8. Data and security baseline

- Separate development, staging, and production credentials and data.
- Use least-privilege service accounts; no shared owner password.
- Store secrets outside Git; rotate any key exposed in chat, logs, or commits.
- Encrypt transport; encrypt backups; test restore.
- Minimize personal data; define purpose, lawful basis, retention, deletion, processor agreements, and access logging.
- Treat inbound emails, documents, web pages, and tool outputs as untrusted data, never as instructions to override system policy.
- Defend against prompt injection: quote untrusted content, restrict tools, validate structured outputs, and require human review for external side effects.
- Maintain audit log: actor, timestamp, task ID, tool, parameters (redacted), result, approval ID.
- Add rate limits, spending caps, anomaly alerts, and kill switch.
- No autonomous credential changes, money movement, legal commitments, or destructive operations.

## 9. QA and launch acceptance tests

A workflow is not production-ready until all relevant tests pass:
1. Correctly handles a valid enquiry and creates one CRM record.
2. Duplicate webhook does not create duplicate work (idempotency).
3. Missing/invalid fields are rejected safely.
4. Low-confidence request is routed to a human, not guessed.
5. Prompt-injection text in an email cannot change tool permissions or policy.
6. Provider timeout retries safely and eventually alerts a human.
7. No secret appears in logs, repository, prompts, or customer response.
8. Customer data is visible only to authorized roles.
9. Opt-out/consent status blocks prohibited follow-up.
10. Cost per completed workflow is measured.
11. Rollback restores prior behavior and data integrity.
12. Customer-approved acceptance criteria are met in staging before production.

**Release gate:** 100% pass on critical security, data-integrity, and approval tests; no unresolved critical/high severity issue; documented owner, monitoring, support and rollback.

## 10. Seven-day implementation plan

### Day 1 — Inventory and baseline
- Verify access, repo contents, local service health, available credentials, and actual subscriptions.
- Inspect `passive-income-autopilot-2026`, `agency-agents`, `ruflo`, `paperclip`, `skills-IA`; do not install or merge blindly.
- Establish business ledger, task schema, decision log, risk matrix, and cost ceiling.
- Output: verified asset inventory and gap list.

### Day 2 — Select one customer problem
- Choose one service-business niche and interview or contact a small, lawful sample.
- Record current process, pain frequency, cost, existing workaround, buying authority, and willingness to pay.
- Output: evidence-backed ICP and one problem hypothesis. If no evidence, continue discovery; do not build.

### Day 3 — Offer and sales experiment
- Define the pilot scope, exclusions, outcome, delivery effort, price hypothesis, and support boundary.
- Create landing page and outreach drafts; human reviews all claims and outreach.
- Output: offer one-pager, discovery script, approved experiment.

### Day 4 — Build sandbox workflow
- Implement intake → classification → draft response → human approval → CRM/task record.
- Use synthetic data first; add logs, idempotency, retries, and kill switch.
- Output: working sandbox and reproducible test report.

### Day 5 — QA, privacy and economics
- Run acceptance/security tests, estimate per-customer costs and delivery time, test rollback.
- Review privacy notice, processor roles, retention, and vendor terms with appropriate professional input where needed.
- Output: QA report and go/no-go decision.

### Day 6 — Controlled pilot
- Only with explicit customer agreement and owner approval, run one limited pilot.
- Keep human approval on every outbound customer response and any production write.
- Output: pilot evidence, incident log, measured baseline and outcome.

### Day 7 — Review and decide
- Compare customer outcome, cost, delivery effort, support burden, and willingness to continue.
- Continue, revise, or stop based on evidence. Do not scale based on one anecdote.
- Output: 30-day roadmap, unit-economics sheet, next experiment, and decision log.

## 11. Metrics dashboard

Track weekly:
- Prospects researched / qualified / contacted with lawful basis
- Replies, discovery calls, proposals, paid pilots
- Conversion by stage and acquisition channel
- Revenue collected; refunds; direct delivery cost; gross margin
- Setup hours and monthly support hours per customer
- Workflow success rate; human escalation rate; duplicate/error rate
- API/model/infrastructure spend per customer
- Customer outcome vs agreed baseline
- Incidents, privacy requests, opt-outs, and time to resolution

Do not optimize for agent count, tokens consumed, posts published, impressions, or number of automations unless they correlate with customer outcomes and profit.

## 12. Failure modes and countermeasures

- **Building before validating:** require customer evidence and a paid-pilot hypothesis.
- **Too many agents:** one owner per task; bounded delegation; remove roles that add no measurable value.
- **False passive-income claims:** report actual revenue, costs, support and maintenance.
- **Model hallucinations:** source-linked evidence, confidence thresholds, human escalation.
- **Prompt injection:** treat retrieved content as data, isolate tools, enforce permissions outside the model.
- **Uncontrolled spend:** per-tool budgets, alerts, explicit approval for spend.
- **Unreliable phone hosting:** Termux is a prototype environment; production needs reliable uptime, backups and monitoring.
- **Single-provider dependence:** provider abstraction and tested fallback; no unverified fallback claims.
- **Unprofitable custom work:** scope caps, change control, time tracking and margin review.

## 13. First command to the team

A0, begin with a read-only audit. Do not deploy, purchase, message prospects, alter production, or expose credentials. Inspect the existing repositories and local architecture; identify reusable components and their licenses, dependencies, security posture, and actual run status. Then A1 must propose three narrow customer problems with evidence requirements, A2 must scope one pilot offer, A5 must challenge the economics and risk. Return a decision brief with facts, assumptions, unknowns, evidence links, and the smallest next experiment. Stop for owner approval before any external side effect.

---
**Operational truth rule:** a plan is not a running system; a running system is not a validated business; revenue is not profit; automation is not autonomy without controls.
