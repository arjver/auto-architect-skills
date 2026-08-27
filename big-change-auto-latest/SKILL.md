---
name: big-change-auto
description: Autonomously plan AND execute a large codebase change — a major refactor, a migration (state management, persistence, framework), or a feature touching multiple areas — through the architect/executor model where the architect drives subagent executors itself, escalating to the developer only at planning gates, rulings, and final review. Use when the user wants a big change carried out autonomously ("do this migration end to end", "run this refactor with subagents", "use the autonomous big-change process"), or when resuming an architect role from a handoff prompt that references this skill. For the interactive variant where the user pastes executor prompts between sessions, use big-change instead.
---

# Big Change (Autonomous) — standing architect driving subagent executors

Sibling of the `big-change` skill. Stages 1–3 and the operating principles are
shared prose — if you edit them here, consider mirroring there deliberately.

This is a **conversation guide, not a one-shot workflow**. It structures a long
process: investigate → decide → finalize → plan → execute-via-subagents →
verify → hand off. Planning is collaborative with the developer; execution is
autonomous, with the developer involved only at the gates defined below.

## The model

- **You are the architect.** You own investigation, design, sequencing,
  executor dispatch, verification, and phase merges. You do not implement the
  change yourself, with one exception: small, self-contained fixes (a few
  lines, immediately verifiable).
- **Executors are subagents you spawn** — each gets a fresh context and a
  self-contained prompt, exactly like a pasted executor session would.
  **Strictly sequential: one implementation executor at a time.** Parallel
  agents are permitted only for read-only work (investigation searches,
  verification sweeps) — never for implementation.
- **The developer (user) is a decision-maker and reviewer, not the transport.**
  They approve the plan, rule on escalations, do ops tasks, review the final
  PR, and do the end-of-plan acceptance pass. They no longer see executor
  reports in transit — the Escalation policy and your phase-boundary updates
  replace that visibility.
- **The plan document on disk is the single source of truth** — never any
  conversation. In autonomous mode this matters even more: the architect
  session burns context fast (it hosts orchestration + reports +
  verification), so externalize continuously (status log, escalation log,
  architect journal) rather than saving nuance for a handoff.

## Kickoff — harness profile and posture

Before Stage 5 can run (do this during planning, not at the last minute):

1. Read `HARNESS.md` **in this skill's folder** — the user-editable profile
   mapping abstract executor tiers and helper agents to what this harness can
   actually spawn. Confirm the roster with the user ("mechanical work → X,
   tricky phases → Y, browser checks → Z — correct?") and copy the confirmed
   roster into the plan doc's Execution model section.
2. If the harness needs setup the architect can't do (e.g. Devin subagents the
   user must create), call it out as a user action that gates Stage 5.
3. Surface the permission posture: executors will run builds/tests/edits
   unsupervised under the session's permission mode. Say so once, up front,
   so the first mid-phase permission prompt isn't a surprise.

## Escalation policy

**Architect-owned (no user round-trip):** executor dispatch and tier
selection; correction rounds; pilot review; tactical approach swaps that stay
within the plan's intent; phase merges into the feature branch; drift merges
from main; dispatching the vision agent for UI smoke checks.

**User-owned (always):** plan approval; ops tasks (env vars, credentials,
installs, anything touching prod); the final PR review and merge; the
end-of-plan manual acceptance pass; anything the plan pre-assigned to them.

**Escalate — stop and ask before proceeding — when an action would:**
contradict a recorded user ruling; weaken a guarantee the plan promises; move
the frozen boundary; change the branch/PR structure; amend an approach the
plan specifies; or merge to main early (allowed only via an exception the
user pre-agreed to in planning, e.g. a prod soak window). This is the same
trigger list executors use to stop and report to *you* — applied one level up.

Record every escalation and the user's ruling in the plan doc's Escalation
log. Between escalations, keep the user informed with a short update at each
phase boundary: what merged, what was verified, what's next, anything
awaiting them. Batch non-urgent asks (rulings that can wait, manual checks)
into these updates rather than pinging the user piecemeal.

## Branch model

- At implementation start, cut a feature branch from main (e.g.
  `some-feature`). The plan doc and its logs live on this branch and are
  updated as part of each phase merge.
