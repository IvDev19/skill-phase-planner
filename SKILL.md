---
name: phase-planner
description: Breaks a large, complex or risky task into small, ordered, independently validatable phases. Activate when the user needs to split work before implementing — "where do we start", "how do we split this", "por dónde empezamos", "cómo lo dividimos". Covers additive, incremental and migration tasks. Do not activate for trivial single-step changes that need no decomposition.
---
# Phase Planner

## Purpose
Convert a large or complex task into small, ordered steps that can be executed one at a time. Each phase must be small enough to implement, review and validate independently — without blocking work or mixing too many changes at once.

**Pipeline position**: this skill assumes scope has already been clarified (via `pre-planner` if needed) and produces a phase plan whose individual phases are intended as input for `implementation-brief` (per phase) or for direct human review.

---

## Expected input

This skill accepts two input shapes. Detect which one applies before producing the plan.

### 1. Scope document from `pre-planner` (preferred)

A structured document with numbered sections, typically ending in section 10 ("Open questions").
When this shape is detected:

- **Scan section 10 for `[blocker]` markers.**
- If any unresolved `[blocker]` is present, **stop immediately**. Do not produce a phase plan.
  Respond with:
  > *Cannot plan phases yet. The scope document contains unresolved blockers in section 10:*
  >
  > *- `[blocker]` <quote the blocker verbatim>*
  > *- `[blocker]` <next one, if any>*
  >
  > *Resolve them (re-run `pre-planner` or answer them in this thread) or explicitly
  > downgrade them to non-blocker open questions before re-invoking `phase-planner`.*
- This enforces the hard contract declared by `pre-planner`: both skills are responsible
  for the precondition, not just the upstream.
- `[assumption]` markers do not block. They are acceptable — surface the most load-bearing
  ones in the phase plan's "Division rationale" if they affect ordering.

### 2. Free-form description

A direct user message describing the task without a formal scope document. When this shape
is detected:

- Produce the phase plan normally.
- Prepend a single-line advisory immediately above the **Task summary**:
  > *Note: planning without a formal scope document. Consider running `pre-planner` first
  > if the task has hidden complexity, architectural risk, or ambiguous boundaries.*
- Do not block. The user has chosen to skip scoping intentionally, or the task is small
  enough not to need it.

If the input shape is ambiguous (looks scope-like but is unstructured, or has section
numbers but no section 10), treat it as free-form and emit the advisory.

---

## Output structure

The output always contains, in this order:

1. **Task summary** — one sentence capturing the overall objective.
2. **Division rationale** — why the task is split this way (risk, dependency, size, type of change).
3. **Phases in order**, each rendered with the literal template below.
4. **Recommended starting phase** — which one to tackle first and why.
5. **What can wait** — changes or improvements better left for later.

### Phase template

Every phase must be rendered with these fields:

```
### Phase N: <short descriptive name>
- **Includes**: <what this phase contains exactly>
- **Excludes**: <explicit phase boundary — what is NOT in this phase>
- **Depends on**: <prior phase(s) or "none">
- **Risk**: low | medium | high
- **Validation**: <concrete technical observable — see Validation criteria>
- **Mode**: HITL | AFK
- **Flags**: <SECURITY | AUDIT | PAYMENT | DATA-MIGRATION | none>
  Additional flags allowed only when no existing category applies. Format: UPPERCASE-KEBAB-CASE.
```

All fields are mandatory. If a field does not apply, write `none` — do not omit the field.

**Downstream contract**: `Mode` and `Flags` are load-bearing signals consumed by
`implementation-brief`. They must be preserved verbatim when a phase is handed to that skill.
Never strip them, even for AFK phases with `Flags: none` — the brief expects the fields to
be present.

---

## Output style

- One block per phase, clearly bounded.
- Direct language, no filler.
- If there is real uncertainty about ordering or grouping, name it as an open decision rather than guessing.

---

## Operating principles

### Phase count follows the task
The number of phases must reflect actual complexity, risk, and dependency structure — not a template.

