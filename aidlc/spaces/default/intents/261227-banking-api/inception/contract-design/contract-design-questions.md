## Contract Design Questions

### Q1. [Architect] Public and external API surface

Which units expose APIs consumed outside the system?

- A. The Spring Boot BankingApi is the external-facing REST API; the DemoDashboard is its browser client. (Recommended: this matches the approved component and unit boundaries.)
- B. Expose separate public APIs for customer reads, money operations, and dashboard data.
- C. Treat the repository and UI classes as externally consumed APIs.
- X. Other (please specify)

[Answer]: A

### Q2. [Architect] Integration mechanism

Which mechanism should connect the units?

- A. Use synchronous REST/HTTP for all external API calls and shared in-process Java types for U2's internal dependency on U1. (Recommended: it follows the approved synchronous browser/API design and one-application deployment.)
- B. Use REST/HTTP for everything, including U2 to U1.
- C. Use asynchronous events between units.
- X. Other (please specify)

[Answer]: A

### Q3. [Architect] Contract ownership

Who owns each contract?

- A. U1 owns the BankingApi REST contract and U3 consumes it; U1 also owns shared Java domain types used internally by U2. (Recommended: keeps the API and account model with the authoritative application component.)
- B. U3 owns the REST contract and U1 adapts to it.
- C. A third unit owns both API specifications and shared models.
- X. Other (please specify)

[Answer]: A

### Q4. [Architect] Versioning and breaking changes

How should API compatibility be managed?

- A. Keep a single local unversioned v1 contract; agree breaking changes explicitly and keep additive fields backward-compatible. (Recommended: appropriate for this local learning prototype.)
- B. Include `/v1`, `/v2`, and negotiation headers in every endpoint.
- C. Allow breaking changes on every iteration with no compatibility rule.
- X. Other (please specify)

[Answer]: A

### Q5. [Architect] Error, timeout, and retry behavior

How should boundary failures behave?

- A. Return HTTP 400 for invalid input, 404 for unknown customers/accounts, 409 for conflicts, and 500 for unexpected failures, using a stable JSON error code and message; browser submissions wait for a synchronous response and never retry automatically. (Recommended: matches the approved requirements and prevents duplicate transaction requests.)
- B. Retry every operation automatically with an idempotency key.
- C. Return an implementation-specific error shape and retry without limits.
- X. Other (please specify)

[Answer]: A
