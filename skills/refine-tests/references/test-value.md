# Judging what a test is worth

Behind every judgment here is one question: if this test were gone, which bug that is caught today would get through? A test earns its place by catching bugs that matter and that nothing else would catch, at a cost in run time, flakiness, and friction that the protection justifies.

## Most tests are easy

Most tests are settled at a glance. A test of a public parser against literal inputs and outputs stays; a test asserting that a constant equals the same literal goes. Spend real investigation where the answer is not obvious, or where being wrong would be expensive.

## Tests that cannot fail for a bug

These detect change, not bugs. Common forms:

- **Tautologies.** The expected value comes from the same place as the actual one, or the assertion holds whatever the code does, such as `assert result is not None` after a call that never returns None.
- **A literal compared with itself.** `assert MAX_RETRIES == 3` fails only when someone changes the value on purpose, and then they update the test too. The exception is a value that is itself a promise to someone outside, such as a documented default or a protocol constant, and even then the better test checks the behavior that uses it.
- **Answers supplied by a mock.** A mock is told to return X, and the test asserts that the result is X, with nothing in between that could be wrong. It verifies the wiring the test itself set up.
- **Type checks in disguise.** Asserting what the type checker or the language already guarantees, such as the type of a constructor's result.
- **Proofs of existence.** A test that imports a module or checks that a function is exported. Any test that uses the function proves more.
- **Framework and library guarantees.** That the ORM saves, that a data class compares by value, that the router routes. Test your use of them, such as your mapping or your configuration, not their implementation.

Before removing one, check whether a real contract hides behind it. If one does, rewrite the test to check that contract.

## Patterns that need judgment

None of these is bad in itself. Each is a common place for a test to protect the wrong thing.

| Pattern | Usually a problem when | Keep it, or look closer, when |
|---|---|---|
| Hardcoded expected values | they pin incidental details: internal class names, machine paths, timestamps, random values, the order of an unordered collection, wording nobody consumes | they are the contract: amounts, status codes, protocol bytes, documented output. A literal stated independently of the code is the best kind of expectation. |
| Expected values computed in the test | the test reimplements the logic under test, so a bug in the logic is copied into the expectation | the computation is a simpler, independent oracle: a brute-force reference, a known identity, an inverse operation |
| Assertions on calls, counts, and order | they copy the implementation's internal call sequence | the call is the observable effect: a payment charged once, authorization before the write, a message sent, a transaction committed |
| Snapshots | they capture large incidental output, such as whole DOM trees or internal objects, and get updated without being read | the output is a contract or worth reviewing as a whole: a serialization format, generated code, compatibility output, a reviewed visual baseline |
| Assertions about source text | they protect private names, or that some line of code exists | they enforce a real rule that tooling does not: a dependency boundary, a banned API, a public key name, the contents of a release artifact |
| Long tests with many assertions | they mix unrelated behaviors, so a failure says little | one behavior has several postconditions that all belong to it. Length is only a lead. |
| One test per function | they mirror the internal decomposition, so any refactoring breaks them while a behavior-level test already covers the same paths | the function is a real boundary with its own callers and contract |
| Regression tests for past bugs | the feature they protected is retired, or a clearer test written later covers the same failure | the failure they encode can still happen. Folding them into the contract's main tests is fine; dropping the protection is not. |
| Test-only hooks in production code | they exist only so a brittle test can reach inside | they are real seams: dependency injection, a controllable clock, resource isolation |
| Tests of test infrastructure | helpers testing helpers, or tests kept alive only to support an old framework | they protect what makes results trustworthy: runner isolation, retry and timeout behavior, the realism of fixtures |
| Characterization tests | nobody remembers that they pin current behavior rather than correct behavior | the code is being refactored and nothing else says what it does |

## Mocks and boundaries

A mock replaces something the test does not want to run. It is right at boundaries that are slow, nondeterministic, or outside your control: network services, the clock, randomness, sometimes the filesystem. Inside the code you own, a mock replaces exactly the collaboration most likely to break, so a test with every collaborator mocked checks wiring the test itself set up. Prefer real collaborators or simple fakes inside, and test behavior at the boundary where it is visible: a component through what a user does and sees, a service through its API, a repository against a real or in-memory database.

The reverse also holds: unit tests cannot prove that pieces fit together. When the risk is in the integration, the protection belongs at the integration, even if it is slower.

## Repeated text is not repeated protection

Tests are read when they fail, often by someone who did not write them, so each should be understandable where it stands, with its inputs, action, and expectation visible together. Repeated setup lines are a fair price for that. Extracting everything into shared helpers and universal fixtures makes the suite shorter and each test harder to read, and it hides what each test depends on.

What the campaign removes is repeated protection: the same contract checked again at the same boundary with no independent evidence. Parametrizing helps when tests check one contract with different inputs, and hurts when it puts different contracts under one name. Shared fixtures are right for expensive setup that the tests do not modify.

## Independence

Two tests of the same contract are not duplicates when they give independent evidence: a different platform or runtime, a different oracle (a literal expectation and a round-trip property), or a different failure domain (a unit check of a pricing rule and an end-to-end check of a payment). For contracts where a miss would be expensive, keeping two kinds of evidence is often right.

The opposite failure deserves a check too. When the tests that remain all share one fixture, one helper, or one assumption, a single mistake in it can make them all wrong together. Make sure at least one of them gets its expectation from somewhere other than the code's own logic.

## Property-based tests

When many example tests enumerate inputs to one rule, a property test (Hypothesis, fast-check, proptest, jqwik) can replace them with a statement of what must hold and a generator of inputs. It needs a property that is actually known, such as a round trip, an invariant, or agreement with a reference implementation, and a generator that reaches the inputs that matter. A property that restates the implementation is a tautology with extra steps. Keep the concrete examples that encode past failures, since generated inputs may never hit them.
