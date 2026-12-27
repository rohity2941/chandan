# Bolt Plan

## Bolt 1 — Walking skeleton

- **Units:** `u1-banking-read-slice` (`U1`)
- **Walking skeleton:** Yes. This is the smallest runnable end-to-end slice:
  Spring Boot starts, collection repositories seed customers/accounts, read
  endpoints return JSON, and the browser displays them.
- **Definition of Done:** U1 builds and starts locally; customer/account read
  endpoints return seeded data; the browser renders identities and balances.
- **Confidence hypothesis:** A browser-to-REST-to-in-memory-repository path
  works in the local Java/Spring Boot workspace.
- **Expected demo:** Open the local application, list seeded customers and
  accounts, and show account balances.

## Bolt 2 — Money operations

- **Units:** `u2-money-operations` (`U2`)
- **Walking skeleton:** No.
- **Definition of Done:** Deposit, withdrawal, and transfer work with exact
  cent arithmetic, valid/invalid amount checks, sufficient-funds checks,
  distinct transfer accounts, and atomic balance updates.
- **Confidence hypothesis:** The account model and transaction rules maintain
  balance correctness and reject failures without partial mutation.
- **Expected demo:** Use API operations to deposit and withdraw, then perform
  a successful and rejected transfer.

## Bolt 3 — Transaction dashboard

- **Units:** `u3-transaction-dashboard` (`U3`)
- **Walking skeleton:** No.
- **Definition of Done:** The browser supports deposit, withdrawal, and
  transfer, shows destination choices and text feedback, refreshes balances,
  prevents repeated submission while pending, and retains input after failure.
- **Confidence hypothesis:** A person can complete the demonstrated customer/
  account and transaction flows by keyboard and understand failures.
- **Expected demo:** Select accounts, perform all three operations, and observe
  updated balances and error feedback.

## Sources

- `requirements`
- `components`
- `unit-of-work`
- `unit-of-work-dependency`
