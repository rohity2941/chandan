# Entities

```yaml source-of-truth
entities:
  - name: Customer
    description: A synthetic banking customer displayed by the local demo.
    attributes:
      - name: id
        logical_type: string
        required: true
        unique: true
        constraints: [stable_seed_identifier]
      - name: displayName
        logical_type: string
        required: true
        unique: false
        constraints: [nonblank]
    constraints:
      - "A Customer cannot be created, updated, or deleted by the API."
    relationships: []
  - name: Account
    description: A synthetic account owned by a Customer and displayed with an exact balance.
    attributes:
      - name: id
        logical_type: string
        required: true
        unique: true
        constraints: [stable_seed_identifier]
      - name: customerId
        logical_type: string
        required: true
        unique: false
        references: Customer.id
      - name: displayName
        logical_type: string
        required: true
        unique: false
      - name: balance
        logical_type: decimal
        required: true
        unique: false
        constraints: [scale_2, exact_decimal]
      - name: currency
        logical_type: string
        required: true
        unique: false
        allowed_values: [USD]
        default: USD
    constraints:
      - "An Account's balance is authoritative in the BankingApi application state."
      - "An Account cannot be created, updated, or deleted by the read API."
    relationships:
      - target: Customer
        cardinality: "many Accounts belong to one Customer"
        direction: Account.customerId -> Customer.id
relationships_summary:
  - "Customer 1 -- * Account"
```

Customer and Account are the only domain entities owned by U1. Their records
are seeded when the application starts and held in collection-backed repositories.

## Sources

- `unit-of-work`
- `requirements`
- `components`
