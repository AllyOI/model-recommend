# Peer Design Review Notes — Model Recommend

**Team:** Allison Oh, Aditya Pawar
**Review session:** October 29, 2026 (written review of Assignment7_D2_Peer_Review.pdf)
**Reviewing teams:** Abby Kraft, Veronica Malusky, Jake Martin, Sophia Munoz (Web-Based Interactive Model Visualizer). Their estimate: about 68 of the 80 points they scored.

## Action items

One row per piece of feedback, from every reviewing team. Rubric criterion is one of completeness, feasibility, clarity, risk. Priority is one of must-fix, worth considering, out of scope for now. Must-fix items are applied to D2 before submission.

| ID | Criterion | Issue (raised by team) | Action | Owner | Priority | Due | Done? |
|---|---|---|---|---|---|---|---|
| PR-01 (MV-01) | Completeness | D0 still showed gaps G1, G2 and G5: I3 returned `cost_usd`, I4 said "Internal RPC (HTTPS)", I1 used plain USD | Applied all three in D0 (revision note at the top of D0); the Requirements Document v1.0 fixed the budget unit everywhere | Aditya Pawar | must-fix | 2026-12-02 | Yes |
| PR-02 (MV-02) | Feasibility | Scope is large for two people (12 endpoints, OIDC, notification outbox, review queue, 46 edge cases) | MoSCoW priorities in the Requirements Document (Section 7): Must items first; REQ-14 to REQ-16, NFR-12 and NFR-16 are Could and deferred unless built by M5 | Allison Oh | must-fix | 2026-10-29 | Yes |
| PR-03 (MV-03) | Feasibility | The identity provider is undecided (G8) | Tracked as OQ-04 with Todd Liebermann; to be decided with the development environment (milestone MI-1) | Aditya Pawar | worth considering | 2026-12-04 | Open |
| PR-04 (MV-04) | Risk | Sanitization only removes emails and phone numbers (G9), so confidential text can reach a vendor | NFR-09 now sets a measurable bar (100% of seeded emails and phone numbers removed, no secrets in logs) and test cases TC-21.1 to TC-21.3; adopting a PII-detection library is OQ-05 | Aditya Pawar | must-fix | 2027-01-20 | Partly (OQ-05 open) |
| PR-05 (MV-05) | Risk | Vendor spend has no number or cap | NFR-07: at most 2 × models × sample prompts calls per run (≤ 200 at realistic size), 3 active runs and 20 runs per hour per company; `client_quota` in configuration (D2 2.7); TC-19 | Aditya Pawar | worth considering | 2026-10-29 | Yes |
| PR-06 (MV-06) | Risk | Conflicts with user stories: AC-01.1 "at least 3 models" vs A2 (G3), and UC-01 "more than 2" 429s vs AC-01.3 (G4) | G4: UC-01 corrected to 2 (OQ-02 resolved). G3: tracked as OQ-01, to settle with the advisors | Allison Oh | must-fix | 2026-12-02 | Partly (OQ-01 open) |
| PR-07 (MV-07) | Clarity | Fig D2-1 and Fig D2-4 are too small when printed | Every figure is also committed full size in `images/` and linked from D2 and the README | Aditya Pawar | worth considering | 2026-10-29 | Yes |
| PR-08 (MV-08) | Clarity | Terms (fit_score, Idempotency-Key, OIDC, JWKS, outbox) and ID families are not defined | Glossary added to the Requirements Document (Section 4); D2 Part 1 conventions list the ID families | Allison Oh | worth considering | 2026-10-29 | Yes |
| PR-09 (MV-09) | Clarity | The sign-in requirement used "US-01–US-05" as its ID with no measurable condition | Became NFR-08: every request without a valid token gets 401, wrong role 403, another company's report 404; TC-20 | Aditya Pawar | worth considering | 2026-10-29 | Yes |

## Summary

- **Criterion that drew the most feedback:** Risk and Clarity (3 items each), then Feasibility (2) and Completeness (1).
- **Changes made because of the review:** PR-01 (D0 interface rows), PR-02 (MoSCoW scope), PR-04 and PR-05 (measurable NFR-09 and NFR-07), PR-06 (UC-01 corrected), PR-08 (glossary) and PR-09 (NFR-08). Most changes landed in the Requirements Document v1.0 and Technical Specification v1.1 rather than in D2 itself. Still open: PR-03 (identity provider), PR-04 (PII library) and PR-06's G3 (minimum of 3 models).

## Issues we raised while reviewing other teams

| Team reviewed | Top issue 1 | Top issue 2 |
|---|---|---|
| Abby Kraft, Veronica Malusky, Jake Martin, Sophia Munoz (Web-Based Interactive Model Visualizer) | The traceability table lists UI widgets (username box, sign-in button) instead of requirements: no requirement IDs, no non-functional rows, no figures or EC IDs cited, and no gaps explained. | The Switcher has no interface (no endpoints for the model list or layers) and no state machine, and the glue components (configuration, notifications, logging beyond an error log) are not designed. |
