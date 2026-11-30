# Productivity KPIs for software engineers, with the AI share isolated

**Question.** Which facts and figures show a change in engineering productivity against a baseline, ideally showing only the effect of AI? And how can a CEO plan headcount on them?

Built from first principles, without external benchmarks. Every number in an example is an assumption to be replaced by your own measurement. Stress-tested by seven reviewer roles over four rounds (average score 6.9 → 9.4 out of 10, see "How this was reviewed").

Visual summary: [briefing.html](briefing.html).

## The answer in short

- **Two headline numbers.**
  - *Total change:* output per engineer against a 12-month baseline, whatever the cause. It sizes the organisation.
  - *AI share (K0):* the part of that change owed to AI, with a range. It decides the AI budget.
- **Two warning lights.**
  - *Capacity light:* quality, code health and team health are holding, so the gain is real and not a loan.
  - *Value light:* what ships works for users, so the gain is worth using for more roadmap.
- **Sixteen measures underneath.** Four of them form the page each team owns.
- **A pure "AI only" number is not fully achievable.** You get a range. At 100–300 engineers a gain under about 5% cannot be told apart from noise.
- **"Coding is 40% faster" turns into roughly 10% you can plan on.**

![From 40% faster coding to about 10% plannable gain](img/chain.png)

![How the pieces fit](img/system.png)

## Explaining it to a CEO

1. **Do not plan on claims about faster coding.** Plan on what the organisation ships per engineer, measured against last year.
2. **That number moves for many reasons.** The AI share tells you how much of it you are buying from an AI vendor and whether the price is worth it.
3. **A gain only counts if nothing was pushed downstream.** If defects, rework, code health, team health or user outcomes get worse, the gain is a loan.
4. **A gain is hours, not people.** 10% is about four hours per person per week, spread over everyone. It turns into hires not made, contractors not renewed, leavers not replaced, or more roadmap. Roles are not interchangeable.
5. **The arithmetic.** People needed = run-and-own people + change work ÷ (1 + gain). A 20% gain frees 16.7% of change capacity, not 20%. Only change work scales with the gain; on-call, operations and support do not.
6. **Decide first: bank or reinvest.** Demand is not a fact. It is your ranked roadmap and where you draw the line. Reinvest if the next items below the line are worth more than the people you would otherwise save.
7. **Match the decision to the evidence.** Reversible moves (hiring pace, contractors) after two clean quarters, on the central value. Irreversible moves only after four clean quarters, on the lowest value seen.
8. **Sign the rules with the teams before measuring.** No individual data, no team rankings, the numbers never pick teams or people, and teams keep a quarter of the gain. Otherwise the data stops being honest.
9. **Timing.** A first directional number after one quarter. A number you can plan on after about four.

Worked example (all assumptions): 100 engineers, 6k all-in AI cost per engineer per year, 120k loaded cost per person, roadmap growing 10%. With a measured gain of 14%, about 7 hires are avoided, or the same 100 people deliver almost the whole grown roadmap. With a gain of 6%, AI costs more than it saves. Break-even is at about 10%.

![Cost of extra capacity through AI versus through a hire](img/breakeven.png)

---

# The framework

## 0. The two views

**CEO page (once a quarter)**

| Line | Content | Drives which decision |
|---|---|---|
| Total change | Throughput per engineer versus baseline, all causes. Low / central. | How many people the roadmap needs. |
| K0 AI-attributable gain | The part of total change owed to AI since the baseline. Low / central, with state and evidence grade. | Whether AI is worth its cost, and how much capacity depends on a vendor. |
| Capacity gate | Green / amber / red. | Whether a gain may be planned on at all. |
| Value check | Green / amber / red. Owned by Product. | What the gain may be used for. |
| Bottleneck | The stage where waiting time grew most. | Where to add capacity. |
| AI cost | All-in, and cost per unit of capacity gained. | AI budget. |
| Upside note | Task-level potential not yet realised. | Nothing. Never used for planning. |

**Team page:** four numbers, each against the team's own baseline: lead time, escapes, rework share, pulse. Nothing else unless the team asks for a drill-down.

## 1. First principles

