# Constraint Register

This register is based on the approved `intent-statement.md` and the answers in `feasibility-questions.md`.

| ID | Category | Constraint | Source and implication |
|---|---|---|---|
| C-01 | Product boundary | No real-money movement or connections to real financial systems. | Confirmed in `intent-statement.md`; keep all workflows demonstrative. |
| C-02 | Product boundary | Authentication and authorization are excluded from the first version. | Confirmed in `intent-statement.md`; use only synthetic data and a local demonstration. |
| C-03 | Data | Use synthetic fictional customer and account data only. | Confirmed in Q2 of `feasibility-questions.md`. |
| C-04 | Persistence | Persistent database storage is excluded; the initial request specifies collection-backed repository data. | Confirmed in `intent-statement.md` and the initial description. |
| C-05 | Environment | Run the demonstration on a local developer machine; production deployment is excluded. | Confirmed in Q3 of `feasibility-questions.md` and `intent-statement.md`. |
| C-06 | Technology | The requester selected Java, Spring Boot, and a controller/service/repository structure. | Initial description; carry as a user-selected constraint for later design, not as a new architecture decision. |
| C-07 | Schedule | The demonstration is due today, 2026-12-26 (local date), with 30 minutes total implementation time. | Confirmed in Q5 and Q6 of `feasibility-questions.md`; full-scope fit is unverified and high risk. |
| C-08 | Compliance | No additional legal, regulatory, or organizational requirements are known. | Requester answer in Q1 of `feasibility-questions.md`; no independent compliance review was performed. |
| C-09 | Capacity | The implementation owner or team is comfortable with Java and Spring Boot. | Requester answer in Q4 of `feasibility-questions.md`. |
| C-10 | Organizational | No organizational or access-related blockers are known. | Requester answer in Q7 of `feasibility-questions.md`. |
