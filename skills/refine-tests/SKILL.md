---
name: refine-tests
description: Run a deliberate refinement campaign on a test suite. Maps which contract each test protects, then removes tests that protect nothing or repeat protection held elsewhere, rewrites tests coupled to implementation details or pinned to incidental values, moves protection to the boundary where the risk is visible, closes real gaps, and addresses what keeps producing low-value tests, with probes showing the remaining suite still catches bugs. Use when the user asks for a deliberate pass over a test suite, such as pruning bloated or redundant tests, removing brittle or change-detector tests, reorganizing tests, or cleaning up tests written by agents. Not for writing tests for new code, fixing a single failing test, or reviewing a small diff.
license: MIT
metadata:
  version: "0.1.0"
---

# Refine Tests

This is a campaign you run once, deliberately, over a test suite. It is not a style to apply while writing tests.

What follows describes what matters and why. It is guidance for your judgment, not a procedure: follow the evidence, go back when you learn something, and skip what does not apply. The few things that are firm are marked as such and explain themselves.

## The idea

A test is evidence that a contract holds: something users, callers, or other systems depend on, whose breaking would be a bug. Its value is the bugs it would catch that nothing else would. Its cost is run time, flakiness, and above all friction: a test that fails when behavior is preserved makes every change more expensive, and teaches people to update expectations without reading them.

Suites bloat through decisions made with local information. Whoever added the fourth test of a rule could not see the three at other layers; whoever pinned the exact wording of an error message did not know that nothing parses it. Agents add habits on top: a test with every change, a test per function, every collaborator mocked, a snapshot of whatever is easy to capture. And they rarely delete. That reluctance comes from a sound rule, never change the tests to make failing code pass, stretched to cover all deletion. Without knowing which contract a test protects and what else protects it, keeping it is the only choice that looks safe. Building that knowledge is what this campaign is for; with it, removing a test is maintenance, not a breach of trust.

Think in terms of **contracts and evidence**, not test counts or files:

- A test with no contract behind it, such as a constant compared with itself, a mock's configured answer asserted back, or a copy of the current call sequence, is evidence of nothing. It only detects change.
- Duplicate protection is one contract verified again at the same boundary, with no independent evidence. Repeated setup code is a different matter: tests should be readable where they stand.
- Protection at the wrong boundary checks a contract where its risk cannot be seen, such as integration "covered" by unit tests whose mocks agree with each other, or lets structure leak in, such as user-visible behavior checked through private state.
- A missing protection is a contract that matters and that nothing would catch if it broke. A campaign that only deletes is half done.

## What done and deep mean

When the campaign is done:

- Every test in scope protects a contract you can name, or it has been rewritten, moved, or removed.
- Each important contract is protected at a boundary where its risk is visible. Several tests of one contract remain only where they give independent evidence: another platform, another oracle, another failure domain.
- Protection is no weaker. Realistic mistakes in the code are caught at least as well as before, the gaps you found are closed or reported, and any contract that lost its last test was retired with the user's approval.
- Changes that preserve behavior break fewer tests than before.
- The tests that should run do run: discovered, executed, and skipped counts are accounted for, and nothing passes because it was deselected, never discovered, or never awaited.
- Whatever kept producing low-value tests has been found and dealt with, so the suite does not grow back.
- There is a record of the contracts, what changed and why, how protection was verified, and the costs before and after.

Depth is what separates a campaign from a cleanup:

- You can explain, for each area in scope, which contracts its tests protect and why the tests have the shape they have.
- Findings are traced to causes. Forty tests mirroring forty functions usually come from one rule, one coverage gate, or one missing seam that forced everything to be mocked. Naming that cause is the finding.
- You looked past what tools report. Two tests with identical coverage can assert entirely different things, and a test no detector flags can still be unable to fail.
- Each removal survived the strongest counterexample you could find.
- What you did not examine is stated, not hidden.

"The suite is in good shape" is a legitimate result, for an area or the whole campaign, when it is earned by looking.

## Scope and authorization

Take scope and goal from the user: the whole suite, a directory, the tests of one module, or a symptom. Symptoms point to different work. A brittle suite usually means coupling to structure. A slow one usually means setup, fixtures, I/O, or scheduling; removing tests rarely speeds it up much. A suite that stays green while bugs slip through holds tests that cannot fail. A bloated one holds duplicate or contract-less protection. Agree on what "better" means before changing anything.

