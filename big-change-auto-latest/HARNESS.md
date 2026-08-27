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
| `mechanical` | Work the prompt can fully specify (proven recipe, traps enumerated) | Devin `run_subagent`, profile `big-change-mechanical` (`gpt-5-6-luna-high`) |
| `strong` | First-of-a-kind units, cross-cutting hard parts, non-trivial in-flight choices | Devin `run_subagent`, profile `big-change-strong` (`gpt-5-6-sol-medium`) |
| `frontier` | Rare — judgment the prompt can't pre-make | Devin `run_subagent`, profile `big-change-frontier` (`gpt-5-6-sol-high`) |

How to choose between tiers is process, not harness config — see the tier
guidance in `references/subagent-executor-guide.md`.

## Verification helpers

| Helper | Used for | Spawn as |
|---|---|---|
| `sweep` | Laborious mechanical verification: cross-commit mess sweeps, universal-claim hunts across many files | Devin `run_subagent`, profile `big-change-sweep` (`gpt-5-6-luna-high`); keep the dispatch prompt read-only |
| `vision` | Browser smoke checks of UI-affecting phases (smoke-level only, sparingly) | Devin `run_subagent`, profile `big-change-visual` (`gpt-5-6-luna-high`); dispatch in the foreground and instruct it to load the `core` skill and use the `agent-browser` CLI |

### Vision dispatch requirement

Every prompt dispatched to `big-change-visual` must include:

> Load the agent-browser `core` skill, then use the `agent-browser` CLI for this
> browser check. Do not use `browser_preview`.

The dispatch must also provide the exact URL, steps to perform, expected
results, and whether authentication is required.

## Capability flags

| Capability | Value | Fallback the architect must use if `no` |
|---|---|---|
| Resumable executors (can message a finished agent to continue with its context) | yes — call `run_subagent` with the prior agent ID in `resume` | Corrections become self-contained mini-briefs for a fresh executor (see subagent-executor-guide.md) |
| Vision/browser agent available | yes — `big-change-visual` | UI checks are delegated to the user with exact steps and expected outcomes |
| Executors share the architect's working tree | yes (sequential-only makes this safe) | If executors run remotely, the architect fetches the pushed phase branch before verifying. (Executors push the phase branch and open the phase PR in either case.) |

## Notes

- The five custom profiles live in `~/.config/devin/agents/`. Their prompts are
  deliberately general-purpose; the architect's executor or verification
  dispatch prompt defines the work.
- Run implementation executors in the foreground so required write and shell
  permissions can be approved. Background subagents receive only permissions
  already approved in the parent session; unapproved tool calls are denied.
- Keep implementation executors sequential because all profiles share the
  architect's working tree. Read-only sweeps may run in parallel.