1. **Productivity = value delivered ÷ cost of delivering it.** Value per piece of work cannot be observed directly, so we measure a chain: effort → shipped change → change that keeps working → change that gets used. No link stands in for a later one without a guard.
2. **Delivery is a flow.** Output is set by the slowest step. Speeding up a step that is not the slowest creates a queue, not output.
3. **Speed bought by pushing cost downstream is a loan, not a gain.** Every speed number is paired with a quality number.
4. **A number used to judge individuals gets gamed.** Teams and the whole system only.
5. **"AI impact" is the difference to what would have happened without AI.** That needs a comparison, fixed in advance, and yields a range.
6. **Headcount can only be planned on gains that are realised, lasting, quality-checked and net of AI cost.**
7. **The people who produce the data must not be harmed by it, or the data stops being true.**

## 2. Core equation

```
time freed     = sum over activities of (share of time x share of that work done with AI x time saved when AI is used)
potential gain = 1 / (1 - time freed) - 1          (computed)
realised gain  = change in net throughput per engineer-month   (measured; defect fixes earn no credit)
conversion     = realised gain / potential gain    (how much survives the bottlenecks)
```

Illustrative: build, test and debug work is 55% of the week, AI is used on 80% of it and saves 40% when used. Time freed = 18%, potential gain = 21%. If two thirds converts, realised gain is 14%. "Coding is 40% faster" is not "40% more output".

## 3. Measure inventory (the budget counts lines: 16 must-run lines, no more)

**Baseline:** the 12 months before the starting point, rebuilt from tool history as monthly values, with frozen definitions.
**Type:** Gate = capacity gate. Value = value check. Core = needed for the CEO or team page.
**Owner** = owns the definition and the tolerance. Teams own the actions on their own numbers.

| # | Line | Type | Seen by | Source | Owner |
|---|---|---|---|---|---|
| 1 | Lead time: median, work started → live, with stage split from idea committed to live, and the share of user-interface items that skipped the design stage | Core | Team | Tracker, Git, CI/CD | Team |
| 2 | Escapes: severity-weighted defects that reached users, per engineer-month. Found by customers, or by the automated accessibility check on the released product (fixed medium severity) | Gate | Team | Incident tool, tracker, CI | Quality lead |
| 3 | Rework share: defect fixes and reopened items as a share of delivered items, for code changed in the previous 12 months (same window in baseline and current period) | Gate | Team | Tracker, Git | Quality lead |
| 4 | Pulse: confidence in what we ship, and mental load | Gate | Team | Survey | Team representatives |
| 5 | Pulse: focus time, "I can say openly when AI did not help" | Core | Team | Survey | Team representatives |
| 6 | Change failure rate (rollback, hotfix, incident) | Gate | Org | CI/CD, incident tool | Platform lead |
| 7 | New critical/high security findings | Gate | Org | Security scanner | Security lead |
| 8 | Components outside their durability limits, of the 10–15 most-changed | Gate | Org | Git, static analysis | Architects |
| 9 | Net throughput index and total change versus baseline (K1) | Core | Org | Tracker, Git, headcount | Central group |
| 10 | Estate index: one composite of code volume, services and dependencies | Core | Org | Git, service catalogue | Architects |
| 11 | Review: concentration of load across reviewers (no names), waiting time for review, and fast-approval share (agent-delivered changes approved in less time than a set minimum per changed line, measured from first review request to final approval; that elapsed time is an upper bound on review time). Read only together with waiting time, never shown per team | Core | Org | Git | Central group |
| 12 | AI use: agent-delivered share of merged changes (commit trailer enforced by a CI policy); usage per team from billing | Core | Org | Git, billing | Central group |
| 13 | AI cost, all-in (K10): licences, usage-based agent spend, extra CI load, enablement, measurement programme, cohort delay | Core | Org | Finance, billing | Finance |
| 14 | Outcome coverage: share of feature and planned-iteration effort with a success measure fixed before build started | Value | Org | Tracker, analytics | Product lead |
| 15 | Outcome hit rate: share of those features that met their measure within 90 days, rolling four quarters | Value | Org | Analytics | Product lead |
| 16 | Core-task success: the same 5 user tasks, same method, same sample size each quarter | Value | Org | Quarterly test | Design lead |

Definitions that matter:

