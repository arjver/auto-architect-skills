# Contract docs

The documents implementation sessions build against. Read this before
Stage 6.

## Which docs a project needs

Core docs exist for every project beyond a throwaway. Conditional docs exist
only when their test is met. A small project folds everything into the
architecture doc.

| Doc | Needed when | Contains | Leaves out |
|---|---|---|---|
| Architecture | Always | Product overview, feature inventory, and non-goals; platforms and delivery order; the stack, with each core dependency's version and the date it was checked; the decision record with rationale and rejected alternatives; one section per hard part describing the design; security posture; testing strategy; hosting and cost; known risks and accepted trade-offs | Schemas, types, API shapes |
| Roadmap | Always | Phases in build order, each with its headline work and its gate; standing rules | Task-level breakdowns — those belong to the phase when it starts |
| Agent notes | Always | Two or three lines on what the project is; the stack in one line; a handful of invariants; an index of the docs | Anything a doc already says |
| Tracker | Always | Open items, verify items with owners, what is next | Settled decisions |
| Readme stub | Always | What it is, its stage, a pointer to the architecture doc | Everything else, until release |
| Data model | The project stores structured data (drafted in Stage 4) | Entities, fields in plain words, relationships, ownership and permission boundary, what is per-user versus shared, deletion and ordering rules, cross-cutting semantics, where the data for later features will live, who can read and write what (where the project has more than one kind of actor or sensitive data), what is left to the implementer | Column types, indexes, tool-specific syntax |
| UI conventions | The project has a user interface. A command-line tool or public API gets the equivalent: naming, error format, output format | Screen and navigation inventory; component policy (which library primitives are used, what may be customized, where shared components live); the interaction patterns that must stay consistent; layout per form factor | Pixel-level design, per-screen specs |
| Behavior contracts | Behavior has edge cases an implementer would decide implicitly | Numbered decisions for concurrency, conflicts, undo, time, failure, and partial states — each stating the rule and, where relevant, what the reference product does | Rationale essays; one or two sentences each |
| Domain specs | Logic whose regressions are silent: grammars, parsers, calculations, protocols, permission matrices | The rules, the precedence and disambiguation order, and the seed cases for a table-driven test suite | The implementation approach |
| Project structure | More than one package, app, or deployable | Layout, dependency direction, where each kind of code goes, the few conventions that enforce the architecture | Tooling minutiae |
| Interop or import spec | It reads or writes someone else's format | The format as verified against a real sample, field mapping, stated limitations | The sample itself if it holds personal data |
| Spike plan and findings | Stage 7 runs | See `spike-guide.md` | |

## Writing rules

- **Write for a fresh session with only the docs and the repo.** That
  reader has none of the conversation. Define terms and give reasons.
- **Architecture and behavior, not code.** If a sentence would need to
  change when a function is renamed, it is too low-level.
- **One home per fact.** State it once; point to it from elsewhere.
  Duplicated facts drift, and the reader cannot tell which copy is current.
- **Reasons travel with decisions.** Include what was rejected and why, in
  a line each.
- **Mark what is unverified**, with how to verify it and who will. Do not
  let a guess read like a decision.
- **Open decisions are marked as open** and resolved before the phase that
  needs them begins.
- **Number the behavior contracts** (R1, C2, …) so tests, code comments,
  and later docs can cite them.
- **Own words only** when the project is modeled on an existing product.
  Concepts and functional syntax can be adopted; documentation text,
  strings, and assets cannot. Put that rule in the agent notes.
- **Docs change in the same change as the deviation.** Say so in the
  roadmap's standing rules. A contract that implementation has quietly left
  behind is worse than no contract.

## Behavior contracts: what to cover

This doc is where planning pays for itself, because each entry replaces a
decision that would otherwise be made silently and differently by whichever
session reaches it first. Enumerate, for the project's hard parts:

- What happens when the same thing is done twice, late, early, or out of
  order.
- What happens when two actors act at once, or one acts on stale state.
- What happens when a parent is deleted, access is revoked, or a referenced
  thing no longer exists.
- What an undo or retry restores, and when it must refuse.
- How time behaves: zones, day boundaries, clock changes, "now" in tests.
- What is idempotent, and what guards make it so.

Where a mutation depends on ambient values (the current time, a user
setting), decide whether the value is captured once and passed in or read at
execution — the two diverge under replay.

## Testing strategy

State it in the architecture doc as a ranked list by payoff, not as a
coverage target. The ranking principle: **spend effort where regressions
are silent, and skip where they are loud.** Table-driven tests for domain
logic and tests of the authorization boundary usually rank first; a few
end-to-end smoke flows next; exhaustive UI and snapshot testing usually not
at all. Name what is deliberately skipped, so a later session does not add
it out of habit.

One working rule belongs in the standing rules: every bug fix in
table-tested logic adds a row first.

## Roadmap shape

Order phases so that nothing built early has to be rebuilt:

1. **Spike** (if any) — the hinge risk, before the real schema.
2. **Foundation** — whatever every feature writes through: schema, shared
   domain logic with its test tables, the write path and its authorization,
   CI, and the first means of running the checks that later gates rely on
   (see "Proving a gate"). No user-facing features yet.
3. **A usable core** — the smallest version the builder can use for real.
4. **Breadth** — the remaining features, in order of dependency.
5. **Platforms and hardening** — additional targets, each behind the seam
   reserved for it.
6. **Release** — naming, licensing, removal of any personal sample data,
   user-facing documentation, distribution.

Shared modules come before their consumers, and seams come before the
platforms that plug into them.

### Gates

Give each phase one gate, and say which kind it is:

- **Mechanical gate** — checkable by running something (a test matrix is
  green, real data imports cleanly). It blocks the next phase.
- **Acceptance gate** — needs a person or a period of real use (the builder
  relies on it day to day, a reminder fires on a real phone). It runs
  alongside the next phase, and its result is recorded when it comes in.
  Making it blocking only results in the gate being waived.

The best acceptance gate for a usable core is the builder relying on it in
place of whatever they used before.

### Proving a gate

Each mechanical gate names the check that proves it, and the roadmap places
the means to run that check in or before the phase it guards. Whoever
builds the phase, usually an agent, must be able to run the check without
help; anything only a person can check is an acceptance gate.

What the means are depends on the project:

| Project | Typical means |
|---|---|
| Library | A test suite with example inputs and expected outputs |
| Command-line tool | Scripted runs against fixture files, comparing output |
| Service or API | One command that brings up a local stack, recreatable test data, and a script that exercises it end to end |
| App with a user interface | The same, plus a way to drive the interface: a browser or simulator harness running a few smoke flows |

The foundation phase builds the first of these. A later phase whose gate
needs something more says what will be built to check it, as part of that
phase.

### Standing rules

End the roadmap with the three or four rules that apply in every phase —
tests before changes to table-tested logic, docs updated with deviations,
risky dependency upgrades as their own commits following the procedure the
spike documented.

## Agent notes

Keep them short enough to be read in full every session. Invariants are
general guidelines, not heavy guardrails: the few rules that, if broken,
quietly undo the architecture (where state may live, the single write path,
where a class of logic must go, what must never be copied in). Everything
else is a pointer to the doc that says it.

One invariant belongs in every project's agent notes, because build
sessions add dependencies too: use the versions the docs record and write
against the documentation for those versions, not from memory; and a new
dependency is checked at its current release, held to the same trust bar
as the planned ones, and recorded in the docs in the same change.

## Tracker

A lightweight list, not a planning document: what is next, what is open,
what needs verifying and by whom. When an item is settled it leaves the
tracker, and its outcome lives in the relevant doc.
