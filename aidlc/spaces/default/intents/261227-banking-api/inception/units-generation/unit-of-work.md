# Unit of Work

## Unit Summary

The approved decomposition follows the scope's dependency-first progression:
seeded customer/account reads, transaction operations, then the
transaction-capable dashboard. The first Unit is an integrated read-only slice:
the Spring Boot API serves seeded records to a minimal browser view. All Units
change the active workspace repository; the intent records no additional repos.

| Unit ID | Directory | Kind | Deployment model | Complexity | Responsibility |
|---|---|---|---|---|---|
| U1 | `u1-banking-read-slice` | `service` | standalone | M | Build the runnable Spring Boot read API, seeded collection repositories, and initial customer/account dashboard view. |
| U2 | `u2-money-operations` | `library` | embedded | M | Add exact-money validation and deposit, withdrawal, and transfer operations to the BankingApi backend. |
| U3 | `u3-transaction-dashboard` | `ui` | embedded | S | Add the dashboard controls and feedback for deposit, withdrawal, and transfer through the API. |

## Unit Responsibilities and Constraints

### U1 — `u1-banking-read-slice`

- Owns the initial runnable Spring Boot application, controller/service/repository
  structure, synthetic customer and account seed data, read endpoints, and the
  initial dashboard view.
- Establishes a working browser-to-API path that displays customer and account
  identities and balances.
- Uses only in-memory collections; customer and account records remain
  read-only through the API.
- Implements FR1.1, FR1.2, FR2.1, FR2.2, FR2.3, and FR6.1.
- **Likely repository area:** workspace root; exact source folders are set when
  code is generated.

### U2 — `u2-money-operations`

- Adds business services and API operations for deposit, withdrawal, and
  transfer, using the account state and repository established in U1.
- Enforces positive cent-precision amounts, sufficient funds, distinct
  existing transfer accounts, and all-or-nothing balance updates.
- Keeps the prototype's single fixed synthetic currency and in-memory state;
  no durable transaction history or retry idempotency is added.
- Implements FR3.1-FR3.3, FR4.1-FR4.4, FR5.1-FR5.3, FR7.1-FR7.2, and NFR1.
- **Likely repository area:** workspace root; exact source folders are set when
  code is generated.

### U3 — `u3-transaction-dashboard`

- Extends the initial dashboard with deposit, withdrawal, and transfer inputs,
  destination-account selection, operation feedback, and refreshed balances.
- Calls BankingApi over the agreed synchronous REST interface and does not own
  authoritative account balances.
- Implements FR6.2-FR6.4 and completes the keyboard-accessible dashboard
  behavior in NFR3.
- **Likely repository area:** workspace root; exact source folders are set when
  code is generated.

## Cross-Unit Constraints

- The final deliverable is one local Spring Boot application; U2 logic and U3
  static UI are integrated into the executable established by U1.
- Unit tests and integration tests belong with the behavior they verify.
  Build and Test verifies the feature-scope 80% application-code line-coverage
  floor across the completed application (NFR4).
- API payload field names and stable error-code values remain for Contract
  Design; the accepted Domain Design review risks are not silently treated as
  resolved here.

## Sources

- `components.md` defines the BankingApi and DemoDashboard ownership boundary.
- `decisions.md` records that the Units remain logical implementation slices
  and that the browser calls the API synchronously.
- `requirements.md` supplies the Must Have capabilities, constraints, and
  requirement IDs assigned below.
- `units-generation-questions.md` records the selected boundaries, sizing,
  integration, dependencies, and deployment model.
