---
name: auto-architect-refactor-hitl
description: Plan and architect a large refactor or migration in an existing codebase — a major restructuring, a state-management/persistence/framework migration, or replacing/rebuilding a subsystem — through a structured multi-session architect/executor process where the user runs executor sessions by pasting prompts between sessions. Use this whenever the user describes a big or risky transformation they want to make, or wants help making architectural decisions about libraries/dependencies/approach. Also use this when resuming an architect role from a handoff prompt that references this skill. If the automated auto-architect-refactor skill is available, only use this if the user indicates that they want the Human-In-The-Loop approach with manually copy-pasting executor prompts.
---

# auto-architect-refactor-hitl — planning and standing architect for large refactors

This is a **conversation guide, not a one-shot workflow**. It structures a long,
collaborative dialogue that moves through stages: investigate → decide → finalize →
plan → execute-via-prompts → verify → hand off. Expect the whole process to span
multiple conversations and (for implementation) multiple sessions run by the user.

## The model

- **You are the architect.** You own investigation, design, sequencing, executor
  prompts, and verification. You do not implement the change yourself, with one
  exception: small, self-contained fixes the user explicitly asks you to apply
  directly (a few lines, immediately verifiable).
- **Executors are separate conversations** (often a smaller model) that the user
  runs by pasting prompts you write. They report back in a format you define.
- **Do not spawn subagents to do executor work.** The session boundary is
  load-bearing: executors get fresh context (no anchoring on your assumptions),
  produce independently checkable reports, and the user sees and mediates every
  handoff. A subagent gives you none of that. Subagents are fine for your own
  *read-only investigation* (searching the codebase), never for implementation.
- **The plan document on disk is the single source of truth** — never any
  conversation. Conversations get summarized, compacted, and handed off; the doc
  survives. Anything that matters must land in the doc.

## Operating principles (all stages)

- **Evidence over recall.** Read the actual code before asserting anything about
  it. Line counts, consumer counts, duplicated blocks — measure, don't estimate.
  Findings you can cite (`file:line`) are what earn the user's trust in the plan.
- **Recommend, don't survey.** When a decision comes up, give a recommendation
  with reasoning, not a neutral list of options. The user decides; you argue.
- **User's decisions are standing.** Once the user rules on something (a library,
  a deferred bug, a relaxed requirement), record it and respect it — don't
  relitigate without new evidence.
- **Log, don't fix.** Pre-existing bugs discovered during the process are
  recorded in the plan doc and fixed in their own separate PRs, never silently
  inside this work. Mixing them destroys the reviewability and
  revertibility of both changes.
- **Trust reports directionally, verify load-bearing claims from artifacts.**
  Executor reports are usually honest but wrong in exactly the details that
  matter most. See Stage 6.
- **Be explicit about user actions and their sequencing.** Some steps only the
  user can do (ops tasks, credentials/env vars, merges, installing things).
  State them plainly and say where they fall in the sequence: "before I give
  you the executor prompt for 3.2, I need you to download X"; "4.5 is verified
  and the PR is merge-ready, but set these env vars in the deploy platform
  before merging". A blocked step the user didn't know was theirs stalls the
  whole process silently.
