# Functional Specification

## Purpose

This specification describes U1, the first runnable walking-skeleton slice:
seeded customer/account reads and a minimal browser view for the local demo.

## Workflows

### FS1 — Application startup

1. The Spring Boot application initializes the seed repositories.
2. The repositories load fixed synthetic Customers and Accounts.
3. The application exposes customer/account read controllers and static dashboard assets.
4. A restart recreates the seed state.

### FS2 — List customers

1. The browser requests `GET /api/customers`.
2. The controller delegates to the customer service.
3. The repository returns seeded customers.
4. The API returns HTTP 200 and a customer array.

### FS3 — Look up one customer

1. The browser or API caller requests `GET /api/customers/{customerId}`.
2. The service asks the repository for the identifier.
3. If found, return HTTP 200 with the Customer.
4. If not found, return HTTP 404 with code `CUSTOMER_NOT_FOUND`.

### FS4 — List accounts

1. The browser requests `GET /api/accounts`.
2. The controller delegates to the account service.
3. The repository returns seeded accounts with exact two-decimal USD balances.
4. The API returns HTTP 200 and an account array.

### FS5 — Look up one account

1. The browser or API caller requests `GET /api/accounts/{accountId}`.
2. The service asks the repository for the identifier.
3. If found, return HTTP 200 with the Account.
4. If not found, return HTTP 404 with code `ACCOUNT_NOT_FOUND`.

### FS6 — Initial dashboard view

1. The dashboard loads customer and account data.
2. It identifies customer and account fields and displays current balances.
3. It renders text status without relying on color alone.
4. It exposes customer/account selection controls later enhanced by U3.

## State and Error Behavior

U1 uses no persistent lifecycle entity state. Application state transitions:

```mermaid
stateDiagram-v2
    [*] --> Seeded
    Seeded --> Seeded: read customer
    Seeded --> Seeded: read account
    Seeded --> [*]: application stops
```

Unknown identifiers do not mutate state. Read failures return the common JSON
error shape:

```json
{"code":"ACCOUNT_NOT_FOUND","message":"Account was not found"}
```

## Entity Relationship View

```mermaid
erDiagram
    CUSTOMER ||--o{ ACCOUNT : owns
    CUSTOMER {
        string id
        string displayName
    }
    ACCOUNT {
        string id
        string customerId
        string displayName
        decimal balance
        string currency
    }
```

This view is derived from `entities.md`.

## Rules Summary

The rules summary is derived from `rules.md`: BR1.1-1.5 cover identifier lookup,
read-only seeded state, exact decimal balances, and synthetic data boundaries.
