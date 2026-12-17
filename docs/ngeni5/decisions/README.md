# Architecture decision register

All implementation decisions are proposed. Facts confirmed by the user are distinguished from design approval.

| Record | Subject | Current disposition |
| --- | --- | --- |
| [ADR-0001](ADR-0001-independent-services.md) | Independent business services | Earlier five-service mandate superseded by reviewed HubSpot-first scope; runtime boundaries proposed. |
| [ADR-0002](ADR-0002-shared-commercial-data.md) | Shared product and pricing authority | Proposed; EA scope/exception assessment pending. |
| [ADR-0003](ADR-0003-hubspot-crm.md) | HubSpot CRM and synchronization | CRM incumbent confirmed; ownership/sync design proposed. |
| [ADR-0004](ADR-0004-identity-sso.md) | Existing SSO capability integration | Proposed; affected owner acceptance pending. |
| [ADR-0005](ADR-0005-solution-isolation.md) | Customer solution isolation and deployment | PP-EA-01 authority/lifecycle contradiction resolved in documentation; topology and isolation decisions remain proposed, with no exception granted. |
| [ADR-0006](ADR-0006-quote-authority.md) | Quote authority and solution handoff | Compared alternatives incorporated; hard-gate evidence and selection pending. |
| [ADR-0007](ADR-0007-infrastructure-operations.md) | Infrastructure and operating model | Proposed; staffing and timing unapproved. |
| [ADR-0008](ADR-0008-approval-gates.md) | EA review and user implementation approval | Gate active by explicit user instruction; architecture decisions remain proposed. |

EA must assess these against the accepted enterprise baseline and identify any additional or superseding ADR/ICR required. Product-local records do not modify enterprise policy.

[OD-01–OD-10](open-decisions.md) records pending accountable owners, evidence and pre-implementation decision points. The [PP-EA-01 narrow review](https://github.com/luzviana/Partner-Portal/pull/1#pullrequestreview-6400028545) covers only the corrected records at `a524bdb`; it does not constitute a whole-revision review or implementation approval.

Latest scope authority: [priority plan](../priority-plan.md). Existing exact-commit EA reports do not approve this newer boundary/priority revision.
