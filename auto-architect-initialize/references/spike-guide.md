# Spike guide

How to plan, dispatch, and verify the spike in Stage 7.

## Whether to spike

Spike when a hinge decision rests on something unproven for this project:

- a young or fast-moving dependency;
- an unusual combination (one tool running inside another, or on a platform
  it was not designed around);
- a performance, capacity, or cost assumption;
- a platform capability or distribution rule;
- a third-party service behaving as its documentation says.

Do not spike a mature stack in a common arrangement — say so and skip. A
spike is also not a prototype of the product: it has no real schema, no
features, and no polish.

If several hinge decisions are unproven and share a stack, one spike carries
criteria for all of them. If they do not share a stack, run separate spikes
one after another.

## The spike plan

A doc in the repo. Skeleton:

```markdown
# Spike plan

Goal: what this validates, and before which commitment (usually the real
schema). An effort limit, in executor sessions or correction rounds, not
calendar time. The stop rule, stated here in full.

## Scope
The real stack and project layout, with a deliberately miniature model —
two or three tables or the smallest equivalent. Named as NOT the real one.

## Exit criteria (each must demonstrably pass)
1. <criterion> — validates <decision>. Verified by <check>.
...

## Out of scope
What a diligent executor would be tempted to add.

## Deliverable
The findings doc. The code may be promoted or discarded; the findings doc
is the required artifact.
```

Rules for exit criteria:

- **Each names the decision it validates** and is demonstrable — something
  can be run or observed, not asserted.
- **Include the failure paths.** A rejected write rolling back cleanly, an
  expired credential refreshing, a dropped connection recovering. The happy
  path almost always works; these are what the decision actually rests on.
- **Include the operational realities** that otherwise surface late in the
  build:
  changing the schema with data present, upgrading the dependency, running
  on the target hardware or budget, backup and restore.
- **One criterion pins exact versions** and records the upgrade procedure.
- **State how each is verified.** Prefer an automated check. Where only a
  manual check is possible, write the exact steps.
- **The stop rule:** if a criterion fails, the executor stops and reports.
  A failure here is information about the architecture. A workaround hides
  it until the real build depends on it.

## Dispatch

One executor, fresh context, at the tier `HARNESS.md` maps for first-of-a-
kind work. A spike is integration work on unfamiliar ground, so do not
under-tier it. The brief is self-contained — the executor has the repo and
none of this conversation:

1. **Role and scope**: implement the spike plan, nothing beyond it.
2. **Read first**: the spike plan, the architecture doc, the agent notes.
3. **Branch**: work on a spike branch. Never merge, never touch main.
4. **Ground rules**, each with its reason:
   - Ordinary debugging is the executor's job. A failed criterion is not
     ordinary debugging — stop and report it.
   - Keep the model miniature. Do not start the real schema.
   - Install the versions in the decision record and write against the
     documentation for those versions. Code written from memory targets an
     older release. If a newer stable release has appeared, say so in the
     report; do not switch to it.
   - Do the work directly; do not delegate implementation further.
   - Secrets, accounts, and anything touching a real server are the user's.
     Name what was needed and wait.
5. **Per criterion**: what to build, how it will be checked, and any trap
   you already know about.
6. **Leave the checks runnable.** A script or test per criterion where
   possible, so the architect can re-run it.
7. **Final report**: per criterion — pass or fail, how it was demonstrated,
   and the pattern that worked, described well enough to reuse; exact
   versions; anything that contradicted the contract docs; what was not
   done; the branch name and commit list.

Run it in the foreground if the harness needs permission prompts approved.

## Verification

Reports are directionally honest and wrong in specific, load-bearing
details. Verify from artifacts before accepting:

- **Re-run every runnable check yourself** on the spike branch. A reported
  pass is evidence of what happened in the executor's context, not of the
  branch's current state.
- **Manual criteria** (two devices, a real server, a store rule): use the
  browser helper if `HARNESS.md` has one, or give the user exact steps and
  the expected result. Record in the findings which criteria were verified
  manually, and by whom.
- **Check that the miniature model stayed miniature**, and that nothing was
  quietly substituted — a criterion met by a different mechanism than the
  one the architecture relies on has not validated the decision.
- **Corrections** go to a fresh executor with a short brief (branch, the
  finding with evidence, the fix, what to re-run), unless the fix is a few
  lines you can apply and re-verify yourself.

## Findings doc

```markdown
# Spike findings

Status: where the spike code lives (branch or tag), and what was promoted.

## Versions validated
| Component | Version |

## Exit criteria
### 1. <criterion>
Result. How it was verified (automated / manual, by whom). The pattern that
worked, in enough detail to implement again. Where it now lives if promoted.

## Deviations affecting the contract docs
| Topic | Spike result | Resolution |
```

## Disposition

**All criteria pass:**

- Amend the contract docs so they agree with the findings: pinned versions,
  the proven patterns, the upgrade procedure in the roadmap's standing rules.
- Mark the validated rows in the decision record.
- Preserve the spike (a tag on the branch is enough). Promote patterns, not
  the miniature model; whether any code is carried forward is decided piece
  by piece.

**A criterion fails:**

- Stop. Establish whether the failure is the dependency, the combination,
  or the criterion being wrong.
- Take it to the user with options and a recommendation: switch to the
  fallback recorded for that decision if there is one, relax the
  requirement the criterion protects, or run a narrower follow-up spike.
- Record the ruling. If the decision changes, mark the old row superseded
  and re-walk every decision that depended on it before continuing.
