---
name: auto-architect-greenfield
description: STUB — not yet written; do not invoke. Will cover planning and executing new work in an existing project (a roadmap phase or a new feature, including new behavior threaded through existing code) through the architect/executor model.
---

# auto-architect-greenfield — STUB

This skill has not been written. This file records its intended scope and
the design points already settled, so the real version starts from them.

## Intended scope

Plan and build new work in an existing project: one roadmap phase, or one
new feature. This includes new behavior threaded through existing code, not
only untouched areas. The architect plans against the project's contract
docs and drives subagent executors, as in `auto-architect-refactor`.

## Boundaries with the other skills

- **After `auto-architect-initialize`.** That skill ends with build-ready
  contract docs and validated spike findings. Each roadmap phase it produces
  is one run of this skill.
- **Before or instead of `auto-architect-refactor`.** If the new work needs
  existing code restructured first, that restructuring is a refactor run.
  The rule for where that line falls is not yet defined.
- **Not for small work.** Bug fixes, polish, and small changes need no
  skill.

## Settled so far

- Its planning stage may amend the contract docs. Revising a contract
  mid-project belongs here when the change is local to the work, and to the
  refactor skill when it is structural.
- There is no existing behavior to freeze. The contract docs and the
  roadmap phase's gate take the place the frozen boundary has in the
  refactor skill.
- When the phase is a project's foundation, the architect checks the
  cross-cutting conventions it sets (schema tooling, identifier format,
  time handling) against the contract docs before later phases build on
  them.

## Open

- How much of the refactor skill carries over unchanged: the plan doc as
  source of truth, the escalation policy, the branch model, the executor
  guide, the verification guide, `HARNESS.md`.
- How a phase is sliced into executor-sized units, and how slices are
  verified when there is no prior behavior to compare against.
- The handover rule to `auto-architect-refactor`.
