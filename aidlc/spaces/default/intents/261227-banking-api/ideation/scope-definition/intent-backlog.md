# Intent Backlog

The backlog is based on `intent-statement.md`, `feasibility-assessment.md`, `constraint-register.md`, and the confirmed choices in `scope-definition-questions.md`. Prioritization uses MoSCoW; the requester has designated all first-demonstration capabilities as Must Have.

## Backlog Items

| Order | ID | Capability | Priority | Dependency | Scope |
|---|---|---|---|---|---|
| 1 | IB-01 | Read or list seeded customer records | Must Have | None | Supports identifying the customer for the demonstration; no customer create, update, or delete actions. |
| 2 | IB-02 | Read or list seeded account records | Must Have | IB-01 | Supports the transaction examples; no account create, update, or delete actions. |
| 3 | IB-03 | Demonstrate a deposit | Must Have | IB-02 | Uses seeded account data. |
| 4 | IB-04 | Demonstrate a withdrawal | Must Have | IB-02 | Uses seeded account data. |
| 5 | IB-05 | Demonstrate a transfer | Must Have | IB-02 | Uses seeded account data. |
| 6 | IB-06 | Provide a minimal interactive client for the end-to-end demonstration | Must Have | IB-01 through IB-05 | Covers the customer/account and transaction capabilities in the selected demo flow. |

No Should Have or Could Have capability is added. No requested capability may be moved out of the first demonstration without the requester's approval. The 30-minute window remains a high schedule risk rather than a basis for lowering priority.

## Value Stream Map

Runtime demonstration: use `IB-06` to select the seeded records from `IB-01` and `IB-02`, then demonstrate deposit (`IB-03`), withdrawal (`IB-04`), and transfer (`IB-05`).

Build sequence: `IB-01` -> `IB-02` -> `IB-03` -> `IB-04` -> `IB-05` -> `IB-06`, following the requester's dependency-first preference.

Text fallback: The demo uses seeded customer and account records, performs deposit and withdrawal before transfer, and presents the complete sequence through a minimal interactive client.

## Won't Have This Time

- Customer and account create, update, and delete operations.
- Authentication, authorization, persistent database storage, production deployment, real-money movement, and real financial-system connections.
- A client or interface beyond the minimal interactive demonstration client.

## Open Dependency

The business rules and failure behavior for deposit, withdrawal, and transfer remain open for Requirements Analysis. This backlog does not decide amount validation, overdraft behavior, or transfer failure handling.