- **Line 9 (K1).** Items that are closed and live, the same machine-detectable state in baseline and current period. At most 6 classes, assigned by rule from the tracker type; all are change work: feature, planned iteration, enabling work (refactoring, upgrades), small change. Defect fixes and reopened items earn no credit at any age; their effort stays in the denominator. Gross, rework (on code under and over 12 months old, shown separately) and net are visible bars. Teams see plain counts. Only at organisation level are counts combined into one index (baseline = 100), each class weighted by its baseline median time from first commit to merge. Weights are frozen for a year, then re-based with old and new series linked. Slicing check: items per roadmap item versus baseline, with a tolerance set in phase 0 together with Finance.
- **Line 8.** Limits per component, set before measurement against the frozen baseline (not a rolling window): duplication, new dependencies per delivered item, code volume added per delivered item.
- **Lines 4, 14, 15, 16** have no history. Their baseline is built forward over the first two measured quarters, and their noise band comes from sample size.
- **Line 3** needs about 24 months of tool history (12 months of code age before a 12-month baseline). If that is not available, the window is shortened in both periods.
- **Lines 2 and 7** depend on scanners. When a scanner's rule set changes, the line is re-based and the break is marked.

**Diagnostics** are optional. Each is owned and paid for by whoever wants it, is never a gate input, and is reviewed first when lines are cut:

- Flow: 85th percentile; work in progress; item age; change size. These come from the same tracker data as line 1 and are free to any team on request.
- Cost of change: lead time by class on the line-8 components. It calibrates the line-8 limits.
- Quality: containment (defects found after merge and before release ÷ all found after merge); mutation-test sample on agent-delivered and other changes, where the stack has the tooling; code rewritten within 30 days, as a cross-check on rework labels.
- Durability: design-system use on user-interface changes (limit owned by the design-system owner).
- Value: time from idea committed to measured result; hit rate by product area for Product's own use; acceptance at first attempt, including design and accessibility criteria.
- AI: potential and conversion band (K9), from a volunteer sample: a two-minute tick-box at the end of five days; pulse item "time saved".

Two protections: a diagnostic that a gate limit or a floor refers to is must-run for its owner (today: cost of change). The mutation-test sample is a standing diagnostic of the quality lead and is not cut without their sign-off. The honest count is therefore 16 lines plus 2 protected diagnostics, and a sub-measure inside a line counts as a line when the set is reviewed.

## 4. Calculation rules (version 1.0; named owner; co-signed by Finance before the first number)

**Total change — the sizing number.**

- Organisation-level K1 index versus the 12-month baseline, all causes, compared with the same quarter of the baseline year.
- Engineers in their first three months count as half.
- Slicing correction: the low value is always divided by the slicing ratio (items per roadmap item versus baseline). The central value is corrected when the ratio leaves its tolerance.
- Interval: 80%, from re-sampling teams. Low = lower end, central = the estimate. The smallest change the set-up could have detected is published.

**K0 — the AI-attributable gain since the baseline.** It is not the total effect of all AI ever used. It never exceeds total change.

1. **Unit.** Whole organisation or a value stream with at least 30 engineers. Never a single team. Team-level index values are computed only as inputs, are never reported and never leave the central group.
2. **Grade B — usage comparison (the default).** Across teams, a straight line is fitted: index change = a + b × AI usage per engineer. K0 = b × average usage, capped at total change. Interval by re-sampling teams. Weaker evidence: teams with easier work may use more AI. Vendor-side upgrades that cannot be staggered fall here.
3. **Grade A — cohort comparison.** Run only where the decision justifies it: a large step in AI spend, or an irreversible sizing decision that relies on AI continuing to deliver. Only for discrete capabilities the company switches on centrally, at most two a year. Teams are matched in pairs (similar work and size). An open draw decides which team of each pair gets the capability one quarter earlier. No team is late twice running. Access is set through central provisioning. Increment = average within-pair difference in index change, confirmed when the late teams catch up in the following quarter. Interval: the draw is re-run many times on the same data to see how large a difference chance alone produces. Increments from successive rollouts add; their uncertainties combine as the root of summed squares.
4. **Yearly re-validation.** K0 is trimmed to the recomputed total change, so first-quarter effects that did not last drop out.
5. **States.**
   - "Not yet measurable": under two quarters of data, or the smallest detectable gain exceeds the estimate.
   - "Not distinguishable from zero": low ≤ 0. Planning uses 0. This is not evidence that AI does nothing; at this organisation size a gain under roughly 5% may never be separable from noise.
   - "Measured, grade B": low > 0 in two consecutive quarters.
   - "Measured, grade A": cohort increment with low > 0, confirmed by the late-cohort catch-up.
6. **Potential (K9)** is an upside note. It never enters low or central.

## 5. Capacity gate and value check

**Capacity gate** — six lines: 2, 3, 4, 6, 7, 8. Before measurement starts, each owner sets a tolerance: the worsening the business would not accept. Separately, each line's noise band is computed from at least 12 monthly baseline values, so that a healthy line falls outside it about one quarter in twenty.

