# Rough Mockups

## Purpose and Scope

These low-fidelity mockups describe the approved local demonstration client for the banking prototype. The scope is a desktop or laptop browser dashboard using seeded customer and account records, followed by deposit, withdrawal, and transfer demonstrations. The wireframes are technology-neutral and do not set transaction rules.

The customer and account data, transaction capabilities, collection-backed local prototype, and minimal interactive client come from the approved `intent-statement.md` and `scope-document.md`. The dependency-first demo sequence and Must Have priorities come from `intent-backlog.md`.

## Information Architecture

- **Banking Demo** — the primary page; opens on seeded customers and their accounts.
- **Account actions** — deposit, withdrawal, and transfer actions available after an account is selected.
- **Operation feedback** — a clear result message and an option to return to the selected account.

Customer and account identity is the first visual priority. Balances and transaction actions remain close to the selected account. The interface uses a neutral grayscale presentation with readable labels.

## Screen 1: Customer and Account Dashboard

```text
+--------------------------------------------------------------------+
| Banking Demo                                  Customers  Accounts  |
+--------------------------------------------------------------------+
| Customers                         | Selected customer              |
|-----------------------------------|--------------------------------|
| [Customer name]                   | Customer: [customer name]      |
| [Customer name]                   |                                |
| [Customer name]                   | Accounts                       |
|                                   | +----------------------------+ |
|                                   | | [account label]  [balance] | |
|                                   | | [account label]  [balance] | |
|                                   | +----------------------------+ |
|                                   | [Select account]              |
+--------------------------------------------------------------------+
```

**Interaction:** Selecting a customer updates the account list. Selecting an account opens its available actions.

**Accessibility:** Use an `h1` for Banking Demo and a logical `h2` for the selected customer and accounts; provide `header`, `nav`, and `main` landmarks. Keyboard entry starts at the page heading, then moves through customer choices and account actions in reading order. Give every choice an accessible name and visible focus.

## Screen 2: Account Actions

```text
+--------------------------------------------------------------------+
| Banking Demo                                  Customers  Accounts  |
+--------------------------------------------------------------------+
| < Back to accounts                                                 |
| Account: [account label]                 Balance: [current balance] |
|                                                                    |
| [Deposit]       [Withdraw]       [Transfer]                        |
|                                                                    |
| Amount [________________]                                          |
| Destination account [________________]  (transfer only)            |
|                                                                    |
| [Submit operation]                                                 |
|                                                                    |
| [Operation result or actionable error appears here]                |
+--------------------------------------------------------------------+
```

**Interaction:** The user chooses deposit, withdrawal, or transfer, enters the relevant information, and submits. The interface shows the operation result or an actionable error and keeps account context visible. Transfer includes a destination account field. Exact validation, balance rules, and failure behavior remain open for Requirements Analysis.

**Accessibility:** Use an `h1` for Banking Demo and an `h2` for the selected account; retain `header`, `nav`, and `main` landmarks. Keyboard entry starts at the back link, then proceeds through the operation choices, labeled fields, and submit button. Announce result changes through a status region and associate field errors with their inputs.

## Shared Screen States

| State | Presentation |
|---|---|
| Loading | Keep the dashboard structure visible and show a short in-context loading message while customer or account data is read. |
| Populated | Show the selected customer's seeded accounts, available balances, and account actions. |
| Empty | Explain that no customer or account records are available and provide a clear way back to the customer list. Do not show a blank table. |
| Error | Show a plain-language message near the affected content and a recovery action such as retrying or returning to the dashboard. Do not expose raw error codes. |
| Partial or edge | Keep long customer names readable, handle one account without changing the layout, and let account lists remain usable when they contain many entries. |
| Operation feedback | Show a success or error result in the operation area; exact transaction acceptance and balance outcomes are determined during Requirements Analysis. |

## Accessibility Baseline

- Keyboard access to every link, choice, field, and button; visible focus at all times.
- Clear, persistent labels for inputs; do not rely on placeholder text as the only label.
- Use text and a status icon or label rather than color alone for operation results.
- Keep error messages adjacent to the relevant action or field and provide a recovery path.
- Use semantic headings and landmarks, with status updates announced to assistive technology.

## Sources

- `aidlc/spaces/default/intents/261227-banking-api/ideation/intent-capture/intent-statement.md` — audience, demo success, requested capabilities, and product boundaries.
- `aidlc/spaces/default/intents/261227-banking-api/ideation/scope-definition/scope-document.md` — seeded data, minimal interactive client, demo flow, and transaction-rule open questions.
- `aidlc/spaces/default/intents/261227-banking-api/ideation/scope-definition/intent-backlog.md` — Must Have capabilities and dependency-first sequence.
