# Units Generation Questions

## Q1. [Architect] Unit boundaries

How should implementation work be divided into Units?

- A. Use dependency-first vertical slices: an integrated customer/account read skeleton, money-operation support, then the transaction-capable dashboard. (Recommended: follows the approved data, operations, client progression and enables an early integrated slice.)
- B. Create one Unit for each architectural component, regardless of workflow dependencies.
- C. Create separate Units for controllers, services, repositories, and UI.
- X. Other (please specify)

[Answer]: A

## Q2. [Architect] Unit granularity

How much work should each Unit contain?

- A. Use three focused Units: a working read-only API/dashboard slice, transaction API operations, then dashboard transaction interactions. (Recommended: keeps the first Unit integrated while separating dependent capability increments.)
- B. Put the entire prototype in one large Unit.
- C. Create a separate Unit for each endpoint and each screen.
- X. Other (please specify)

[Answer]: A

## Q3. [Architect] Dependencies

Which dependencies should the DAG enforce?

- A. Money operations depend on the seeded-account API; transaction dashboard work depends on the read slice and money-operation API. (Recommended: captures the actual code and API dependencies.)
- B. Mark the Units independent and integrate them only at the end.
- C. Make every Unit depend on every earlier Unit, regardless of actual dependency.
- X. Other (please specify)

[Answer]: A

## Q4. [Architect] Integration points

How should these Units integrate?

- A. Keep API and domain behavior in the same Spring Boot application; transaction logic uses the BankingApi-owned account state, and the dashboard calls the API over synchronous REST. (Recommended: preserves one owner for balances and the approved interface boundary.)
- B. Give each Unit a separate data store and synchronize account balances between them.
- C. Let the browser update account balances directly.
- X. Other (please specify)

[Answer]: A

## Q5. [Architect] Deployment model and Unit kinds

How should the Units be packaged for the local demo?

- A. Deliver them together in one local Spring Boot application serving the static dashboard; classify the read skeleton as `service`, transaction logic as `library`, and dashboard interactions as `ui`. (Recommended: matches the simple local prototype without introducing separately deployed services.)
- B. Deploy the API and dashboard independently as separate services.
- C. Use a separate production-style infrastructure deployment for each Unit.
- X. Other (please specify)

[Answer]: A
