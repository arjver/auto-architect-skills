# Architect → architect handoff

The ideal handoff point is the end of a phase — a verified, quiet state is the
easiest to transfer (skippable when the finished phase and the next are both
tiny). Mid-phase handoffs are the just-in-case option for very long phases or
heavy back-and-forth, not the norm: in-progress executor work is the hardest
state to describe faithfully. The user's answer is final in both directions.
Hand off to a fresh conversation with the same or similarly capable model. The
handoff prompt is NOT an executor prompt — the successor is a peer who must
inherit judgment, not just instructions. Deliver it in a single fenced code
block.

## What makes a good handoff

The state lives in the repo (plan doc, status log, branches); what the repo
CANNOT carry is the nuance — why decisions went the way they did, what the user
has ruled, what verification taught you about this specific work, and where you
yourself went wrong. That's what the handoff transfers. A successor with only
the plan doc will relitigate settled decisions and re-trust executor reports;
the handoff exists to prevent exactly that.

## Required sections

1. **Role + working model** — architect/executor split, the user runs executor
   sessions by pasting prompts, verify from artifacts never self-reports,
   plan doc is the source of truth. Tell the successor to invoke the
   `auto-architect-refactor-hitl` skill in the new conversation so the full process guide loads.
2. **The problem and the analysis behind it** — condensed but with the actual
   evidence (the quantified findings, the live bugs), so the successor can
   defend the plan, not just follow it.
3. **Decisions already litigated, with rationale** — each major decision, the
   requirements-based reasoning, and the honest caveats conceded at the time.
   Mark them "do not reopen without new evidence".
4. **History** — what's done (branches, commits, merged PRs), what's in flight,
   with enough precision that the successor can verify rather than trust
   (branch names, HEAD hashes, gate states).
5. **Verification lessons** — the specific ways executor reports proved wrong
   on THIS project, and the checks that caught them. This calibrates the
   successor's trust better than any general warning.
6. **Standing user rulings** — deferred bugs (and where they're tracked),
   relaxed requirements, process preferences, personal context that shapes
   communication.
7. **Cautionary tales from your own work** — mistakes the architect itself made
   and what they revealed (e.g. a fix that broke a coupled test because the
   test used the bug being suppressed as its wiring proof). Successors repeat
   exactly the mistakes that aren't written down.
8. **State of the repo right now** — branch, HEAD, gate status, plan-doc status
   log state. Facts the successor should re-verify on arrival.
9. **Immediate next steps** — concrete, ordered, with anything mid-flight
   called out (an executor session awaiting a correction, an unmerged PR).
10. **Closing instruction**: re-orient from the repo before acting (read the
    plan doc, `git log`, the status log) and treat the repo as truth wherever
    this prompt has drifted from it. The handoff describes the world at
    handoff time; the repo describes it now.

## Also

- If persistent memory is available, update it at handoff time (progress
  marker, standing rulings, pointer to the plan doc) — memory is the backstop
  that survives even a lost handoff prompt.
- Tell the user explicitly: paste this into a new conversation, and this
  (old) conversation is done as architect — parallel architects diverge.
- Calibration: good handoffs for a months-long effort run 100–200 lines.
  Below that, nuance is missing; above, it's duplicating the plan doc.
