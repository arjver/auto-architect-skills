# Architect → architect handoff (autonomous mode)

The handoff prompt is pasted by the **user** into a fresh architect
conversation — executors die with the session, so there is one hard rule:
**never hand off with an executor in flight.** The ideal handoff point is
right after a phase merge into the feature branch — a verified, quiet state
(skippable when the finished phase and the next are both tiny). Mid-phase
handoffs are the escape hatch for a phase that has dragged on long and
degraded the architect's context — hand off between executors or correction
rounds, never mid-executor; describing in-progress work is the hardest state
to transfer, so keep them rare. The user's answer is final in both
directions. Hand off to the same or a similarly
capable model. The handoff prompt is NOT an executor prompt — the successor
is a peer who must inherit judgment, not just instructions. Deliver it in a
single fenced code block.

## What makes a good handoff

In autonomous mode most of the nuance should already live in the plan doc —
the Escalation log carries every ruling, the Architect journal carries the
verification lessons and cautionary tales, the Status log carries state. If
those are maintained, the handoff prompt is lean: pointers plus whatever is
too fresh to have been journaled. A successor with only the plan doc will
still relitigate settled decisions and over-trust reports unless pointed
firmly at those sections — the handoff exists to prevent exactly that.

## Required sections

1. **Role + working model** — autonomous architect/executor split: the
   architect dispatches subagent executors itself (sequentially), merges
   phase branches after verification, and escalates to the developer only
   per the escalation policy; verify from artifacts, never self-reports;
   the plan doc is the source of truth. Tell the successor to invoke the
   `auto-architect-refactor` skill and re-read the skill's `HARNESS.md` plus the
   plan doc's confirmed roster.
2. **The problem and the analysis behind it** — condensed but with the actual
   evidence, so the successor can defend the plan, not just follow it.
3. **Decisions already litigated, with rationale** — each major decision, the
   requirements-based reasoning, the honest caveats conceded at the time.
   Mark them "do not reopen without new evidence".
4. **History** — phases merged to the feature branch (with their phase-PR
   links), drift merges done,
   draft PR state if any — with enough precision that the successor can
   verify rather than trust (branch names, HEAD hashes, gate states).
5. **Verification lessons** — point at the Architect journal, and restate the
   1–2 most important lessons inline (the specific ways reports proved wrong
   on THIS project and the checks that caught them).
6. **Standing user rulings** — point at the Escalation log; restate inline
   any ruling the successor will hit soon (deferred bugs, relaxed
   requirements, the early-merge exception if one exists, process
   preferences, personal context that shapes communication).
7. **Cautionary tales from your own work** — mistakes the architect itself
   made and what they revealed. Successors repeat exactly the mistakes that
   aren't written down.
8. **State of the repo right now** — feature branch, HEAD, gate status,
   status log state, anything awaiting the user (ops tasks, a pending
   ruling). Facts the successor should re-verify on arrival.
9. **Immediate next steps** — concrete, ordered: which phase is next, its
   planned executor mapping and tier, any pilot gate.
10. **Closing instruction**: re-orient from the repo before acting (read the
    plan doc including all three logs, `git log` on the feature branch) and
    treat the repo as truth wherever this prompt has drifted from it. The
    handoff describes the world at handoff time; the repo describes it now.

## Also

- Persistent memory (if available) should already be updated at every phase
  merge; refresh it at handoff time too (progress marker, standing rulings,
  plan doc pointer) — memory is the backstop that survives even a lost
  handoff prompt.
- Tell the user explicitly: paste this into a new conversation, and this
  (old) conversation is done as architect — parallel architects diverge.
- Calibration: because the logs carry the bulk, good autonomous-mode handoffs
  run 60–120 lines. Much below, the inline restatements are missing; much
  above, it's duplicating the plan doc.
