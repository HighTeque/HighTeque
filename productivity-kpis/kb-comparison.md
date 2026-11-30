# Comparison: the knowledge base versus the framework

The framework in [README.md](README.md) was built from first principles, without outside sources. This note compares it with what the knowledge base holds on engineering productivity, the effect of AI and capacity planning.

How it was done: the knowledge-base session answered a read-only request from its own digests on 30 November 2026. Nothing in the knowledge base was changed. Codes in brackets are its digest ids. I did not see the underlying sources, so every knowledge-base figure below is as that session reported it. Most of the measurement material comes from DX, a vendor of a measurement platform, and has no control group.

The framework itself was not changed by this comparison. Suggested changes are listed at the end.

## Bottom line

- **The logic matches.** Flow and bottleneck, quality as a guard, no pure AI number, team level only, rules agreed first: the knowledge base says the same.
- **The starting assumptions in our example look optimistic.** We assumed AI frees about 7 hours a week; the knowledge base has 3.6 to 6 hours, self-reported.
- **The bottom line of our example holds.** Our gain of 6% (low) to 14% (central) sits inside the knowledge base's measured middle half of 2 to 17%, around its median of 7.8%.
- **At that median, AI just pays for itself in our example,** and no more. If AI cost doubles, it does not.
- **The knowledge base warns against the very thing the brief asked for:** turning a gain into headcount. Our cautious version (hires avoided against a plan, low value, reversible decisions only) is in line with the warning; a headcount cut derived from a gain would not be.
- **The knowledge base cannot confirm the planning part.** It is thin on headcount planning, on noise at company size and on controlled trials.

## Our example figures against the knowledge base

![Framework assumptions against knowledge-base figures](img/kbrange.png)

| Assumption in our example | Knowledge base | How solid | What it means |
|---|---|---|---|
| Build, test and debug work is 55% of the week | Writing code is about 14% of the week, earlier research 11 to 18% [S377]. Coding is 25 to 50% of shipping a feature [S082] | Weak. Definitions differ; one thin study and one estimate | 55% is at the top end. A range of 25 to 50% is easier to defend |
| AI frees 18% of the week (7 hours) | 3.6 hours a week in 2025, about 6 in 2026 [S337, S371] | Self-report, large sample | Our figure is above even the 2026 self-report |
| Two thirds of the saving turns into shipped work | No support for two thirds. Commits up as much as 180% while releases rose 20 to 30% [S369]. Reported savings rose while the share of time on new work stayed flat [S335, S370] | One study, second-hand | My reading of these figures: anything from about a tenth to about three quarters, depending on the yardstick. It has to be measured |
| Realised gain 6% low, 14% central | Median PR throughput up 7.8%, mean 13%, middle half 2 to 17%, bottom tenth negative [S336] | Vendor data, 400+ companies, no control group | Our range brackets the median. Our central case is nearer the mean than the median |
| AI cost 6k per engineer per year, all-in | About 1,300 dollars per developer in one quarter of 2026, roughly 5k a year, up twentyfold in a year [S335] | Vendor chart, 500+ organisations | Today's level matches. The rise means our "2x" case is the likely next year, not a stress test |
| A gain under about 5% cannot be told from noise | No figure. A tenth of companies went down [S336] | Gap | Stays our assumption |

Two further findings the knowledge base holds, both in line with our caution about self-report: a small, disputed study found 16 experienced developers about 19% slower with AI while feeling 20% faster [S154], and a cited randomised trial found lower code comprehension with AI [S074].

Larger numbers also exist: complexity-weighted throughput up about 75% in four quarters across 500+ organisations, not attributed to AI [S335], and merged PRs per engineer up 43% in a year at another vendor, with no quality measure [S157]. These count activity, not shipped work, which is the difference our framework insists on.

## What the knowledge base's gains do to our worked example

![Net result in the worked example at different gains](img/kbnet.png)

| Gain in output per engineer | Where the figure comes from | Engineers needed | Hires avoided | Net per year |
|---|---|---|---|---|
| 2% | Knowledge base, lower quartile | 107.0 | 1.5 | −0.46m |
| 6% | Our low case | 104.1 | 4.4 | −0.10m |
| 7.8% | Knowledge base, median | 102.9 | 5.6 | +0.05m |
| 13% | Knowledge base, mean | 99.6 | 8.9 | +0.47m |
| 14% | Our central case | 99.0 | 9.5 | +0.54m |
| 17% | Knowledge base, upper quartile | 97.3 | 11.2 | +0.76m |

Same example as in the README: 100 engineers, roadmap growing 10%, 120k per person, 6k AI cost per engineer per year.

- Break-even is at about 7%. The knowledge base's median company sits almost exactly on it.
- With AI cost at 12k, break-even moves to about 15%, above both the median and the mean. Net at the median gain is then −0.57m.
- So on the knowledge base's own numbers, a typical company should not expect AI to pay for itself through headcount. The case for AI rests on what the extra capacity is used for.

## Which named sources are in this comparison

- **DX: yes, it is the main source.** Its figures are totals across its customers (400+ and 500+ companies), not case studies of named companies.
- **Named frameworks: yes, five.** The knowledge base holds DORA, SPACE, DevEx, DX Core 4 and DX's AI Measurement Framework [measurement-frameworks]. DORA is the research programme run by Google.
- **Google or any other named company: no.** The knowledge-base answer contained no company case. Studies are cited without names: 16 experienced developers [S154], more than 100,000 developers [S369], a survey of 58,000 developers [S337], and "another vendor" [S157].

