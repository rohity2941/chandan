# RAID Log

This log uses the approved `intent-statement.md` and the confirmed answers in `feasibility-questions.md`.

## Risks

| ID | Risk | Likelihood / impact | Response |
|---|---|---|---|
| R-01 | The complete customer, account, deposit, withdrawal, and transfer demonstration, including setup and verification, may not fit the 30-minute implementation window. | High / High | Keep the time limit visible in Scope Definition. Do not remove requested behavior without the requester's approval. |
| R-02 | Transaction rules are not yet defined, including invalid amounts, insufficient balances, and transfer failure behavior. Different interpretations could produce an incomplete or misleading demonstration. | Medium / High | Resolve these behaviors in Requirements Analysis before implementation. |
| R-03 | Using real customer data or connecting the prototype to a real financial system would violate the confirmed demonstration boundary and increase exposure. | Low while the boundary is followed / High | Keep data synthetic and the demo local; re-evaluate feasibility if the boundary changes. |

## Assumptions

None.

## Issues

None.

## Dependencies

| ID | Dependency | Needed by | Status |
|---|---|---|---|
| D-01 | Requirements work must define the expected behavior and failure cases for each transaction operation. | Requirements Analysis and implementation | Open |
| D-02 | The local machine must have a usable Java/Spring Boot build environment. | Project setup | Not verified |
| D-03 | Scope Definition must preserve the 30-minute implementation limit when prioritizing the first successful demonstration. | Scope Definition | Open |
