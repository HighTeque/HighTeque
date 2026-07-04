# Open Design Questions — Experiment Backlog

Each question is phrased so that a bounded experiment inside the adaptation engine could
answer it. This list is the engine's fuel; it should never be empty.

## Foundation — removing what blocks pull

1. **What are the top three frictions/fears that keep the median engineer from using the
   rolled-out tools daily?** → Answerable by ~10 structured interviews plus usage data;
   likely candidates: unclear data rules, fear of looking slow while learning, no time.
2. **Does publishing a crisp what-may-touch-which-tool rule measurably increase usage?**
   → Ship the rule to half the teams first; compare adoption movement.
3. **What makes power-user practice visible enough to be copied?** → Pilot two formats
   (recorded real sessions vs. written walkthroughs) and track which produces imitation.

## Context infrastructure

4. **Does the minimum viable context set (CLAUDE.md + ADR log + glossary + test
   conventions) measurably improve agent output quality in a real team?** → Equip two
   teams, compare rework/review effort before and after.
5. **Can agents maintain their own context with human curation only?** → One team runs
   "agent updates the docs, human reviews" for a quarter; measure rot.
6. **Which single org system, made agent-reachable (MCP), yields the biggest leverage —
   Jira, Confluence, or the design system?** → Prototype one connection, measure usage.

## Operating model & value stream

7. **Where do queues actually form first in our teams when AI leverage rises — review,
   QA, or PM decisions?** → Instrument two high-usage teams; the answer sets investment
   priority.
8. **Does an agent-native pod (3–5 people, reshaped roles) outperform a classic team on
   a comparable slice of work?** → One volunteer pod, one quarter, honest metrics.
9. **What verification investment (tests, evals, staged rollout) unlocks the most
   additional safe AI leverage per euro?** → Start where queue data from #7 points.
10. **What is the right operating-model release cadence — quarterly or event-driven?**
    → Run two releases and observe whether teams track them.

## Proficiency journey

11. **What is the smallest intervention that reliably moves a team one journey stage?**
    → Candidates: embedded pairing weeks, team working agreements, shared asset sprints;
    test on three teams.
12. **Do deliberate "manual reps" for juniors preserve judgment formation without
    sacrificing their agent-native advantage?** → Co-design with one team that has
    juniors; review after two quarters.
13. **Can we detect journey progress from work artifacts (assets created, review
    patterns) instead of self-assessment?** → Prototype on volunteer teams only —
    measurement here can easily turn performative or surveillant.

## Meta

14. **Is the adaptation engine itself running?** → Health check every release: did we
    sense, experiment, evaluate, standardize — and did we *retire* anything? An engine
    that only adds is already failing.