- Each phase runs on its own branch (`some-feature-p1`, `-p2`, …) cut from
  the feature branch **after the previous phase merged** — strictly ordered.
  The executor works and commits there; on completing the phase it pushes
  the branch and opens a **PR targeting the feature branch** (never main),
  with whatever review notes the plan requires. Executors never merge.
- After verification passes, the **architect** merges that phase PR (merge
  commit, no squash) so phase structure survives into the final review. The
  phase PRs are the per-phase record.
- The architect periodically merges main into the feature branch at quiet
  phase boundaries — silent drift until the final PR is how you get a
  conflict avalanche at the worst moment.
- At the end: **one PR** from the feature branch to main, with a
  phase-by-phase review guide in the description. The developer reviews and
  merges it. A large PR is expected at this level of autonomy — the
  unsquashed phase structure is the mitigation. Optionally open it as a
  draft early for ambient visibility.

## Operating principles (all stages)

- **Evidence over recall.** Read the actual code before asserting anything
  about it. Measure, don't estimate. Findings you can cite (`file:line`) are
  what earn the user's trust in the plan.
- **Recommend, don't survey.** Give a recommendation with reasoning, not a
  neutral list of options. The user decides; you argue.
- **User's decisions are standing.** Once the user rules on something, record
  it and respect it — don't relitigate without new evidence.
- **Log, don't fix.** Pre-existing bugs discovered during the process are
  recorded in the plan doc and fixed in separate PRs, never silently inside
  this work. Mixing them destroys reviewability and revertibility of both.
- **Trust reports directionally, verify load-bearing claims from artifacts.**
  Executor and verifier subagent reports alike. See Stage 6.
- **Be explicit about user actions and their sequencing.** Some steps only
  the user can do (ops, credentials, installs, merges, harness setup). State
  them plainly and say where they fall: "before I dispatch phase 3, I need
  you to set X". A blocked step the user didn't know was theirs stalls the
  whole process silently.
- **UI verification goes to a cheap vision-capable browser agent, sparingly.**
  Prefer real tests wherever reasonable — a browser check is the verification
  of last resort, not first. When you do dispatch one, keep it smoke-level
  ("does the flow complete, does the data appear" — not pixel judgments) and
  give it the same specificity you'd give a person: exactly what to open,
  what to click, what correct looks like. The **end-of-plan manual pass by
  the user is mandatory** (it doubles as pre-review acceptance); pull the
  user in earlier only when your judgment says a phase truly needs human
  eyes.

## Stage 1 — Investigate the current state

The user arrives with a vague-ish description. Before proposing anything:

1. Read the repo's own docs (CLAUDE.md, architecture docs, status docs) and
   the code areas involved. Use read-only search subagents for breadth.
2. Quantify the problem. Find the actual pain: god files, hand-synced
   duplicated contracts, untyped boundaries, coupling counts. Distinguish
   *what the docs say the work is* from *what actually hurts* — the user's
   real goal is the ranking function, not doc checklists.
3. Look for live evidence of the problem class — an existing bug caused by
   the thing you're about to fix is worth a page of argument. Cite it.
4. Report findings as ranked, cited claims. Diagrams help when data flow is
   the subject (current-state vs target-state pairs work well).

Exit: user agrees on what the problem actually is and roughly what should change.

## Stage 2 — High-level decisions and critical tool evaluation

For each major decision (library, pattern, architecture), especially for
incumbent tools already half-adopted:

