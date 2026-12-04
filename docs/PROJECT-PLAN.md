# Carton Count Reconciliation

Phase 1 of [the program](https://github.com/jortega0033/carton-count-reconciliation/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Know if the evidence points to one mix | Classify zero, one or multiple valid counts | The 12-gram example has two mixes |
| Understand the difference | Show both count vectors and their exact grams | Adding the C scan leaves one mix |
| Keep a reproducible receiving record | Export the counted types and pinned reading | The same saved revision reopens and exports |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 accepts up to 10 carton types, 60 cartons and exact whole-gram weights. Each half of the solver has a declared tuple budget. A cap reports an unfinished result.

### Core method

1. Subtract a whole-gram tare interval from the gross interval using conservative endpoints. Each type has an exact unit weight and bounded carton count from the scan evidence. Normalize lower and upper counts, and check basic count and weight bounds before search.
2. Split the sorted types into two groups. Enumerate bounded count tuples for each half and index right tuples by carton count and sorted weight. For each left tuple, use the required remaining count and binary search the allowable weight range. Distinct tuples in that range are distinct full mixes.
3. Track zero, one or multiple valid mixes, retaining the first two in canonical input order. Return unique only after complete search. A budget stops with an unfinished status and any found witness. Verify each witness directly against all count and weight bounds.

### Data contracts

- Manifest has gross interval, tare interval, target carton count and per-type grams, minimum and maximum counts.
- Result has classification, ordered count witnesses, checked gram totals and source revision.

### Local workflow and failure boundaries

Load the 12-gram manifest, inspect its two possible mixes, add the C scan and export the unique result. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Types A, B and C weigh two, three and five grams. Four cartons weigh 12 grams with either B=4 or A=2, B=1, C=1. The result is ambiguous.
2. Requiring at least one C makes the 12-gram case unique. A total of seven grams cannot fit four cartons.
3. If the gross range is 13 to 14 and tare is two, the net range is 11 to 12, including both endpoints.

Match exact classifications and checked witnesses on 350 exhaustive cases. The 12-gram case is ambiguous until a C scan makes it unique.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/carton-count-reconciliation/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match exact classifications and checked witnesses on 350 exhaustive cases. The 12-gram case is ambiguous until a C scan makes it unique.
2. Verify each witness independently and keep an unfinished status under a tuple cap when uniqueness is unproved.
3. In offline Chrome, add the C observation, inspect the result change, restart and export the same count and scale evidence.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 CR-01 Define carton counts and scale inputs | The current scaffold | 13 |
| 2 | #3 CR-02 Enumerate bounded half mixes | #2 CR-01 | 14 |
| 3 | #4 CR-03 Join counts and classify results | #3 CR-02 | 15 |
| 4 | #5 CR-04 Compare exhaustive manifest outcomes | #2 CR-01 | 13 |
| 5 | #6 CR-05 Build reading and ambiguity review | #4 CR-03 | 13 |
| 6 | #7 CR-06 Connect offline save and receiving export | #5 CR-04, #6 CR-05 | 13 |

Freeze the input format in CR-01. The engine follows CR-02 and CR-03. The reference work in CR-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
