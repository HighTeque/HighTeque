# Design Target 2 — The Team Operating Model

*How should teams operate the SDLC in the age of AI — and how does that model stay
current when the ground shifts every few months?*

## A versioned model, not a fixed framework

Any collaboration framework designed in 2026 is partially wrong by 2027. So the
deliverable is not "the new operating model" — it is the **mechanism that keeps
rewriting the operating model**, plus its current output.

Concretely: the operating model is a **versioned artifact** — "Operating Model v1.0" —
with releases, changelogs and deprecations, like software. That single move makes
"AI-native is a rate, not a state" tangible for 250 people: they can *see* the org
updating itself.

## The adaptation engine

The loop that maintains the operating model:

1. **Sense** — what are teams actually trying? What did the model/agent landscape just
   change?
2. **Experiment** — bounded pilots with real teams on real work, not lab demos.
3. **Evaluate** — against outcome metrics, not enthusiasm.
4. **Standardize** — fold what works into the next operating-model release.
5. **Retire** — kill practices that new capabilities made obsolete. The step everyone
   forgets; skipping it accumulates practice-debt.

Failure modes to design against:

- The loop becomes **governance theater** (meetings about AI instead of changed work).
- **Perpetual-pilot syndrome** — experiments that never standardize.
- **Standardization without retirement** — the operating model only ever grows.
- **Unresourced slack** — delivery pressure eats experimentation time first. The loop
  must have explicit capacity (people, hours, air cover) or it stops within two quarters.

## Value-stream economics: what the model must answer

When code generation gets cheap, the constraint moves — twice.

**First move: verification becomes the bottleneck.**

> **Our AI-leverage ceiling equals our verification capacity.**

Verification must shift from humans reading every line to systems: test infrastructure,
evals, staged rollouts, agents checking agents. Investment in test infrastructure is
literally the rate limiter on how much AI the org can safely absorb — doubly so with
client-data sensitivity, where unreviewed AI output near client deliverables is the
nightmare scenario.

**Second move: the constraint goes upstream.** If building speeds up 2–5x in pockets,
product decisions, discovery and prioritization can't feed the machine fast enough.
Expect and design for:

- **Prototype-driven discovery** — PMs and UX shipping working prototypes as the
  communication artifact instead of specs.
- **Changed portfolio logic** — at a fraction of the build cost, building three
  throwaway variants and picking one becomes rational; sunk-cost instincts calibrated to
  expensive code become actively wrong.

**The instrument panel: queues.** Rebalancing shows up as queues, in a predictable
order — code-review queues and QA cycles first, then PM decision latency, then discovery
quality. Where a queue forms, the value stream hasn't rebalanced yet. Watch the queues,
not the usage dashboards.

## Org design: change structure as a conclusion, not a premise

No preemptive reorg. Instead:

- **Agent-native pods as experiments** — 3–5 people with heavy agent leverage and
  reshaped roles, run *inside* the adaptation engine. The org chart changes as a
  conclusion of what the pods prove, not as an opening move.
- **Structural permission to reshape** — teams may shrink or recompose as their leverage
  grows, without it being read as failure or headcount threat.
- **Roles defined by accountability, not activity.** PM accountable for value decisions,
  engineering for technical integrity, UX for experience quality, QA for verification
  systems. Activities can then migrate freely across role boundaries (a PM prototyping,
  an engineer generating design variants) without identity collapse.
- **QA's evolution is strategic, not defensive**: from executing tests to *owning the
  verification infrastructure* — per the economics above, arguably the most important
  role in the building.

## Open questions

- What is the right release cadence for the operating model — quarterly? Event-driven on
  capability shifts?
- Who owns the adaptation engine — a small enablement core with rotating practitioners
  from teams? How much capacity is "explicitly resourced slack" in practice?
- What outcome metrics does "evaluate" use, and how do we avoid vanity metrics
  (acceptance rates, token counts) becoming proxies?
- What do the first two agent-native pod experiments look like, and which teams volunteer?
