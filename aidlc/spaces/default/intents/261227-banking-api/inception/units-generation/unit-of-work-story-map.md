# Unit of Work Story Map

No User Stories artifact was produced for this workflow. The rows below map
each functional requirement sub-ID from `requirements.md` to the Unit that
implements it.

| Requirement ID | Unit ID | Unit directory |
|---|---|---|
| FR1.1 | U1 | `u1-banking-read-slice` |
| FR1.2 | U1 | `u1-banking-read-slice` |
| FR2.1 | U1 | `u1-banking-read-slice` |
| FR2.2 | U1 | `u1-banking-read-slice` |
| FR2.3 | U1 | `u1-banking-read-slice` |
| FR3.1 | U2 | `u2-money-operations` |
| FR3.2 | U2 | `u2-money-operations` |
| FR3.3 | U2 | `u2-money-operations` |
| FR4.1 | U2 | `u2-money-operations` |
| FR4.2 | U2 | `u2-money-operations` |
| FR4.3 | U2 | `u2-money-operations` |
| FR4.4 | U2 | `u2-money-operations` |
| FR5.1 | U2 | `u2-money-operations` |
| FR5.2 | U2 | `u2-money-operations` |
| FR5.3 | U2 | `u2-money-operations` |
| FR6.1 | U1 | `u1-banking-read-slice` |
| FR6.2 | U3 | `u3-transaction-dashboard` |
| FR6.3 | U3 | `u3-transaction-dashboard` |
| FR6.4 | U3 | `u3-transaction-dashboard` |
| FR7.1 | U1; U2 | `u1-banking-read-slice`; `u2-money-operations` |
| FR7.2 | U2 | `u2-money-operations` |

## Implementation Work Within Each Unit

- **U1 `u1-banking-read-slice`:** establish the application and collection
  repositories; expose customer/account reads; connect the initial dashboard
  view to those reads.
- **U2 `u2-money-operations`:** implement amount and account validation;
  implement deposit and withdrawal; implement atomic transfer; return
  consistent failures without mutating balances.
- **U3 `u3-transaction-dashboard`:** add account and amount controls; add
  destination selection; submit each operation and present its result and
  updated balance accessibly.

## Coverage Check

Every functional sub-requirement ID is assigned to at least one Unit. FR7.1
spans U1 and U2 because the common API error contract applies to both read and
transaction endpoints. Every Unit has at least one mapped functional
requirement.

## Sources

- `requirements.md` is the authoritative source for functional IDs and scope.
- `components.md` and `decisions.md` define component ownership and
  interaction constraints.
- `unit-of-work.md` defines the Unit IDs, directories, kinds, and
  responsibilities.
