# Domain Design: Component Catalogue

## Component Catalogue

```yaml
components:
  - name: BankingApi
    summary: Owns synthetic banking data, REST endpoints, and balance-changing business rules.
    behaviour: >
      Exposes customer and account reads and validates deposits, withdrawals, and
      transfers. Applies transaction rules to account balances. Implements the
      requested controller, service, and repository layers internally.
    responsibilities:
      - Own Customer and Account records and their identifiers.
      - Own deposit, withdrawal, transfer, and balance integrity rules.
      - Expose the REST API and consistent request handling.
      - Read and update in-memory collection-backed repository data.
    depends_on: []
    dependents:
      - component: DemoDashboard
        interaction: The browser client sends REST requests and renders API results.
    external_dependencies: []
    entities:
      - name: Customer
        identifier: id
        attributes: [id, displayName]
      - name: Account
        identifier: id
        attributes: [id, customerId, displayName, balance, currency]
  - name: DemoDashboard
    summary: Presents the local banking demonstration and lets a person submit operations.
    behaviour: >
      Displays seeded customer and account information, offers deposit,
      withdrawal, and transfer actions, and presents operation results and errors.
      It holds only transient presentation state; the API is authoritative.
    responsibilities:
      - Display customer and account identities and current balances.
      - Collect transaction inputs and submit them to BankingApi.
      - Show operation outcomes, updated balances, and textual validation errors.
      - Keep source and destination account selection clear for transfers.
    depends_on:
      - component: BankingApi
        interaction: The client calls the REST API for reads and money operations.
        style: sync
    dependents: []
    external_dependencies: []
    entities: []
```

## Component Diagram

```mermaid
flowchart LR
    DemoDashboard -->|synchronous REST requests| BankingApi
```

Text fallback: The DemoDashboard calls BankingApi synchronously over REST. BankingApi owns all domain records and balance-changing behavior.

## Component Summary

| Component | Purpose | Depends On | Dependents | Entities Owned |
|---|---|---|---|---|
| BankingApi | REST API and banking domain behavior | None | DemoDashboard | Customer, Account |
| DemoDashboard | Local single-page demonstration client | BankingApi | None | None |

## Entity Ownership

| Entity | Owning Component | Identifier | Attributes | References |
|---|---|---|---|---|
| Customer | BankingApi | id | id, displayName | None |
| Account | BankingApi | id | id, customerId, displayName, balance, currency | customerId identifies its associated Customer |

## External Dependencies

| Component | Dependency | Kind | Purpose |
|---|---|---|---|
| None | None | None | No external service or persistent store is required for the local prototype. |

## Rationale

| Component | Boundary rationale | Alternatives considered |
|---|---|---|
| BankingApi | Customer, account, and transaction rules share balance invariants and must remain cohesive for all-or-nothing transfers. Controllers, services, and repositories are internal code layers, not independent components. | Splitting account catalog from transaction processing adds cross-component coordination around mutable balances; treating each code layer as a component creates artificial boundaries. |
| DemoDashboard | Browser interaction has a distinct presentation responsibility and consumes the explicitly requested REST API; it must not own authoritative account state. | Combining UI and API concerns hides the REST boundary; direct object calls from browser code are not an available interaction mechanism. |

## Accepted Review Risks

The Requirements Analysis approval accepted review findings R-01, R-02, and R-03 as risks. This design keeps the success/error payload details for Contract Design, while detailed loading/recovery and concurrent-operation behavior remain to be resolved in later design and test work. This catalogue does not claim those details are already specified.
