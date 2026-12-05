# Business scenario tests · 12 fictional companies

**Executed 4 December 2026.** The inputs below were run through the actual development pilot script in a local simulated DOM harness (`src-pilot/scenarios.mjs`). Results, recommendation order and four-week plans were extracted from its rendered output. These are automated logic tests, **not** a real-browser visual review or validation by Swedish businesses or industry experts. All company names are fictional.

## Input notation

`P = [industry, employee size, current AI use, main goal, manual work]`. Industry indices 0–11 follow the table below. Size: 0=1–9, 1=10–49, 2=50–249, 3=250+. AI use: 0=not yet, 1=occasional experiments, 2=some regular use, 3=across several processes. Goal: 0=reduce administration, 1=improve customer service, 2=improve analysis/reporting, 3=introduce AI responsibly. Manual work: 0=documents/forms, 1=customer communication, 2=reporting, 3=scheduling/follow-up, 4=internal handovers. `R` lists the 12 readiness answers in question order (0–4 or `u` for unknown). `C` lists the three control answers (0=absent, 2=partial, 4=in place, `u`=unknown). Thus every input can be reproduced without hidden company data.

| ID · industry · fictional company | P | R | C | Score / known | Control concern |
| --- | --- | --- | --- | --- | --- |
| S01 · Logistics & Transport · Öresund Freight | `[0,0,0,0,0]` | `[0,1,1,0,1,0,1,0,0,1,0,0]` | `[0,2,4]` | 10 / 12 | High |
| S02 · Manufacturing · Nordline Components | `[1,2,2,2,2]` | `[2,2,2,2,2,2,2,2,2,2,2,2]` | `[2,4,4]` | 50 / 12 | Moderate |
| S03 · Construction · Sund Build | `[2,1,1,0,4]` | `[2,2,1,2,2,1,2,2,1,2,1,2]` | `[4,u,4]` | 42 / 12 | Insufficient control information |
| S04 · Accounting & Finance · Klar Ledger | `[3,0,0,3,0]` | `[4,3,4,3,4,3,4,3,4,3,4,3]` | `[4,4,4]` | 88 / 12 | Lower |
| S05 · HR & Recruitment · People Bridge | `[4,1,0,3,3]` | `[1,0,1,0,1,0,1,0,1,0,1,0]` | `[0,0,2]` | 13 / 12 | High |
| S06 · Retail & E-commerce · Baltic Basket | `[5,2,2,1,1]` | `[3,4,3,4,3,4,3,4,3,4,3,4]` | `[4,2,4]` | 88 / 12 | Moderate |
| S07 · Real Estate · Harbor Homes | `[6,1,3,0,3]` | `[2,2,2,2,2,2,2,2,2,2,2,2]` | `[4,4,4]` | 50 / 12 | Lower |
| S08 · Hospitality · Malmö Guesthouse | `[7,0,0,0,4]` | `[0,1,0,1,1,0,1,0,0,1,0,1]` | `[u,4,4]` | 13 / 12 | Insufficient control information |
| S09 · Professional Services · Civic Advisory | `[8,1,2,3,0]` | `[2,2,2,2,2,2,2,2,2,2,2,2]` | `[4,4,4]` | 50 / 12 | Lower |
| S10 · IT & Technology · Stackshore IT | `[9,2,3,2,2]` | `[4,4,4,4,4,4,4,4,4,4,4,4]` | `[4,4,4]` | 100 / 12 | Lower |
| S11 · Wholesale & Distribution · Skåne Wholesale | `[10,1,1,0,3]` | `[3,u,2,u,1,2,2,u,2,1,1,u]` | `[2,u,4]` | 46 / 8 | Moderate; one unknown |
| S12 · Other · Local Services | `[11,0,0,0,0]` | `[2,u,2,u,2,u,2,u,2,u,2,2]` | `[u,u,u]` | **No overall score** / 7 | Insufficient control information |

For S11, each area has at least one known answer and the eight-answer threshold is met; the 46 score is shown with coverage 8/12. For S12, every area has at least one known answer but only seven are known in total; the overall score is withheld and opportunities are labelled **provisional**. In S09 all six areas are 50; in S10 all six are 100. The results avoid inventing a unique strongest or weakest area from these ties.

## Output review