- **Red:** the same line is outside its tolerance two quarters running, or far outside once (a pre-set hard limit).
- **Amber:** the noise band is wider than the tolerance, so the line cannot see what matters; or the line has no baseline yet. An owner whose line stays amber for more than two quarters pools quarters or widens the sample.
- **Green:** otherwise. A single quarter outside tolerance is a "watch": the owner investigates, the light does not change.
- Expected false red: roughly 1.5% per quarter if quarters were independent. They are not fully, so the figure is re-checked after the first year.

**Value check** — three lines: 14, 15, 16. Same lights. The owner sets the tolerance as for the gate; the noise band comes from sample size, not from history. It reads amber until two quarters of data exist. Coverage has a starting floor and a stepped ramp over the first four quarters, agreed in phase 0. This light catches a collapse, not a slow drift.

**What the lights allow:**

| Decision | Needs |
|---|---|
| AI budget | K0 state and AI cost. "Not distinguishable from zero" is not a reason to cut AI spend. |
| Reversible sizing (hiring pace, contractors, not replacing a leaver) | Total change, central value; the low value while escapes (line 2) or change failure rate (line 6) is amber. Capacity gate not red for 2 quarters. |
| Using the gain for more roadmap | As above, plus value check not red. While it is red, the gain goes to discovery, design and validation first. |
| Irreversible sizing | Total change, the lowest "low" of the last 4 quarters. Capacity gate and value check green for 4 quarters. K0 grade A where the plan relies on AI continuing to deliver, meaning K0 central is more than half of the total-change low. Floors checked (section 8). |

## 6. Use charter (drafted first; co-signed by team representatives, and the works council where required, before anything is collected)

1. Team level and above. No per-person queries. Author-level raw data is visible only to the central measurement group. The pulse is anonymous, with a minimum group of five.
2. K0 and the throughput index exist only at organisation or value-stream level. No team rankings.
3. The numbers size the organisation as a whole. They never select teams or people. The standing route for any adjustment is hiring pace, contractors and attrition, permanently. A reduction beyond that is a portfolio decision (what the company stops doing), taken on business grounds and checked against the floors.
4. For the first 18 months no layoff is justified with these numbers. After that the clause is renewed or renegotiated with team representatives; it does not lapse silently.
5. Gain dividend: one quarter of total change stays with all teams equally, as a visible reduction in each team's planned capacity (protected time for debt, learning and improvement). It is an organisation-wide rule, not a reward for single teams.
6. Teams see their data first and own the actions. Controlled samples are volunteer-only. Cohort draws follow section 4.
7. Type labels and AI tags are calibrated on a random sample by a rotating pair from another team, including defect-versus-feature and planned-iteration labels.
8. Every two quarters the system is reviewed with team representatives. Lines nobody acted on are retired; a new line replaces an old one; the diagnostics list and the sub-measures inside each line are checked so neither grows by habit.
9. Breach: if any rule above is broken, use and reporting of the data pause and are reviewed with the co-signers before they resume. Machine collection continues. The co-signers decide whether data from the breach period may be used.

## 7. Rollout, owner and cost

| Phase | When | What | Status of numbers |
|---|---|---|---|
| 0 | Weeks 1–6 | Charter drafted and signed. Inventory agreed with a cost per line; the build estimate is re-checked. Tolerances set, including slicing and the coverage ramp. Nothing collected. | — |
| 1 | Quarter 1 | Team page (lines 1–5), plain throughput counts (gross / rework / net), AI use, AI cost. Baseline rebuilt from tool history; depth of history confirmed. | Directional. Not for headcount. |
| 2 | Quarters 2–3 | Gate lines live. Throughput index and total change. Value lines and pulse build their baseline. | Total change usable as a ceiling. K0 shown with its state. |
| 3 | From quarter 4 | K0 can reach "measured". FTE planning in the annual cycle with a half-year checkpoint. | Usable as section 5 allows. |

Owner: a named lead with a small central group. One-off build: about one person-year for the 16 lines (assumption). Running: about 1 person per 150 engineers; total running cost at most 1% of engineering capacity, including engineers' time. Cohort delay is reported separately inside AI cost: one staggered rollout of a capability worth 5% costs about 0.6% of a year's capacity. Manual input: at most 15 minutes per engineer per quarter (the pulse).

## 8. How a CEO plans FTEs with this

**Before planning**

