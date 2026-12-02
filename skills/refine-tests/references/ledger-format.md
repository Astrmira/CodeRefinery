# Ledger format

The campaign record has two jobs: letting you, or a later session, resume without redoing work, and letting the user review your reasoning. Anything that serves those jobs belongs in it; anything that doesn't is overhead. Keep entries terse.

Below is one shape that works for a test campaign. Drop sections that do not apply, add what this campaign needs, and let the map grow only as detailed as the decisions require. Similar tests can share one entry. On resume, read the record first and check open items against the current code and suite, because both may have moved on.

~~~markdown
# Refinery ledger: <campaign>

Scope: <paths, modules, or the whole suite>
Goal: <the user's goal in one or two sentences>
Status: <where the campaign stands, and what is next>
Updated: <YYYY-MM-DD>

## Baseline
How to run the suite and its tiers; discovered, executed, and skipped counts; failures at
the start and how each was classified; run time and how it was measured; known flaky
tests; probe results at the start (mutants tried and caught, refactoring probes and what
broke).

## Contract map
| Contract | Authority (docs, API, incident, caller) | Protected by (tests, boundary) | Notes |
|---|---|---|---|

## Findings
### T-01 <short name>
- Tests: <paths or a pattern, and how many>
- What they protect: <the contract, or why nothing>
- Protection afterwards: <the tests that catch the same bugs, or retired, with the approval>
- Conclusion: <what you propose and why>
- Verification: <probes run and what they showed; counts before and after>
- Status: <proposed, approved, done, rejected, deferred>

## Causes
<what kept producing low-value tests, and what was done about it>

## Open questions
<contracts you could not judge, and the fact that is missing>

## Out of scope
<finding, where, and why it was not handled>

## Final report
<written at close: counts, lines of tests and of fixtures and helpers, run time with its
conditions, probe results before and after>
~~~