Asking for this campaign is asking for tests to be removed, merged, rewritten, and moved where their protection is absent or held elsewhere, so do not ask again for each one. Stop for the user only where a change would leave a behavior unprotected, which retires a contract, or where you cannot tell whether something is a contract at all, and keep working on the rest meanwhile. If repository or agent instructions forbid changing tests, or demand a test for every function or change, raise that with the user first: this campaign cannot quietly override them, and they are often part of the cause.

## How the work tends to go

A campaign moves through mapping, deciding, changing, verifying, and making the result stick. In practice these loop: a probe that catches nothing sends you back to the map, and one rewrite reveals a whole cluster. Treat the sections below as concerns to keep in view, not steps to complete.

### Map the contracts and the suite

The goal is the view no single test author had: which contracts exist in scope, which tests protect each, at what boundary, and at what cost. Contracts come from public APIs and their documentation, command-line and wire formats, persisted data and migrations, user-visible behavior, incidents and issue history, and callers, including ones outside the repository. Where nothing says what is correct, pinning current behavior is legitimate protection for refactoring, but record that it says what the code does, not what it should do.

Learn how the suite really runs: what the runner discovers, how CI routes and tiers it, what is skipped or quarantined, where the time goes, which tests are flaky, and what already fails at the start. Classify existing failures before touching anything, since one may be a real bug. Cheap, broad means come first (collection listings, durations, history, coverage per test, searches for common patterns), and depth goes where candidates cluster. [Mapping the suite](references/mapping-the-suite.md) has techniques.

If your environment supports subagents or parallel workers, delegate by area, and ask each for map rows with file:line evidence rather than file contents.

### Decide what each test is worth

One question settles most cases: if this test were gone, which bug that is caught today would get through? The answers tend to take a few shapes:

- None, because the test cannot fail for a bug. It goes, unless a real contract hides behind it; then it is rewritten to test that contract.
- None, because another test at a suitable boundary catches the same bugs. Merge or remove it, after checking the differences that could matter: platform, input class, oracle, and what actually executes.
- A real one, but only through structure. Rewrite it at the boundary where the behavior is visible, then remove the old one.
- A real one, but the test is slow or flaky. Fix it, narrow it, or move it to another tier; inconvenience is not a reason to remove the only protection.
- You cannot tell, because the contract is unclear. Leave it, and record which fact is missing.

Hardcoded values deserve care, because the obvious correction is wrong. What matters is not whether an expected value is a literal but whether it belongs to the contract. A literal amount, status code, or protocol byte is the best kind of expectation, because it carries knowledge independent of the code. A pinned incidental detail (a message nobody parses, an internal class name, the order of an unordered collection, a timestamp, a machine path) is coupling. And an expectation computed by the same logic as the code copies its bugs into the test. [Test value](references/test-value.md) covers the common patterns, mocks, and when tests that look alike are not duplicates.

Before settling, look for what would prove you wrong: the caller that depends on exactly that message, the old-format data still being read, the regression test with an incident behind it, the second platform.

Before large changes, show the user the map, the clusters, the causes, and what you propose, unless they asked you to proceed on your own. This is not asking permission test by test; it is the cheapest moment to learn about contracts they know and you do not.

### Change in units someone can review

Make each change about one contract or one cluster. Put the protection that must survive in place first and see it catch a bug, then remove the duplicates, along with the fixtures, helpers, configuration, and test-only seams that nothing else uses. In that order there is never a window without protection, and you keep the comparison. Merge into parametrized tests and shared fixtures only where the result stays readable in place and does not hide different contracts under one name.

Add a test only where you found a contract that matters and nothing protecting it, and make sure it fails when the bug is present. A test written by habit is the problem this campaign exists to fix.

### Verify that protection survived

A suite that passes after losing tests proves nothing; passing only got easier. The evidence comes from probing:

- **Can it still fail?** Make the realistic mistakes the removed tests were meant to catch, in the code under test, and watch the remaining tests go red. For contracts that matter, a mutation tool limited to the module gives broader evidence; compare the same mutants before and after, since a higher score elsewhere does not offset a contract that lost its protection.
- **Does it tolerate refactoring?** Make a few changes that preserve behavior, such as renaming a private function, inlining a helper, or reordering independent calls, and count what breaks before and after.
- **Does it actually run?** Compare discovered, executed, and skipped counts before and after, so that a file the runner no longer finds cannot pass for success.

