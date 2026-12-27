# Unit of Work Dependencies

## Dependency Topology

```mermaid
flowchart TD
    U1["U1 u1-banking-read-slice"] --> U2["U2 u2-money-operations"]
    U1 --> U3["U3 u3-transaction-dashboard"]
    U2 --> U3
```

Text fallback: U2 uses the seeded account model and backend established by U1.
U3 uses the customer/account reads from U1 and the transaction API added by U2.

## Machine-Readable Dependency DAG

```yaml
units:
  - name: u1-banking-read-slice
    kind: service
    depends_on: []
  - name: u2-money-operations
    kind: library
    depends_on: [u1-banking-read-slice]
  - name: u3-transaction-dashboard
    kind: ui
    depends_on: [u1-banking-read-slice, u2-money-operations]
```

## Integration Points

| Caller Unit | Provider Unit | Integration point | Interaction |
|---|---|---|---|
| U2 `u2-money-operations` | U1 `u1-banking-read-slice` | Existing Account model and in-memory repository within BankingApi | Internal synchronous code dependency |
| U3 `u3-transaction-dashboard` | U1 `u1-banking-read-slice` | Customer/account read API and initial dashboard shell | Synchronous REST |
| U3 `u3-transaction-dashboard` | U2 `u2-money-operations` | Deposit, withdrawal, and transfer API operations | Synchronous REST |

The REST request and response schemas are defined in Contract Design. The
Units do not introduce a separate database, message broker, or external
financial dependency.

## Parallel Development

There are no independent Units in this DAG: each later Unit depends on prior
backend or API behavior. The graph contains no dependency cycle.

## Integrated Slice

U1 is the first resolved DAG Unit and the smallest planned integrated slice.
It can run as a Spring Boot application, load synthetic customer/account
records from in-memory collections, expose read endpoints, and display their
results in the browser dashboard before transaction operations are added.

## Sources

- `components.md` defines the components and their ownership.
- `decisions.md` records the in-process backend ownership and synchronous REST
  interaction.
- `requirements.md` defines the customer/account read and browser display
  requirements satisfied by the first slice.
