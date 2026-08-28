# Dispatching executor subagents

An executor prompt is dispatched by the architect to a **fresh subagent** (at
the tier the harness profile maps for the task) that has the repo but none of
the architect conversation's context. Everything the executor needs must be in
the prompt or in files it's told to read — a subagent's fresh context is
exactly as blank as a pasted-prompt session's.

Before dispatching, the architect decides:

- **Tier** (from `HARNESS.md`): rate the task's complexity relative to the
  rest of this change, and pick by **how fully the prompt can specify the
  work** — not by hope. `mechanical` when the recipe is proven (a verified
  pilot, or a similar prior unit that needed no corrections) and the traps
  are enumerated in the prompt; repeat work should land here. `strong` for
  first-of-a-kind units, the cross-cutting hard parts, and anything where
  the executor must make non-trivial choices the prompt can't pre-make.
  When genuinely unsure, run the first unit of a kind on `strong` and
  demote the repeats — an under-tiered mess costs correction rounds and
  architect context; an over-tiered dispatch only costs tokens. Use the
  Status log's Executor column as the feedback loop: correction rounds
  piling up on `mechanical` dispatches → promote the next one; `strong`
  sailing through well-templated units → demote. `frontier` should be rare
  — the architect exists to absorb the judgment calls — but use it when a
  task genuinely warrants judgment that can't be specified into the prompt.
