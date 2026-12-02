# Verification probes

After a test campaign the suite still passes, and that proves almost nothing: removing tests can only make passing easier. These probes give evidence that what remains still protects what it should. Use the ones that fit the risk. A cluster of tautologies needs little; the last protection of a payment rule needs a lot.

## Probing without disturbing anything

Probes change code on purpose, so run them where they cannot leak: a separate worktree (`git worktree add`) or a scratch copy that holds the state you want to probe. Revert each probe as soon as it has run, and confirm the tree is back to where it was before you move on. Never use stash, reset, or checkout on a tree that holds other people's uncommitted work.

## Can the suite still fail?

The most direct probe: make the mistakes the removed tests were supposed to catch, in the code under test, and run the remaining tests. Choose realistic mistakes: an off-by-one at a boundary, a dropped error path, an inverted condition, a skipped permission check, a field that is not persisted. If nothing goes red, the protection is gone, or it never existed.

Mutation tools make the same probe broader and repeatable: Stryker for JavaScript, TypeScript, C#, and Scala; PIT for the JVM; mutmut or Cosmic Ray for Python; cargo-mutants for Rust. Other languages have community tools; check how well maintained one is before relying on it. In a campaign:

- Limit them to the module whose tests changed. Whole-repository runs are slow, and the noise drowns the signal.
- Fix the source revision, the mutators, and the scope, and compare the same mutants before and after. A contract that lost its protection is not offset by new mutants killed elsewhere.
- Read the surviving mutants rather than the score. A survivor in code that matters is a gap; a survivor that changes nothing observable (an equivalent mutant) is not.
- Know what the report fields mean. In Stryker's report schema, `coveredBy` lists the tests that executed a mutant and `killedBy` the tests that caught it, and because runners usually stop at the first failing test, `killedBy` may name only one. Neither field tells you which tests are redundant.
- Remember the limit. A suite that kills every mutant tried can still miss a real fault, as at least one published suite-reduction study found. Mutation results are evidence about the mistakes tried, not a promise about future bugs.

## Does the suite still tolerate refactoring?

The other half of a good suite is that it stays green when behavior is preserved. Make a few changes that a maintainer could plausibly make without changing behavior, and run the suite:

- rename a private function, or move it to another module;
- inline a helper, or extract one;
- replace an internal data structure with an equivalent one;
- reorder calls that do not depend on each other;
- reword a log or error message that nothing consumes.

Each failure points at a test coupled to structure. Counting the failures for the same probes before and after the campaign shows whether the suite became less brittle, which test counts cannot show. Choose probes that fit the code, and check each against the contract first: a probe that changes behavior by accident proves nothing.

## Does it actually run?

- Compare discovered, executed, skipped, and failed counts before and after each unit. A drop you cannot explain is usually a test the runner no longer finds.
- After moving or renaming test files, check the discovery patterns, CI path filters, and test-selection configuration.
- Test-selection tools (pytest-testmon, affected-test runners) choose what to run for a given change; they do not decide what to keep. A test selected out of most runs must still run somewhere, and dependency tracking often misses static resources and external services.

## Does each assertion run, and fail for the right reason?

Some tests stay green because their assertions never execute, or check something other than they seem to:

- async assertions that are not awaited or returned;
- assertions inside callbacks, loops, or branches that never run;
- assertions inside a catch block for an error that is never thrown;
- expected-error checks that accept any error, such as `pytest.raises(Exception)` or a bare `toThrow()`, and so pass on a different failure.

To check one, break the behavior the test claims to check and watch it fail with the message you expect. Lint rules catch some of these mechanically; the Jest and Vitest plugins, for example, have rules that require an assertion, require async expectations to be awaited, and forbid conditional expectations.

## Does a new test catch its bug?

A test added for a bug or a gap should fail on the code without the fix. Run it against the previous revision in a separate worktree, or reintroduce the bug briefly. A new test that passes either way protects nothing.

## Removal experiments

Necessist removes statements and method calls from tests, one at a time, and reports the removals after which the test still passes. Each one is a lead. It may be an assertion that checks nothing or setup that is never needed, or something benign, such as idempotent setup or a deliberately redundant precondition. Investigate before acting; the right response is often fixing an assertion rather than removing a test.

## Speed

If a faster suite is part of the goal, measure it like any performance claim: the same machine and configuration, several runs before and after, and the spread reported. One run each way is an anecdote. Expect test count and run time to move separately. Removing many fast tests often barely changes wall time, while one shared fixture or one removed sleep can change it a lot.