Each row below gives the **rendered order** of process / no-code / AI ideas. The first suggestion is the bounded use case named in week 3. Every rendered idea includes a business problem, solution, qualitative benefit, preparation, risk and first step. Week 4 is a manual, non-sensitive evaluation with AI deferred for S01, S02, S03, S05, S06, S08, S11 and S12; for S04, S07, S09 and S10 it is a small non-sensitive test with comparison to the starting point.

| ID | Rendered recommendation order | Evaluation |
| --- | --- | --- |
| S01 | Transport-team handoffs (process) → shipment status updates (no-code) → shipment documentation (AI) | Groundwork first is relevant to manual documents and absent data control. AI is conditional; high concern is not hidden by the other known answers. |
| S02 | Work instructions (process) → operational reports (AI) → maintenance requests (no-code) | A documented process is a sensible first step for manufacturing. Partial data control defers AI; week 3 evaluates work instructions. |
| S03 | Procurement administration (no-code) → project documentation (process) → proposal preparation (AI) | A routine procurement flow fits the administration goal. Approved-tool control is unknown: the first no-code step now requires checking access and approved tools **before** an automated handoff; AI remains conditional. |
| S04 | Document classification (AI) → routine-report review (process) → reminders (no-code) | Strong reported readiness and complete controls support a small trial. **Weakness:** profile says no AI use yet while all readiness answers are high. The tool does not detect or challenge this inconsistency. |
| S05 | Candidate-data handling (process) → interview scheduling (no-code) → job-ad drafts (AI) | Sensitive recruitment work and two absent controls correctly put data handling first. AI is deferred. Human review remains essential for hiring-related content. |
| S06 | Order-status enquiries (no-code) → returns handling (process) → product descriptions (AI) | Customer-service goal fits a rule-based order-status workflow. Partial approved-tool control requires checks before connecting systems; AI trial is deferred. |
| S07 | Viewing appointments (no-code) → property listings (AI) → enquiry handling (process) | Scheduling is a reasonable rule-based first case at 50 readiness. **Weakness:** profile reports AI across processes while readiness is only medium; self-report contradiction is not surfaced. |
| S08 | Shift handovers (process) → booking administration (no-code) → guest-reply drafts (AI) | A low-readiness hospitality firm is directed to manual handovers. Unknown data protection control is visible; no AI trial is suggested for week 4. |
| S09 | Internal knowledge capture (process) → client-proposal drafts (AI) → engagement routing (no-code) | Equal area scores are interpreted without false ranking. A common knowledge base is a reasonable bounded first case; proposal drafting still needs review. |
| S10 | Support notes (AI) → ticket routing (no-code) → runbooks (process) | All reported controls and 100 readiness support a bounded, non-sensitive AI experiment. **Limit:** the tool cannot verify those optimistic self-reports or production suitability. |
| S11 | Pricing approval (process) → order administration (no-code) → demand summaries (AI) | Eight known answers allow a score, while four unknowns remain disclosed. Partial control takes precedence over another unknown; the first action is an approval process. |
| S12 | Internal handovers (process) → follow-ups (no-code) → internal documentation (AI) | Seven known answers correctly suppress the overall score. Suggestions are marked provisional; control unknowns and low coverage warrant more answers before investment. |

## Findings and proposed follow-up

1. **Profile/answer conflicts (S04, S07):** the numerical score intentionally uses only the 12 readiness answers, so profile AI-use contradictions do not alter it. Pilot testers should be asked whether a non-scoring warning would help. Any methodological change requires separate author approval.
2. **General catalog limits:** each industry has only three fixed ideas. Company-specific constraints, sector rules, accessibility needs, budgets and suppliers are not verified. Ask pilot businesses which options are irrelevant and whether a process-only option would be more useful.
3. **Unknown controls (S03, S08, S11, S12):** unknown answers remain visible; an absent or partial control still determines high/moderate concern. The safer no-code first step was added for gaps, but a real company must check tool permissions and data handling before any integration.
4. **No measured benefit:** qualitative benefits are illustrative. No time, money or productivity saving is calculated or promised. The plan should be tested for feasibility with real volunteer businesses.

The scenario harness proves these specific outputs for these inputs. It does not prove industry expertise, full translation quality, browser accessibility or the correctness of a real company's self-report.
