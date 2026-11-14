# Harness profile (user-editable)

This file maps the skill's abstract agent roles to what YOUR coding harness
can actually spawn. The architect reads it twice: before Stage 3, for the
web-access flags that stack research depends on, and before Stage 7 (the
spike), when it confirms the roster with you and copies it into the spike
plan. Edit it to match the harness you're running the architect in.

## Spike executor

| Tier | Used for | Spawn as |
|---|---|---|
| `strong` | The spike: first-of-a-kind integration work against exit criteria | Devin `run_subagent`, profile `big-change-strong` (`gpt-5-6-sol-medium`) |
| `frontier` | Rare — a spike whose criteria need judgment the brief can't pre-make | Devin `run_subagent`, profile `big-change-frontier` (`gpt-5-6-sol-high`) |

## Helpers

| Helper | Used for | Spawn as |
|---|---|---|
| `research` | Read-only breadth research: library landscape, maintenance status, platform limits. May run in parallel. Also runs the cold read of the contract docs in Stage 6 | Devin `run_subagent`, profile `big-change-sweep` (`gpt-5-6-luna-high`); keep the dispatch prompt read-only |
| `vision` | Browser checks of spike criteria that can only be observed in a UI | Devin `run_subagent`, profile `big-change-visual` (`gpt-5-6-luna-high`); dispatch in the foreground and instruct it to load the `core` skill and use the `agent-browser` CLI |

## Capability flags

| Capability | Value | Fallback the architect must use if `no` |
|---|---|---|
| Web search available to the architect | not yet confirmed for this harness | Stack research cannot be done from memory. Before Stage 3, ask the user to enable web access or to supply current documentation and versions; record no dependency as decided until its current release has been checked |
| Web search available to `research` helpers | not yet confirmed for this harness | The architect does the web research itself; helpers only read local files |
| Resumable executors | yes — call `run_subagent` with the prior agent ID in `resume` | Corrections become short self-contained briefs for a fresh executor |
| Vision/browser agent available | yes — `big-change-visual` | Manual spike criteria go to the user with exact steps and expected results |
| Executors share the architect's working tree | yes | If executors run remotely, the architect fetches the pushed spike branch before verifying |

## Notes

- The profiles are the same ones the `auto-architect-refactor` skill uses
  and live in `~/.config/devin/agents/`.
- Run the spike executor in the foreground so write and shell permissions
  can be approved. Background subagents receive only permissions already
  approved in the parent session.
