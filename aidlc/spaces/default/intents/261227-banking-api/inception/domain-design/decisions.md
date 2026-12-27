# Architecture Decisions

## ADR-001: Keep the banking domain in one backend component

### Status
Proposed

### Date
2026-12-27

### Context

The approved requirements cover seeded customers and accounts plus deposit,
withdrawal, and transfer. Transfers must update two balances all-or-nothing.
The prototype is local, uses in-memory collections, and is requested to follow
controller, service, and repository layers. The browser dashboard is a separate
user-facing interaction surface.

### Decision

Use two logical components: `BankingApi` owns Customer and Account data, all
balance-changing rules, REST controllers, services, and collection-backed
repositories; `DemoDashboard` owns browser presentation state and calls the API.
Keep the requested code layers internal to `BankingApi`.

### Consequences

- **Positive:** A single backend owner can enforce account and transfer
  invariants without cross-component writes; the requested layers remain clear
  without adding architectural machinery.
- **Negative:** The backend component contains several related responsibilities
  and is not independently scalable by subdomain; that trade-off fits the
  local prototype.
- **Neutral:** Units Generation will decide how these logical components map
  to implementation units and deployment packaging.

### Alternatives Rejected

- **Split CustomerAccount and TransactionProcessing components:** clearer
  separate labels, but transaction processing would need coordinated mutation
  of accounts owned elsewhere, increasing transfer consistency complexity.
- **One undifferentiated component including the browser UI:** fewer component
  names, but weakens the REST API boundary and mixes presentation with
  authoritative domain state.

### References

- `requirements.md` FR1-FR6 and NFR2.
- `domain-design-questions.md` Q1, Q2, and Q4.

## ADR-002: Use synchronous REST calls from the dashboard

### Status
Proposed

### Date
2026-12-27

### Context

The prototype explicitly requires a REST API and a minimal interactive browser
client. The client must display current account data and an immediate result
after a transaction request. No external service integration or asynchronous
business workflow is in scope.

### Decision

`DemoDashboard` calls `BankingApi` using synchronous HTTP REST requests for
customer/account reads and transaction actions. API response field names and
the closed error-code set remain for Contract Design.

### Consequences

- **Positive:** The request/response interaction maps directly to the
  demonstration and makes result handling straightforward.
- **Negative:** The dashboard depends on the local API being available; the
  design introduces no offline transaction queue or retry/idempotency guarantee.
- **Neutral:** This is a logical interaction choice, not a deployment-topology
  decision.

### Alternatives Rejected

- **Asynchronous events:** useful for decoupled long-running workflows, but
  adds correlation and delayed-result handling without a need in this demo.
- **Direct in-process calls from the dashboard:** would bypass the requested
  REST boundary and is not a suitable browser-to-server interaction.

### References

- `requirements.md` FR3-FR7 and NFR2.
- `domain-design-questions.md` Q3.

## Open Review Risks Carried Forward

- **R-01:** Success/error response schemas and stable error-code values are
  not defined here; Contract Design must address the API contract.
- **R-02:** Loading, empty-data, and data-load recovery behavior remains
  unspecified; Functional Design should either define it or keep it explicitly
  out of scope.
- **R-03:** Concurrent balance operations and the maximum representable balance
  remain unspecified; Functional Design and Build and Test must address the
  accepted risk without implying these details are already approved.
