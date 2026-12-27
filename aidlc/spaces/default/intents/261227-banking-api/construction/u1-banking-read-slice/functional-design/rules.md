# Business Rules

```yaml source-of-truth
rules:
  - id: BR1.1
    statement: Customer identifiers must resolve to a seeded Customer.
    category: validation
    applies_to: Customer read
    trigger: GET /api/customers/{customerId}
    logic: IF the identifier exists THEN return the Customer ELSE return HTTP 404.
    violation_behaviour: "Return CUSTOMER_NOT_FOUND with HTTP 404 and make no state change."
    source: FR1.2
  - id: BR1.2
    statement: Account identifiers must resolve to a seeded Account.
    category: validation
    applies_to: Account read
    trigger: GET /api/accounts/{accountId}
    logic: IF the identifier exists THEN return the Account ELSE return HTTP 404.
    violation_behaviour: "Return ACCOUNT_NOT_FOUND with HTTP 404 and make no state change."
    source: FR2.2
  - id: BR1.3
    statement: Every read response uses the seeded application state.
    category: policy
    applies_to: Customer and Account reads
    trigger: Any read request
    logic: IF the in-memory repositories contain seeded records THEN return them ELSE return an application error.
    violation_behaviour: "Do not synthesize records or mutate repository state."
    source: FR1.1, FR2.1, FR2.3
  - id: BR1.4
    statement: Account balances use exact two-decimal USD arithmetic.
    category: calculation
    applies_to: Account read model
    trigger: Account serialization
    logic: IF an Account is read THEN serialize its balance as an exact two-decimal USD value.
    violation_behaviour: "Never return or calculate money with binary floating-point arithmetic."
    source: NFR1
  - id: BR1.5
    statement: The read API exposes only synthetic seeded state.
    category: constraint
    applies_to: Customer and Account repositories
    trigger: Application startup or read
    logic: IF the application starts THEN seed the collections from fixed synthetic records ELSE keep only that state.
    violation_behaviour: "No create, update, or delete operation is exposed."
    source: NFR2, FR2.3
```

| ID | Rule | Applies to |
|---|---|---|
| BR1.1 | Unknown customer returns 404 | Customer lookup |
| BR1.2 | Unknown account returns 404 | Account lookup |
| BR1.3 | Reads use seeded state | Customer and account collections |
| BR1.4 | Exact two-decimal USD | Account serialization |
| BR1.5 | Synthetic read-only seed state | Application startup |
