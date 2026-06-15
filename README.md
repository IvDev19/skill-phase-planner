# skill-phase-planner

Breaks a large, complex or risky task into small, ordered, independently validatable phases.

## Intro

`phase-planner` converts a large or complex task into a sequence of phases that can each be implemented, reviewed, and validated independently. It sits in the middle of the `pre-planner → phase-planner → implementation-brief` skill chain: it consumes either a scope document from `pre-planner` or a free-form task description, and produces a phase plan whose individual phases are intended as input for `implementation-brief`.

## How it works

The skill starts by detecting the input shape. If it receives a scope document from `pre-planner`, it checks for unresolved `[blocker]` markers and stops if any are found. It then determines the task type — additive/greenfield, incremental improvement, or migration/refactor — and produces a phase plan in order: task summary, division rationale, phases with a standardised template, a recommended starting phase, and what can wait. Each phase carries `Mode` (HITL/AFK) and `Flags` (SECURITY, AUDIT, PAYMENT, DATA-MIGRATION) as load-bearing signals for `implementation-brief`.

## Usage

```
/phase-planner
```

Pass the task description or scope document from `/pre-planner` in the conversation. If the scope document contains unresolved `[blocker]` markers in section 10, the skill stops and requires resolution before producing a plan.

## Files in this repo

| File | Purpose |
|------|---------|
| `SKILL.md` | Skill definition, phase template, operating principles, and HITL/AFK classification rules |

## Install

Clone this repo into a `claude-skills` library under `skills/phase-planner/`, then run the library's sync step to publish the `/phase-planner` command.
