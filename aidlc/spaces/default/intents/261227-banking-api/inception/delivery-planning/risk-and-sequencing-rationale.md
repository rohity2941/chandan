# Risk and Sequencing Rationale

## Sequencing heuristic

The plan uses **walking-skeleton-first** sequencing (Cockburn's Crystal Clear
method): it builds the smallest runnable end-to-end slice before transaction
features. This is appropriate because the largest unknown is whether the local
workspace can establish a working Spring Boot browser/API integration quickly.

The Unit DAG permits only dependency-preserving order: U1 first, U2 after U1,
and U3 after U1 and U2. No Bolt deviates from this topology.

## Risk register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Java/Spring Boot workspace is not configured | Medium | Medium | Bolt 1 establishes build and startup first, before deeper feature work |
| Binary floating-point money arithmetic | Medium | High | Bolt 2 uses `BigDecimal`, scale 2, and exact cent test cases |
| Partial transfer mutation | Low | High | Bolt 2 applies debit and credit through one synchronized all-or-nothing operation |
| UI submission repeats or loses input | Low | Medium | Bolt 3 disables pending submission and retains editable input on failure |
| Contract review findings remain open | Medium | Medium | Contract findings are carried as explicit implementation constraints; no finding blocks the approved minimal demo |

## Why this order

1. Bolt 1 validates the runnable Spring Boot, collection repository, REST, and
   browser path before implementing transaction behavior.
2. Bolt 2 validates the highest-value domain rules and balance invariants.
3. Bolt 3 completes the demonstration UI on top of the verified API.

This sequence avoids large-batch integration and keeps each Bolt small enough
to verify before proceeding.
