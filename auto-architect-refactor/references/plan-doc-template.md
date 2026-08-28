# Plan document template

The plan doc is the single source of truth for the whole change. It must be a
**complete handoff document**: a fresh session given only this doc + the repo
can continue the work. Write it for that reader, not for the user who already
knows the context. It lives on the feature branch and is updated as part of
each phase merge.

Adapt the skeleton below to the change — sections that don't apply get
dropped, not filled with filler. What never gets dropped: the execution model
(with the harness roster), the branch model, the status log, the escalation
log, the frozen boundary, and the rollback story.

## Skeleton

```markdown
# <Change name> — Plan

> One-paragraph summary: what this changes and why.
> Status line: DRAFT / APPROVED / IN PROGRESS — pointer to the Status log.
> Pointers to companion docs (architecture refs, prior related plans).

## Execution model
- Autonomous architect/executor split: the standing architect conversation
  owns sequencing, decisions, executor dispatch, verification, and phase
  merges; work happens in subagent executors dispatched from self-contained
  prompts, strictly one at a time. This doc — not any conversation — is the
  source of truth; executors read it first and update the Status log.
- Confirmed harness roster (copied from the skill's HARNESS.md at kickoff):
  which agents/models serve the `mechanical` / `strong` executor tiers and
  the `sweep` / `vision` verification helpers; whether executors are
  resumable; whether they share the working tree or push remotely.
- Escalation policy: the architect self-approves dispatch, corrections,
  tactical swaps within plan intent, pilot review, and phase merges; it
  escalates to the developer anything that would contradict a recorded
  ruling, weaken a promised guarantee, move the frozen boundary, change the
  branch/PR structure, amend a specified approach, or merge to main early.
  Rulings land in the Escalation log.
- User-owned steps, named explicitly: plan approval, ops tasks (env vars,
  credentials, installs, prod), the final PR review + merge, the end-of-plan
  manual acceptance pass, any harness setup.
- Executors do not deviate silently: anything contradicting the plan is
  logged in the Status log Notes for architect review. Pre-existing bugs are
  logged under "Known pre-existing defects", never fixed inline.
- Verification is evidence-based: a checkpoint is done when its definition of
  done is demonstrable from artifacts on the branch, independent of any
  agent's self-report.

## Branch model / packaging
- Feature branch `<feature>` cut from main at implementation start; this doc
  lives on it.
- One phase branch per phase (`<feature>-p1`, `-p2`, …), cut from the feature
  branch after the previous phase merges. Executors commit there; the
  executor completing a phase pushes the branch and opens a PR targeting the
  feature branch (never main). Only the architect merges phase PRs (merge
  commit, no squash), after verification — the phase PRs are the per-phase
  record.
- Architect merges main into the feature branch at quiet phase boundaries.
- Final delivery: ONE PR `<feature>` → main with a phase-by-phase review
  guide; the developer reviews and merges. Note whether an early draft PR is
  kept open for visibility.
- Early merge to main only via the pre-agreed exception recorded here (e.g.
  prod soak after phase N), if any — otherwise never.
- Commits are the units of work: one commit = one domain / coherent piece,
  named accordingly. Only architect-verified checkpoints (phase-branch heads
  at merge time) must be green (full gates) and cleanly revertible;
  intermediate commits should build but don't need every gate. State
  explicitly which checkpoints are gated.
- Executor mapping: which phases run as one executor vs. split at reasoning
  boundaries (and where any pilot-review gate falls).

## Goal / Non-goals
- Non-goals prevent scope creep. Typical entries: the frozen boundary ("no
  storage-format change"), "no UI rewrite bundled in", "no behavior changes —
  intentional fixes ship separately".

## Why (evidence)
- The cited, quantified findings from investigation. Include any live bug
  that demonstrates the problem class.

## Invariants (hold at every checkpoint)
- The frozen boundary, stated precisely, + how it's mechanically verified.
- Ownership rules (e.g. "every field lives in exactly one system at any
  commit"), monotonicity ("every phase merged strictly shrinks the
  problem"), revertibility.

## Verification machinery
- The mechanical checks, each matched to what it can actually verify: golden
  fixtures pinning current behavior (bugs included); compile-time
  exhaustiveness/partition checks; runtime differential comparisons where
  state ownership moves; closure invariants. Note which windows each covers.
- Where browser smoke checks (vision helper) apply, and the rule that real
  tests are preferred wherever reasonable.
- Recovery nets that exist independently (backups, version history) and any
  ops prerequisites (who runs the backup, when).

## Work breakdown
- Phase tables: per unit — scope, exit criterion. Default shape: harness
  first, rising order of risk, deletions last — but the ordering is the
  architect's judgment call (fail-fast on a hinge risk can beat rising
  order); state the chosen order's rationale. Where a repeatable recipe will
  be mass-produced, mark the pilot unit explicitly: "architect reviews this
  before the executor proceeds". Changes without such a recipe skip the
  pilot — don't invent one to fit the template.
- The hard-parts inventory: cross-cutting writers, import/merge paths,
  key-dispatched code — each with its handling strategy. Where a hard part
  is a *protocol* rather than a collection of functions — for example
  stateful/concurrent/transactional work — the plan specifies it as one
  system up front (legal states, ownership, lock order, idempotency
  identity) instead of letting executors discover it correction-by-
  correction; the architect judges per-situation which hard parts need
  this. This section is where plans fail; be exhaustive here and terse
  elsewhere.
- Open placement/ownership questions, flagged for ruling during execution.

## Per-unit checklist (the recipe)
- The steps every unit repeats, written once. Include the greps/tests that
  define "consumers fully switched" and "deleted from all legacy copies".

## Rollback playbook
- Per-unit revert; unmerged phase branches are simply discarded; what happens
  when a validation window flags a problem (fix and re-validate, slip to next
  batch — no user exposure); catastrophic recovery (the backup).

## Known pre-existing defects (fix separately, never inside this work)
- Grows during execution. Each entry: precise characterization, where it's
  tracked, any suppression applied (with "remove when fixed" markers).

## Status log
- One row per work unit: | Phase | Unit | Scope | Status | Date | Branch/PR link | Executor (tier · corrections) | Notes |
- Statuses: todo / in progress / in review / merged-to-feature / blocked / slipped.
- Executor column records which tier ran the unit and how many correction
  rounds it took (e.g. `mechanical · 2`) — the architect fills it at
  verification time. This is the calibration data for later tier choices and
  for a successor architect.
- Notes column carries deviations, decisions, and discoveries — executors
  write real notes, not just "done".

## Escalation log
- One row per escalation: | Date | Trigger | What was asked | Ruling | Consequences |
- This replaces the visibility the developer would have had seeing every
  executor handoff — every stop-and-ask and its outcome is recorded here,
  with attribution.

## Architect journal
- Append-only notes by the architect: verification lessons (the specific way
  a report proved wrong and the check that caught it), executor failure
  patterns observed on this project, cautionary tales from the architect's
  own fixes. When correction rounds pile up on a unit, note whether the
  cause was prompt gaps or tier misfit — that's what should change for the
  next dispatch. This is what keeps handoff prompts lean — a successor reads
  it to inherit calibration, not just state.
```

## Writing notes

- **Sizing honesty**: estimate phases/commits/calendar and name the
  bottleneck (usually validation windows, where they apply). Soak/validation
  windows are conditional on the project actually needing them — real users
  or real data at stake; an early-stage app in dev used by no one doesn't.
  Where they do apply, say whether they can run concurrently with later
  phases instead of sequentially — it's typically the biggest calendar-time
  lever.
- **Decisions carry rationale**: record not just "we chose X" but the
  requirements-based reasoning, so a future architect doesn't relitigate.
- **Standing user rulings** (deferred bugs, relaxed requirements, the early-
  merge exception if any) go in the doc with attribution — they must survive
  conversation handoffs.