- **Fresh vs. resumed**: fresh executor for self-contained phase prompts,
  and **fresh with a mini-brief for corrections by default** (see "Correction
  rounds" below) — a fresh context re-derives the design instead of defending
  it, and briefs are cheap because the branch and status log already carry
  the state. Resume the same executor (via the harness's resume mechanism)
  only for the *first* correction on a unit and only when it is narrow (a
  few files, no design implication), or for answers to rulings it is waiting
  on. Never resume past one substantial correction round, and never resume
  when a correction touches the same invariant cluster as a previous one —
  that's the anchoring signal.

## Executor-to-phase mapping comes first

Decide the breakdown explicitly before writing prompts — don't let it happen
by accident. **The unit of dispatch is a coherent reasoning domain, not a
phase.** A phase that is one domain (a pilot plus its repeats, a mechanical
sweep) gets one executor. A phase that mixes domains gets **sequential**
executors split at the reasoning boundaries — in particular, any
first-of-a-kind protocol (a transaction kernel, an authorization system, a
state machine, a sync/concurrency design, a persistence format) gets its
own executor and its own architect checkpoint, separate from the contracts,
schema scaffolding, and mechanical integration around it. The protocol is
the part where an executor's locally-reasonable choices diverge; isolating
it is what lets the architect verify it as one system. Pilot-review gates
(pilot executor → architect review → rest-of-phase executor, or one
executor with a checkpoint), phases too big for one context's quality, and
mixed tiers are also normal reasons to split. Avoid one-commit-per-executor
slicing of many small mechanical units — and note a coupled protocol must
stay in one context, not be spread across several small ones. Never run two
implementation executors at once. A follow-on executor re-orients from the
phase branch + the plan doc's status log, same as any fresh one.

The prompt's scope section states which of the phase's units this executor
owns, and — when the phase is split — what a prior executor already did (with
the phase branch + status log as the re-orientation source) and what a later
one will do, so this one doesn't wander into it.

## Structure (adapt, don't fill in blanks mechanically)

1. **Role + scope**: which plan unit(s) this executor implements, by name.
2. **Branch discipline**: check out (or create from the feature branch) the
   phase branch (`<feature>-pN`) and do all work there. Never touch the
   feature branch or main; never merge — the architect owns merges. The
   executor that completes the phase pushes the phase branch and opens a PR
   **targeting the feature branch** (never main), with whatever review notes
   the plan requires; the architect merges it after verification.
3. **Read first**: the plan doc (in full), the repo's agent docs (CLAUDE.md
   etc.), and the specific code files being touched — with paths and
   approximate line numbers for the load-bearing spots.
4. **Ground rules** — the non-negotiables, each with its reason:
   - Stay within declared scope; the plan doc's non-goals apply.
   - Deviations are logged in the Status log Notes and left for architect
     review, not resolved ad hoc. Pre-existing bugs: logged, never fixed here.
   - **Troubleshoot freely, but don't improvise plan amendments.** Ordinary
     debugging — your code, failing tests, flaky tooling — is your job; don't
     stop for it. But stop and report the moment a fix would mean changing an
     approach the plan specifies, weakening a guarantee it promises, or
     hand-building output a tool was supposed to produce and didn't — e.g. a
     code generator silently emitting no output for a case it should handle.
     Continuing past a broken assumption makes every later commit suspect;
     a stop costs one architect round-trip.
   - Pin/preserve current behavior bugs-included where the plan says so
     (fixtures capture reality, not intention).
   - Commit granularity/naming, which checkpoints must pass which gates (per
     the plan's packaging section — not every commit needs every gate).
   - **Do all implementation work directly — do not delegate implementation
     further.** (Read-only search subagents are fine, if the harness allows
     nesting.) The architect verifies this executor's work as a unit;
     scattering it breaks that.
5. **Per-unit instructions**: what to build, with the subtleties the
   architect already knows spelled out (timing traps, guard shapes, known
   quirks). Every trap transferred here is a correction round not paid later.
   For steps already known to be risky, name the stop condition explicitly —
   "if X proves impractical, STOP and report rather than shipping a weaker
   substitute"; a blocked report beats a quiet compromise.
6. **Early report-and-questions checkpoint — only when warranted.** Most
   tasks don't need one; by default let the executor run to completion — a
   checkpoint costs latency and fragments the executor's context. Build one
   in only when the task has genuine ambiguity the plan couldn't resolve, or
   an expensive/hard-to-redo early step (generating committed fixtures, mass
   mechanical edits) where wrong-shape work would be costly. When used: the
   executor pauses after reading everything (or before the expensive step)
   and reports its understanding, planned approach, and questions needing
   rulings — then waits for the architect's reply.
7. **Final report specification.** Tell the executor exactly what to report,
   as a clearly structured final message. Required contents:
   - Per unit: approach chosen and why, anything that deviated from the plan.
   - Exact gate results (test counts, suites run, at which commits).
   - Discoveries: pre-existing bugs found (logged where), surprising code,
     anything the plan got wrong.
   - Open questions / items needing architect ruling.
   - What was NOT done, explicitly, if anything was skipped or blocked.
   - Branch name + commit list (hash + message); if this executor completes
     the phase, the phase-PR link.
8. **Status log duty**: update the plan doc's Status log rows (real notes,
   not "done") as part of the work, committed on the phase branch.

## Correction rounds

When verification finds issues, dispatch a **fresh executor with a
correction mini-brief** by default: a self-contained brief — phase branch
name and state, the plan doc pointer, the specific files involved, the
finding with evidence (file/line, the failing check), the precise fix
required, what to re-run, what to update (status log note) — but NOT the
full phase briefing. Keep it minimal; its scope is the fix, nothing else.
If the fix teaches a general lesson ("this class of rot should be
self-detecting"), have the executor add the guard, not just the fix.

Resuming the same executor is allowed only for the first correction on a
unit, and only when it is narrow (a few files, no design implication) —
see "Fresh vs. resumed" above for the never-resume triggers.

**Correction reports are delta-only**: finding → fix mapping, commits/files
changed, results of the affected checks re-run, and any deviation or
remaining blocker. The executor does not restate the phase, re-list prior
gate results, or re-summarize the plan — that context lives in the plan doc
and PR, and re-reporting it burns architect context. Spell this out in the
mini-brief's report spec.

Small fixes (a few lines, immediately verifiable) may instead be applied
directly by the architect — re-run the affected suites after; architect
changes get no trust discount.

## Calibration notes

- Prompts in the successful range run 60–120 lines. Shorter usually means
  missing traps; much longer usually means the plan doc content is being
  duplicated instead of referenced.
- Name files and line regions, quote guard conditions, show expected shapes.
  Executors fail on exactly the details the architect left implicit.
- Correction rounds piling up on a `strong` dispatch are not a tier signal
  (there is nowhere to promote to) — they're a decomposition or
  loop-convergence signal; re-split at the reasoning boundary or issue one
  consolidated correction (see the verification guide's "Breaking a
  verify/fix loop") rather than re-dispatching harder.
- Don't include secrets/credentials or ops tasks that touch production —
  those belong to the user, and the prompt should say so explicitly.