These are evidence about the mistakes tried, not a promise about future bugs. Run the targeted tests for each unit, and the full suite at milestones and before you close. [Verification probes](references/verification-probes.md) covers tools, pitfalls, and how to probe without disturbing the working tree.

### Make it stick

A cleaned suite grows back if what produced it stays. Look for the cause: a coverage threshold that rewards trivial tests, instructions that demand a test per function or per change, snapshots by default, production code without seams so that everything gets mocked, a review culture that reads test count as diligence. The fix is often subtractive, removing or reconciling a rule; those rules belong to the user, so propose the change rather than making it silently.

Lock in what tooling can enforce, preferring what the repository already has: lint rules for real defects in tests (no assertion, unawaited async assertions, assertions that may never run, focused or skipped tests committed), and dependency rules that keep tests off private internals. If the user also wants written guidance, a few lines built from this repository's own good and bad examples serve better than general rules.

### Close

The campaign is over when every area in scope has a considered conclusion and the approved work is done or deliberately deferred, when the remaining value no longer justifies the risk, or when the user's goal is met. Report the contracts in scope and where each is protected now; what was removed, rewritten, moved, and added, grouped by reason; contracts retired and their approval; probe results and test counts before and after; cost changes, each reported separately (test count, lines of tests and of fixtures and helpers, run time with its conditions, flakiness); the causes found and what was done about them; and what you left alone and the limits of what you could see.

## Thinking deeper

These are the questions that turn a cleanup into a refinement. Return to them whenever the work starts to feel mechanical.

- If this test were gone, which bug that is caught today would get through?
- Would anyone outside this code care if this expected value changed?
- Why is this test here? A rule, a coverage gate, an incident, a debugging session nobody cleaned up?
- If someone who knew every contract designed this suite today, which tests would exist, and at which boundaries?
- Do the tests that remain share an assumption that would make them all wrong together?
- Do several bad tests share one cause?
- When the evidence changes your mind, change the plan and say so.

## Where to be careful

Most of this campaign is judgment. A few moves fail silently or decide things that are not yours to decide, so treat these as firm:

- **Removing a test** fails silently: the suite stays green, and the missing protection surfaces later as a bug nobody caught. Before removing one, be able to say which bug it catches that nothing else would. "None" needs its reason: the test cannot fail for a bug, or a named test catches the same bugs. If you cannot say, keep it or rewrite it.
- **What counts as correct** is decided by the contract and the user, not by the code under test. Never change an expectation, skip a test, or narrow what runs in order to make code pass, and never remove a test merely because it fails. When a test turns out to assert the wrong thing, that is a question about behavior: report it, and change it with the user's approval.
- **Retiring a contract**, removing the last protection of a behavior because you judge it no longer matters, is a decision about what the software promises. It needs explicit approval.
- **Contracts the repository cannot show you**: wire and file formats, persisted data and migrations, compatibility with old data and clients, security and permission rules, public APIs. Their tests can look redundant or have no visible caller. "No current caller" does not mean retired.
- **Other people's work**: leave unrelated changes in the tree alone, and use no destructive version-control operations.

## Keeping a record

A campaign usually outlives one context window. Keep a record in `.refinery/<campaign>/ledger.md`, or wherever the user prefers, with two jobs: letting you or a later session resume without redoing work, and letting the user review your reasoning. On resume, read it first and check it against the current code and suite. [Ledger format](references/ledger-format.md) shows one shape that works; keep what serves this campaign. Ask whether the user wants it committed.

## References

Read these when the work calls for them, not up front:

- [references/mapping-the-suite.md](references/mapping-the-suite.md): where contracts come from, how the suite really runs, and cheap ways to find candidates.
- [references/test-value.md](references/test-value.md): judging common test patterns, mocks and boundaries, readability, and independence.
- [references/verification-probes.md](references/verification-probes.md): probes that show the remaining suite still catches bugs and still runs, and their pitfalls.
- [references/ledger-format.md](references/ledger-format.md): one shape for the campaign record.