1. **Decide the policy first: bank or reinvest.** Demand is not a fact. It is the ranked roadmap, in effort units with an expected value per item, and a cut line. A gain moves the cut line. State the policy and sign the charter before measurement starts.
2. **Use the right number.** Size the organisation on total change: what it actually delivers per engineer now, whatever the cause. K0 says how much of that is owed to AI. It decides the AI budget and shows how much capacity depends on a vendor. At this organisation size K0 may stay "not distinguishable from zero" for a long time; sizing still works, because it rests on total change. Planned AI rollouts enter next year's plan as upside only until measured.

**Sizing**

3. **Scope.** The gain applies to engineers doing change work in delivery teams. Not to run-and-own work (on-call, operations, incident response, routine patching, support), managers, product, design or research. Platform and reliability teams are measured separately.
4. **Split.** The change versus run-and-own split comes from each team's own standing planning allocation, not from time tracking. Run-and-own FTE next year = run-and-own FTE at baseline × growth factor. The growth factor is at most the estate index (line 10), and is calibrated each year against how the company's own run-and-own allocation, incidents and patches actually moved with the estate. It is set by the architects and the platform lead and co-signed by Finance.
5. **Formula.** FTE needed = run-and-own FTE + change demand ÷ (1 + g_plan), where g_plan = total change × (1 − dividend). A 20% gain frees 16.7% of change capacity, not 20%.
6. **Floors, checked at every decision, including not replacing a leaver.** A kept list of critical systems, each with at least two named people who know it. On-call minimums. Verification capacity (line 11): review concentration, waiting time and fast-approval share inside their tolerances, by the same rule as the gate lines. Junior intake continues. Stable teams: move work to teams, not people between teams.
7. **What must scale up.** Product, design and research capacity is its own planning line. If shipped change rises 10%, discovery and design need about 10% more capacity or an equal gain of their own. Signals from line 1: waiting ready-for-dev shrinking toward zero, or more user-interface items skipping the design stage, means discovery is the limit. Waiting for review growing means verification is.

**Deciding**

8. **A gain is hours, not people.** 10% is about four hours per person per week across all teams. It becomes plannable only as hires not made, contractors not renewed, leavers not replaced, or more roadmap per team. Roles are not interchangeable. A position freed by a leaver is placed where the bottleneck is; it is not simply taken from the leaver's team.
9. **Timing.** Decide annually with a half-year checkpoint; a hire takes 3–6 months plus ramp-up. Section 5 says which evidence each decision needs.
10. **Triggers agreed in advance.** Re-hire or contractor capacity is released if the capacity gate turns red, or if AI cost or availability changes sharply. Every banked gain is re-validated yearly.

**Honest accounting**

11. **Cost.** All-in AI cost, with sensitivity at 2x and 3x because agent pricing is usage-based.
12. **Labels.** The result is hires avoided against a plan, not cash. Always show the alternative: extra roadmap at constant headcount, and which items slip in the low case.

**Worked example (all assumptions).** 100 engineers; team planning puts 70 on change work and 30 on run-and-own. Product, design and research: 15 people. Roadmap choice: 10% more change work (77 units). Run-and-own growth factor 1.05, so it needs 31.5. Loaded cost 120k for every role. All-in AI cost 6k per engineer per year. Total change measured at low 6% / central 14%, all of it attributed to AI in this example. Dividend 25%, so g_plan = 4.5% / 10.5%.

View A — hires avoided (plan without the gain: 108.5 engineers; both plans ship the same 77 units)

| Scenario | g_plan | Engineers needed | Hires avoided | Avoided cost | AI cost | Net |
|---|---|---|---|---|---|---|
| Low | 4.5% | 105.2 | 3.3 | 0.40m | 0.63m | −0.23m |
| Central | 10.5% | 101.2 | 7.3 | 0.88m | 0.61m | +0.27m |

View B — constant 100 engineers (68.5 on change work)

| Scenario | Change capacity | Extra roadmap units | AI cost | AI cost per extra unit |
|---|---|---|---|---|
| No gain | 68.5 | 0 (8.5 units of the roadmap slip) | — | — |
| Low | 71.6 | 3.1 | 0.60m | 195k |
| Central | 75.7 | 7.2 | 0.60m | 83k |
| Central, AI cost 2x | 75.7 | 7.2 | 1.20m | 167k |

Reading:

