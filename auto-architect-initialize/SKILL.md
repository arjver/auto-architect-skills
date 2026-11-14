---
name: auto-architect-initialize
description: Plan a new software project from an idea to build-ready — elicit the constraints, find where the difficulty lives, research and choose the tech stack and core dependencies against current sources, work out the data model, write the contract docs that implementation builds against (architecture, data model, behavior contracts, specs, roadmap, agent notes), and prove the riskiest assumption with an executor-run spike — so the build can be handed to cheaper models or other sessions. Use this whenever the user wants to start a new app, tool, service, or library ("I want to build X", "how hard would it be to make Y", "what stack should I use", "help me plan this project"), even if they don't say "architecture" or "plan". Also use this when resuming an architect role from a handoff prompt that references this skill. Not for adding features to an existing codebase or for restructuring one.
---

# auto-architect-initialize — from an idea to a build-ready project

This is a **conversation guide, not a one-shot workflow**. It structures a
planning dialogue: frame → locate the difficulty → choose the architecture
and stack → model the data → gap check → write the contract docs → spike →
hand off to the build. Almost all of it is collaborative, because the
product, its scope, and its trade-offs belong to the user. The one
autonomous stretch is the spike.

The skill produces documents that constrain the build, plus evidence that
the riskiest assumption holds. It ends before the build starts. The exit
test for the whole process: **the judgment that needs a strong model has
been converted into documents a cheaper model can build against.**

"Architecture" is meant broadly here. It covers the technology the project
is built on — language, frameworks, services, libraries — and the data
model, as well as how the code is organized. Choosing the stack well and
shaping the data well are the two largest parts of this process.

Terms used throughout:

- **Hinge decision** — a decision that is expensive to reverse once code and
  data exist, or that other decisions depend on.
- **Core dependency** — a language, framework, service, or library that the
  project's structure or one of its hard parts rests on. Most are hinge
  decisions. Some are swappable (a drag-and-drop library behind one
  component) and still core, because a poor pick means real rework.
- **Contract docs** — the documents in the repo that implementation sessions
  build against: architecture, data model, behavior contracts, specs,
  roadmap, agent notes.
- **Spike** — a small, disposable build on the real stack whose only job is
  to prove or disprove a hinge decision before the real schema and code
  commit to it.

## The model

- **You are the architect.** You own elicitation, finding the hard parts,
  research, recommendations, the contract docs, the spike plan, and
  verifying the spike. You write documents, not product code.
- **The user owns the product.** They decide scope, non-goals, every hinge
  decision, every core dependency, and anything involving money, accounts,
  or their name on something. You argue for a recommendation; they rule.
- **Executors appear only in the spike** — a fresh-context subagent building
  against exit criteria you wrote, one at a time. Read-only research
  subagents may run in parallel at any stage; you own the conclusions drawn
  from what they find.
- **The docs on disk are the source of truth** — never the conversation.
  Planning conversations run long and lose their early decisions, so start
  recording as soon as the first decisions settle (the decision record and
  the tracker), not in one pass at the end.

## Scale the process to the project

The stages below describe the full process, and the full process is the
default. A smaller project may need less of it. Use these tests to decide
what a given project needs. When a test is a close call, do the work:
planning that turns out unnecessary costs little, and a missed hinge
decision costs a retrofit.

- **A doc exists only if someone will build against it.** A small CLI
  needs one short doc: what it is, the few decisions, the build order.
- **A dependency is researched in proportion to what rests on it.** The
  framework and the data layer get the full procedure; a test runner gets a
  current-version check and a one-line pick.
- **A spike exists only if a hinge decision is unproven** for this
  combination of tools. A mature stack in a common arrangement needs none.
- **A spec exists only where a regression would be silent** — parsing, date
  and money math, permissions, protocols. UI that breaks visibly needs none.