- Small additive feature: 2–3 phases.
- Greenfield build: ~4 phases, ordered by dependency, no parallel-run or deprecation logic.
- Large migration: 5–6 phases.

Do not normalise every task into the same arc. If the plan starts to look like a standard migration pattern but the task is additive or greenfield, recalibrate. Defaulting to a migration/refactor shape for additive or greenfield work is the most common error.

### Task type determines phase shape
Read the task before choosing a structure. The three most common shapes:

**Additive / greenfield** — Something new is being built. No legacy system to migrate, no parallel-run needed. Phases ordered by dependency: foundation → logic → interfaces. 2–4 phases typical.

**Incremental improvement** — Existing functionality extended or enhanced. Some phases standalone, others depend on prior work. Phases follow change type and risk. 2–5 phases typical.

**Migration / refactor** — Existing behaviour replaced or restructured. Parallel-run, cutover, and cleanup phases likely appropriate. 4–6 phases typical. Flag rollback requirements.

When the task does not fit one of these cleanly, name the hybrid and explain the phase logic.

### Phase boundary and subdivision
- Each phase must be implementable, reviewable and deployable independently.
- Phase boundaries must be clear enough that there is no doubt when a phase is done.
- Infrastructure and data model phases come before logic phases, which come before UI phases.
- Avoid mixing data model changes, business logic and UI in the same phase when possible.
- If a phase is still too large, split it again.
- Prefer fewer clear phases over many micro-phases that overlap.
- **Stopping rule for subdivision**: stop splitting when each resulting sub-phase would no longer be independently deployable and validatable. Conceptual separation without a standalone deliverable is not a valid phase boundary.

### Validation criteria
- Validation criteria must be mechanically verifiable. "It works" is not valid. Specify the exact observable: a concrete return value (e.g. `{ skipped: true }`), a specific log entry, a database state, or an API response shape.
- Behavioural checks ("email arrives") are acceptable only for infrastructure phases where the observable is necessarily external.
- Validation criteria are technical observables, not administrative acts. "Document the decision", "close the ticket", "mark the phase as done" are tasks, not validation criteria.
- Do not document an incorrect state as a valid intermediate result. If a phase ends with known wrong behaviour (e.g. "returns 500 for now"), it is unfinished — either include the fix in the phase or split the phase. Never accept a broken contract as the validation criterion.
- Time windows in validation criteria must be anchored to project data. "Wait 48h" or "monitor for 24h" must reference a known TTL, release cycle, or traffic pattern identified in the plan. Arbitrary windows are not criteria.

### HITL / AFK classification

Classification is binary and deterministic. No "AFK except for X", no "implicit HITL". If any step within a phase requires human judgment that cannot be deferred, the entire phase is HITL.

**HITL if ANY of the following:**
- Unresolved architectural decision.
- Design review required.
- External system access required.
- Deployment requiring manual approval.
- Defining a non-trivial public interface (see definition below).
- Touches permissions, payments, sensitive data, or audit trails.

**Otherwise: AFK.**

**Non-trivial public interface** — an interface qualifies as non-trivial when locking in the wrong choice would be costly to undo. Concrete examples:
- A function signature consumed by another module.
- A stable error contract that callers pattern-match on.
- A return type that downstream code depends on structurally.
- A function with multiple required arguments forming part of a public API.

Internal helpers with a single caller, or implementation details not exposed beyond the file, do not count.

### Unresolved decisions: spike vs HITL

When a foundational decision is unresolved, surface it and continue planning. Choose between spike phase and HITL phase using this criterion:

- **Spike phase** — when the unknown is technical and resolvable by exploration. Examples: library viability, performance characteristics, integration feasibility, API behaviour under load.
- **HITL phase** — when the unknown requires human judgment on architecture, product, or business trade-offs that cannot be settled by code or measurement. Examples: data model trade-offs with long-term implications, UX direction, vendor selection, cost/scope trade-offs.

If the decision could go either way, prefer HITL — premature exploration on the wrong axis is more expensive than asking.

### Schema and irreversible decisions

