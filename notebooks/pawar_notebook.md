# Design Notebook: Aditya Pawar

**Project:** Model Recommend (Concentrate AI) · **Team:** Allison Oh, Aditya Pawar · **Course:** CS5001 Senior Design, Fall 2026
**Roles (Team Contract):** Lead Developer/Architect; QA/Test Owner for design-time test planning

**Note on reconstruction.** Every entry below was **reconstructed on Dec 2, 2026** from the commit history, the dated documents in this repository and my calendar, because I did not keep a notebook week by week. Hours are my best estimates. Weeks run Thursday to Wednesday, ending on that week's due date. I used Claude to draft and format several documents, as disclosed in the [Ethics Statement](../Ethics_Statement.md).

## Week 1 (Aug 27 to Sep 2): Professional biography *(reconstructed)*
- **Worked on:** Wrote my professional biography (A1); read the course outline and capstone expectations.
- **Decisions:** Pursue an AI-infrastructure project connected to Concentrate AI, where I work.
- **Hours:** 3
- **Blockers:** None.

## Week 2 (Sep 3 to 9): Team formation and project description *(reconstructed)*
- **Worked on:** Formed the team with Allison; agreed the topic, an AI model recommender for Concentrate AI customers; uploaded the first files (commit Sep 9).
- **Decisions:** Two-person team; project framed around Concentrate AI's customers rather than a general consumer tool.
- **Hours:** 3
- **Blockers:** Needed a faculty advisor and confirmation from Concentrate AI.

## Week 3 (Sep 10 to 16): Advisor selection *(reconstructed)*
- **Worked on:** Asked Todd Liebermann at Concentrate AI to be the industry advisor; Allison secured Dr. Aurisano as faculty advisor.
- **Decisions:** Two advisors, one faculty and one industry.
- **Hours:** 2
- **Blockers:** Waiting on advisor confirmations.

## Week 4 (Sep 17 to 23): Constraints essay and team contract *(reconstructed)*
- **Worked on:** Wrote the design constraints essay (economic, security, social, legal) and the team contract (commits Sep 18).
- **Decisions:** Security (redacting customer prompts) takes priority over the cheapest design; explainable recommendations over a black box.
- **Hours:** 4
- **Blockers:** None.

## Week 5 (Sep 24 to 30): User stories and use cases *(reconstructed)*
- **Worked on:** Wrote US-01 to US-05, UC-01 and UC-02 with acceptance criteria and the INVEST check (commit Sep 28).
- **Decisions:** Added two hidden stakeholders: the client IT security reviewer (US-04) and the platform operator (US-05).
- **Hours:** 4
- **Blockers:** None.

## Week 6 (Oct 1 to 7): D0 high-level design *(reconstructed)*
- **Worked on:** D0 block and data-flow diagrams, interfaces I1 to I4 and the decision log (commits Oct 2).
- **Decisions:** Client-server with a short pipeline inside one server; rejected microservices as too much for two people.
- **Hours:** 6
- **Blockers:** Image paths broke on GitHub and needed fixes.

## Week 7 (Oct 8 to 14): D1 and D2 detailed design *(reconstructed)*
- **Worked on:** D1 data model, algorithms A1 (parallel dispatch with per-vendor rate limits) and A2 (scoring), API E1 to E4 (Oct 8); D2 with the remaining components, run lifecycle, edge cases and traceability (Oct 14).
- **Decisions:** E1 returns 202 and starts a run instead of holding the request open; idempotency keys; fail closed if vendor approvals can't be checked.
- **Hours:** 8
- **Blockers:** Identity provider still undecided (G8).

## Week 8 (Oct 15 to 21): D2 peer review *(reconstructed)*
- **Worked on:** Reviewed the Model Visualizer team's D2 and wrote our two top issues for them; prepared our D2 PDF for their review.
- **Decisions:** Keep the review focused on traceability and missing interfaces.
- **Hours:** 4
- **Blockers:** None.

## Week 9 (Oct 22 to 28): Task list, timeline and effort matrix *(reconstructed)*
- **Worked on:** Tasklist, milestones, Gantt chart, WBS, PERT effort matrix and risk register (A8); D2 figures D2-1 to D2-5; moved design files into `Design_Diagrams/` (commits Oct 28).
- **Decisions:** Split 15 tasks 8 to 7 at about 118 and 119 hours; I own the Recommendation Server and LLM adapter.
- **Hours:** 7
- **Blockers:** None.

## Week 10 (Oct 29 to Nov 4): Requirements, specification and test plan *(reconstructed)*
- **Worked on:** Requirements Document v1.0 and Technical Specification v1.0 (Oct 29); applied the peer review feedback (MV-01 to MV-09); Technical Specification v1.1 and the Test Plan with Allison as test lead (Nov 4).
- **Decisions:** Retired NFR-01 to NFR-04 into constraints CON-01 to CON-04; numbered test cases as TC-nn.m groups.
- **Hours:** 9
- **Blockers:** Open questions OQ-01 to OQ-07 waiting on advisors.

## Week 11 (Nov 5 to 11): Ethics statement *(reconstructed)*
- **Worked on:** Ethics, privacy, security, licensing and AI-use statement; MIT license and NOTICE file; secret scan of the repository; collected both signatures (Nov 11).
- **Decisions:** MIT license for our code; disclose all AI assistance, including the earlier structuring help.
- **Hours:** 5
- **Blockers:** Waiting for Allison's signed copy (returned the same day).

## Week 12 (Nov 12 to 18): Presentation draft and advisor review *(reconstructed)*
- **Worked on:** Concentrate AI branding and slide content for the deck Allison set up; filled the abstract, constraints, division-of-work and Expo slides; presented to Dr. Aurisano (Nov 17); wrote the advisor feedback log; recorded the presentation with Allison (Nov 18). Set up the gateway benchmark pilot for Concentrate AI.
- **Decisions:** Benchmark ahead of time by task type rather than on live customer data.
- **Hours:** 6
- **Blockers:** No settled method yet for mapping usage logs to a recommendation.

## Week 13 (Nov 19 to 25): Final deck, run sheet and peer reviews *(reconstructed)*
- **Worked on:** Run sheet and rehearsal log from the recording; final deck exported; three peer reviews (PenPen, Data-Day, Chess Blunder-Risk Analyzer); prepared the benchmark to run three times a day on a Linux VM.
- **Decisions:** Keep the final deck identical to the recorded one; cap benchmark spend at $20 per day per gateway key.
- **Hours:** 7
- **Blockers:** SSH access through Concentrate's gateway needed two-factor authentication.

## Week 14 (Nov 26 to Dec 2): Design report *(reconstructed)*
- **Worked on:** Assembled the README design report; rebuilt the traceability matrix against the latest documents; closed peer review items MV-01 and the UC-01 wording; wrote this notebook and my self-assessment.
- **Decisions:** Report the least certain design element (how usage data maps to a recommendation) with a plan to resolve it before M1.
- **Hours:** 8
- **Blockers:** Advisor assessment depends on Dr. Aurisano's schedule.

---

**Total hours (Weeks 1 to 14): 76**

**Summary.** This semester I led the technical design: D0 through D2, the requirements and specification, and the planning documents, while Allison led the test plan and kept the team on schedule. My biggest contributions were the run-lifecycle design (E1 returning 202 with cancellation and review) and the per-vendor rate-limit handling in A1. Outside the course I built the gateway benchmark, which gives us real cost and speed data to build on. The weakest part of my process was not keeping this notebook weekly; next semester I will log each week as it happens.