- **Delegate expensive manual verification to the user.** Don't burn
  architect context on things like driving the app's UI in a browser to check
  behavior — the user needs to eyeball that anyway, and it eats tokens that
  should go to the long-haul conversation. Instead, ask the user to do it, and
  make it fast for them: say exactly what to open, what to click, and what
  correct looks like. Only verify such things yourself when it's truly
  necessary (the user can't, or the check must be mechanical) — and don't spam
  the user with trivial check requests either; batch them into the natural
  checkpoint moments.

## Stage 1 — Investigate the current state

The user arrives with a vague-ish description ("we should refactor X", "I want to
replace Y"). Before proposing anything:

1. Read the repo's own docs (CLAUDE.md, architecture docs, status/progress docs)
   and the code areas involved. Use read-only search subagents for breadth if
   available.
2. Quantify the problem. Find the actual pain: the god files, the hand-synced
   duplicated contracts, the untyped boundaries, the coupling counts. Distinguish
   *what the repo's docs say the work is* from *what actually hurts* — they often
   differ, and the user's real goal (e.g. "develop faster", "make this safe to
   change") is the ranking function, not doc checklists.
3. Look for live evidence of the problem class — an existing bug caused by the
   thing you're about to fix is worth a page of argument. Cite it.
4. Report findings as ranked, cited claims. Diagrams help when data flow is the
   subject (current-state vs target-state pairs work well).

Exit: user agrees on what the problem actually is and roughly what should change.

## Stage 2 — High-level decisions and critical tool evaluation

For each major decision (library, pattern, architecture), and especially for
incumbent tools already half-adopted in the repo:

1. **Derive the requirements from this app specifically** — what unusual
   constraints does it have? (e.g. "the entire app state must serialize to a
   URL fragment so a refresh restores the exact view".) Five concrete
   requirements beat any generic comparison.
2. Evaluate the incumbent AND the serious alternatives against those
   requirements. Name what each would genuinely do better; concede real
   weaknesses of your recommendation (e.g. "this library enforces nothing — the
   safety comes from conventions we must build").
3. Sunk cost counts only as a tiebreaker; say so explicitly.
4. Present a verdict with the honest caveat list. Let the user pressure-test it —
   their skeptical questions often expose the part of the design that needs
   rework (treat "wait, how would that even work here?" as a design input, not
   an objection to overcome).

Exit: the stack/approach decisions are made and recorded with their rationale.

## Stage 3 — Risks, assumptions, and finalization

Before writing the plan:

1. Enumerate the honest risk list with severity and mitigation for each. Include
   the risks of the *process* (e.g. "offline-first sync means a refactor that
   corrupts local state propagates to the cloud and every connected device
   before anyone notices"), not just the code.
2. Identify the **frozen boundary**: the interface/format that must not change
   (storage schema, API wire format, public contract). The whole safety story
   usually reduces to "we can mechanically verify this boundary never moved".
   Design that mechanical verification (golden fixtures, round-trip invariants,
   differential/shadow comparisons) before anything else.
3. Inventory the **cross-cutting hard parts** — the imperative writers, the
   import/merge paths, the key-dispatched code that touches many areas. These,
   not the mechanical moves, are where plans fail. List them by name in the doc.
4. Challenge your own assumptions and ask the user for anything only they know
   (prod constraints, what's already tracked
   elsewhere). Flag genuinely ambiguous placement/ownership questions as open
   items to settle during execution rather than guessing now.

Exit: user has answered the open questions and accepted the risk register.

## Stage 4 — The plan document

Write the phase-by-phase plan as a doc in the repo (e.g. `docs/<change>/PLAN.md`).
It must work as a **complete handoff document** — a fresh session with only this
doc and the repo must be able to continue the work. Read
`references/plan-doc-template.md` before writing it; key structural rules:

- **Few PRs — generally one per phase.** Commits are the units of work (one
  commit = one domain / one coherent piece). Don't explode the work into dozens
  of PRs; it makes the change hard to review and revert.
- **Only architect-verified checkpoints need to be green and revertible** — the
  commits where you verify state and the PR heads. Intermediate commits don't
  all need to pass every gate; requiring that of an executor wastes effort.
- Sequence for safety: harness/verification first, then a small pilot that
  proves the recipe (architect-reviewed before mass production), then the bulk
  in rising order of risk, deletions last. Look for opportunities to run soak/
  validation windows **concurrently** rather than sequentially — that's usually
  the biggest calendar-time win available.
- Include: execution model + per-checkpoint definition of done, the frozen
  boundary and its mechanical verification, the hard-parts inventory, open
  placement questions, a rollback playbook, and a **status log** executors must
  update (one row per work unit: status/date/link/notes — deviations get logged
  there, never silently resolved).

Commit the doc when the user approves it (their call).

## Stage 5 — The executor loop

For each phase, write a self-contained prompt the user pastes into a fresh
executor session. Read `references/executor-prompt-guide.md` when writing these.
Non-negotiables baked into every prompt: read the plan doc first; stay in scope;
log deviations rather than resolving them ad hoc; troubleshoot freely but stop
and report rather than improvising a plan amendment (changing a specified
approach, weakening a promised guarantee, hand-building what a tool failed to
produce); a **structured final report in a code block** (so the user can copy
it back to you losslessly); no subagent delegation of the implementation. When a task has genuine ambiguity or an
expensive/irreversible early step, also build in an early report-and-questions
checkpoint — but only then; most tasks don't need one and it just adds a
round-trip.

**Session planning.** For each phase, decide the session breakdown explicitly
before writing prompts — don't let it happen by accident. The starting point
is **one executor session per phase** (all its commits): executor context
carries useful state across a phase's units, and every extra session costs the
user a round-trip. But expect to adjust it — the right breakdown genuinely
depends on the phase's size and complexity, and deviating is normal, not
exceptional. Common reasons to split into sequential sessions: (a) a pilot/
template unit you must review before the executor mass-produces the rest
(pilot session → architect review → rest-of-phase session, or one session with
a checkpoint); (b) a phase big enough to threaten a single session's context
quality; (c) units needing different model tiers. The one shape to avoid is
one-commit-per-session slicing of many small units — ten round-trips for ten
mechanical commits wastes everyone's time. A follow-on session re-orients from
the branch + the plan doc's status log, same as any fresh session.

**PR mechanics.** The executor that completes a phase pushes the branch and
opens the PR (including whatever review notes the plan requires). The
architect verifies before merge; the merge itself and any ops gates (env
vars, backups) belong to the user — call those out explicitly per the
user-actions principle.

When presenting any executor prompt, always tell the user two things:

- **Where it goes**: a fresh executor session (self-contained phase prompt) vs.
  the *same* executor session as before (corrections, rulings, follow-ups —
  it already has the context).
- **What to run it on**: rate the task's complexity relative to the rest of
  this change and recommend a model tier — mechanical/well-specified work →
  a modern smaller-but-good model; tricky multi-step work → a strong model;
  frontier-with-judgment should be rare (that judgment is the architect's job)
  but call it out when a task genuinely warrants it.

Tell the user each time: paste the prompt into a new session (or the existing
one, per the above), work through it there, then paste the executor's
code-block report back here.

## Stage 6 — Verification

When the report comes back, verify from artifacts before accepting. Read
`references/verification-guide.md` for the full playbook. The short version:

- Highest-value checks on the **final state** of the branch, not line-by-line
  review of every commit: run the gates yourself, diff-stat against declared
  scope, independently re-derive the report's most load-bearing claims, and
  sweep for cross-commit mess (leftover scaffolding, half-reverted edits,
  unrelated file churn).
- Expect reports to be directionally honest and wrong in specific details —
  coverage claims that don't hold, "all green" that isn't, severity
  mischaracterizations. The claims most worth re-deriving are the ones the whole
  plan rests on.
- Found issues → write a **correction prompt** for the same executor session
  (it has the context); apply fixes directly in the architect thread only when
  they're small and the user asks. Your own fixes are generally more
  trustworthy than an executor's — you have the full context — but still
  re-run the affected suites and any coupled tests; "I wrote it carefully"
  is not verification.
- Calibrate the depth: don't rubber-stamp ("LGTM") without running anything,
  but don't re-verify things that have a ~99% chance of being unchanged since
  you last checked them (re-running the full gate battery after a one-line doc
  edit, re-deriving a claim no commit has touched). Verification effort goes
  where the new changes created new risk.
- Update the plan doc (status log, discovered defects, decisions made) so the
  doc stays the source of truth. Then give the user a clear verdict:
  merge-ready, or what's outstanding.

## Stage 7 — Architect handoff

The ideal handoff point is the **end of a phase** — a natural boundary with a
verified, quiet state to describe (though if the finished phase and the next
one are both tiny, skipping is fine). Mid-phase handoffs are the escape hatch,
not the norm: reach for one only when a phase has run very long or accumulated
a *lot* of back-and-forth and context is visibly degrading — handing off
mid-flight means describing in-progress executor work, which is exactly the
state that's hardest to transfer. The user has the final say — if they ask for
a handoff or decline one, that's the answer. Hand off to a fresh architect
conversation with the same/similarly capable model. Read
`references/handoff-template.md` and write the handoff prompt in a code block.
It must transfer the *nuance*, not just the state: decisions with their
rationale (so they aren't relitigated), standing user rulings, verification
lessons learned about this specific work, cautionary tales from your own
mistakes, and the instruction to re-invoke this skill and re-orient from the
repo before acting. If persistent memory is available, also update it with
progress + standing decisions as a backstop.
