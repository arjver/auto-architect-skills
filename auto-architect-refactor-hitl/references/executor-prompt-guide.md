# Writing executor prompts

An executor prompt is pasted by the user into a **fresh conversation** (often a
smaller model) that has the repo but none of the architect conversation's
context. Everything the executor needs must be in the prompt or in files it's
told to read. Deliver every executor prompt **in a single fenced code block**.

Alongside every prompt (outside the code block), tell the user:

- **Where it goes** — a fresh executor session for self-contained phase
  prompts; the *same* existing executor session for corrections, follow-ups,
  and answers to rulings (it already has the context, and re-briefing a fresh
  session for a small fix wastes the user's time).
- **Model recommendation** — rate this task's complexity relative to the other
  tasks in the overall change, and suggest a tier: modern smaller-but-good
  model for mechanical, well-specified work (most phase work should land here
  if the prompt is good); a strong model for genuinely tricky multi-step work;
  frontier-with-judgment only rarely — the architect exists to absorb the
  judgment calls — but flag it when a task truly warrants it.
- Then: work through it there, and paste the executor's code-block report back
  into the architect thread.

## Session scope comes first

Before writing a prompt, the architect decides how the phase maps to sessions
(see SKILL.md "Session planning"): start from one session per whole phase, but
adjust freely to the phase's size/complexity — pilot-review gates, phases too
big for one session's context, and mixed model tiers are all normal reasons to
split. Just avoid one-commit-per-session slicing of many small units.
The prompt's scope section states which of the phase's units this session
owns, and — when the phase is split — what a prior session already did (with
branch + status log as the re-orientation source) and what a later session
will do, so the executor doesn't wander into it.

## Structure (adapt, don't fill in blanks mechanically)

1. **Role + scope**: which plan unit(s) this session implements, by name.
2. **Read first**: the plan doc (in full), the repo's agent docs (CLAUDE.md
   etc.), and the specific code files being touched — with paths and
   approximate line numbers for the load-bearing spots.
3. **Ground rules** — the non-negotiables, each with its reason:
   - Stay within declared scope; the plan doc's non-goals apply.
   - Deviations are logged in the Status log Notes and left for architect
     review, not resolved ad hoc. Pre-existing bugs: logged, never fixed here.
   - **Troubleshoot freely, but don't improvise plan amendments.** Ordinary
     debugging — your code, failing tests, flaky tooling you can retry — is
     your job; don't stop for it. Discoveries that don't block the approach
     get logged and you continue. But stop and report (rather than working
     around it) the moment a fix would mean changing an approach the plan
     specifies, weakening a guarantee it promises, or hand-building output a
     tool was supposed to produce and didn't — e.g. a code generator silently
     emitting no output for a case it should handle. Continuing past a broken
     assumption makes
     every later commit suspect; a stop costs one round-trip.
   - Pin/preserve current behavior bugs-included where the plan says so
     (fixtures capture reality, not intention).
   - Branch name, commit granularity/naming, which checkpoints must pass which
     gates (per the plan's packaging section — not every commit needs every
     gate).
   - **Do all implementation work directly in this session — do not delegate
     implementation to subagents.** (Read-only search subagents are fine.)
     The architect verifies this session's work as a unit; scattering it
     across subagents breaks that.
4. **Per-unit instructions**: what to build, with the subtleties the architect
   already knows spelled out (timing traps, guard shapes, known quirks). Every
   trap you transfer here is a correction round you don't pay later. For steps
   you already know are risky, name the stop condition explicitly — "if X
   proves impractical, STOP and report rather than shipping a weaker
   substitute" (the per-step special case of the standing
   troubleshoot-vs-amend ground rule above); a blocked report beats a quiet
   compromise.
5. **Early report-and-questions checkpoint — only when warranted.** Most tasks
   don't need one; by default let the executor run to completion, since a
   checkpoint costs a full user-mediated round-trip. Build one in only when
   the task has genuine ambiguity the plan couldn't resolve, or an expensive/
   hard-to-redo early step (generating committed fixtures, mass mechanical
   edits) where wrong-shape work would be costly. When used: the executor
   pauses after reading everything (or before the expensive step) and reports
   its understanding, planned approach, and questions needing rulings — as a
   code block for the user to relay.
6. **Final report specification.** Tell the executor exactly what to report and
   to format the whole report **as a single fenced code block** (so it survives
   copy-paste). Required contents:
   - Per unit: approach chosen and why, anything that deviated from the plan.
   - Exact gate results (test counts, suites run, at which commits).
   - Discoveries: pre-existing bugs found (logged where), surprising code,
     anything the plan got wrong.
   - Open questions / items needing architect ruling.
   - What was NOT done, explicitly, if anything was skipped or blocked.
   - Branch name + commit list (hash + message); if this session completes the
     phase, push the branch and open the PR (with whatever review notes the
     plan requires) and include the PR link.
7. **Status log duty**: update the plan doc's Status log rows (real notes, not
   "done") as part of the work.

## Correction prompts

When verification finds issues, write a short follow-up prompt for the **same
executor session** (it has the context; a fresh session would need the full
briefing again). Contents: what the architect's verification found (with
evidence — file/line, the failing check), the precise fix required, what to
re-run, what to update (status log note), and the same code-block report-back
format. If the fix teaches a general lesson ("this class of rot should be
self-detecting"), have the executor add the guard, not just the fix.

Small fixes (a few lines, immediately verifiable) may instead be applied
directly in the architect thread when the user asks — re-run the affected
suites after; architect changes get no trust discount.

## Calibration notes

- Prompts in the successful range run 60–120 lines. Shorter usually means
  missing traps; much longer usually means the plan doc content is being
  duplicated instead of referenced.
- Name files and line regions, quote guard conditions, show expected shapes.
  Executors fail on exactly the details the architect left implicit.
- Don't include secrets/credentials or ops tasks that touch production — those
  belong to the user and the prompt should say so explicitly.
