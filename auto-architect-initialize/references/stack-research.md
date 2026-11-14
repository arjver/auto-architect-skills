# Stack and dependency research

Used in Stage 3. How to choose the technology the project is built on: what
needs a choice, whether to adopt or build, how to research it, the rules on
current sources, what to prefer, what makes a dependency trustworthy
enough, and how to
bring it to the user.

## What needs a choice

List every component before choosing any. Typical entries — drop what does
not apply and add the project's own:

- Language and runtime
- Application framework, per platform target
- UI layer: component library and styling approach
- Data store, data access, and migrations
- Client-side state, and any sync or caching layer
- Authentication and sessions
- Background work: jobs, scheduling, messaging
- One entry per hard part from Stage 2 (the date library, the parser, the
  payments provider, the drag-and-drop library)
- Packaging and distribution, per target
- Build, test, lint, and CI tooling
- Hosting and deployment
- Third-party services (email, push, payments, file storage)

Anything on this list that the project's structure or a hard part rests on
is a **core dependency** and gets the full procedure below. Minor tooling
gets a current-version check and a one-line pick.

## Adopt or build

- **Adopt** when the problem is hard, well understood, and already solved
  by something mature: calendar and timezone math, cryptography and
  authentication, sync, parsing of standard formats. Building these means
  rediscovering years of other people's bugs.
- **Build** when the need is small or specific to this project, when a
  dependency would bring far more than is used, or when nothing available
  clears the trust bar (below) and the thing is small enough to own.
- **An obscure package is almost never the answer.** A repository with a
  few stars and no track record has to be relied on like a trusted
  dependency and maintained like the project's own code. If a trusted
  option exists, use that; otherwise build it. The exception is narrow: a niche
  problem too complex to build, where there is a specific reason to believe
  this package is sound. That is a judgment for the architect and the user
  together, and the reason is recorded.

### Wrapping what is adopted

Putting a dependency behind one module of the project's own keeps it
replaceable, and it means the project's tests, not the dependency's, define
correct behavior. Whether to do it is a judgment about cost:

- **Worth it** for a dependency with a narrow call surface that carries a
  hard part: date math, a parser, a payments client.
- **Not worth it** for a dependency that shapes the code around it, such as
  a UI framework or a sync layer used throughout. An abstraction over one
  of those leaks, hides the features it was chosen for, and costs more than
  the replacement it insures against. There the protection is the research,
  the spike, and data kept in a portable form.

Say which case each core dependency is, so the implementer does not add or
omit a wrapper by habit.

## Research procedure

For each core dependency:

1. **Survey the current field.** Search for it; do not list candidates from
   memory. The field includes tools released or matured after your
   knowledge ends, and the option you remember as standard may have been
   overtaken, abandoned, or relicensed. Find out what the ecosystem has
   moved toward and away from recently, and why.
2. **Derive the requirements from this project** — the specific, unusual
   ones. "Writes must be validated on the server because projects will be
   shared" sorts candidates better than any generic comparison.
3. **Shortlist the serious candidates**, usually two to four, and name what
   each would do better than the others. Sometimes only one survives the
   requirements; that is a finding, not a gap in the research.
4. **Check each candidate at its current release**, from primary sources:
   its documentation, its repository, its release notes.

   | Check | Why |
   |---|---|
   | Latest stable version and its release date | The version that will be installed and written into the docs |
   | Release cadence and most recent activity | Whether it is alive |
   | Who maintains it | One person, a team, or a company with a reason to continue |
   | Breaking-change history and upgrade notes | What staying current will cost |
   | Issues affecting the planned use | Known problems in exactly the area the project depends on |
   | License, pricing, and hosted-service terms | Whether it can be used and distributed as planned |
   | Support for the exact combination planned | Whether it works with the other picks, on the target platforms |

5. **Confirm the capabilities the project depends on** in the documentation
   for the current release. APIs are renamed, removed, and added between
   releases, so a feature remembered from an older one proves nothing.
6. **Follow what it forces.** A dependency often dictates others (a sync
   engine that requires one database, a framework that requires one host).
   Present the whole chain, not the single pick.
7. **Name the exit cost**: what replacing it later would involve, and what
   can be done now to lower that (a wrapper module where it is worth its
   cost, a portable storage format).
