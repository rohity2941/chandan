# Team Allocation

This feature plan uses one AI developer to build each Bolt. A mob is a group
working on the same implementation pass; no team-formation artifact was
produced for this scope, so the allocation stays simple.

| Bolt | Unit(s) | Planned builder |
|---|---|---|
| Bolt 1 — Walking skeleton | U1 / `u1-banking-read-slice` | `aidlc-developer-agent` |
| Bolt 2 — Money operations | U2 / `u2-money-operations` | `aidlc-developer-agent` |
| Bolt 3 — Transaction dashboard | U3 / `u3-transaction-dashboard` | `aidlc-developer-agent` |

The Bolts execute serially because the Unit DAG has U2 depend on U1 and U3
depend on U1 and U2. No separate team handoff or Program Board is needed.
