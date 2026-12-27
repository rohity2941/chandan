# User Flow

## Seeded-Record Banking Demonstration

The flow follows the approved demo sequence: use seeded customer and account records, then demonstrate deposit, withdrawal, and transfer through the minimal interactive client. It does not decide amount validation, overdraft behavior, or transfer failure handling.

```text
[Open Banking Demo]
        |
        v
[Load seeded customers and accounts]
        |
        v
[Choose customer] -----> [No records or load error: show recovery message]
        |
        v
[Review customer's accounts and balances]
        |
        v
[Choose account]
        |
        v
[Choose deposit, withdrawal, or transfer]
        |
        v
[Enter amount; enter destination account for transfer]
        |
        v
[Submit operation]
        |
        +----> [Show operation result or actionable error]
        |                    |
        |                    v
        |              [Return to account]
        |
        v
[Continue with another operation or choose another account]
```

Text fallback: The user opens the local demo, selects a seeded customer and one of that customer's accounts, then chooses a deposit, withdrawal, or transfer. The client submits the operation, presents its result or a recoverable error, and returns to the account context so the user can continue the demonstration.

## Conceptual System Interaction

```text
[User]
   |
   v
[Browser demo client] ---- customer/account request ----> [Banking API]
        ^                                                    |
        |                                                    v
        +----- customer/account response ------------- [Seeded data]
        |
        +----- operation request ----------------------> [Banking API]
        ^                                                    |
        +----- result or error response --------------------+
```

Text fallback: The browser client requests customer and account information from the banking API, displays the returned records, and submits the selected transaction operation. The API responds with an operation result or error for the client to present. The approved prototype uses seeded, collection-backed data; persistence and real financial-system connections are out of scope.

## Decision Points and Recovery

- **Customer or account data unavailable:** show a plain-language message and a way to retry or return to the dashboard.
- **Operation response:** display the result or actionable error; the specific transaction rules and failure conditions are deferred to Requirements Analysis.
- **After the response:** let the user return to the selected account or select another account to continue the demo.

## Sources

- `aidlc/spaces/default/intents/261227-banking-api/ideation/intent-capture/intent-statement.md` — requested customer, account, deposit, withdrawal, and transfer capabilities; synthetic local prototype boundary.
- `aidlc/spaces/default/intents/261227-banking-api/ideation/scope-definition/scope-document.md` — selected customer/account flow, transaction demonstration order, and unresolved transaction behavior.
- `aidlc/spaces/default/intents/261227-banking-api/ideation/scope-definition/intent-backlog.md` — Must Have transaction operations and dependency-first sequencing.
