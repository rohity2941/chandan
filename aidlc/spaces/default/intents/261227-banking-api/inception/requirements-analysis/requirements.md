# Requirements

## Intent analysis

Build a local learning prototype that demonstrates a small banking REST API and a minimal browser client using synthetic customer and account data. Success is an end-to-end demonstration of customer and account reads, deposit, withdrawal, and transfer. The approved scope keeps every capability as Must Have and sequences the demo as customer/account selection, deposit, withdrawal, then transfer.

The initial request specifies Java, Spring Boot, controller/service/repository layers, and collection-backed repository data. The prototype is not a real banking service and must not handle real customer data or real-money movement.

## Functional requirements

### Customer and account reads

**FR1 — Read seeded customers.** The system shall expose the seeded synthetic customer records through the REST API.

- **FR1.1** A request to list customers returns the seeded customer records, including a stable identifier and display name.
- **FR1.2** A request for an unknown customer identifier returns HTTP 404 and does not change application data.
- **Priority:** Must Have.
- **Source:** Initial description; `intent-statement.md`; `scope-document.md`.

**FR2 — Read seeded accounts.** The system shall expose the seeded synthetic account records through the REST API.

- **FR2.1** A request to list accounts returns each account's stable identifier, associated customer identifier, display name or masked account reference, balance, and currency.
- **FR2.2** A request for an unknown account identifier returns HTTP 404 and does not change application data.
- **FR2.3** Customer and account records are seeded at startup and cannot be created, updated, or deleted through the prototype API.
- **Priority:** Must Have.
- **Source:** Initial description; `intent-statement.md`; `scope-document.md`.

### Money operations

**FR3 — Deposit.** The system shall deposit a valid amount into an existing account.

- **FR3.1** Given an existing account and a positive amount with no more than two decimal places, when a deposit is submitted, then the account balance increases by exactly that amount.
- **FR3.2** A zero, negative, missing, malformed, or over-precision amount is rejected with HTTP 400 and leaves the balance unchanged.
- **FR3.3** A deposit for an unknown account is rejected with HTTP 404 and leaves all balances unchanged.
- **Priority:** Must Have.
- **Source:** Initial description; `scope-document.md`; Requirements Analysis Q1.

**FR4 — Withdrawal.** The system shall withdraw a valid amount from an existing account when sufficient funds are available.

- **FR4.1** Given an existing account with sufficient funds and a valid positive amount, when a withdrawal is submitted, then the account balance decreases by exactly that amount.
- **FR4.2** A zero, negative, missing, malformed, or over-precision amount is rejected with HTTP 400 and leaves the balance unchanged.
- **FR4.3** A withdrawal exceeding the available balance is rejected with HTTP 409 and leaves the balance unchanged.
- **FR4.4** A withdrawal for an unknown account is rejected with HTTP 404 and leaves all balances unchanged.
- **Priority:** Must Have.
- **Source:** Initial description; `scope-document.md`; Requirements Analysis Q1 and Q2.

**FR5 — Transfer.** The system shall transfer a valid amount between two existing, distinct accounts.

- **FR5.1** Given a source account with sufficient funds and a distinct existing destination account, when a valid transfer is submitted, then the source balance decreases and the destination balance increases by exactly the same amount.
- **FR5.2** A transfer with an unknown account, identical source and destination, invalid amount, or insufficient source balance is rejected with an appropriate HTTP error and leaves both balances unchanged.
- **FR5.3** The debit and credit are one all-or-nothing operation: a failed transfer never leaves only one account changed.
- **Priority:** Must Have.
- **Source:** Initial description; `scope-document.md`; Requirements Analysis Q1, Q2, and Q3.

### Demonstration client and API errors

**FR6 — Interactive demonstration.** The system shall provide a minimal single-page browser client for the local demonstration.