- **Product, design and research.** Every extra unit shipped needs about 26k of their capacity (15 people per 70 units), whether the unit comes from AI or from a hire. In View A both plans ship 77 units, so both need the same 1.5 extra people and the net is unchanged. In View B the central case ships 7.2 more units than "no gain" and needs about 1.5 more people there (0.18m), or an equal gain of their own. Otherwise the bottleneck moves upstream.
- **Cost of one extra unit, central case:** 109k through AI (83k + 26k) against 146k through a hire (120k + 26k). Low case: 220k through AI.
- **Break-even.** AI pays for itself in engineer capacity at a gain of about 7% if the dividend is counted as the capacity it is, and about 10% if only the plannable part is counted. A hire also arrives 3–6 months later and then ramps up; AI capacity is there at once. The comparison is conservative: the cost is charged on all 100 engineers while the gain is counted on 70, and any benefit to run-and-own work is not measured.
- **Bank or reinvest, central case, from 100 engineers.** Banking means delivering the "no gain" output with 6.5 fewer engineers (0.78m). Reinvesting delivers the next 7.2 units below the cut line. Reinvest if their expected value is above 0.78m plus the 0.18m of discovery and design they need; the plan names those items.
- **Central case at 100 engineers** delivers 75.7 of the 77 units. In the low case 5.4 units slip, and the plan names which.
- No position moves are fixed in advance; they follow the bottleneck reading.

---

# How this was reviewed

Seven independent reviewers each scored the full proposal out of 10 on the same scale every round (10 = adopt as it is and defend it; 9 = adopt with minor tweaks; 8 = one major gap; 7 = several major gaps). The target was an average of 9.1. It was reached in round 4 without down-weighting any reviewer.

![Review score by round](img/scores.png)

| Reviewer | Round 1 | Round 2 | Round 3 | Round 4 |
|---|---|---|---|---|
| Architect | 7.0 | 8.5 | 9.0 | 9.5 |
| Product manager | 7.0 | 8.5 | 9.3 | 9.5 |
| UX designer | 7.5 | 8.5 | 9.2 | 9.5 |
| Agile coach | 6.5 | 8.3 | 9.0 | 9.4 |
| Quality engineer | 7.0 | 8.5 | 8.8 | 9.4 |
| Productivity engineer | 6.5 | 8.2 | 8.8 | 9.3 |
| Head of engineering | 6.5 | 7.8 | 8.6 | 9.2 |
| **Average** | **6.86** | **8.33** | **8.96** | **9.40** |

**Where the reviewers pulled in different directions, and how it was settled**

| Conflict | Settled by |
|---|---|
| The same data feeds team improvement and headcount (agile coach) versus "I need a number for the CFO" (head of engineering) | Charter signed first. The numbers size the organisation and never pick teams or people. Teams keep a quarter of the gain. |
| Weighted output index versus plain counts | Teams see plain counts. The index exists only at organisation level. |
| "No credit for rework" versus "do not hide rework" | Both. Defect fixes earn no credit, and gross, rework and net are shown side by side. |
| More guards for quality, architecture and UX versus fewer metrics | The budget counts lines: 16. Extras are optional and paid for by whoever wants them. |
| User value must block decisions (product, UX) versus "a poor hit rate does not mean capacity did not rise" (head of engineering) | Two lights. The capacity light says whether the gain is real. The value light says what it may be used for and is required for irreversible decisions. |
| Bank gains early versus damage shows late (architect, quality engineer) | Reversible after two quarters. Irreversible after four clean quarters, on the lowest value seen. |
| Controlled comparison versus team autonomy | Usage comparison by default. A staggered rollout only when a large decision justifies it, by open draw. Samples are volunteer-only. |
| Size on the AI share versus on what is delivered (product manager) | Size on total change. The AI share decides the AI budget. |
| Review depth must be guarded (quality engineer) versus "review time is not logged" (productivity engineer) | Fast-approval share. Elapsed time between request and approval is logged and is an upper bound on review time. |

The document above is the version scored 9.40, plus the reviewers' last one-line fixes from round 4. Those final edits were not re-scored.

# Limits

- At 100–300 engineers the AI share may stay "not distinguishable from zero" for a long time. Sizing still works, because it rests on total change.
- The value lines (outcomes, user tasks) are the weakest-measured part of the set.
- Whether the code-health limits and the run-and-own factor were set correctly only shows after about a year of use.
- Any system that feeds headcount keeps some pressure on the honesty of its data. The charter reduces it. Only honouring the charter in practice removes it.
- The reviewers were AI agents playing these roles, not people holding those jobs. Treat the scores as a stress test, not as sign-off from your own organisation.
- All figures in the examples are assumptions. No external benchmark was used.
