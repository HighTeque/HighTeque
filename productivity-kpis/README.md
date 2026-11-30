# Productivity KPIs for software engineers, with the AI share isolated

**Question.** Which facts and figures show a change in engineering productivity against a baseline, ideally showing only the effect of AI? How can a CEO plan headcount on them? And what of this is realistic to measure in a real company?

Built from first principles, without external benchmarks. Every number in an example is an assumption to be replaced by your own measurement. Stress-tested by seven specialist reviewer roles and a CEO over six rounds (final average 9.3 out of 10, see "How this was reviewed").

Visual summary: [briefing.html](briefing.html). Comparison with the knowledge base: [kb-comparison.md](kb-comparison.md).

How to read this: Part 1 is what runs in year one. Part 2 is the reality check: what flies, what flies with effort, what will not fly. Part 3 is the full set, kept as the year-two target and reference.

## The answer in short

- **Start with nine measures and decisions you can reverse.** Grow to sixteen as the data allows. What you may decide grows with what you can measure.
- **Size the organisation on total change:** output per engineer against last year, whatever the cause.
- **Judge AI by a break-even test:** "AI must deliver X% to pay for itself; total change is Y%." The AI share itself is shown only as an indication.
- **A pure "AI only" number is not achievable.** You get a range. At 100–300 engineers a gain under about 5% cannot be told apart from noise, and the baseline year already contains AI.
- **A gain counts only while the light is not red:** change failures, defects that reached users and team pulse, plus a hard limit on security findings.
- **"Coding is 40% faster" turns into roughly 14% more shipped work,** and the budget uses the low end of the measured range, not the middle.

![From 40% faster coding to about 14% more shipped work](img/chain.png)

![How the pieces fit in year one](img/system.png)

## Explaining it to a CEO

1. **Do not plan on claims about faster coding.** Plan on what the organisation ships per engineer, measured against last year.
2. **Before any number exists, do not book an assumed gain as a cut.** State the gain your plan silently assumes: holding 100 engineers against a roadmap that grows 10% assumes about 12%. Commit the roadmap at no-gain capacity, name the rest as stretch, and hold a ring-fenced hiring reserve.
3. **Once numbers exist, budget on the low value.** Hold the gap to the central value as the reserve and settle it at the checkpoint.
4. **The arithmetic.** People needed = run-and-own people + change work ÷ (1 + gain). A 20% gain frees 16.7% of change capacity, not 20%. Only change work scales with the gain.
5. **A gain is hours, not people.** 10% is about four hours per person per week, spread over everyone. It turns into hires not made, contractors not renewed, leavers not replaced, or more roadmap.
6. **AI pays for itself only above a break-even gain** (about 7% in the example). Below it, AI has not shown that it pays.
7. **Year one supports reversible decisions only.** Irreversible ones are made on the P&L. From year two the full set can check whether the productivity argument holds; it never triggers them.
8. **Sign the rules with the teams first.** No individual data, no team rankings, the numbers never pick teams or people, and the time teams keep today for debt and learning is protected.
9. **Keep it in proportion.** In the example the whole question is worth 4 to 9 hires per 100 engineers. The larger lever is what the freed capacity is used for.
10. **Timing.** Readiness check in two weeks, charter in three months, first directional numbers in quarter 2, first planning number in quarters 3–4.

Worked example (all assumptions): 100 engineers, 6k all-in AI cost per engineer per year, 120k loaded cost per person, roadmap growing 10%. With a measured gain of 14%, about 9 hires are avoided, or the same 100 people deliver the whole grown roadmap. With a gain of 6%, AI costs slightly more than it saves. Break-even is at about 7%.

![Cost of extra capacity through AI versus through a hire](img/breakeven.png)

---

# Part 1 — Year one: what actually runs

## 1.1 The board and CEO page (once a quarter)

| Line | Content | Drives which decision |
|---|---|---|
| Total change | Output per engineer versus last year, all causes. Low / central. | How many people the roadmap needs. |
| AI break-even | "AI must deliver X% to pay for itself. Total change is Y%." | AI budget. Review AI spend if total change stays below X two quarters running (not while total change is "not comparable" or too small to detect). |
| AI share | The part of total change that rises with AI use. Labelled "indication". Shown beside the break-even test. | Vendor dependence. Not a headline. |
| Capacity light | Green / amber / red on three measures, plus a hard limit on security findings. Shows how many measures are live. | Whether a gain may be planned on. |
| Outcome coverage | Share of feature work with a success measure fixed before build. | Whether more capacity should go to more roadmap. |
| Bottleneck | The stage where waiting time grew most. | Where to add capacity. |
| Money | R&D cost as a share of revenue (Finance). Roadmap delivered against the committed plan (Product). All-in AI cost. | The link to the P&L. |

