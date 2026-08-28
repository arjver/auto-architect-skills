# Plan document template

The plan doc is the single source of truth for the whole change. It must be a
**complete handoff document**: a fresh session given only this doc + the repo can
continue the work. Write it for that reader, not for the user who already knows
the context.

Adapt the skeleton below to the change — sections that don't apply (e.g. a soak
window for a low-risk refactor) get dropped, not filled with filler. What never
gets dropped: the execution model, the status log, the frozen boundary, and the
rollback story.

## Skeleton

```markdown
# <Change name> — Plan

> One-paragraph summary: what this changes and why.
> Status line: DRAFT / APPROVED / IN PROGRESS — pointer to the Status log.
> Pointers to companion docs (architecture refs, prior related plans).

## Execution model
- Architect/executor split: standing architect conversation owns sequencing,
  decisions, verification; work happens in fresh executor sessions from
  self-contained prompts. This doc — not any conversation — is the source of
  truth; executor sessions read it first and update the Status log.
- Executors do not deviate silently: anything contradicting the plan is logged
  in the Status log Notes for architect review. Pre-existing bugs discovered
  mid-work are logged under "Known pre-existing defects", never fixed inline.
- Verification is evidence-based: a checkpoint is done when its definition of
  done is demonstrable from artifacts on the branch, independent of the
  executor's self-report.

## PR / commit packaging
- Table: one row per PR (generally one per phase) — contents, gate to merge.
- Commits are the units of work: one commit = one domain / coherent piece,
  named accordingly.
- Only ARCHITECT-VERIFIED CHECKPOINTS must be green (full gates) and cleanly
  revertible: PR heads and any commit the architect signs off on mid-PR.
  Intermediate commits should build but don't all need every gate — demanding
  that wastes executor effort. State explicitly which checkpoints are gated.
- Note the merge strategy if commit-level revert matters (no squash).
- Session mapping: which phases run as one executor session vs. split (and
  where the split/review gate falls). PR mechanics: the phase's executor
  pushes the branch and opens the PR; architect verifies before merge; the
  merge and any ops gates are the user's.

## Goal / Non-goals
- Non-goals prevent scope creep. Typical entries: the frozen boundary ("no
  storage-format change"), "no UI rewrite bundled in", "no behavior changes —
  intentional fixes ship separately".

## Why (evidence)
- The cited, quantified findings from investigation. Include any live bug that
  demonstrates the problem class — it justifies the work better than argument.

## Invariants (hold at every checkpoint)
- The frozen boundary, stated precisely, + how it's mechanically verified.
- Ownership rules (e.g. "every field lives in exactly one system at any
  commit"), monotonicity ("every merged PR strictly shrinks the problem"),
  revertibility.

## Verification machinery
- The mechanical checks, each matched to what it can actually verify:
  golden fixtures pinning current behavior (bugs included — pin reality, not
  intention); compile-time exhaustiveness/partition checks; runtime
  differential comparisons (leader/follower) where state ownership moves;
  permanent closure invariants ("a load then save can never lose what the doc
  contained"). Note which windows each covers: pre-change / during / after.
- Recovery nets that exist independently (backups, version history) and any
  ops prerequisites (who runs the backup, when).

## Work breakdown
- Phase tables: per unit — scope, exit criterion. Rising order of risk;
  harness first; pilot unit explicitly marked "architect reviews this before
  the executor proceeds"; deletions last.
- The hard-parts inventory: cross-cutting writers, import/merge paths,
  key-dispatched code — each with its handling strategy. This section is where
  plans fail; be exhaustive here and terse elsewhere.
- Open placement/ownership questions, flagged for ruling during execution
  rather than guessed now.

## Per-unit checklist (the recipe)
- The steps every unit repeats, written once. Include the greps/tests that
  define "consumers fully switched" and "deleted from all legacy copies".

## Rollback playbook
- Per-unit revert; what happens when a validation window flags a problem
  (fix and re-validate, slip to next batch — no user exposure); catastrophic
  recovery (the backup).

## Known pre-existing defects (fix separately, never inside this work)
- Grows during execution. Each entry: precise characterization, where it's
  tracked, any suppression applied (with "remove when fixed" markers).

## Status log
- One row per work unit: | PR | Unit | Scope | Status | Date | Link | Notes |
- Statuses: todo / in progress / in review / done / blocked / slipped.
- Notes column carries deviations, decisions, and discoveries — executors
  write real notes, not just "done".
```

## Writing notes

- **Sizing honesty**: estimate PRs/commits/calendar and name the bottleneck
  (usually validation windows). If validation can run concurrently across
  units instead of sequentially, say so — it's typically the biggest
  calendar-time lever.
- **Decisions carry rationale**: record not just "we chose X" but the
  requirements-based reasoning, so a future architect doesn't relitigate.
- **Standing user rulings** (deferred bugs, relaxed requirements) go in the doc
  with attribution — they must survive conversation handoffs.
