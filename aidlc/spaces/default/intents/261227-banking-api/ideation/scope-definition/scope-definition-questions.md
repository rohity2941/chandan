## Sources

- [desc] Initial description is recorded in `aidlc/spaces/default/intents/261227-banking-api/ideation/intent-capture/intent-capture-questions.md`.
- [scope] Workflow-selected scope: `feature`.
- Approved `intent-statement.md`, `feasibility-assessment.md`, and `constraint-register.md`.

## Q1. [Product] Should the first demonstration include all five requested capabilities?

The approved success target includes customer, account, deposit, withdrawal, and transfer in one end-to-end demonstration. The available implementation window is 30 minutes, so this sets how the first slice should be treated without changing the overall target.

- A. All five are must-haves in the first demonstration; keep the scope even if it exceeds 30 minutes
- B. Keep all five in the overall initiative, but a smaller first slice may be proposed; get my approval before deferring any capability
- C. The 30-minute window is flexible if needed to complete all five in the first demonstration
- D. Use a different priority rule (specify it)
- E. Not yet decided
- X. Other (please specify)

[Answer]: A. All five are must-haves in the first demonstration; keep the scope even if it exceeds 30 minutes

## Q2. [Product] What customer and account actions are required in the first demonstration?

The initial request names customer and account capabilities but does not state whether they need full create, read, update, and delete behavior.

- A. Create and read/list customers and accounts
- B. Full create, read, update, and delete behavior for both
- C. Use seeded customer and account records; no create, update, or delete actions are needed
- D. A different set of actions (specify it)
- E. Not yet decided
- X. Other (please specify)

[Answer]: C. Use seeded customer and account records; no create, update, or delete actions are needed

## Q3. [Product] Is a separate user interface or client application in scope?

The request is for a REST API and does not specify a separate interface.

- A. REST API only; no separate interface or client
- B. Include a minimal interactive client for the demonstration
- C. Another interface boundary (specify it)
- D. Not yet decided
- X. Other (please specify)

[Answer]: B. Include a minimal interactive client for the demonstration

## Q4. [Product] Which data setup should the end-to-end demonstration use?

The selected flow determines whether the demo must create its customer and accounts during the demonstration or can use seeded examples.

- A. Create or select a customer, create or select two accounts, then demonstrate deposit, withdrawal, and transfer
- B. Use seeded customer and account records, then demonstrate deposit, withdrawal, and transfer
- C. A different end-to-end flow (describe it)
- D. Not yet decided
- X. Other (please specify)

[Answer]: B. Use seeded customer and account records, then demonstrate deposit, withdrawal, and transfer

## Q5. [Product] What should guide the order of work?

This sets backlog sequencing while keeping the approved overall target intact.

- A. Dependency-first: customer and account setup before transaction operations
- B. Value-first: build the operation with the clearest demonstration value first
- C. Risk-first: settle transaction and failure behavior before the other capabilities
- D. Use a different order (specify it)
- E. Not yet decided
- X. Other (please specify)

[Answer]: A. Dependency-first: customer and account setup before transaction operations

## Consolidated Summary Confirmation

- The first demonstration must include customer, account, deposit, withdrawal, and transfer capabilities, even if the 30-minute implementation window is exceeded. No capability is deferred without approval. [Q1] [intent-statement.md]
- Customer and account records will be seeded; create, update, and delete actions are not needed. A minimal interactive client is included. [Q2] [Q3]
- The demo flow uses seeded customer and account records, then demonstrates deposit, withdrawal, and transfer. Work is ordered dependency-first. [Q4] [Q5]
- The broader initiative remains a local learning prototype using synthetic data, with no real-money movement, real financial-system connections, authentication or authorization, persistent storage, or production deployment. [intent-statement.md] [feasibility-assessment.md]

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