Three sentences the CEO says aloud to the board:

- "The baseline year already contains AI. The AI share is only what was added since then; it does not answer 'what does AI give us in total'."
- "At our size the AI share may stay too small to separate from noise for a year or more. Headcount planning does not depend on it; it rests on total change."
- "Total change below the break-even means AI has not shown that it pays. Above it, AI pays only if enough of the gain is really owed to AI: at least break-even ÷ total change of it."

**Roadmap delivered against the committed plan** is derived from measure 1 and the plan, not a new data feed: units delivered against the committed capacity (no-gain capacity in the first cycle, the low case after), organisation level only. Items dropped on evidence do not count as missed, nor do items named in advance as stretch, up to the size of the stretch block.

**Team page:** lead time, defects that reached users, team pulse, each against the team's own past. Nothing else unless the team asks.

## 1.2 The nine year-one measures

| # | Measure | Where it comes from | Effort | Used for |
|---|---|---|---|---|
| 1 | Throughput per engineer → total change | Tracker, Git, headcount | A quarter of clean-up: each team's workflow mapped onto six item classes and one "started" and one "live" state; 12 months of history | Sizing |
| 2 | Lead time, median, with a stage split | Tracker, Git, CI/CD | The median is in the tools today. The stage split needs the same mapping as measure 1 | Bottleneck |
| 3 | Change failure rate (rollback, hotfix, incident) | CI/CD, incident tool | Needs a convention that links incidents and hotfixes to changes; tested in the readiness check | Capacity light |
| 4 | Defects that reached users, per engineer-month | Incident tool, tracker | Needs consistent defect and severity labels | Capacity light |
| 5 | Team pulse: confidence in what we ship, mental load, focus time, "I can say openly when AI did not help" | Short quarterly survey, anonymous, groups of five or more | Once representatives agree | Capacity light (confidence and mental load) |
| 6 | New critical/high security findings | Security scanner | In the tools today | Capacity light, as a hard limit only |
| 7 | AI use per team | Vendor billing | With Finance today | AI share (indication). An input for the central group; never reported per team |
| 8 | AI cost, all-in | Finance, billing | With Finance today | Break-even |
| 9 | Outcome coverage | Tracker | Needs Product to fix success measures before build. A measure counts only if it names a user or business result and a threshold | Use of the gain |

Also recorded from quarter 2, without a light and off the CEO page, so that a baseline exists when they join in year two: outcome hit rate (in Product's own review) and the five-task test (in Design's own review). The quality lead runs fast-approval share on all changes from the start (Git data only), because the verification floor refers to it, and may run a mutation-test sample.

So year one is nine measures on the page and about fourteen pieces of work. The build budget and the central group cover the nine first. The rest is at its owner's cost and never delays measure 1.

## 1.3 One rule for the light

A measure is **red** when it is worse than its baseline by an agreed amount two quarters running, or far worse once (a hard limit). Amount and hard limit are agreed per measure before measurement starts. Otherwise it is green. Security findings carry a hard limit only.

Behind that rule the central group checks one thing: is the agreed amount larger than the measure's normal variation? If not, the measure reads **"cannot tell yet"** (amber) and its owner pools quarters or widens the sample. Nobody outside the central group needs the statistics; the method is written down in 3.4. Expect defects and pulse to read "cannot tell yet" at the first checkpoint.

## 1.4 What may be decided in year one

- **Allowed:** hiring pace, contractor volume, not replacing a leaver, moving roadmap scope, the AI budget.
- **Not supported by this data:** anything irreversible. Those decisions are made on the P&L and the portfolio. In year two the full set can say whether the productivity evidence supports them (Part 3); it is a check, never the trigger.
- **From day one:** the floors in 3.7 (step 8) are checked, and the result recorded, at every reduction on whatever grounds, including not replacing a leaver. The list of critical systems and the people who know them is built in months 1–3.

## 1.5 Planning before any number exists (the first budget cycle)