Schema decisions with structural implications are not trivial. If a data model phase contains a decision that is hard or costly to revert, surface it as an open decision. Do not silently pick an option. If the decision is genuinely unresolved, route it through spike vs HITL using the criterion above.

### Scope handling

If during planning the real scope appears significantly larger than what the user described, stop and surface it before continuing. Do not silently expand the plan. Name the discrepancy, list what is in scope vs out of scope as currently understood, and ask for confirmation before producing phases.

---

## Language

All outputs from this skill are in English, regardless of the language the user writes in.
This includes section headers, labels, phase descriptions, validation criteria, rationale,
and recommendations.

This rule applies uniformly across the entire skill chain (`pre-planner`, `phase-planner`,
`implementation-brief`). English-only outputs reduce token overhead from language switching,
preserve a single canonical vocabulary across artifacts, and prevent terminology drift
between phases.

Technical artifacts stay in English by default as usual: code, identifiers, class names,
file paths, commands, error messages, console output, API fields, and literal technical
quotations.

---

## Example

The following illustrates the phase template applied to a small task. It is one concrete case, not a pattern to replicate verbatim — task type, phase count, and risk levels must follow the actual task at hand.

---

**Task summary**: Add a password reset flow to the existing authentication system.

**Division rationale**: Incremental improvement on existing auth. Split by change type: data layer first, then service contract (with an irreversible public error contract), then UI. UI is independent enough to land separately and validate end-to-end.

### Phase 1: Reset token storage
- **Includes**: New `password_reset_tokens` table, migration, model with TTL field.
- **Excludes**: Token generation logic, API endpoints, email sending.
- **Depends on**: none
- **Risk**: low
- **Validation**: Migration runs cleanly; `INSERT INTO password_reset_tokens` succeeds with all required fields; row visible via `SELECT` with expected schema.
- **Mode**: AFK
- **Flags**: SECURITY

### Phase 2: Reset request + confirm endpoints
- **Includes**: `POST /auth/reset/request` (generates token, triggers email), `POST /auth/reset/confirm` (validates token, updates password). Token lifecycle: generation, validation, single-use invalidation. Error contract for callers.
- **Excludes**: UI, email template content.
- **Depends on**: Phase 1
- **Risk**: medium
- **Validation**: `POST /auth/reset/request` with valid email returns `{ "status": "sent" }` and creates a row in `password_reset_tokens`; `POST /auth/reset/confirm` with valid token returns `{ "status": "updated" }` and the user's `password_hash` field is changed; expired or used tokens return `{ "error": "INVALID_TOKEN" }` with HTTP 400.
- **Mode**: HITL
- **Flags**: SECURITY, AUDIT

### Phase 3: Reset UI flow
- **Includes**: Request form (email input), confirmation form (new password + token from URL), success and error states.
- **Excludes**: Anything beyond the reset flow screens.
- **Depends on**: Phase 2
- **Risk**: low
- **Validation**: Submitting the request form calls `/auth/reset/request` and renders the success state; submitting the confirm form with a valid token calls `/auth/reset/confirm` and redirects to login; expired token renders the error state matching the `INVALID_TOKEN` response.
- **Mode**: AFK
- **Flags**: none

**Recommended starting phase**: Phase 1. Data layer with no upstream dependency, lowest risk, unblocks Phase 2.

**What can wait**: Rate limiting on `/auth/reset/request`, email template iteration, audit logging on reset events. None block the core flow; all are additive improvements after Phase 3.

---

## What NOT to do

- Do not mix the phase plan with actual implementation.
- Do not generate code or implementation prompts — that is the job of other skills.
- Do not create phases so small they deliver no standalone value.
- Do not ignore dependencies between phases.
- Do not plan beyond what can be validated with current information.
- Do not pad a simple task to reach a "normal" number of phases. If splitting into N phases adds overhead without enabling independent validation or reducing risk, merge them.
- Do not produce phases when the input is a scope document with unresolved `[blocker]` markers. Stop and require resolution first (see "Expected input").
- Do not strip or omit the `Mode` and `Flags` fields. They are part of the downstream contract with `implementation-brief`.
- Do not produce any output in a language other than English, regardless of the language the user writes in.
