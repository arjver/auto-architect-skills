# Decision guide

Used in Stages 1, 3, 4, and 5: what to ask, which decisions cannot wait, how
to tier them, and how to record the result. How to research and choose the
technology itself is in `stack-research.md`.

## Constraints to elicit

Ask the ones whose answer would change a decision. For the rest, state your
assumption and let the user correct it.

| Area | What to find out | What it changes |
|---|---|---|
| Builder | Who writes the code (solo, team, mostly agents) and what they know well | Familiarity outweighs marginal technical merit; agent-built work favors mainstream, well-documented tools |
| Users and scale | How many users, how concurrent, how much data | One boring machine versus anything distributed |
| Platforms and distribution | Web, mobile, desktop, CLI, embedded; app stores; installers | UI technology, shells, where OS integration sits |
| Multi-user | Single-user forever, or sharing, teams, roles later | The ownership model in the data from the first migration |
| Connectivity | Must it work offline or across several devices | Where state lives and who is authoritative |
| Data sensitivity | Personal or regulated data, end-to-end encryption, residency | Can rule out whole architectures |
| Cost | Ceiling for running it; willingness to trade money for time | Hosting model, managed versus self-run |
| Operations | Who runs it, self-hostable or not, uptime expectations | Number of moving parts worth having |
| Openness | Open source or not, license preference | Which dependencies are usable at all |
| Money | Is it sold; billing, plans, entitlements | A payments and entitlement model in the data |
| Incumbent | What users migrate from | Import path and the fields the data model must represent |
| Interop | Formats, protocols, or APIs it must speak | Public contracts that must be right early |
| Ambition | Throwaway prototype, or something to live with | How much of this process applies at all |
| Non-goals | What it will deliberately not do | Everything above |

## Retrofit-hostile inventory

These are the decisions that are cheap now and expensive after code and data
exist. For each category, either decide it or state why it does not apply.

- **Ownership and tenancy.** What owns a record, and what is the permission
  boundary. A schema built on single-user ownership needs its tables, its
  access rules, and its data rewritten when sharing arrives.
- **Identity.** How records and users are identified: generated on the
  client or the server, sortable or not, stable across import and export.
- **Where state lives.** Server-authoritative, local-first, or peer-to-peer;
  how conflicts resolve. Sync added later touches every write path.
- **Per-user versus shared state.** Anything that would be wrong to share
  (preferences, read state, personal reminders) kept apart from shared
  records from the start.
- **Persistent formats and public interfaces.** File formats, wire
  protocols, public APIs, plugin APIs, CLI flags, saved queries — anything
  others will depend on or that gets stored. Version them from the start.
- **Deletion, retention, and history.** Soft or hard delete, what is kept
  forever, what an undo or audit feature will need to have been recorded.
- **Time, money, and locale.** Timezone and calendar semantics, currency
  precision, whether text will ever be translated.
- **Security and privacy posture.** Encryption model, where authorization is
  enforced, compliance scope. Some postures are structurally incompatible
  with otherwise attractive architectures, so settle this before those.
- **Platform targets.** Every platform the project will eventually ship on,
  so that OS-specific capabilities sit behind one interface from the start.
- **Deployment and cost model.** Long-lived processes or per-request
  functions, one machine or many, self-hostable or not.
- **Concurrency and performance envelope.** For systems software: threading
  or async model, single or multiple writers, latency and memory budgets.
- **Dependency licensing.** Whether the licenses of the hinge dependencies
  are compatible with how the project will be distributed.

## Tiers

| Tier | Test | What to do |
|---|---|---|
| Hinge | Reversing it means migrating data, breaking a public contract, or touching most of the codebase; or other decisions depend on it | Decide now with the user. Record rationale and rejected alternatives. If unproven for this combination, make it a spike criterion |
| Default | Cheap to replace: the change stays inside one module or one area of the code | Record the pick and what keeps it replaceable (a wrapper module, or use confined to one place). Do not call it locked. If the user wants to research it, track it as theirs |
| Deferred | Cannot be decided well before implementation | List it with who decides (usually the implementer of a named phase) and the doc where they must record it |

The tier sets how firmly a choice is fixed and whether it is spiked. It does
not set how carefully the choice is made: a core dependency gets the full
research in `stack-research.md` whichever tier it lands in. A swappable
library chosen carelessly still costs the build a replacement.

Tier honestly in both directions. Calling a cheap-to-replace choice locked
invites the first implementer who finds a better fit to override it, which
teaches every later session that the docs are negotiable. Calling a hinge
decision a default is the costlier mistake, because it is then made
casually and found out after data exists. When unsure which a decision is,
treat it as a hinge.

Deferred does not mean unrecorded. Whoever makes a deferred decision writes
it into the contract docs in the same change, with its reason.

## Facts that are not about dependencies

The current-source rules in `stack-research.md` cover dependencies. The same
discipline applies to the other facts a plan rests on:

- **Platform and store rules, pricing, and legal constraints** change.
  Check them at decision time and record the date.
- **How a reference product behaves** is often recalled imprecisely. Mark
  each such claim as unverified and put a verify item on the tracker with
  an owner — usually the user, who can check in the product itself.
- **Separate facts from recommendations** when reporting, so the user can
  see which parts were checked and which are judgment.

## Decision record

Keep one table on disk from the moment the first decision settles. It
becomes the decisions section of the architecture doc.

| Decision | Tier | Choice | Version · date checked | Why (requirements it meets) | Alternatives (one line each; mark the spike fallback, or "clear-cut") | Status |
|---|---|---|---|---|---|---|

The version column applies to dependencies and holds the current stable
release that was looked up, with the date. Leave it empty for structural
decisions.

Status values: `recommended` · `ruled by user (date)` · `pending user
research` · `validated by spike` · `superseded by <decision>`.

Never delete a superseded row. The reason a choice was abandoned is what
stops a later session from proposing it again.
