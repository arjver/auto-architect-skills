# Harness profile (user-editable)

This file maps the skill's abstract executor tiers and helper agents to what
YOUR coding harness can actually spawn. The architect reads it at kickoff,
confirms the roster with you, and copies it into the plan doc. Edit it to
match the harness you're running the architect in.

The skill's process is written against the abstract names on the left; only
this file knows the concrete spawn mechanics on the right.

## Executor tiers

| Tier | Used for | Spawn as |
|---|---|---|
| `mechanical` | Work the prompt can fully specify (proven recipe, traps enumerated) | Agent tool, `subagent_type: general-purpose`, `model: sonnet` |
| `strong` | First-of-a-kind units, cross-cutting hard parts, non-trivial in-flight choices | Agent tool, `subagent_type: general-purpose`, `model: opus` |
| `frontier` | Rare — judgment-heavy work that can't be fully specified into a prompt; the architect exists to absorb judgment calls, so use only when a task genuinely warrants it | Agent tool, `subagent_type: general-purpose`, `model: fable` |

How to choose between tiers is process, not harness config — see the tier
guidance in `references/subagent-executor-guide.md`.

## Verification helpers

| Helper | Used for | Spawn as |
|---|---|---|
| `sweep` | Laborious mechanical verification: cross-commit mess sweeps, universal-claim hunts across many files | Agent tool, `subagent_type: Explore` (read-only), `model: sonnet` |
| `vision` | Browser smoke checks of UI-affecting phases (smoke-level only, sparingly) | Agent tool, `subagent_type: general-purpose`, `model: haiku`, instructed to use the harness's browser tools |

## Capability flags

| Capability | Value | Fallback the architect must use if `no` |
|---|---|---|
| Resumable executors (can message a finished agent to continue with its context) | yes — `SendMessage` by agent name/ID | Corrections become self-contained mini-briefs for a fresh executor (see subagent-executor-guide.md) |
| Vision/browser agent available | yes | UI checks are delegated to the user with exact steps and expected outcomes |
| Executors share the architect's working tree | yes (sequential-only makes this safe) | If executors run remotely (e.g. Devin), the architect fetches the pushed phase branch before verifying. (Executors push the phase branch and open the phase PR in either case.) |

## Notes

- Executors inherit this session's permission mode — the architect surfaces
  this at kickoff.
- Example for a harness with user-created subagents (e.g. Devin): create the
  executor subagents yourself first, then fill the "Spawn as" column with
  their names, set "Resumable executors" per that harness's behavior, and set
  the working-tree flag to `no` (remote executors push their phase branch).
