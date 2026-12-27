# Delivery Planning Questions

## Strategic questions

### Q1. [Delivery] What should be built first?

- A. Walking-skeleton first: deliver U1 as a runnable read API and dashboard slice, then U2 and U3. (Recommended: proves Spring Boot and browser/API integration before transaction work.)
- B. Risk-first: build money operations and transfer rules before the read path.
- C. Value-first: build deposit, withdrawal, and transfer UI immediately.
- X. Other (please specify)

[Answer]: A

### Q2. [Delivery] How should the work be scored?

- A. Use walking-skeleton sequencing with no formal WSJF scoring. (Recommended: the three-unit dependency chain is small and already ordered.)
- B. Use formal WSJF with value, urgency, risk reduction, and job size.
- C. Use a risk-first ranking only.
- X. Other (please specify)

[Answer]: A

### Q3. [Delivery] How large should each Bolt be?

- A. One Bolt for one Unit: U1 first, U2 second, U3 last. (Recommended: fastest way to validate dependencies while keeping checkpoints small.)
- B. Bundle U1 and U2 in one Bolt.
- C. Bundle all three Units in one Bolt.
- X. Other (please specify)

[Answer]: A

### Q4. [Delivery] Can Bolts run in parallel?

- A. Run serially in dependency order. (Recommended: matches the existing unit-major serial execution choice.)
- B. Run U1 serially, then attempt U2 and U3 in parallel.
- C. Run all three in parallel.
- X. Other (please specify)

[Answer]: A

### Q5. [Delivery] External dependencies

- A. None. This is a local Spring Boot demo with synthetic in-memory data. (Recommended.)
- B. An external database or account service is required.
- C. An external deployment or approval team is required.
- X. Other (please specify)

[Answer]: A

### Q6. [Delivery] Biggest concern

- A. Preserve exact monetary arithmetic and all-or-nothing transfer behavior. (Recommended.)
- B. Optimize throughput.
- C. Integrate external infrastructure.
- X. Other (please specify)

[Answer]: A
