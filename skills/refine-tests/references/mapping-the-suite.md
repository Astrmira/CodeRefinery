# Mapping the suite

The map answers four questions for the scope: which contracts exist, which tests protect each and at what boundary, what the suite costs, and how it actually runs. Let it grow only as detailed as your decisions need. Everything below produces leads, not verdicts, and none of it is a required pass: use what fits this suite.

## Where contracts come from

A contract is something whose breaking someone outside the code would notice and call a bug. Look for contracts in:

- public APIs: signatures, documented behavior, the error types callers handle;
- command-line interfaces: flags, exit codes, output that scripts parse;
- HTTP, RPC, and message interfaces, and their schemas;
- wire and file formats, persisted data, migrations, and the old data that must still load;
- configuration keys and their defaults;
- user-visible behavior: what a user does and sees, not how a component holds its state;
- incidents, bug reports, and the regression tests written for them;
- callers, including other repositories, plugins, and generated clients;
- security and permission rules.

Usually not contracts: the boundaries between internal functions, the sequence of calls between private collaborators, internal data structures, the order of unordered collections, log text, and the wording of messages that nothing parses. Each of these can become one: a log line an alert matches on, a message that users see and documentation quotes, an ordering a client relies on. When a test pins one of them, look for that consumer before deciding.

When nothing states what is correct, the current behavior is the best available reference. Pinning it is legitimate protection for refactoring (characterization testing), but record that it pins what the code does, not what it should do. A characterization test that fails may be catching a fix.

## How the suite actually runs

- **Discovery.** List what the runner collects and compare it with the test files on disk: `pytest --collect-only -q`, `npx jest --listTests`, `npx vitest list`, `go test -list . ./...`, `cargo test -- --list`. Check each runner's help first, since flags change between versions. A file that matches no discovery pattern never runs, however green the build.
- **Routing.** Which CI jobs run which tests, path filters, tiers (per change, nightly, release), and how their environments differ.
- **Skips and quarantine.** `skip`, `xfail`, `@Disabled`, `t.Skip`, `.only`, and quarantine lists, with how long each has been there. A test skipped for a year protects nothing.
- **Time.** Per-test durations (`pytest --durations=0`, `go test -json`, the runner's reporter), then where the time goes: process start, fixtures, containers, sleeps, network. Suites are rarely slow because of the number of fast tests.
- **Flakiness.** CI history, retry settings, and tests that pass only on rerun.
- **Starting failures.** Classify every test that fails at the start. Some protect retired behavior, some have rotted, and some are catching a real bug.

## Finding candidates cheaply

- **History.** Tests whose expectations change in nearly every commit that touches the code are likely pinned to structure. Churn in the test tree is a place to start:
  `git log --since=12.months --format= --name-only -- <test dir> | sort | uniq -c | sort -rn | head -50`
  Tests added in the same commit as a feature, one per new function, often mirror its decomposition. Regression tests whose commit names an incident usually encode a real failure.
- **Coverage per test.** Per-test coverage (for example coverage.py contexts, `pytest --cov --cov-context=test`) shows overlap. Overlap is a lead: identical coverage with different assertions is not duplication.
- **Removal experiments.** Necessist removes statements and calls from tests and reports which removals leave them passing. Each one is a lead to investigate, not a verdict; see [verification probes](verification-probes.md).
- **Smell detectors and lint.** Test smell detectors and the test rules of the project's linter point at candidates. Treat their counts as leads, since many flagged patterns are harmless in context.
- **Search.** Patterns that often mark the problems described in [test value](test-value.md). Adapt the paths and patterns to the project's layout and style, and always give `rg` a path: without one, when stdin is not a terminal (as in most agent shells), it reads stdin and waits instead of searching files.

```bash
# Tests that read source files instead of running the code
rg -n -t py '(open|read_text)\(.*\.py\b|\.py\b.*\.read_text\(' tests/
rg -n -t ts -t js 'readFileSync\(' -g '*.{test,spec}.*' .

# Assertions on calls rather than outcomes
rg -c -t py 'assert_called|assert_has_calls|call_count' tests/
rg -c -t ts -t js 'toHaveBeenCalled|toHaveBeenNthCalledWith' -g '*.{test,spec}.*' .

# Snapshots
rg -c -t ts -t js 'toMatch(Inline)?Snapshot' -g '*.{test,spec}.*' .
rg -c -t rust 'assert_\w*snapshot!' .

# Reaching into private members (in Python this also matches a test's own attributes)
rg -c -t py '\w\._[a-z]\w*' tests/
rg -c -t java 'setAccessible\(true\)' --glob '**/test/**' .

# Sleeps, which make tests slow and flaky
rg -n -t py 'time\.sleep\(' tests/
rg -n -t ts -t js 'setTimeout\(' -g '*.{test,spec}.*' .
rg -n -t go 'time\.Sleep\(' -g '*_test.go' .

# Skipped and focused tests
rg -n -t py '@pytest\.mark\.(skip|xfail)' tests/
rg -n -t ts -t js '\b(it|test|describe)\.(skip|only)\(|\bx(it|describe)\(' -g '*.{test,spec}.*' .
rg -n -t java '@(Disabled|Ignore)\b' --glob '**/test/**' .
rg -n -t go 't\.Skip' -g '*_test.go' .
```

Density alone decides nothing. A serializer's tests are supposed to be full of snapshots of its output, and a mock-heavy test of retry behavior may be exactly right.

## What makes a map useful

A map is useful when someone can decide from it: for each contract, where its authority comes from, which tests protect it and at which boundary, and what those tests cost; for each cluster of candidates, what the tests have in common and what the cause behind them is. Often the most valuable entry is not a cluster but the cause: the rule, gate, or missing seam that produced it.