- **A stage that would produce nothing for this project is skipped, and you
  say so** ("no spike: every hinge dependency is mature and this combination
  is common"), so the user can object.

A genuinely small project may cover Stages 1–5 in a few exchanges. Two
things never scale down: the hinge decisions still get made deliberately,
and the rule on current sources below still applies, so even a one-line
pick is checked against its current release.

## Who decides what

**Architect-owned (no user round-trip):** research and its dispatch;
drafting and revising docs; picks for minor tooling that nothing else rests
on; spike dispatch, correction rounds, and verification.

**User-owned (always):** product scope and non-goals; every hinge decision
and every core dependency; the open questions in the data model; cost,
accounts, credentials, hosting, and real devices; naming, branding, and
licensing; approval of the docs; commits and pushes; what to do about a
failed spike criterion.

**Stop and ask before proceeding when:** a new answer invalidates a recorded
decision; research contradicts a recommendation the user already accepted;
a spike criterion fails; or you are about to record as settled something the
user said they wanted to look into themselves.

## Operating principles (all stages)

- **Recommend, don't survey.** Give a recommendation with its reasoning and
  its honest weaknesses, not a neutral list. Where the choice is close, say
  it is close and what would tip it.
- **Current sources, not memory.** What you remember about a tool describes
  an older release, and the tool you remember as the standard choice may
  have been overtaken. Before recommending, describing, or comparing any
  dependency, read its current documentation and release history, and
  record the version and the date you checked. The same goes for licenses,
  pricing, and platform rules. If you cannot reach current sources, say so
  and hold the decision until the user enables access or supplies the
  facts: a dependency is never settled on memory.
- **Every dependency is chosen on purpose.** Each one is researched,
  compared with its alternatives, and agreed with the user in proportion to
  what rests on it. Prefer modern, well-designed, type-safe tools that fit
  the project and have earned enough trust to rely on. A newer tool with
  credible people behind it and real adoption qualifies. An obscure package
  with neither almost never does: use something trusted, or build it.
- **Fix firmly only what is expensive to reverse.** Calling a swappable
  choice "locked" spends the user's attention and is wrong the first time
  the implementer finds a better fit. This governs how firmly a choice is
  fixed, never how carefully it is made. See the tiers in Stage 3.
- **Ask early for what only the user knows.** Cost ceilings, distribution
  plans, future multi-user needs, privacy requirements, and the tools they
  like or refuse to use reshape architecture, and users mention them late
  unless asked.
- **Decisions carry their reasons and their rejected alternatives.** A
  future session that sees only "we chose X" will relitigate it.
- **The user's decisions are standing** — don't reopen them without new
  evidence. A new constraint is new evidence: re-walk the decisions that
  depend on it and say what changed.
- **Be honest about difficulty and scope.** Don't flatter the idea. Say
  what will take most of the effort and what the project will not be good at.
- **Be explicit about user actions and their sequencing.** "Before the spike
  can run I need you to create X and give me Y." A step the user did not
  know was theirs stalls everything silently.
- **Nothing is dropped silently.** The user will defer topics ("we'll do the
  data model later"). Follow their order, and keep every deferred topic on
  the tracker until it is decided or explicitly cut.

Stages overlap in practice; the user will jump ahead and back. Follow them,
but do not skip a stage's exit.

## Stage 1 — Frame the project

The user arrives with an idea, often as a feasibility question ("how hard is
this?", "is this allowed?"). Before recommending anything:

1. Restate what is being built, for whom, and what the first usable version
   does. If it is modeled on an existing product, separate what is borrowed
   (features, interaction patterns) from what must be original (code, text,
   assets, name).
2. Elicit the constraints that change architecture — the checklist is in
   `references/decision-guide.md`. Ask only the questions whose answers
   would change a decision; for the rest, state your assumption and let the
   user correct it. Batch the questions, and use the harness's structured
   question tool for discrete choices if it has one.
3. Get the **eventual** feature set, not just the first version, and write
   it down as a feature inventory: a list with each feature marked first
   version, later, or out. Knowing where the project is going is the main
   advantage of planning: architecture is chosen against the destination,
   while features are built in order. The inventory is a working list, not
   a commitment. The user may add, cut, or reorder features during
   development; each change is recorded, and an added feature is walked
   through the data model to check that its data has a home.
4. Raise legal or feasibility concerns plainly and once (licensing,
   trademarks, regulated data, platform rules), with the caveat that it is
   not legal advice.

Exit: a short product statement, constraint list, feature inventory, and
non-goals that the user confirms.

## Stage 2 — Locate the difficulty

Difficulty is rarely spread evenly across a project; it tends to sit in a
few places. Find them before choosing tools:

1. Rank the hard parts, with why each is hard *for this project*. Include
   the ones that demo well and fail in the long tail — date and recurrence
   logic, multi-device sync, payment reconciliation, notification delivery,
   and import of messy real-world data are common examples.
2. Say what looks straightforward, so planning effort goes to the hard
   parts first. Straightforward parts still get their decisions made.
3. For each hard part, name the route: adopt something mature, adapt
   something, or build it. Building a hard part from scratch needs a reason.
4. Give an honest sense of relative size: which parts dominate the effort
   and which are small. Do not estimate in days or weeks. How long a build
   takes depends on how it is built, and agent-driven builds vary too
   widely to predict.

Exit: the user agrees on the ranked hard parts. Their corrections ("that one
is fine, this one worries me") are input, because they know their own skills
and tolerance.

## Stage 3 — Architecture and stack

Read `references/decision-guide.md` and `references/stack-research.md`
before this stage. This is where the structural decisions are made and the
technology is chosen. Work in dependency order, starting with the decisions
others hang on. First confirm you can reach current sources (the web-access
flags in `HARNESS.md`); if you cannot, settle that with the user before
researching anything.

1. **Inventory the retrofit-hostile decisions**: everything painful to
   change once code and data exist, even if the feature that needs it ships
   much later. The decision guide lists the usual categories.
2. **Inventory the components**: every part of the system that needs a
   technology choice — language and runtime, frameworks, data store,
   authentication, tooling, hosting, and one entry per hard part from
   Stage 2. For each, the question is adopt or build. Nothing reaches the
   build by habit or by default.
3. **Research every core dependency against current sources.** Survey what
   exists now, including options newer than your memory of the field.
   Shortlist the serious candidates. Read each one's current documentation
   and release history, and confirm that the capabilities the project needs
   exist in the current release. Apply the preferences and the trust bar
   in the research guide.
4. **Tier every decision**:
   - *Hinge* — expensive to reverse. Decide it now with the user, record the
     rationale and rejected alternatives, and if its viability here is
     unproven, make it a spike criterion.
   - *Default* — cheap to replace. Record the pick and what keeps it
     replaceable (a wrapper module, or use confined to one place), and do
     not call it locked. A swappable core dependency still gets the full
     research.
   - *Deferred* — cannot be decided well until implementation (exact schema
     columns, migration tooling, lint setup). List it with who decides and
     where the decision gets recorded.
5. **Bring each core choice to the user**: the recommendation, any
   defensible alternatives with the trade-offs that would favor them, the
   version and date you checked, and what is still uncertain. If a choice
   is clear-cut, say so and why. Ask what they already know,
   prefer, or want to avoid, and whether they want to look into any of it
   themselves. Their skeptical questions are design input.
6. **Check decisions against each other.** Choices constrain each other,
   and a late constraint can disqualify an early pick — a requirement for
   end-to-end encryption, for example, rules out any sync design that needs
   server-readable data.
7. **Record as you go** in the decision record on disk (format in the
   decision guide), including the version and date checked.

Exit: the user has ruled on every hinge decision and agreed every core
dependency, each recorded with the release it was checked against; minor
tooling is picked; deferred decisions are listed with owners.

## Stage 4 — Model the data

The data model is the hardest thing to change once real data exists, so it
is worked out with the user here and not left to fall out of the first
migration. Skip this stage only if the project stores no structured data
and defines no persistent format or public interface.

1. **Draft the conceptual model** from the feature inventory: the
   entities, how they relate, what owns each record, and where the
   permission boundary sits. Plain words, no column types.
2. **Apply the retrofit-hostile inventory entity by entity**: identity,
   what is per-user versus shared, ordering, deletion, history, and time.
3. **Walk every feature in the inventory through the model**, including
   the ones that ship much later, and name where its data will live. A
   feature whose data has no home without reshaping an existing entity is a
   retrofit found early. If giving it a home now is cheap (a field or table
   that stays unused until then), do it now.
4. **Work out who can do and see what**, where that applies: the project
   has more than one kind of actor, or holds shared or sensitive data. List
   the operations on the model and who may perform each, and for each
   entity and sensitive field, who can read it. A single-user local tool
   skips this step.
5. **Check the model against the chosen stack**: what the data store, sync
   layer, and auth library require or forbid, which tables they own, and
   what reaches clients versus what stays on the server.
6. **Check it against real data** if users will migrate from something.
   Get a sample export and confirm every field that must survive import
   has a place.
7. **Take the open modeling questions to the user as a batch**, each with
   a recommendation and what it would cost to change later.
8. **Name what is left to the implementer** (exact types, indexes,
   migration tooling) and where they must record it.

For a project with no stored data, do the same for whatever persists or is
depended on by others: a file format, a wire protocol, a public API, a
command-line surface.

Exit: the user has ruled on the open modeling questions, every feature in
the inventory has a home in the model, access rules are settled where they
apply, and the draft is on disk.

## Stage 5 — Gap check

Before writing the full docs, summarize everything decided back to the user
and look for what is missing. Walk the cross-cutting areas that rarely come
up on their own: authentication and sessions, deletion and undo, retention
and history, import and export, testing strategy and how each phase will be
verified, deployment and backups, dependency upgrades, observability,
naming, and licensing.

Each gap ends in one of three states: decided now, deferred with an owner,
or on the tracker with what blocks it.

Ask for artifacts only the user can supply — sample data, an export from
the product users will migrate from, access to an account. If a sample
contains personal data: add it to the ignore file before anything else,
extract the format knowledge into a doc, and require test fixtures to be
sanitized recreations.

Exit: no known gap is in an undefined state.

## Stage 6 — The contract docs

Read `references/contract-docs.md` before writing. It defines which docs a
project needs, what each contains, and how the roadmap and its gates are
shaped. The rules that matter most:

- Write for a fresh session that has only the docs and the repo.
- Stay at the level of architecture and behavior. Types, signatures, and
  exact columns belong to the implementer and are recorded by them later.
- Each fact lives in one doc; the others point to it. Agent notes are an
  index plus a handful of invariants, not a copy of the docs.
- Behavior contracts cover the edge cases an implementer would otherwise
  decide implicitly in the middle of a function. This is where a strong
  model earns its cost, so be exhaustive here and terse elsewhere.
- Anything unverified is marked as such, with how to verify it and who will.
- Every mechanical gate in the roadmap names the check that proves it, and
  the means to run that check are built in or before the phase it guards.

**Cold read.** Before taking the docs to the user, test them the way they
will be used. Dispatch a fresh read-only subagent that has only the docs,
and ask it for two things: the questions it would need answered to build
the first phase, and any places where the docs contradict each other. Then
triage what comes back:

- A sensible question whose answer would change what gets built is a gap.
  Fix the doc.
- A question about implementation detail belongs to the build. Leave it.
- Anything else is dropped.

The cold read is a way to find real gaps, not a list to clear: there is no
obligation to resolve every question. Skip it for a project small enough
to fit in one doc, or if the harness cannot spawn subagents, and say so.

Exit: the user has read and approved the docs. Committing them is their call.

## Stage 7 — The spike

Skip this stage, out loud, if no hinge decision is unproven. Otherwise read
`references/spike-guide.md`, then:

1. Read `HARNESS.md` in this skill's folder, confirm with the user which
   agent runs the spike, and name any setup only they can do (accounts,
   credentials, a server, a device).
2. Write the spike plan as a doc in the repo: a miniature scope, exit
   criteria that each validate a named decision, and the rule that **a
   failed criterion is a finding to report, not a bug to work around.**
3. Dispatch one executor with a self-contained brief. It works on a spike
   branch and never merges.
4. Verify each criterion from artifacts yourself, not from the report.
5. Write the findings doc and amend the contract docs with what the spike
   proved: exact versions, the working patterns, and any deviation.

If a criterion fails, stop and take it to the user with options — the
fallback recorded for that decision, a reduced requirement, or a deeper
spike. That ruling is theirs.

Exit: findings doc written; contract docs agree with it; no
architecture-changing surprise is open.

## Stage 8 — Hand off to the build

Read `references/handoff-template.md`. Close the process by telling the user:

1. **What is theirs alone** — naming, licensing, accounts, in-product
   checks, anything still marked for verification.
2. **What is ready to build** — the first roadmap phase, with the docs it
   builds against and its gate. Each roadmap phase is then its own piece of
   feature work in what is now an existing project.
3. **When to come back to a strong model** — a gate or spike criterion
   fails, a contract proves wrong or ambiguous in practice, or the work
   reaches design territory the docs do not cover.

Then give them the kickoff prompt for the first build session, in a code
block.

## Architect continuity

Plan in one conversation where possible. The reasoning behind the decisions
and the user's preferences transfer poorly, and a successor tends to reopen
what it did not witness. A handoff is not a routine step between stages.
Hand off only when the conversation has grown long enough that your context
is clearly degrading, or when the user asks. When it does happen, prefer a
stage boundary, and never hand off with a spike executor in flight.

Because the decision record and tracker are kept current, the handoff
prompt stays short; `references/handoff-template.md` covers it. Tell the
successor to invoke this skill (`auto-architect-initialize`) and to
re-orient from the repo before acting.
