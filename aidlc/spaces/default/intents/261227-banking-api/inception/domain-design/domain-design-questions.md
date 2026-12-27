# Domain Design Questions

## Q1. [Architect] Component boundaries

How should the logical building blocks be divided?

- A. Use one BankingApi component for the domain, REST API, and transaction logic, plus a separate thin DemoDashboard component that calls it. (Recommended: keeps the simple backend cohesive while preserving a clear browser-client boundary.)
- B. Split the backend into CustomerAccount and TransactionProcessing components, plus DemoDashboard. (Separates concerns but adds coordination around account balance ownership and atomic transfers.)
- C. Put the browser interface and all backend code in one undifferentiated component. (Fewer labels, but obscures the API and UI boundary.)
- X. Other (please specify)

[Answer]: A

## Q2. [Architect] Entity ownership

Which component should own the domain records and balance-changing rules?

- A. BankingApi owns Customer, Account, and all deposit, withdrawal, and transfer rules; DemoDashboard owns only transient presentation state. (Recommended: one backend owner preserves transfer consistency.)
- B. CustomerAccount owns Customer and Account, while TransactionProcessing owns the balance-changing rules.
- C. DemoDashboard owns the account state and sends changed balances to the API.
- X. Other (please specify)

[Answer]: A

## Q3. [Architect] Component interaction

How should the browser client communicate with the backend?

- A. DemoDashboard makes synchronous HTTP REST requests to BankingApi and displays each response. (Recommended: matches the interactive local demo and the requested REST API.)
- B. Use asynchronous events for all browser actions and show results later.
- C. Call backend implementation objects directly from the browser client.
- X. Other (please specify)

[Answer]: A

## Q4. [Architect] Code-layer boundaries

How should the requested controller, service, and repository pattern map to the components?

- A. Keep controllers, business services, and collection-backed repositories as internal layers of BankingApi; do not model layers or repositories as separate components. (Recommended: honors the requested pattern without adding artificial component boundaries.)
- B. Treat controllers, services, and repositories as separate components with cross-component dependencies.
- C. Put transaction rules in the controllers and access collections directly from them.
- X. Other (please specify)

[Answer]: A
