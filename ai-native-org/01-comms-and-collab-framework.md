# Design Target 1 — Comms & Collaboration in the Age of AI

*How do best practices, decisions and context flow through a 250-person org when agents
are part of the workforce?*

## The core shift

**Code becomes regenerable; context becomes the asset.** The "why", the constraints, the
domain rules — that is what agents cannot invent, and it is exactly what we currently
store in Slack threads, meeting rooms and people's heads.

From this follows the single most consequential idea for our comms framework:

> **Every act of communication now has a second audience: agents.**

A decision made verbally in a meeting is invisible to agents. The same decision written
in a structured, findable place multiplies — every agent session in every team can build
on it. The exchange rate between "say it" and "write it down properly" has fundamentally
changed. As an operating principle, deliberately provocative:

> **A decision doesn't exist until it is machine-legible.**

The classic objection — "we don't have time to document" — inverts in the age of AI:
agents write and maintain most of the context; humans curate it.

## Context as code: four layers

Context has to be treated like code — versioned, reviewed, owned — because context rots
faster than code.

| Layer | What it is | Examples |
|-------|-----------|----------|
| **Repo-level agent context** | What an agent needs to work well in one codebase | `CLAUDE.md`, conventions, ADRs, test strategy |
| **Org-level knowledge access** | Making org knowledge reachable by agents | MCP connections into Jira/Confluence/design system, domain glossaries |
| **Reusable action assets** | Shared, *owned* building blocks of agent work | Skills, prompts, slash commands, agent definitions |
| **Feedback layer** | How agent failures improve the context | "The agent got this wrong → fix the context, not just the output" |

Working hypothesis for the **minimum viable context set per team** (smallest set that
yields the biggest agent-leverage delta):

1. A maintained `CLAUDE.md` (or equivalent)
2. An ADR log (decisions with their why)
3. A domain glossary
4. Written test conventions

## Best-practice flow without a top-15% program

Skill inequality compounds: power users accelerate away, the gap widens, the middle
disengages. A framework built as "best practices flow downhill from power users" silently
becomes a program *for* the top 15%. Design counterweights:

- **Design for the median person's Tuesday**, not for the frontier. Every practice we
  standardize must survive the question: does this work for a normal person on a normal
  day under delivery pressure?
- **Make excellence legible, not just available.** The blocker is rarely missing
  material; it is that nobody *sees* how the best people actually work. Formats that show
  real work (session recordings, annotated transcripts, "how I built X" walkthroughs)
  beat abstract guidelines.
- **Practices travel as assets, not as advice.** A best practice that ships as a skill,
  a template or a `CLAUDE.md` section gets adopted; one that ships as a slide does not.

## Design principles for the framework (v0)

1. Written, structured and findable beats verbal and ephemeral — because of the second
   audience.
2. Every context artifact has an owner; unowned context is scheduled rot.
3. Agents produce documentation; humans curate it.
4. Best practices ship as usable assets with a named maintainer.
5. Optimize for the median adopter; let the frontier run ahead in sanctioned experiments
   (see [operating model](02-team-operating-model.md)).

## Open questions

- What is the actual minimum viable context set — does the 4-item hypothesis survive
  contact with three real teams?
- Which of our current meetings deserve to become documents, and which documents deserve
  to become nothing?
- How do we make cross-team context discoverable without building a graveyard wiki 2.0?
- Where does client-data sensitivity constrain what may flow into shared context, and
  how do we make that boundary crisp enough that nobody has to guess?
