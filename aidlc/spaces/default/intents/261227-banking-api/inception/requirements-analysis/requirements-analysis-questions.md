# Requirements Analysis Questions

## Q1. [Product] Monetary amount validation

How should deposit, withdrawal, and transfer amounts be validated?

- A. Require a positive amount with at most two decimal places; reject invalid amounts without changing balances. (Recommended)
- B. Allow zero amounts as no-op transactions, but reject negative values.
- C. Accept any decimal precision and round to two decimal places.
- X. Other (please specify)

[Answer]: A

## Q2. [Product] Insufficient funds

What should happen when a withdrawal or transfer exceeds the source account balance?

- A. Reject the operation, return a conflict response, and leave all balances unchanged. (Recommended)
- B. Allow the account to become overdrawn.
- C. Partially process the operation up to the available balance.
- X. Other (please specify)

[Answer]: A

## Q3. [Product] Transfer integrity

What rules should apply to a transfer between accounts?

- A. Require two existing, distinct accounts; apply both balance changes together or apply neither. (Recommended)
- B. Allow transfers to the same account and treat them as no-ops.
- C. Allow partial completion if one balance update fails.
- X. Other (please specify)

[Answer]: A

## Q4. [Product] Currency

What currency behavior should the synthetic demonstration use?

- A. Use one fixed demo currency (USD), with exact two-decimal monetary values and no currency conversion. (Recommended)
- B. Allow each account to have a currency and reject transfers between different currencies.
- C. Support currency conversion with an exchange rate.
- X. Other (please specify)

[Answer]: A

## Q5. [Design] Transfer destination

How should the demonstration client identify a transfer destination?

- A. Select a seeded destination account from a list that excludes the source account. (Recommended)
- B. Enter a destination account identifier as free text.
- C. Enter a customer name and resolve the destination account automatically.
- X. Other (please specify)

[Answer]: A

## Q6. [Developer] API errors

How should the API distinguish common request and transaction failures?

- A. Return standard HTTP status codes and a consistent JSON error body; use 400 for invalid input, 404 for missing records, and 409 for balance or transfer conflicts. (Recommended)
- B. Return HTTP 200 for every result and put success or failure in the response body.
- C. Return a plain-text error message without a stable error code.
- X. Other (please specify)

[Answer]: A
