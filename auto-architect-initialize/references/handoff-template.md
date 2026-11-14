# Handoffs

Two different handoffs. The **build handoff** ends this skill: planning is
done and implementation sessions take over. The **architect handoff** moves
unfinished planning to a fresh architect conversation.

## Build handoff (Stage 8)

### What to tell the user

1. **Yours alone.** Naming, branding, licensing, accounts, in-product
   checks, anything on the tracker marked for them to verify, and any
   acceptance gate that needs them.
2. **Ready to build.** The first roadmap phase, the docs it builds against,
   and its gate. Say which later phases still have open decisions and when
   those must be settled.
3. **When to come back to a strong model.** A mechanical gate or spike
   criterion fails. A contract turns out wrong or ambiguous in practice.
   The work reaches design territory the docs do not cover. Otherwise the
   docs should carry the build.
4. **What to keep doing.** The standing rules from the roadmap, in one or
   two sentences.

### Kickoff prompt for the first build session

Deliver it in a single fenced code block. It is short because the docs
carry the content; it only orients a session that has none of this
conversation.

1. **What the project is**, in two sentences, and that planning is complete.
2. **Read first**: the agent notes, then the docs this phase builds against,
   by path.
3. **Scope**: the roadmap phase by name, and what is explicitly not in it.
4. **Gate**: what must be demonstrably true for the phase to be done.
5. **Deferred decisions this phase owns**, and the doc where each must be
   recorded when made.
6. **Standing rules**: docs are contracts — a deviation updates the doc in
   the same change; if a contract seems wrong, stop and report rather than
   quietly building something else. Use the dependency versions the docs
   record and read the documentation for those versions; a new dependency
   is checked at its current release and recorded.
7. **Report**: what was built, gate results, decisions recorded, anything
   the docs got wrong.

## Architect handoff (unfinished planning)

This is the exception, not a routine step between stages. Planning is best
done in one conversation, because the reasoning behind decisions and the
user's preferences transfer poorly. Hand off only when the conversation has
grown long enough that context is clearly degrading, or when the user asks.
When it does happen, prefer a stage boundary, and never hand off with a
spike executor in flight.

The user pastes the prompt into a fresh conversation; deliver it in a single
fenced code block. Use the same or a similarly capable model — the successor
inherits judgment, not just a task list.

Required contents:

1. **Role and working model**: architect for a new-project planning process;
   invoke the `auto-architect-initialize` skill; the docs on disk are the
   source of truth.
2. **The project**, condensed: product statement, constraints, non-goals.
3. **Where the process stands**: stages completed, the current stage, and
   what its exit still needs.
4. **Decisions already ruled on**: point to the decision record, and restate
   inline the hinge decisions with their reasons. Mark them "do not reopen
   without new evidence".
5. **The user's standing preferences**: how they like to work, what they
   chose to research themselves, anything they have deferred on purpose.
6. **Open items**: point to the tracker, and restate the ones due next.
7. **Anything too fresh to be on disk** — a recommendation made but not yet
   ruled on, a concern not yet raised.
8. **Closing instruction**: read the docs and the tracker before acting, and
   treat the repo as truth wherever this prompt has drifted from it.

Tell the user that the old conversation is finished as architect once the
new one starts; two architects on one plan diverge.