- **FR6.1** The client presents seeded customer and account identities and current balances before transaction actions.
- **FR6.2** The client supports the demonstrated sequence of deposit, withdrawal, and transfer and displays the operation result and updated balance.
- **FR6.3** The destination account is selected from seeded accounts and the source account is not offered as its own destination.
- **FR6.4** The client identifies invalid input and transaction failures in text, retains editable input after a failed operation, and prevents repeated activation while a submission is in progress.
- **Priority:** Must Have.
- **Source:** `scope-document.md`; `wireframes.md`; `user-flow.md`; Requirements Analysis Q5.

**FR7 — Consistent API error responses.** The REST API shall return a consistent JSON error response containing a stable error code and a human-readable message.

- **FR7.1** Invalid request data returns HTTP 400; missing customers or accounts return HTTP 404; insufficient-funds and transaction-conflict failures return HTTP 409.
- **FR7.2** A rejected operation does not mutate any account balance.
- **Priority:** Must Have.
- **Source:** Requirements Analysis Q2, Q3, and Q6.

## Non-functional requirements

**NFR1 — Monetary accuracy.** The system shall represent and calculate balances using exact decimal arithmetic with two fractional digits and one fixed synthetic currency, USD. It shall not use binary floating-point arithmetic for money. Verification: boundary tests confirm exact results for cent values and reject amounts with more than two fractional digits.

**NFR2 — Local synthetic-data boundary.** The prototype shall run locally, use only fictional seeded data held in in-memory collections, and make no connection to external financial systems. Verification: the application starts and completes the demonstration without external service credentials or network dependencies; a restart restores the seeded initial state.

**NFR3 — Keyboard operation.** Every function in the demonstration client shall be operable by keyboard, with visible focus and programmatically associated labels. Operation status and errors shall be conveyed with text and not color alone. Verification: complete the customer/account selection and each transaction flow using only a keyboard.

**NFR4 — Test quality.** Automated tests shall cover the implemented requirements and achieve at least 80% line coverage for application code. Verification: the Build and Test stage reports the test result and measured line coverage.

## Constraints

- Implement the prototype in Java with Spring Boot, using controller, service, and repository layers.
- Store seeded customer and account data in in-memory collections in the repository layer; transaction state is ephemeral and resets when the process restarts.
- Keep all data synthetic and the application local. No authentication or authorization, persistent database, production deployment, or real-money movement is included.
- Provide the minimal desktop browser client described by the approved mockups.
- The 30-minute implementation window is a high schedule risk, not permission to drop a Must Have capability.
- The workspace's Java/Spring Boot build environment has not yet been verified.

## Assumptions & Open Questions

- **A1 — Demo currency:** USD is a fixed synthetic demonstration currency; there is no exchange-rate or multi-currency behavior. Rationale: a single currency keeps balances comparable without implying a real account's currency.
- **A2 — Transaction scope:** The prototype updates in-memory balances only. It does not provide durable transaction history, reversal, or idempotency guarantees across client retries; the client prevents repeated submission while a request is in flight.
- **A3 — Error mapping:** HTTP 409 represents insufficient funds and invalid transfer relationships; HTTP 400 represents malformed or invalid request fields; HTTP 404 represents unknown customer/account identifiers.
- No performance, availability, regulatory, or production-scale targets were specified. The app is a local learning demonstration, not a financial service.

## Out of scope

- Authentication, authorization, roles, or multi-tenant access control.
- Persistent storage, transaction history, audit trail, reversals, or recovery after restart.
- Real customer or financial data, external financial integrations, currency conversion, and real-money movement.
- Customer/account creation, update, and deletion.
- Production deployment, production-scale performance or availability, and regulatory certification.

## Sources

- [desc] Initial description: Build a Rest API for a simple banking application with customers, accounts, withdrawal, deposit, transfer. Use language Java, springboot. Use controllers, services, repo pattern. For now hardcode data in repo layer in collections.
- [scope] Workflow-selected scope: feature.
- `intent-statement.md` and `scope-document.md` establish the learning-demo goal, synthetic local data, required capabilities, exclusions, and demo sequence.
- `requirements-analysis-questions.md` records the selected transaction rules, currency, destination selection, and API error contract.
- `wireframes.md` and `user-flow.md` provide the approved browser-client direction and demo interaction context.
