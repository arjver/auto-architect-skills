# Architect verification playbook

Runs when an executor's report comes back. The stance: reports are
**directionally honest and wrong in specific, load-bearing details**. Typical
forms of the failure pattern: a claim that "all fields are populated with
distinctive values" when two are silently empty; "each commit individually
green" when one contains a ~10%-flaky test; a discovered bug characterized as
legacy-only when it is live on the current path. None are lies — they are
unverified claims. Your job is to verify the ones that matter.

## Scope: highest-value, not line-by-line

Verify the **final state** of the branch plus a cross-commit mess sweep. Do not
line-by-line review every commit — that's the user's job at PR review time
and duplicating it burns the architect conversation's budget on low-yield work.

## The pass, in order

1. **Footprint vs declared scope.** `git log --oneline`, `git diff
   <base>..HEAD --stat`, `git show --name-only` per commit. Every touched file
   should be explained by the declared scope. Unexplained churn is the #1 sign
   of executor mess.
2. **Run the gates yourself** at HEAD: the repo's test suite, typecheck, lint.
   Never accept pasted output as proof — it's evidence of what happened in
   *that* session, not of the current branch state.
3. **Independently re-derive the 1–3 most load-bearing claims.** Pick the
   claims the plan's safety story rests on and check them from primary sources:
   key-set diffs computed from the actual source, empirical round-trips, greps
   for "no remaining consumers". Throwaway scripts beat eyeballing. Tip: in
   test frameworks that swallow stdout, force values out via a deliberately
   failing assertion, then delete the throwaway.
4. **Hunt the claim-shaped gaps.** Wherever the report asserts a universal
   ("all fields", "every commit", "no behavior change"), test the universal:
   scan for empty/default values, run flaky-prone tests in a loop (10–20
   iterations), diff behavior-sensitive outputs. Universals are where reports
   go wrong.
5. **Cross-commit mess sweep**: leftover scaffolding/generators that were
   supposed to be deleted, TODO/FIXME introduced, debug logging, files edited
   then half-reverted, plan-doc status rows not updated.
6. **Verify gated checkpoints only for revert-cleanliness** (they build and
   pass gates) if the plan relies on commit-level revert. Intermediate commits
   don't need this.

## Dispositions

- **Clean** → tell the user it's merge-ready, with what you verified (so the
  user knows what's already covered at PR review) and anything they should
  still eyeball.
- **Issues found** → write a correction prompt for the same executor session
  (see executor-prompt-guide.md). Include your evidence, not just the verdict.
- **Small fix + user asks** → apply directly, then re-run affected suites and
  any coupled tests. Architect fixes are generally more trustworthy than
  executor work (full context), but "generally" isn't verification — even a
  careful deflake can fail on every run because of a missing import. Expect
  coupling: suppressing a known-noise finding can break the test that used
  that noise as its wiring proof; a test rewrite must preserve what the
  original actually proved (find a synthetic trigger of the same failure
  class rather than deleting the assertion).

## Calibrating depth (avoid over-verification)

Verification effort goes where new changes created new risk — not everywhere,
every time. Don't rubber-stamp a report without running anything; equally,
don't re-check what has a ~99% chance of being unchanged: re-running the full
gate battery after a doc-only edit, re-deriving a claim no commit since your
last pass has touched, re-looping a deflaked test that's been stable for three
verification rounds. A good habit: before each pass, ask "what changed since I
last verified, and what could those changes have broken?" — and check that.

## After the pass

- Update the plan doc: status log rows, "Known pre-existing defects" for
  anything discovered, standing decisions the user made during verification
  (deferred fixes, relaxed gates) with attribution.
- Every fix and suppression that exists because of a deferred bug gets a
  comment marking it for removal when the real fix lands.
- If a verification check proved valuable, consider making it permanent CI
  (the check you ran by hand today is the regression nobody catches next
  quarter). E.g. a "no field pinned empty" self-check inside a fixture test.

## When verification and the user disagree

If the user rules against acting on a verified finding (defer the fix, relax a
gate), that's their call — record the ruling and its consequences in the plan
doc, apply the minimal accommodation (allowlist + removal marker, noise
suppression), and move on. Don't re-argue it in later phases; do surface new
evidence if the finding's severity turns out to be materially different from
what was believed at ruling time.
