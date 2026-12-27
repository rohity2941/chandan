# Contract Design Summary

The minimal local demo uses one Spring Boot application and one synchronous
REST contract. U1 owns the API and seeded account state; U2 operates on U1's
in-process account model and repositories; U3 is a browser client that calls
the U1 REST API.

## Contracts table

| # | Provider Unit | Consumer | Mechanism | Owner |
|---|---|---|---|---|
| C1 | `u1-banking-read-slice` (`U1`) | External browser dashboard (`U3`) | Synchronous REST/HTTP | U1 / BankingApi |
| C2 | `u1-banking-read-slice` (`U1`) | `u2-money-operations` (`U2`) | Shared in-process Java types | U1 / BankingApi |

## C1 — BankingApi REST contract

The contract is an OpenAPI 3.0 document for the local demo. It exposes seeded
customer and account reads plus deposit, withdrawal, and transfer operations.
The browser sends JSON, expects JSON responses, and does not retry automatically.

```yaml OpenAPI
openapi: 3.0.3
info:
  title: Local BankingApi
  version: local
paths:
  /api/customers:
    get:
      operationId: listCustomers
      responses:
        "200":
          description: Seeded customers
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/Customer"
  /api/customers/{customerId}:
    get:
      operationId: getCustomer
      parameters:
        - $ref: "#/components/parameters/CustomerId"
      responses:
        "200":
          description: Customer found
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Customer"
        "404":
          $ref: "#/components/responses/NotFound"
  /api/accounts:
    get:
      operationId: listAccounts
      responses:
        "200":
          description: Seeded accounts
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/Account"
  /api/accounts/{accountId}:
    get:
      operationId: getAccount
      parameters:
        - $ref: "#/components/parameters/AccountId"
      responses:
        "200":
          description: Account found
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Account"
        "404":
          $ref: "#/components/responses/NotFound"
  /api/accounts/{accountId}/deposit:
    post:
      operationId: deposit
      parameters:
        - $ref: "#/components/parameters/AccountId"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/AmountRequest"
      responses:
        "200":
          description: Deposit applied
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Account"
        "400":
          $ref: "#/components/responses/BadRequest"
        "404":
          $ref: "#/components/responses/NotFound"
  /api/accounts/{accountId}/withdraw:
    post:
      operationId: withdraw
      parameters:
        - $ref: "#/components/parameters/AccountId"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/AmountRequest"
      responses:
        "200":
          description: Withdrawal applied
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Account"
        "400":
          $ref: "#/components/responses/BadRequest"
        "404":
          $ref: "#/components/responses/NotFound"
        "409":
          $ref: "#/components/responses/Conflict"
  /api/transfers:
    post:
      operationId: transfer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/TransferRequest"
      responses:
        "200":
          description: Transfer applied atomically
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/TransferResult"
        "400":
          $ref: "#/components/responses/BadRequest"
        "404":
          $ref: "#/components/responses/NotFound"
        "409":
          $ref: "#/components/responses/Conflict"
components:
  parameters:
    CustomerId:
      name: customerId
      in: path
      required: true
      schema:
        type: string
    AccountId:
      name: accountId
      in: path
      required: true
      schema:
        type: string
  responses:
    BadRequest:
      description: Invalid request data
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
    NotFound:
      description: Customer or account not found
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
    Conflict:
      description: Insufficient funds or invalid transfer relationship
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
  schemas:
    Customer:
      type: object
      required: [id, displayName]
      properties:
        id:
          type: string
        displayName:
          type: string
    Account:
      type: object
      required: [id, customerId, displayName, balance, currency]
      properties:
        id:
          type: string
        customerId:
          type: string
        displayName:
          type: string
        balance:
          type: string
          pattern: "^\\d+\\.\\d{2}$"
          description: Exact USD balance with two decimal places.
        currency:
          type: string
          enum: [USD]
    AmountRequest:
      type: object
      required: [amount]
      properties:
        amount:
          type: string
          pattern: "^\\d+\\.\\d{1,2}$"
          description: Positive amount; no more than two decimal places.
    TransferRequest:
      type: object
      required: [sourceAccountId, destinationAccountId, amount]
      properties:
        sourceAccountId:
          type: string
        destinationAccountId:
          type: string
        amount:
          type: string
          pattern: "^\\d+\\.\\d{1,2}$"
    TransferResult:
      type: object
      required: [source, destination]
      properties:
        source:
          $ref: "#/components/schemas/Account"
        destination:
          $ref: "#/components/schemas/Account"
    Error:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
          enum:
            - INVALID_REQUEST
            - CUSTOMER_NOT_FOUND
            - ACCOUNT_NOT_FOUND
            - INSUFFICIENT_FUNDS
            - INVALID_TRANSFER
            - INTERNAL_ERROR
        message:
          type: string
```

## C2 — U2 shared in-process model contract

U2 uses U1-owned `Customer`, `Account`, repository interfaces, and exact-decimal
balance types. U1 returns a fully constituted `Account`; U2 never mutates it
except through U1-owned repository operations. The source and destination
balance updates for a transfer execute in one synchronized application operation
and roll back together if validation or mutation fails.

```yaml shared-schema
shared_contract:
  provider: u1-banking-read-slice
  consumer: u2-money-operations
  model:
    - type: Customer
      fields: [id: string, displayName: string]
    - type: Account
      fields: [id: string, customerId: string, displayName: string, balance: BigDecimal, currency: string]
    - type: AccountRepository
      operations: [findById, findAll, save]
  money_type: java.math.BigDecimal
  scale: 2
  currency: USD
  mutation:
    single_operation: true
    rollback_on_failure: true
```

## Contract ownership

- U1 owns C1 and C2.
- U3 is not an API owner; it consumes C1.
- U2 consumes C2 and implements operations invoked by C1 controllers.
- U1 may add fields only when existing consumers ignore unknown fields.
- A payload or status-code change that is not backward-compatible requires
  explicit agreement before implementation.
- The local contract is unversioned and may be revised together by U1/U3 while
  this prototype remains in one repository and one deployable application.

## Open questions

| Contract | Question | Blocks |
|---|---|---|
| C1 | None. The stable error-code set and JSON payloads are fully defined for this prototype. | None |
| C2 | None. U1 owns the account model and repository mutation contract. | None |

## Sources

- `unit-of-work.md` defines U1, U2, U3 and their responsibilities.
- `unit-of-work-dependency.md` identifies U2's dependency on U1 and U3's
  synchronous REST dependencies.
- `components.md` defines BankingApi as the authoritative data and rule owner.
- `requirements.md` defines read, transaction, error, and monetary requirements.