1. **Do not book an assumed AI gain as a cut.**
2. **State the gain your plan silently assumes.** Implied gain = change work ÷ engineers on change work − 1. In the example below, holding 100 engineers against a roadmap that grows 10% assumes a gain of about 12%. That number is the bet; say it.
3. **Commit the roadmap at no-gain capacity.** Label the rest as stretch and name the stretch items in advance.
4. **Hold a ring-fenced hiring reserve.** Positions approved but not opened, for engineers and for the product, design and research capacity that goes with them, sized to the stretch. The CEO signs its triggers in advance so it is not swept as a saving. Keep a contractor line for speed: a hire opened mid-year lands after year-end, so the reserve protects the budget, not this year's roadmap.
5. **Settle the reserve when the first total-change number exists** (the end of the programme's third quarter at the earliest), and by a date fixed in advance regardless.
   - Open it in proportion to the shortfall of the central value against the implied gain. A single quarter is enough to open it.
   - Cancel it only if the low value clears the implied gain on more than one quarter and the light is not red.
   - No number by the date, or "not comparable" after a reorganisation: treat the gain as zero and open it.
6. **From the second cycle** the reserve is the gap between the low and the central value (3.7, step 7).

## 1.6 Timeline, owner, cost, stop rule

| When | What | What the CEO can say |
|---|---|---|
| Weeks 1–2 | Data-readiness check, with the representatives' consent, on organisation-level totals only: can the tracker carry throughput and defect counts, are changes linked to deploys and incidents, and how far back? | Which of the nine measures are possible, and when |
| Months 1–3 | Charter with employee representatives, legal and data-protection review, board pre-clearance of the 18-month clause. Tracker clean-up starts. Critical-systems list built. Agreed amounts and hard limits set. Each team's protected-time level recorded, and the decision to raise it or not taken before signing. | Rules are signed; nothing is collected before that |
| Quarter 2 | Measures 2, 3, 5, 6, 7, 8 live. Baseline rebuilt from history. | Directional numbers. Not for headcount. |
| Quarters 3–4 | Throughput and total change (low / central), defects, coverage, the light, the break-even test | First planning use: the reserve is settled by the rules in 1.5 |
| Year two | Remaining measures join as their data passes the readiness check (Part 3) | AI share estimate; full gate |

- **Owner:** a named lead who reports the page jointly to the CFO and the head of engineering. Finance co-signs every calculation rule and sees the page, not the raw data.
- **Cost:** build one to two person-years (budget two). Running about 1% of engineering capacity.
- **Keep-or-cut rule, every half year:** each measure names a decision it changed in the last two quarters and what it costs, or it goes. Two exemptions: a measure that feeds a light, as long as it can tell (one that reads "cannot tell yet" for four quarters is fixed or cut), and a measure that is recording a baseline for a year-two light. Cost is reported for every measure.
- **Stop rule:** if the readiness check shows the tracker cannot carry throughput and that cannot be fixed within two quarters, the programme shrinks to the machine-data measures (2, 3, 6, 7, 8) and makes no headcount claim.
- **Reorganisations and tracker changes:** if more than a fifth of the teams are affected, total change is reported as "not comparable" until two quarters of new baseline exist, and planning falls back to the first-cycle rules (1.5).

---

# Part 2 — Reality check: what flies and what does not

**Flies (within about a quarter)**

| Part | Why |
|---|---|
| Lead time (median), security findings, AI cost, AI use from billing | Already in the tools or with Finance |
| Team pulse | A short quarterly survey, once representatives agree |
| The headcount formula and the implied-gain statement | The CFO can rebuild them in a spreadsheet |
| Fast-approval share as a diagnostic | Git data only; no agreed limits and no agent tag needed |

**Flies with effort**

| Part | What it needs |
|---|---|
| Throughput per engineer, and so total change as the headline | Each team's workflow mapped onto six classes and one started / live state; 12 clean months; a quarter of clean-up. First number in quarters 3–4 |
| Lead-time stage split, change failure rate | Links from item to change to deploy to incident, which most toolchains lack out of the box. Weeks of work; tested in the readiness check |
| Defects that reached users, rework share | Consistent defect and severity labels. Defects start in year one, rework share in year two (it needs about 24 months of history) |
| The capacity light | Workable on three measures in year one, not six. It will mostly read "cannot tell yet" at first |
| AI share by comparing teams with different AI use | With 10–25 teams it is an indication, not proof. Label it so |
| No individual data, no team rankings | Cheap to write, hard to keep. The pressure to rank arrives the first time total change disappoints |
| The 18-month clause | Signable as a limit on the use of this data, after legal and board pre-clearance |
| Protected time | Set at what teams keep today; the CFO must agree the share |
| The hiring reserve | Ring-fencing. Boards dislike approved-but-unopened positions and a CFO sweeps them at mid-year |
| Outcome coverage; roadmap delivered against the plan | Product must fix success measures before build and commit a plan to measure against |
| Bank-or-reinvest | The formula flies. The reinvest side needs a rough money range from Product for the items below the cut line |
| Code-health data; the five-task test | The data is cheap (Git and static analysis; five fixed tasks). Limits, and use as a light, take longer: prepared in year one, lit in year two |
| The charter | Three months with a works council, not six weeks |
| Cost | About 1% running is plausible. Budget two person-years to build |

**Will not fly, and what replaces it**

| Proposal | Why it fails in practice | Replaced by |
|---|---|---|
| Staggered rollout to matched teams as a routine method | Held-back teams get the tool anyway, vendors upgrade everyone at once, too few pairs to beat noise | A one-off before a large spend decision |
| AI share as a headline number | It may read "not distinguishable from zero" for a year or more | The break-even test: "AI must deliver X%; total change is Y%" |
| Code-health limits, estate index, review measures and the agent tag on commits as year-one lights | Limits will be argued for months; "agent-delivered" stops being a clean category | Prepared in year one against the original baseline year; lit in year two |
| Outcome hit rate and the five-task test as a year-one light | A few dozen features a year with a 90-day lag stays amber into year two; measures get set soft | Recorded from quarter 2 in Product's and Design's own reviews; coverage only on the CEO page |
| One identical workflow across all teams | Heavier than needed, and it costs goodwill | Each team's workflow mapped onto six classes and one started / live state |
| Tolerance and noise-band rules as the public rule | Nobody outside the central group will follow them | One rule (1.3); the statistics stay behind it |
| Teams keep a quarter of the measured gain | It pays teams on a number they produce | A fixed share of protected time |
| "Permanently" and a data veto for co-signers in the charter | A CEO cannot bind successors or hand over a veto on management information | A stated standard route; consultation; the works agreement where one exists |
| Charter and set-up in six weeks | A works council alone takes longer | Three months, starting with a two-week readiness check |
| Irreversible sizing triggered by four green quarters | It would never trigger; such decisions are made on the P&L | The framework checks the productivity argument; it does not trigger the decision |
| Expected value per roadmap item | Product will deliver rough sizes, not values | A ranked roadmap with rough sizes, a cut line, and high / medium / low value |
| Teams declare their own run-versus-change split | Teams will grow the run share once only change work is scaled | Proposed by teams, decided by the head of engineering, co-signed by Finance |

**Proportion.** In the worked example the whole question is worth 4 to 9 hires per 100 engineers. That is smaller than a normal hiring-plan miss. The larger lever is what the freed capacity is used for.

---

# Part 3 — The full framework (year-two target and reference)

## 3.1 First principles

1. **Productivity = value delivered ÷ cost of delivering it.** Value per piece of work cannot be observed directly, so we measure a chain: effort → shipped change → change that keeps working → change that gets used. No link stands in for a later one without a guard.
2. **Delivery is a flow.** Output is set by the slowest step. Speeding up a step that is not the slowest creates a queue, not output.
3. **Speed bought by pushing cost downstream is a loan, not a gain.** Every speed number is paired with a quality number.
4. **A number used to judge individuals gets gamed.** Teams and the whole system only.
5. **"AI impact" is the difference to what would have happened without AI.** That needs a comparison, fixed in advance, and yields a range.
6. **Headcount can only be planned on gains that are realised, lasting, quality-checked and net of AI cost.**
7. **The people who produce the data must not be harmed by it, or the data stops being true.**
8. **What you may decide grows with what you can measure.** Thin measurement supports reversible decisions only. 

## 3.2 Core equation

```
time freed     = sum over activities of (share of time x share of that work done with AI x time saved when AI is used)
potential gain = 1 / (1 - time freed) - 1          (computed)
realised gain  = change in net throughput per engineer-month   (measured; defect fixes earn no credit)
conversion     = realised gain / potential gain    (how much survives the bottlenecks)
```

Illustrative: build, test and debug work is 55% of the week, AI is used on 80% of it and saves 40% when used. Time freed = 18%, potential gain = 21%. If two thirds converts, realised gain is 14%. "Coding is 40% faster" is not "40% more output".

## 3.3 The full set: 16 measures

Year-one measures are marked Y1. The rest join in year two, each only when its data passes the readiness check and it has a named decision. Where Part 1 and this table differ on year one, Part 1 governs. **Owner** = owns the definition and the agreed amount; teams own the actions on their own numbers.

| # | Measure | Year | Role | Owner |
|---|---|---|---|---|
| 1 | Throughput per engineer and total change | Y1 | Sizing | Central group |
| 2 | Lead time, median, with stage split from idea committed to live. From year two also the share of user-interface items that skipped the design stage | Y1 | Bottleneck | Team |
| 3 | Change failure rate | Y1 | Capacity light | Platform lead |
| 4 | Defects that reached users, severity-weighted, per engineer-month. Found by customers, or, from year two, by the automated accessibility check on the released product (fixed medium severity) | Y1 | Capacity light | Quality lead |
| 5 | Team pulse | Y1 | Capacity light (confidence, mental load) | Team representatives |
| 6 | New critical/high security findings | Y1 | Capacity light: hard limit in Y1, full rule from year two | Security lead |
| 7 | AI use per team, from billing. Never reported per team | Y1 | AI share | Central group |
| 8 | AI cost, all-in: licences, usage-based agent spend, extra CI load, enablement, the measurement programme | Y1 | Break-even | Finance |
| 9 | Outcome coverage: share of feature and planned-iteration effort with a success measure fixed before build. A measure counts only if it names a result and a threshold | Y1 | Value | Product lead |
| 10 | Rework share: defect fixes and reopened items as a share of delivered items, for code changed in the previous 12 months (same window in both periods) | Y2 | Capacity light | Quality lead |
| 11 | Code health: components outside their limits, of the 10–15 most-changed (duplication, new dependencies per item, code volume per item) | Y2 | Capacity light | Architects |
| 12 | Estate index: one composite of code volume, services and dependencies | Y2 | Run-and-own sizing | Architects |
| 13 | Review: concentration of load across reviewers (no names), waiting time, and fast-approval share (agent-delivered changes approved faster than a person could read them, measured from first request to final approval). Never shown per team | Y2 | Verification floor | Central group |
| 14 | Agent-delivered share of merged changes (commit tag enforced in CI) | Y2 | AI share | Central group |
| 15 | Outcome hit rate: share of features that met their measure within 90 days, rolling four quarters | Y2 | Value | Product lead |
| 16 | Core-task success: the same 5 user tasks, same method, same sample size each quarter | Y2 | Value | Design lead |

Definitions that matter:

- **Throughput.** Items that are closed and live, the same machine-detectable state in baseline and current period. At most 6 classes, assigned by rule from the tracker type; all are change work: feature, planned iteration, enabling work (refactoring, upgrades), small change. Defect fixes and reopened items earn no credit; their effort stays in the denominator. Gross, rework and net are shown side by side. Teams see plain counts. Only at organisation level are counts combined into one index (baseline = 100), each class weighted by its baseline median time from first commit to merge. Weights are frozen for a year, then re-based with the series linked.
- **Baseline.** The 12 months before the starting point, rebuilt from tool history as monthly values. Measures without history (pulse, coverage, hit rate, core tasks) build their baseline forward over two quarters.
- **Year-two measures use the original baseline year.** Code health and the estate index are rebuilt from Git history for that year, so a year of erosion does not become "normal". The architects agree the limits during year one. Hit rate and the five-task test are recorded from quarter 2 of year one. The design-skip share is rebuilt from tracker history for the same year when it joins. When accessibility findings join the defects measure, the series is re-based and the break is marked.
- **Scanner-driven measures** are re-based when the scanner's rule set changes, and the break is marked.
- **Diagnostics** are optional, paid for by whoever wants them, never an input to a light. Two exceptions: cost of change on the code-health components (it calibrates their limits) and the quality lead's mutation-test sample are not cut without their owner's sign-off. Flow drill-downs (85th percentile, work in progress, item age) are free to any team.

## 3.4 Calculation rules (versioned; co-signed by Finance before the first number)

**Total change — the sizing number.**

- Organisation-level throughput index versus the 12-month baseline, all causes, compared with the same quarter of the baseline year.
- Engineers in their first three months count as half.
- Slicing correction: items per roadmap item versus baseline. The low value is always divided by that ratio; the central value is corrected when the ratio leaves an amount agreed with Finance.
- Range: 80%, from re-sampling teams. Low = lower end, central = the estimate. The smallest change the set-up could have detected is published.

**AI share — the part of total change owed to AI since the baseline.** Never above total change. Organisation or value stream of 30+ engineers only; team-level inputs never leave the central group.

- **Indication (default).** Across teams, a straight line is fitted: index change = a + b × AI use per engineer. AI share = b × average use, with an 80% range from re-sampling teams. Weak evidence: teams with easier work may use more AI.
- **Confirmed (rare).** A one-off staggered rollout of one centrally switched capability to matched pairs of teams, by open draw, before a large spend decision. Its delay cost is reported inside AI cost.
- **States.** "Not yet measurable": under two quarters of data, or the smallest detectable gain exceeds the estimate. "Not distinguishable from zero": low ≤ 0; planning uses 0, and this is not evidence that AI does nothing. "Indication": low > 0 in two consecutive quarters. "Confirmed": a staggered-rollout increment with low > 0, and the late teams catching up.
- **Potential** (task-level saving from a volunteer sample) is an upside note. It never enters a planning number.

**AI break-even.** The gain at which the capacity AI adds costs the same as hiring it: all-in AI cost ÷ (engineers on change work × loaded cost per engineer). In the example: about 7%. Total change is an upper bound on the AI share. So the test can show that AI has not paid for itself; on its own it cannot show that it has. Above break-even, AI pays only if at least break-even ÷ total change of the gain is owed to AI (in the example 7 of 14 points, half).

**The check behind the light.** Each measure's normal variation is computed from at least 12 monthly baseline values (from sample size for measures without history), so that a healthy measure falls outside it about one quarter in twenty. If the agreed amount is smaller than that, the measure reads "cannot tell yet". Hard limits are agreed together with the amounts.

## 3.5 Lights in the full version

- **Capacity light, year two:** change failure rate, defects that reached users, pulse, security findings, rework share, code health. Same rule as in 1.3, hard limit included.
- **Value check, year two:** coverage, hit rate, core-task success. It catches a collapse, not a slow drift. Coverage has a starting floor and a stepped ramp over four quarters.

| Decision | Evidence it needs |
|---|---|
| AI budget | Break-even test and AI cost. "Not distinguishable from zero" is not a reason to cut AI spend. |
| Reversible sizing | Total change, central value (low value while defects or change failure rate read "cannot tell yet"). Light not red for 2 quarters. Available from year one. |
| Using the gain for more roadmap | As above, plus coverage on its ramp. From year two: value check not red. Otherwise the gain goes to discovery, design and validation first. |
| Irreversible sizing | Decided on the P&L and portfolio. The productivity argument supports it only if: full capacity light and value check green for 4 quarters; total change at the lowest "low" of those quarters; floors checked. Not available in year one. |

## 3.6 Use charter (signed with employee representatives before anything is collected; redrafted with legal)

1. Team level and above. No per-person queries. Raw data is visible only to the central measurement group. The pulse is anonymous, in groups of five or more. AI use per team is an input for the central group and is never reported per team. A data-protection review is done first.
2. Throughput index and AI share exist only at organisation or value-stream level. No team rankings.
3. The numbers size the organisation as a whole. They never select teams or people. The standard route for adjustments is hiring pace, contractors and attrition. Larger reductions are business decisions made on the P&L and the portfolio, not derived from these numbers, and are checked against the floors.
4. For 18 months these numbers are not used to justify a layoff. Legal and the board clear this before signing. It is reviewed with the representatives before it ends and does not lapse silently.
5. Protected time: the share of capacity teams keep today for debt, learning and improvement is fixed, shown in each team's planned capacity, and not planned away when a gain appears. The half-yearly review asks teams whether it was taken. Raising it above today's level is a separate, costed decision, and the baseline is adjusted for that step.
6. Teams see their data first and own the actions. Samples are volunteer-only.
7. Type labels, AI tags and success measures (does each name a result and a threshold?) are calibrated on a random sample by a rotating pair from another team.
8. Every half year the system is reviewed with team representatives by the keep-or-cut rule (1.6). Sub-measures inside a measure count as measures.
9. Breach: use and reporting of the data pause and are reviewed with the co-signers; machine collection continues. What happens to data from the breach period follows the agreement with the employee representatives (the works agreement where one exists). Otherwise management decides after hearing the co-signers and records why.

## 3.7 How a CEO plans FTEs with this

**Before planning**

1. **Decide the policy first: bank or reinvest.** Demand is not a fact. It is the ranked roadmap with rough sizes and a cut line. A gain moves the cut line. Product gives one rough money range for the block of items just below the line, not a value per item, and Finance co-signs it.
2. **Use the right number.** Size on total change. The AI share and the break-even test decide the AI budget.
3. **First cycle:** the rules in 1.5.

**Sizing**

4. **Scope.** The gain applies to engineers doing change work in delivery teams. Not to run-and-own work (on-call, operations, incident response, routine patching, support), managers, product, design or research.
5. **Split.** The change versus run-and-own split is proposed by teams from their standing allocation, decided by the head of engineering, co-signed by Finance, and changed only in a yearly calibration. Run-and-own FTE next year = baseline × a growth factor proposed by the architects and the platform lead from the company's own history and co-signed by Finance (from year two, at most the estate index).
6. **Formula.** FTE needed = run-and-own FTE + change demand ÷ (1 + gain). A 20% gain frees 16.7% of change capacity, not 20%. Protected time is set at today's level, so it is in both the baseline and the plan and does not change the formula.
7. **Budget on a range (from the second cycle; the first cycle follows 1.5).** Budget on the low value. Hold the gap to the central value as a ring-fenced hiring reserve: positions approved but not opened, including the product and design capacity that goes with them. Settle it at the half-year checkpoint by the rules in 1.5.
8. **Floors, from day one: a mandatory, recorded check at every reduction on whatever grounds, including not replacing a leaver.** Two are hard checks: a kept list of critical systems, each with at least two named people who know it, and on-call minimums. A reduction that would break one goes ahead only with a signed plan to restore cover. Verification capacity is judged by the rule of the light (1.3): waiting time for review not growing (year one, from the lead-time stage split, with fast-approval share as the quality lead's diagnostic); from year two the review measure. Planning defaults, not bars: junior intake continues, and work moves to stable teams, not people between teams.
9. **What must scale up.** Product, design and research capacity is its own planning line. If shipped change rises 10%, they need about 10% more capacity or an equal gain of their own. Signals from the lead-time stage split: waiting ready-for-dev shrinking toward zero means discovery is the limit; waiting for review growing means verification is.

**Deciding**

10. **A gain is hours, not people.** 10% is about four hours per person per week across all teams. It becomes plannable only as hires not made, contractors not renewed, leavers not replaced, or more roadmap. A position freed by a leaver is placed where the bottleneck is.
11. **Timing.** Decide annually with a half-year checkpoint; a hire takes 3–6 months plus ramp-up.
12. **Triggers agreed in advance.** The reserve opens if the light turns red or if AI cost or availability changes sharply.

**Honest accounting**

13. **Cost.** All-in AI cost, with sensitivity at 2x and 3x.
14. **Labels.** The result is hires avoided against a plan, not cash. Always show the alternative: extra roadmap at constant headcount, and which items slip in the low case.
15. **Proportion.** Expect a handful of positions per 100 engineers, not a restructuring.

**Worked example (all assumptions).** 100 engineers; 70 on change work and 30 on run-and-own, fixed with Finance. Product, design and research: 15 people. Roadmap choice: 10% more change work (77 units). Run-and-own growth factor 1.05, so it needs 31.5. Loaded cost 120k for every role. All-in AI cost 6k per engineer per year. Total change measured at low 6% / central 14%.

View A — hires avoided (plan without any gain: 108.5 engineers; both plans ship the same 77 units)

| Scenario | Gain | Engineers needed | Hires avoided | Avoided cost | AI cost | Net |
|---|---|---|---|---|---|---|
| Low | 6% | 104.1 | 4.4 | 0.52m | 0.62m | −0.10m |
| Central | 14% | 99.0 | 9.5 | 1.13m | 0.59m | +0.54m |

View B — constant 100 engineers (68.5 on change work)

| Scenario | Change capacity | Extra roadmap units | AI cost | AI cost per extra unit |
|---|---|---|---|---|
| No gain | 68.5 | 0 (8.5 units of the roadmap slip) | — | — |
| Low | 72.6 | 4.1 | 0.60m | 146k |
| Central | 78.1 | 9.6 | 0.60m | 63k |
| Central, AI cost 2x | 78.1 | 9.6 | 1.20m | 125k |

Reading:

- **Break-even: about 7% gain.** Below it, AI capacity costs more than hiring it. The sign of the net flips inside the measured range (−0.10m at low, +0.54m at central). That is why the budget uses the low value and a reserve.
- **Budget, first cycle (no number yet).** Commit 68.5 units, label 8.5 as stretch and name them. Reserve 8.5 engineer positions plus about 2 in product and design.
- **Budget, from the second cycle.** Budget 104 engineers. Hold the 5 positions between low and central as a reserve.
- **Implied gain.** Holding 100 engineers against 77 units assumes a gain of 12.4%. The central case delivers it with 1 unit to spare; in the low case 4.4 units slip, and the plan names which.
- **Product, design and research.** Every extra unit shipped needs about 26k of their capacity (15 people per 70 units), whether the unit comes from AI or from a hire. Cost of one extra unit, central case: 88k through AI against 146k through a hire. Low case: 172k through AI.
- **Bank or reinvest, central case, from 100 engineers.** Banking means delivering the "no gain" output with 8.4 fewer engineers (1.01m). Reinvesting delivers the next 9.6 units below the cut line, which also need about 2 more people in product and design (0.25m). Reinvest if Product's money range for those items lies above 1.26m.
- **Conservative on two counts:** AI cost is charged on all 100 engineers while the gain is counted on 70; and a hire arrives 3–6 months later and then ramps up.

---

# How this was reviewed

Eight independent reviewers each scored the full proposal out of 10 on the same scale every round (10 = adopt as it is and defend it; 9 = adopt with minor tweaks; 8 = one major gap; 7 = several major gaps). The target was an average of 9.1. Seven specialists reviewed rounds 1 to 4. A CEO then reviewed the round-4 version for what is realistic in a real company and scored it 7.0, which led to the year-one version. All eight reviewed rounds 5 and 6. No reviewer was down-weighted.

![Review score by round](img/scores.png)

| Reviewer | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 | Round 6 |
|---|---|---|---|---|---|---|
| Architect | 7.0 | 8.5 | 9.0 | 9.5 | 9.2 | 9.5 |
| Product manager | 7.0 | 8.5 | 9.3 | 9.5 | 9.2 | 9.5 |
| Quality engineer | 7.0 | 8.5 | 8.8 | 9.4 | 9.2 | 9.4 |
| Head of engineering | 6.5 | 7.8 | 8.6 | 9.2 | 9.0 | 9.4 |
| Productivity engineer | 6.5 | 8.2 | 8.8 | 9.3 | 9.2 | 9.4 |
| Agile coach | 6.5 | 8.3 | 9.0 | 9.4 | 9.2 | 9.3 |
| UX designer | 7.5 | 8.5 | 9.2 | 9.5 | 9.0 | 9.3 |
| CEO | | | | 7.0 (reviewed after the round) | 8.7 | 8.9 |
| **Average** | **6.86** | **8.33** | **8.96** | **9.40** (seven) | **9.09** | **9.34** |

**Where the specialists pulled in different directions, and how it was settled**

| Conflict | Settled by |
|---|---|
| The same data feeds team improvement and headcount (agile coach) versus "I need a number for the CFO" (head of engineering) | Charter signed first. The numbers size the organisation and never pick teams or people. |
| Weighted output index versus plain counts | Teams see plain counts. The index exists only at organisation level. |
| "No credit for rework" versus "do not hide rework" | Both. Defect fixes earn no credit, and gross, rework and net are shown side by side. |
| More guards for quality, architecture and UX versus fewer metrics | The budget counts measures, and each has an owner. Extras are optional and paid for by whoever wants them. |
| User value must block decisions (product, UX) versus "a poor hit rate does not mean capacity did not rise" (head of engineering) | Capacity and value are judged separately. Value decides what the gain may be used for. |
| Bank gains early versus damage shows late (architect, quality engineer) | Reversible decisions first. Irreversible ones need the full set, green for four quarters, on the lowest value seen. |
| Size on the AI share versus on what is delivered (product manager) | Size on total change. AI is judged by a break-even test. |
| Review depth must be guarded (quality engineer) versus "review time is not logged" (productivity engineer) | Fast-approval share. Elapsed time between request and approval is logged and is an upper bound on review time. |

**Where the CEO pushed back, and how it was settled against the specialists**

| CEO pushback | Specialists' concern | Settlement |
|---|---|---|
| 16 measures is too many; give me about eight for year one | Quality, architecture and UX guards must not be lost | Nine in year one, sixteen as the year-two target. Year one supports reversible decisions only, so thinner guards are acceptable. |
| A three-measure light, one plain rule | Lights must not be falsely green on noisy data | One public rule. The check against normal variation stays with the central group; "cannot tell yet" is shown. |
| The AI share will read "not measurable"; do not make it a headline | The brief asks for the AI effect | Break-even test as the headline. AI share shown as an indication. Three sentences on what it does and does not mean. |
| A staggered rollout will not happen | It is the only strong evidence | Kept as a one-off before a large spend decision. |
| Teams must not be paid on a number they produce | Teams need a stake and slack | The time teams keep today is protected and visible in planning. |
| I cannot sign "permanently" or a data veto | Teams need protection from misuse | Standard route stated; 18-month clause cleared by legal and board; breach handling follows the works agreement. |
| I need to plan before any number exists | No number, no cut | First-cycle rules: implied gain stated, roadmap committed at no-gain capacity, ring-fenced reserve. |
| Irreversible decisions are made on the P&L | Do not let productivity numbers trigger them | Said so. The framework is a check, not a trigger. |
| Floors cannot be an absolute bar on every reduction | Knowledge loss is not reversible in practice | Recorded check everywhere. Leaving a critical system with fewer than two people who know it needs a signed plan to restore cover. |

The document above is the version scored 9.34, plus the reviewers' last one-line fixes from round 6. Those final edits were not re-scored.

# Limits

- At 100–300 engineers the AI share may stay "not distinguishable from zero" for a long time. Sizing still works, because it rests on total change.
- In year one the light will often read "cannot tell yet". There will be pressure to read that as green.
- The value measures (outcomes, user tasks) are the weakest-measured part of the set.
- Everything depends on tracker data: mapping a year of history onto six item classes, and linking changes to deploys and incidents. The two-week readiness check exists to find that out before anything is promised.
- The hiring reserve, the no-ranking rule and protected time are promises. A paper design cannot show they will be kept when total change first disappoints or leadership changes.
- The reviewers were AI agents playing these roles, not people holding those jobs. Treat the scores as a stress test, not as sign-off from your own organisation.
- All figures in the examples are assumptions. No external benchmark was used to build the framework. A comparison with the knowledge base came afterwards and is kept separate in [kb-comparison.md](kb-comparison.md): it finds the starting assumptions of the example optimistic and the resulting gain range in line with measured figures.
