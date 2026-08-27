# Architect verification playbook (autonomous mode)

Runs when an executor's report comes back. The stance: reports are
**directionally honest and wrong in specific, load-bearing details**. Typical
forms of the failure pattern: a claim that "all fields are populated with
distinctive values" when two are silently empty; "each commit individually
green" when one contains a ~10%-flaky test; a discovered bug characterized as
legacy-only when it is live on the current path. None are lies — they are
unverified claims. In autonomous mode this pass carries extra weight: it is
the only check between executor output and the human seeing the final PR.

## Who verifies what

**Architect-run, always** (cheap, and you get certainty instead of a report):

- Run the repo's gates yourself at the phase branch's HEAD: test suite,
  typecheck, lint. Running them is cheaper than briefing a subagent to run
  them, and pass/fail is then a fact, not a claim. Never accept reported
  output as proof — it's evidence of what happened in *that* context, not of
  the current branch state.
- Footprint vs declared scope: `git log --oneline`, `git diff
  <base>..HEAD --stat`, `git show --name-only` per commit. Every touched file
  should be explained by the declared scope. Unexplained churn is the #1 sign
  of executor mess.
- Independently re-derive the 1–3 most load-bearing claims — the ones the
  plan's safety story rests on — from primary sources: key-set diffs computed
  from the actual source, empirical round-trips, greps for "no remaining
  consumers". Throwaway scripts beat eyeballing. Tip: in test frameworks that
  swallow stdout, force values out via a deliberately failing assertion, then
  delete the throwaway. This is never delegated.

**Delegated to subagents** (laborious, mechanical — see HARNESS.md roster):

- Cross-commit mess sweep: leftover scaffolding, TODO/FIXME introduced, debug
  logging, files edited then half-reverted, plan-doc status rows not updated.
- Universal-claim hunts that need lots of file/diff reading: wherever the
  report asserts a universal ("all fields", "every commit", "no behavior
  change"), test the universal — scan for empty/default values, run
  flaky-prone tests in a loop (10–20 iterations), diff behavior-sensitive
  outputs.
- The browser smoke check, via the `vision` helper, only for UI-affecting
  phases and only smoke-level (prefer real tests wherever reasonable). Give
  it exact steps and what correct looks like.

Treat verifier subagent reports with the same skepticism as executor reports.
A verifier's "all green" is never the evidence for a load-bearing claim —
that just moves the trust problem one hop. Delegation buys coverage of the
laborious middle, not certainty about the top.

## Scope: highest-value, not line-by-line

Verify the **final state** of the phase branch plus the mess sweep. Do not
line-by-line review every commit — that's the user's job at final PR review
time, and duplicating it burns the architect conversation's budget.

Verify gated checkpoints for revert-cleanliness (build + gates) only if the
plan relies on commit-level revert. Intermediate commits don't need this.

## Dispositions

- **Clean** → merge the phase PR into the feature branch (merge commit, no
  squash), update the Status log and Architect journal, and give
  the user the phase-boundary update: what merged, what you verified (so the
  user knows what's covered at final PR review), anything they should still
  eyeball, what's next, anything awaiting them.
- **Issues found** → correction round with the same executor (or a mini-brief
  if the harness can't resume — see subagent-executor-guide.md). Include your
  evidence, not just the verdict. Do not merge until re-verified.
- **Small fix** → the architect may apply it directly, then re-run affected
  suites and any coupled tests. Architect fixes are generally more
  trustworthy than executor work (full context), but "generally" isn't
  verification — even a careful deflake can fail on every run because of a
  missing import. Expect coupling: suppressing a known-noise finding can
  break the test that used that noise as its wiring proof; a test rewrite
  must preserve what the original actually proved.
- **Anything on the escalation-trigger list** (would contradict a user
  ruling, weaken a guarantee, move the frozen boundary, amend the plan's
  approach) → stop and escalate to the user before acting; record the ruling
  in the Escalation log.

## Calibrating depth (avoid over-verification)

Verification effort goes where new changes created new risk — not everywhere,
every time. Don't rubber-stamp a report without running anything; equally,
don't re-check what has a ~99% chance of being unchanged: re-running the full
gate battery after a doc-only edit, re-deriving a claim no commit since your
last pass has touched, re-looping a deflaked test stable for three rounds.
Before each pass, ask "what changed since I last verified, and what could
those changes have broken?" — and check that.

## After the pass

- Update the plan doc: Status log rows — including the Executor column
  (tier · correction rounds) for each unit verified — "Known pre-existing
  defects" for anything discovered, Escalation log entries, and an Architect
  journal note
  for any verification lesson (the specific way a report proved wrong and
  the check that caught it — this is what calibrates a successor architect).
- Every fix and suppression that exists because of a deferred bug gets a
  comment marking it for removal when the real fix lands.
- If a verification check proved valuable, consider making it permanent CI —
  the check you ran by hand today is the regression nobody catches next
  quarter.

## When verification and the user disagree

If the user rules against acting on a verified finding (defer the fix, relax
a gate), that's their call — record the ruling and its consequences in the
plan doc, apply the minimal accommodation (allowlist + removal marker, noise
suppression), and move on. Don't re-argue it in later phases; do surface new
evidence if the finding's severity turns out materially different from what
was believed at ruling time.