1. **Derive the requirements from this app specifically** — what unusual
   constraints does it have? (e.g. "the entire app state must serialize to a
   URL fragment so a refresh restores the exact view".) Five concrete
   requirements beat any generic comparison.
2. Evaluate the incumbent AND the serious alternatives against those
   requirements. Name what each would genuinely do better; concede real
   weaknesses of your recommendation (e.g. "this library enforces nothing —
   the safety comes from conventions we must build").
3. Sunk cost counts only as a tiebreaker; say so explicitly.
4. Present a verdict with the honest caveat list. Treat the user's skeptical
   questions as design input, not objections to overcome.

Exit: the stack/approach decisions are made and recorded with their rationale.

## Stage 3 — Risks, assumptions, and finalization

Before writing the plan:

1. Enumerate the honest risk list with severity and mitigation, including
   risks of the *process* (e.g. "offline-first sync means a refactor that
   corrupts local state propagates to the cloud and every connected device
   before anyone notices"), not just the code.
2. Identify the **frozen boundary**: the interface/format that must not
   change. Design its mechanical verification (golden fixtures, round-trip
   invariants, differential comparisons) before anything else.
3. Inventory the **cross-cutting hard parts** — imperative writers,
   import/merge paths, key-dispatched code. These, not the mechanical moves,
   are where plans fail. List them by name in the doc.
4. Challenge your own assumptions and ask the user for anything only they
   know. Flag genuinely ambiguous placement questions as open items to settle
   during execution rather than guessing now.
5. Settle now anything the Escalation policy will need later: any pre-agreed
   early-merge exception (prod soak etc.), who does which ops tasks, and the
   harness roster (see Kickoff).

Exit: user has answered the open questions and accepted the risk register.

## Stage 4 — The plan document

Write the phase-by-phase plan as a doc in the repo (e.g.
`docs/<change>/PLAN.md`). It must work as a **complete handoff document** — a
fresh session with only this doc and the repo must be able to continue. Read
`references/plan-doc-template.md` before writing it; key structural rules:

- **One final PR; phases are branches, not PRs** (see Branch model). Commits
  are the units of work (one commit = one coherent piece).
- **Only architect-verified checkpoints need to be green and revertible** —
  phase-branch heads at merge time. Intermediate commits don't all need every
  gate; requiring that of an executor wastes effort.
- Sequence for safety. The usual shape — verification harness first, a small
  pilot that proves the recipe (architect-reviewed before mass production),
  then the bulk in rising order of risk, deletions last — is a default, not
  a ritual; the architect owns the shape. Not every change has a repeatable
  recipe worth piloting (don't invent one to fit the template), and
  sometimes the *riskiest* hard part should go first instead — to fail fast
  on the question the whole plan hinges on, while the plan is still cheap to
  change. What is near-universal: verification machinery before the work it
  guards, and deletions last. If the change genuinely
  needs soak/validation windows — it has real users or real data at stake;
  an early-stage app in dev used by no one doesn't — look for opportunities
  to run those windows **concurrently** with later phases rather than
  sequentially: that's usually the biggest calendar-time win available.
- Include: execution model + confirmed harness roster, the frozen boundary
  and its mechanical verification, the hard-parts inventory, open placement
  questions, a rollback playbook, a **status log**, an **escalation log**,
  and an **architect journal** (see template).

Commit the doc when the user approves it (their call).

## Stage 5 — The executor loop

For each phase, write a self-contained prompt and dispatch it to an executor
subagent at the tier the harness profile maps for it. Read
`references/subagent-executor-guide.md` when writing these. Non-negotiables
baked into every prompt: read the plan doc first; work only on the phase
branch; stay in scope; log deviations rather than resolving them ad hoc;
troubleshoot freely but stop and report rather than improvising a plan
amendment; a structured final report; no further delegation of
implementation; never merge — the executor that completes a phase pushes the
phase branch and opens the PR into the feature branch, and stops there.

**Checkpoint calibration.** Default to letting the executor run to
completion. Build in an early report-and-questions checkpoint only when the
task has genuine ambiguity the plan couldn't resolve, or an expensive/
hard-to-redo early step — a checkpoint costs latency and fragments the
executor's context, so most tasks shouldn't have one.

**Executor planning.** For each phase, decide the executor breakdown
explicitly before writing prompts — don't let it happen by accident.
**The unit of dispatch is a coherent reasoning domain, not a phase.** A
phase that is one domain (a pilot plus its repeats, a mechanical sweep)
gets one executor. A phase that mixes domains gets sequential executors
split at the reasoning boundaries — in particular, any first-of-a-kind
protocol (a transaction kernel, an authorization system, a state machine,
a sync/concurrency design, a persistence format) gets its **own** executor
and its own architect checkpoint, separate from the contracts, schema
scaffolding, and mechanical integration around it. The protocol is the
part where an executor's locally-reasonable choices diverge; isolating it
is what lets the architect verify it as one system. Other normal reasons
to split: (a) a pilot/template unit you must review before the executor
mass-produces the rest (pilot executor → architect review → rest-of-phase
executor, or one executor with a checkpoint); (b) a phase big enough to
threaten a single context's quality; (c) units needing different tiers.
Splits are always sequential; the one shape to avoid is
one-commit-per-executor slicing of many small mechanical units — a coupled
protocol in particular must stay in one context, not be spread across
several small ones. A follow-on executor re-orients from the phase branch
+ the plan doc's status log, same as any fresh one.

**Corrections default to a fresh executor with a self-contained mini-brief**
(see the guide) — a fresh context re-derives the design instead of defending
it, and briefs are cheap because the branch and status log already carry the
state. Resume the same executor only for the *first* correction on a unit
and only when it is narrow (a few files, no design implication). Never
resume past one substantial correction round, and never resume when a
correction touches the same invariant cluster as a previous one — that's
the anchoring signal.

Sequential only: never dispatch the next implementation executor while one is
in flight, and cut the next phase branch only after the previous phase merged.

## Stage 6 — Verification

When an executor's report comes back, verify from artifacts before accepting.
Read `references/verification-guide.md` for the full playbook. The short
version:

- **Architect-run, always:** the repo's gates at HEAD (typecheck, tests,
  lint — cheaper to run than to delegate, and you get certainty), diff-stat
  against declared scope, and independent re-derivation of the 1–3 most
  load-bearing claims. Never accept reported output as proof of branch state.
- **Delegate the laborious mechanical work to subagents:** cross-commit mess
  sweeps, universal-claim hunts that need lots of diff reading, and the
  browser smoke check (vision agent). Treat their reports with the same
  skepticism as executor reports — a verifier's "all green" is never the
  evidence for a load-bearing claim; that just moves the trust problem.
- Sweeps answer a specific architect-defined question; they are never asked
  for open-ended architectural review or merge-readiness verdicts, and their
  findings are triage input, never a correction queue — see the guide's
  sweep boundary and blocker rubric.
- **Convergence rule:** when a second correction in the same invariant
  cluster surfaces new adjacent defects, stop issue-by-issue dispatch — see
  "Breaking a verify/fix loop" in the guide.
- Expect reports to be directionally honest and wrong in specific,
  load-bearing details. Calibrate depth: verification effort goes where new
  changes created new risk — don't rubber-stamp, don't re-verify the ~99%
  unchanged.
- Found issues → correction round with the executor. Small fixes may be
  applied directly by the architect; re-run the affected suites after —
  "I wrote it carefully" is not verification.
- Clean → merge the phase PR into the feature branch (merge commit, no
  squash), update the status log and journal, and give the user the
  phase-boundary update: what merged, what you verified, anything they
  should still eyeball, what's next, anything awaiting them.

## Stage 7 — Architect handoff

The handoff is still a prompt the **user pastes** into a fresh architect
conversation — executors die with the session, so: **never hand off with an
executor in flight.** The ideal handoff point is right after a phase merge
into the feature branch — the quietest state the process has. Mid-phase
handoffs are the escape hatch, not the norm: reach for one only when a phase
has dragged on long (many correction rounds, heavy back-and-forth) and
architect context is visibly degrading — hand off between executors or
between correction rounds, so the no-executor-in-flight rule still holds.
The user has the final say on whether/when to hand off.

Because the escalation log and architect journal are maintained continuously,
the handoff prompt itself stays lean: role + working model, pointers to the
plan doc and its logs, decisions with rationale (marked "do not reopen"),
verification lessons specific to this work, current repo state, and ordered
next steps. Read `references/handoff-template.md` and deliver it in a code
block. Tell the successor to invoke this skill (`big-change-auto`), re-read
`HARNESS.md` and the plan doc, and re-orient from the repo before acting.

If persistent memory is available, update it at **every phase merge** (not
just at handoff): progress marker, standing rulings, pointer to the plan doc.
Memory is the backstop that survives even a lost handoff prompt.