A follow-up asking the knowledge-base session for named company examples was sent on 30 November 2026. Whatever it returns will be added here.

How our year-one measures line up with DORA's four key metrics. This mapping is from general knowledge, not from the knowledge base:

| DORA key metric | In our year-one set? |
|---|---|
| Deployment frequency | No. Suggested below |
| Lead time for changes | Yes: lead time, with a stage split |
| Change failure rate | Yes: part of the capacity light |
| Time to restore service | No. Close to the time-to-fix suggested below |

## Where they agree

- Faster coding helps only if coding is the bottleneck [coding-share, factory-throughput].
- Speed bought with later defects needs a quality guard [S369, S335].
- There is no AI-only number; compare by level of use [S337, S369].
- Team level only, no rankings, rules announced first [S340, S376].
- Lead time by stage, review load and all-in cost per unit of output are worth tracking [S365, S335, S157].
- The CEO reviewer's cut to a small year-one set: one or two metrics per layer, and most companies need no causal study [S369].
- Run-and-own headcount is set by operating a system, not by building it [S270].

## Where the knowledge base warns, and what I make of it

| Warning | Does it hit the framework? | What follows |
|---|---|---|
| Do not turn time saved into hours or FTE. Time shifts across the lifecycle and new work appears, such as reviewing AI code, so "share × use × saving" assumes things add up that do not [S369] | Partly. We use that equation only for "potential", which never enters a planning number, and we measure the realised gain directly. But we also print it as the core equation | Keep it as an explanation of why a headline claim shrinks. Do not let anyone compute a plan from it |
| Saved time does not convert by itself [S335, S370] | Yes, for the two-thirds figure. It is unsupported | Drop two thirds as a default. Measure it |
| "10% of 500 equals 50 engineers" is no longer held even by its authors [S336, S369]. Teams need not shrink [S011]. Close the review gap before cutting [S065] | No. We say the same: people needed = work ÷ (1 + gain), only change work scales, a gain is hours not people, review capacity is a floor, reductions are P&L decisions | Our FTE section is the cautious form of what the brief asked for. It should stay framed as hires avoided against a plan |
| Do not invent your own framework [S351] | Partly. Most of our nine year-one measures are standard ones. The invention is in the planning rules and the light. The source sells a framework, so its interest applies | Rename our measures to the standard names where they match, so numbers can be compared outside the company |
| Giving no credit for defect fixes hides where most AI use goes: maintenance and fixes [S349] | Yes. This is a blind spot. Our rule guards against counting rework as output, but it also makes AI's benefit on maintenance invisible | Keep no credit for sizing. Add time-to-fix as a visible measure so the benefit shows somewhere |
| Team comparisons are confounded: the heaviest AI users were already the top performers [S378] | Partly. We compare each team's change against its own past, which removes differences in level, and we label the result an "indication". Differences in trajectory remain | Keep the label. Never present the AI share as proof |

## In the knowledge base, missing in the framework

| Item | Worth adding? |
|---|---|
| Deployment frequency, as the test that work survives to production [S369] | Yes, in year one. It is machine data and we already need deploy data for change failure rate |
| Share of time on new work, as the test that savings are reinvested [S369] | Yes. It is the direct check on conversion, which is our weakest assumption |
| Survival of AI-written code after merge [S349]; PR size; review capacity against authoring capacity [S335] | Partly there as diagnostics (code rewritten within 30 days, change size, the year-two review measure). Review capacity against authoring capacity is the sharper form of our verification floor |
| The industry benchmark trend as a control [S366] | As a second "indication" for the AI share only. It depends on a vendor's data |
| Experience sampling [S344] | Already there in spirit: our volunteer tick-box sample for the potential gain |
| Survey items on maintainability and change confidence; cognitive debt [S362, S381] | Yes, one item: "I understand the code I change". It covers code nobody understands, which our pulse does not ask |
| Work AI made possible that nobody would have done [S354] | No new measure. It supports our point that hours saved cannot show value |
| Human interactions per PR as an automation index [S188] | Not now. Our year-two agent-delivered share is close |

## In the framework, missing in the knowledge base

- A capacity equation and a conversion ratio.
- A noise floor by company size.
- The headcount formula, the split between reversible and irreversible decisions, and break-even against hiring.
- First-budget-cycle rules: the implied gain, the roadmap committed at no-gain capacity, the ring-fenced reserve.
- Value measured as shares (coverage, hit rate). The knowledge base only says to put a success measure in every spec [S087].
- "Approved faster than a person could read it". The knowledge base has zero-review merges and a reading limit of about 450 lines an hour [S065, S142], which would give our fast-approval share its threshold.
- A charter with employee representatives, and security findings as a measure.

## How solid the knowledge-base evidence is

- Deep on DX's method: about 50 audited digests from 2024 to November 2026.
- Moderate on independent evidence: other vendors, and studies cited second-hand.
- Thin on headcount planning, on noise and on controlled trials.

So it can test our measures and our example figures, and it did. It cannot confirm or refute the planning rules.

## Suggested changes (not applied)

1. Replace the 55 / 80 / 40 illustration with ranges anchored in the knowledge-base figures, and drop two thirds as a default conversion.
2. Add deployment frequency to the year-one set.
3. Add share of time on new work as the test that savings are reinvested.
4. Add time-to-fix so AI's benefit on maintenance is visible.
5. Treat double AI cost as the base case for next year, not as a sensitivity.
6. Add one pulse item on understanding the code one changes.
7. Use about 450 lines an hour as the threshold for the fast-approval share.
8. Use standard names where our measures match standard ones.