8. **Recommend one, with its honest weaknesses, and set out every
   defensible alternative** with the trade-off that would make someone
   choose it. If nothing else is defensible, say the choice is clear-cut
   and why; do not invent a contest. For a choice that will be spiked,
   record which alternative, if any, is the fallback should the spike fail.

Use parallel read-only research agents for breadth, and read the primary
source yourself for any claim a decision rests on. Comparison articles are
a way to find candidates, not evidence about them: many are out of date,
and many are written by one of the vendors.

Prefer a dependency's best-supported path over a clever arrangement,
especially for the riskiest dependency in the stack.

## Current-source rules

These apply to every dependency, however small.

- **Nothing is recommended, described, or compared from memory alone.**
  Memory is a starting point for the search and nothing more.
- **The version written into the docs is the current stable release,
  looked up at decision time, with the date.** Never a version number
  recalled.
- **Features and limits are read from the documentation for that release.**
- **When a source contradicts memory, the source wins.** If it also
  contradicts something already said to the user, correct that explicitly.
- **A prerelease is used only by the user's explicit decision**, recorded
  with the reason.
- **If current sources cannot be reached**, say so before Stage 3 begins.
  Ask the user to enable access or to supply the documentation and
  versions. No dependency is recorded as decided until its current release
  has been checked.
- **The rule carries into the build.** The spike brief and the agent notes
  tell implementers to use the recorded versions and to write against the
  documentation for those versions.

## What to prefer

All else equal, prefer tools with these properties. Raise them with the
user, who may weigh them differently and will have preferences of their own.

- **Type safety end to end.** Strong static types, with types generated or
  inferred across boundaries (schema to queries to client) over
  hand-written copies that have to be kept in sync.
- **Current design.** The approach the ecosystem now considers good
  practice, not an older one kept alive by inertia.
- **Active maintenance.** Regular releases and answered issues.
- **Good documentation and clear errors.** Both matter more when agents
  write most of the code.
- **Explicit over implicit.** A small, composable interface over a large
  one that works by convention and hidden behavior.
- **Open formats.** Data stored in a standard or portable form, so the
  tool can be replaced without converting the data.
- **First-class support for the planned combination**, over an integration
  that technically works.
- **Fit with the constraints**: license, self-hosting, cost, and what the
  people or agents writing the code already know well.

## Trustworthy enough

The target is the modern, well-designed option that fits this project and
has earned enough trust to rely on. The trust bar is about evidence, not
age: a recent tool can clear it, and a long-lived one can fail it.

| Signal | Clears the bar | Does not |
|---|---|---|
| Adoption | Used for real by others, visibly: production users, an active community, healthy usage for its niche | A few stars, demos, and announcements |
| Who is behind it | A team, a company, or a single maintainer with a track record | An unknown author and no adoption |
| Activity | Regular releases, issues answered | Long inactive |
| Release discipline | Stable releases, a changelog, a documented upgrade path | Prerelease only, or breaking changes without notes |

No single signal decides. Weigh them together:

- **Young is not the same as obscure.** A newer tool with credible people
  behind it, real adoption, and active development is a legitimate pick,
  and often the best-designed one available. Choosing it over an older
  incumbent is right when it fits the project better. What youth calls for
  is care in proportion to what rests on the tool: spike it if it is a
  hinge decision, pin the exact version, expect its API to change, record a
  fallback if a defensible one exists, and tell the user plainly.
- **A single maintainer is not a failure.** Many heavily used, well-run
  projects have one. A single maintainer with minimal adoption is.
- **Old is not the same as trustworthy.** An unmaintained library fails the
  bar however long it has existed.
- **Popular is not the same as fitting.** Usage numbers say nothing about
  this project's requirements.
- **Obscure fails the bar**: minimal adoption and nobody credible behind
  it. Apart from the narrow exception under "Adopt or build", when nothing
  trustworthy fits, the default is to build.

## Bringing it to the user

The user agrees every core dependency. Make that easy:

- Once the picks cohere, show the whole stack as one table: component,
  pick, version checked, one-line reason, tier.
- Go through the contested or close choices one at a time: the
  recommendation, each defensible alternative with the trade-off that would
  favor it, and what is still uncertain.
- Where a choice is clear-cut, say so in a line with the reason and move
  on. Not every pick has a real alternative.
- Say which claims were checked against current sources and when.
- Ask what they already know, like, and refuse to use. Familiarity is a
  legitimate reason to pick a slightly weaker tool.
- If they want to research a choice themselves, record it as pending and
  theirs. Do not record it as decided.
