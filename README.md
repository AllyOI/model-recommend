# Model Recommend: Final Design Report

**CS5001 Senior Design, Fall 2026 · University of Cincinnati**
**Team:** Allison Oh, Aditya Pawar · **Advisors:** Dr. Jillian Aurisano (Faculty), Todd Liebermann (Concentrate AI)
**Repository:** https://github.com/AllyOI/model-recommend · **Release tag:** `cs5001-final`

This README is the team's final design report. Each section summarizes one part of the semester's work and links to the full document, which is one click away.

## Table of Contents

1. [Team Names and Project Abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team Names and Project Abstract

| Role | Name | Contact |
|---|---|---|
| Team member | Allison Oh (BS Computer Science) | ohao@mail.uc.edu |
| Team member | Aditya Pawar (BS Computer Science) | pawarat@mail.uc.edu |
| Faculty advisor | Dr. Jillian Aurisano, Department of Computer Science, UC | aurisajm@ucmail.uc.edu |
| Industry advisor | Todd Liebermann, Concentrate AI | via Concentrate AI |

**Abstract** (369 ASCII characters):

> Model Recommend helps Concentrate AI's business customers pick the right AI model. A product manager submits a brief (budget, latency, task). The system benchmarks models from vendors the company's IT reviewer approved on cost, speed and quality, and returns a ranked shortlist with 0-100 fit scores and plain reasons. Prompts are redacted before they reach any vendor.

## 2. Project Description

Hundreds of AI models are available, and the same model can cost several times more depending on the provider that serves it. Teams without in-house machine-learning expertise either guess, default to the most expensive model, or run their own benchmarks. Model Recommend, built for Concentrate AI (an LLM gateway that gives one API to many AI models), benchmarks the models a customer is allowed to use and recommends the one that fits the customer's budget, latency and task.

The system is a client-server application with three components: a React **Recommendation Client**, a TypeScript **Recommendation Server**, and a PostgreSQL **Report Store**. External systems are the vendor model APIs, an OIDC identity provider, an email provider and an operations webhook.

Full documents:

- [Project-Description.md](Project-Description.md): team, advisors and topic area
- [Team_Contract.md](Team_Contract.md): roles, communication, meetings and decision process
- [Requirements_Document.md](Requirements_Document.md) (v1.0): REQ-01 to REQ-16, NFR-05 to NFR-16, constraints CON-01 to CON-05

## 3. User Stories and Design Diagrams

### 3.1 User stories

Full stories, use cases and acceptance criteria: [User_Stories.md](User_Stories.md).

| ID | Stakeholder | Story (short form) |
|---|---|---|
| US-01 | Product manager (primary) | Get a ranked shortlist of models that fit my budget and latency, without running my own benchmarks. |
| US-02 | Product manager (primary) | See the reasoning behind each model's rank, so I can defend the choice to engineering leadership. |
| US-03 | Concentrate AI solutions engineer (secondary) | Annotate or override a recommendation before the client sees it, to catch cases the benchmark missed. |
| US-04 | Client IT security reviewer (hidden, compliance) | See which vendors will receive our prompts before a benchmark runs, and approve the list against our data-handling policy. |
| US-05 | Concentrate AI platform operator (hidden, operations) | Be notified when a vendor's rate limit is close to being exceeded during a run, so I can throttle before results are delayed. |

Use cases: UC-01 Generate Model Recommendation, UC-02 Approve Vendor List for Benchmark.

### 3.2 Design diagrams

| Level | Document | Diagrams |
|---|---|---|
| D0 | [D0_High_Level_Design.md](Design_Diagrams/D0_High_Level_Design.md) | [Block diagram](images/D0_block_diagram.png), [data-flow diagram](images/D0_dataflow_diagram.png) |
| D1 | [D1_Detailed_Design.md](Design_Diagrams/D1_Detailed_Design.md) | [Data model](images/D1_data_model.png); algorithms A1 (parallel dispatch) and A2 (scoring); API E1 to E4 |
| D2 | [D2_Detailed_Design.md](Design_Diagrams/D2_Detailed_Design.md) | [Fig D2-1 data model](images/f1_data_model.png), [Fig D2-2 client states](images/f4_client_states.png), [Fig D2-3 run lifecycle](images/f2_run_states.png), [Fig D2-4 main sequence](images/f3_sequence.png), [Fig D2-5 notifications](images/f5_notify.png) |
| Review | [Peer_Review_Notes.md](Design_Diagrams/Peer_Review_Notes.md) | Peer design review of D2 |

**D0 block diagram**

![D0 block diagram](images/D0_block_diagram.png)

**D2 run lifecycle (Fig D2-3)**

![Fig D2-3 run lifecycle](images/f2_run_states.png)

**Conventions** (shared by all D2 figures):

- Requirement IDs (US-nn, UC-nn, AC-nn.n) refer to [User_Stories.md](User_Stories.md); REQ, NFR and CON IDs to [Requirements_Document.md](Requirements_Document.md). Interfaces I1 to I7 and decisions D-nn come from D0. Algorithms A1 and A2 and endpoints E1 to E4 come from D1, and E5 to E12 are new in D2.
- In data-model figures a box is a PostgreSQL table. In state machines a rounded box is a state and an arrow is a transition labelled `trigger [result]`. In sequence diagrams a column is a component, a solid arrow is a call and a dashed arrow is a response.
- Red boxes are failure states and amber boxes are degraded but recoverable states.
- Money is in USD, latency in milliseconds, and timestamps are ISO-8601 UTC.

### 3.3 Components and their purpose

Component names are the same in D2 (Part 2.0) and in the [Technical Specification](Technical_Specification.md).

| Component | Purpose |
|---|---|
| Recommendation Client | React single-page app with six screens (S1 to S6): submit a brief, read the shortlist, view history, approve vendors, review, select. Holds no persistent data. |
| Recommendation Server | One TypeScript service: API E1 to E12, run lifecycle, prompt sanitization, A1 parallel dispatch with per-vendor limits, A2 scoring and ranking, review and selection. |
| Report Store | Managed PostgreSQL database for every record: clients, vendor approvals, runs, vendor calls, reports and annotations (Fig D2-1). |
| Recommendation LLM adapter | `callVendor`: sends one prompt to one vendor model and returns the answer, latency, tokens and computed cost (I3). |
| Authentication (glue) | Checks the identity-provider token and the user's role (`authenticate`, `requireRole`). |
| Notifications (glue) | Outbox and dispatcher with retries for email, in-app and the operations webhook (Fig D2-5). |
| Configuration (glue) | Loads and validates the versioned configuration and secrets at startup (`getConfig`). |
| Logging (glue) | Structured logs with secret redaction, plus the vendor usage log (`logVendorCall`). |

### 3.4 Requirements, specification and test plan

- [Requirements_Document.md](Requirements_Document.md) (v1.0): what the system must do, with MoSCoW priorities
- [Technical_Specification.md](Technical_Specification.md) (v1.1): architecture, interfaces, technology stack and constraints
- [Test_Plan.md](Test_Plan.md) (v1.0): V&V strategy, metrics, 79 test cases in groups TC-01 to TC-29, environments and schedule

### 3.5 Traceability matrix

Every requirement (REQ) and non-functional requirement (NFR) ID maps to a design component and at least one test case. Every test case traces back to a requirement or constraint. The test-case IDs are the individual cases in [Test_Plan.md](Test_Plan.md). The constraint rows (CON) list test-case groups; CON-05 is checked at milestone reviews.

| ID | Requirement | Design component (D0/D1/D2) | Test cases |
|---|---|---|---|
| REQ-01 | Ranked shortlist with 0–100 fit scores | Recommendation Server: A1 dispatch (D1), A2 ranking (D1), E1 + E5 (D2 2.2); Report Store: `reports`, `report_entries` (Fig D2-1) | TC-01.1, TC-01.2, TC-01.3, TC-01.4, TC-01.6 |
| REQ-02 | Reasoning text for every entry | Recommendation Server: A2 reasoning template (D1); `report_entries.reasoning`; Client S2 | TC-02.1, TC-02.2, TC-02.3 |
| REQ-03 | Invalid brief → 400 naming the field, no dispatch | Recommendation Server: `validateBrief` (zod), E1 (D1 Part 5); Client S1; EC-06, EC-07 (D2) | TC-03.1, TC-03.2, TC-03.3 |
| REQ-04 | Prompts only to approved, active vendors; fail closed | Recommendation Server: `getApprovedModels`, A1 grader selection (D1); E1 409/503; Report Store `vendor_approvals`; EC-22, EC-23 (D2) | TC-04.1, TC-04.2, TC-04.3, TC-04.4 |
| REQ-05 | Reviewer saves 1–50 vendors; 0 rejected | Recommendation Server: E4 (D1), `putApprovals`; Client S4 (D2 2.1); `vendor_approvals.approved_at` | TC-05.1, TC-05.2, TC-05.3 |
| REQ-06 | Two 429s → `delayed` within 5 s, pause, others continue | Recommendation Server: A1 `VendorLimiter.on429` (D1); `callVendor` errors (D2 2.4); EC-11 | TC-06.1, TC-06.2, TC-06.3, TC-06.4 |
| REQ-07 | Vendor list with retention-policy links | Recommendation Server: E7 (D2); Report Store `vendors.retention_policy_url`; Client S4 | TC-07.1, TC-07.2 |
| REQ-08 | Product manager selects one `ok` entry | Recommendation Server: E9, `selectEntry` (D2 2.2–2.3); `reports.selected_entry_id`; EC-20 | TC-08.1, TC-08.2 |
| REQ-09 | Solutions-engineer review, ≤ 2 moves | Recommendation Server: E8, E10, `pending_review` state (Fig D2-3); `report_annotations`, `original_rank`; Client S5; EC-17, EC-18, EC-25 | TC-09.1, TC-09.2, TC-09.3 |
| REQ-10 | Operator rate-limit warning | Recommendation Server: A1 + `rate_limit_remaining_pct` (D2 2.4); Notifications glue `rate_limit_warning` (D2 2.6, Fig D2-5); EC-37 | TC-10.1, TC-10.2, TC-10.3 |
| REQ-11 | Every vendor call in the usage log | Logging glue: `logVendorCall` (D2 2.8); Report Store `vendor_calls`; EC-44, EC-46 | TC-11.1, TC-11.2, TC-11.3 |
| REQ-12 | Report history; other companies → 404 | Recommendation Server: E2, E3 (D1); Report Store index `(client_id, generated_at)`; Client S3; EC-24, EC-35 | TC-12.1, TC-12.2, TC-12.3 |
| REQ-13 | Cancel within 5 s; idempotent resubmission | Recommendation Server: E6, `Idempotency-Key` on E1 (D2 2.2); `runs` unique key; Client S2; EC-02, EC-09 | TC-13.1, TC-13.2, TC-13.3 |
| REQ-14 | 90-day expiry and 7-day reminder | Report Store `vendor_approvals.expires_at`, `reminder_sent_at` (D1, D2); `ApprovalReminderJob`; EC-40 | TC-14.1 |
| REQ-15 | Product managers notified when list is active | Notifications glue `vendor_list_active` (D2 2.6); outbox in E4 transaction | TC-15.1, TC-15.2 |
| REQ-16 | Auto-release after 24 h | Recommendation Server `ReviewTimeoutJob` (D2 2.2, Fig D2-3); `review_overdue` notification; EC-19 | TC-16.1, TC-16.2 |
| NFR-05 | 95% of runs terminal within 90 s | Recommendation Server: A1 80 s deadline and limiters (D1); run lifecycle (Fig D2-3); config check EC-43 | TC-17.1, TC-17.2, TC-17.3 |
| NFR-06 | Read endpoints p95 ≤ 500 ms | Report Store indexes (D1 Part 2, D2 2.3); E2, E3, E5, E7, E11, E12 | TC-18.1, TC-18.2 |
| NFR-07 | Call cap per run; 3 active and 20 per hour per company | Configuration `client_quota`, `dispatch` (D2 2.7); E1 409/429; A1 deduplication (D1); EC-08 | TC-19.1, TC-19.2, TC-19.3 |
| NFR-08 | 401/403/404 matrix | Authentication glue `authenticate`, `requireRole` (D2 2.5); `app_users`; EC-31–EC-35 | TC-20.1, TC-20.2, TC-20.3 |
| NFR-09 | Redaction before vendors; no secrets in logs | Recommendation Server `PromptSanitizer` (D1 Part 4); Logging glue pino `redact` (D2 2.8); EC-16, EC-45 | TC-21.1, TC-21.2, TC-21.3 |
| NFR-10 | TLS, in-memory token, 0 secrets in repo | Client token handling (D2 2.1); Configuration secrets (D2 2.7); hosting (D1 Part 6); CI secret scan | TC-22.1, TC-22.2, TC-22.3 |
| NFR-11 | 4 of 5 PMs finish a brief in 3 min | Recommendation Client S1, S2 and state machine (Fig D2-2) | TC-23.1, TC-23.2 |
| NFR-12 | 4 of 5 reviewers approve in 2 min | Recommendation Client S4 (D2 2.1) | TC-24.1 |
| NFR-13 | Plain-language errors | Recommendation Client screen error column (D2 2.1); error envelope (Section 3.3) | TC-03.3, TC-25.1, TC-25.2 |
| NFR-14 | One failing vendor does not fail the run | A1 per-vendor isolation (D1); `callVendor` error mapping (D2 2.4); EC-10, EC-11, EC-26, EC-27 | TC-26.1, TC-26.2, TC-26.3, TC-26.4, TC-26.5 |
| NFR-15 | No silent loss on write failure or restart | Report Store `storeReport` retry (D0 I4, D1); `RunRecovery.onStartup` (D2 2.2); EC-15, EC-21 | TC-27.1, TC-27.2, TC-27.3 |
| NFR-16 | Notification retry and deduplication | Notifications glue dispatcher, `dedupe_key` (D2 2.6, Fig D2-5); EC-36–EC-38 | TC-28.1 |
| CON-01 | Economic: metered spend | `vendor_calls.cost_usd` (D2), `client_quota` (D2 2.7), E6 cancel, Idempotency-Key, sampled prompts in A1 (D1) | TC-11, TC-13, TC-19 |
| CON-02 | Security: sensitive text | `PromptSanitizer`, approved-vendor check, log redaction, OIDC (D1, D2 2.5, 2.8) | TC-04, TC-20, TC-21 |
| CON-03 | Social: explainable | A2 weighted sum and reasoning template (D1); `within_limits`; review notes (D2) | TC-02 |
| CON-04 | Legal: vendor terms | Report scoped to one client company (D1 E2, EC-35); reasoning wording; vendor SDKs only (D1 Part 4) | TC-12, TC-29 (inspection of reasoning wording) |
| CON-05 | Project: two people, April 2027 | Client-server pattern and single server (D0 Part 6, D-03); managed hosting (D1 Part 6) | Checked at milestone reviews M1–M7 (Plan.md), not by a test case |

**Orphan check.** All 28 REQ and NFR IDs in the Requirements Document appear above with at least one test case. All 79 test cases in the Test Plan name a requirement or constraint that appears above. NFR-01 to NFR-04 were retired in v1.0 and became CON-01 to CON-04.

## 4. Project Tasks and Timeline

- [Tasklist.md](Tasklist.md): tasks T1 to T15 with owners
- [Planning/Plan.md](Planning/Plan.md): milestones, timeline, effort matrix (PERT estimates), work breakdown structure and risk register
- [Gantt chart](Planning/gantt.png), [work breakdown structure](Planning/wbs.png)
- [Assignment 8 PDF](Planning/Assignment8_Task_List_Milestones_Timeline_Effort.pdf)

**Division of work** (from the effort matrix): Aditya Pawar owns the Recommendation Server, the LLM adapter, Authentication and validation (8 tasks, 118 hours). Allison Oh owns the Report Store, Configuration and Logging, Notifications, the approval and review endpoints, the Client screens and end-to-end tests (7 tasks, 119 hours).

| Milestone | Date | What it shows |
|---|---|---|
| Fall design complete (A1 to A14) | Dec 2, 2026 | Requirements, D0 to D2, specification, test plan, ethics statement, presentation |
| Development environment ready | Dec 4, 2026 | Keys, identity provider and hosting work; vendor research memo |
| M0 CI and configuration | Jan 20, 2027 | Tests run on every push |
| M1 Walking skeleton | Jan 29, 2027 | Sign in, call the Server, read and write the Report Store |
| M2 Real vendor benchmarks | Feb 16, 2027 | Calls, tokens and cost logged for two vendors |
| M3 Ranked shortlist through the API | Mar 9, 2027 | Scored, reasoned shortlist in under 90 s |
| Expo poster to print | Early March 2027 | Poster handoff for the April Expo |
| M4 MVP advisor demo | Mar 25, 2027 | Product manager submits a brief and reads the shortlist |
| M5 Feature complete | Apr 10, 2027 | Approval, review, selection and notifications |
| Validation and final presentation | Apr 28 to Apr 30, 2027 | All tests pass; handoff to Concentrate AI |

**Progress outside the core system.** A gateway benchmark (Concentrate AI vs OpenRouter on speed, cost, reliability and answer quality) is built and running a scheduled pilot. It is the first source of real benchmark data for the recommendation engine.

### 4.1 Readiness: the least certain part of the design

**Least certain element: how usage data maps to a recommendation.** D1's A2 scores models with a weighted sum of cost, latency and quality, but it is not settled how a customer's workload is described from its logs or brief. The advisor review on Nov 17, 2026 (see [Advisor_Feedback.md](Presentation/Advisor_Feedback.md)) raised three points:

- Should we benchmark ahead of time or sample live data?
- Where would labelled data for a workload classifier come from?
- Should the system report a confidence and be able to recommend keeping the current model?

**Plan to resolve it.**

1. Benchmark models ahead of time by task type, using the pilot data as the first baseline.
2. Compare simple rule-based task tags with a classification model on pilot logs, and record where the labels come from.
3. Add a confidence value and a "keep current model" outcome to A2.
4. Record the decision in D2 and the Technical Specification before M1. Owner: Aditya Pawar.

Other open questions (identity provider, rate-limit warning threshold, PII-detection library) are tracked as G1 to G9 in [D2 Part 1](Design_Diagrams/D2_Detailed_Design.md) and as OQ-01 to OQ-07 in the [Requirements Document](Requirements_Document.md).

## 5. ABET Concerns Essay

- [Constraints_Essay.md](Constraints_Essay.md): economic, security, social and legal constraints and the trade-offs between them
- [Ethics_Statement.md](Ethics_Statement.md) ([PDF](Assignment11/Ethics_Statement.pdf)): privacy, security self-audit, licensing, attribution and AI-use disclosure, signed by both members

**Summary.** Economic: Concentrate AI funds API costs as needed, so vendor spend is metered and benchmarks use sampled prompts. Security: customer prompts are sensitive, so they are redacted before any vendor call and go only to vendors the customer approved. Social: recommendations must explain their trade-offs rather than act as a black box. Legal: vendor terms limit benchmarking and publishing comparisons, so results stay accurate and scoped to one customer, never public head-to-head claims. Making the system safer and more transparent costs more to run, and the design records where we accepted that cost.

## 6. PPT Slideshow

- Final deck: [ModelRecommend_Presentation_Final.pdf](Presentation/ModelRecommend_Presentation_Final.pdf) ([PPTX](Presentation/ModelRecommend_Presentation_Final.pptx))
- Recorded presentation: [video (UC OneDrive)](https://mailuc-my.sharepoint.com/personal/pawarat_mail_uc_edu/_layouts/15/stream.aspx?id=%2Fpersonal%2Fpawarat%5Fmail%5Fuc%5Fedu%2FDocuments%2FCapstone%2DPresentation%2DRecording%2FModelRecommend%2DPresentation%2DTrimmed%2Emp4), 8 minutes 15 seconds
- [Run_Sheet.md](Presentation/Run_Sheet.md): speakers, timing, hand-offs, anticipated questions and rehearsal log
- [Advisor_Feedback.md](Presentation/Advisor_Feedback.md): advisor review of the draft deck; [Slide_Outline.md](Presentation/Slide_Outline.md); [draft deck](Presentation/ModelRecommend_Presentation_Draft.pdf)

## 7. Self-Assessment Essays

- [Allison Oh](Self_Assessments/Allison_Oh_Self_Assessment.md)
- [Aditya Pawar](Self_Assessments/Aditya_Pawar_Self_Assessment.md)

The peer ratings from the Team and Self Assessment are submitted privately on Canvas and are not in this repository.

## 8. Professional Biographies

- [Allison Oh](Professional-Biography_Allison-Oh.md)
- [Aditya Pawar](Aditya_Pawar_Professional_Biography.md)

## 9. Budget

**Expenses to date: none.** The team has spent no money on the project.

**Donated items and services**, all from Concentrate AI:

| Item | Source | Value |
|---|---|---|
| API credits for the gateway benchmark pilot | Concentrate AI | Up to $20 per day per gateway key (Concentrate AI and OpenRouter), approved for the pilot |
| Development virtual machine for scheduled benchmark runs | Concentrate AI | Provided internally; no cost to the team |
| Access to the Concentrate AI gateway and model catalog | Concentrate AI | Provided under the project agreement |

No hardware was purchased or donated.

## 10. Appendix

### 10.1 References

- Concentrate AI documentation and model catalog (https://concentrate.ai)
- OpenRouter API documentation (https://openrouter.ai/docs)
- Vendor API terms of service as listed in [NOTICE.md](NOTICE.md) and the [Ethics Statement](Ethics_Statement.md)
- Third-party libraries, tools and licenses: [NOTICE.md](NOTICE.md), [LICENSE](LICENSE) (MIT)

### 10.2 Repository links

- Repository: https://github.com/AllyOI/model-recommend
- Commit history: https://github.com/AllyOI/model-recommend/commits/main
- Final release: https://github.com/AllyOI/model-recommend/releases/tag/cs5001-final
- Assignment PDFs: [Assignment9/](Assignment9/), [Assignment10/](Assignment10/), [Assignment11/](Assignment11/), [Presentation/](Presentation/)

### 10.3 Meeting notes

[Meetings.md](Meetings.md) records the advisor review, the peer design review and the team's working sessions. Weekly team check-ins were held over iMessage and are not minuted.

### 10.4 Evidence of effort (45 hours per member)

| Member | Design notebook | Hours, Weeks 1 to 14 |
|---|---|---|
| Allison Oh | [notebooks/oh_notebook.md](notebooks/oh_notebook.md) | 73 |
| Aditya Pawar | [notebooks/pawar_notebook.md](notebooks/pawar_notebook.md) | 76 |

Hours are cross-checked against the [commit history](https://github.com/AllyOI/model-recommend/commits/main), the assignment submissions listed in [Plan.md](Planning/Plan.md) (A1 to A14), and the meetings in [Meetings.md](Meetings.md). Most files were committed from Aditya's account through the GitHub web uploader, so commit authorship alone understates Allison's work. Allison's work on shared documents, the presentation deck and the test plan is recorded in her notebook.

### 10.5 Document versions

| Document | Version | Date | Traces to |
|---|---|---|---|
| Requirements_Document.md | 1.0 | 2026-10-29 | User_Stories.md, Constraints_Essay.md |
| Technical_Specification.md | 1.1 | 2026-11-04 | Requirements Document v1.0 |
| Test_Plan.md | 1.0 | 2026-11-04 | Requirements Document v1.0, Technical Specification v1.1 |
| Ethics_Statement.md | 1.0 | 2026-11-11 | Requirements Document v1.0, Technical Specification v1.1, Test Plan v1.0 |
| This report (README.md) | 1.0 | 2026-12-02 | All of the above |
