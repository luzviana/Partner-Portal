# ADR-0005 Customer solution isolation and deployment

**Latest user scope:** [HubSpot-first priority plan](../priority-plan.md) supersedes old five-service/phase assumptions. AI Sales Support is cross-page with no menu item; Site Designer includes multisite; Site Designer/Discovery are deferred and not initialized. Existing review and control obligations remain.
- Status: **Proposed**, except the explicit review gate which applies immediately.
- Date: 2026-10-06
- Accountable roles: Product + Security + EA + solution data owners; named acceptance pending.
- EA v2: changes required against a60a88d; no approval recorded.
- PP-EA-01 reconciliation: **resolved in documentation** by [exact-commit EA narrow re-review](https://github.com/luzviana/Partner-Portal/pull/1#pullrequestreview-6400028545) at `a524bdb6edda5234d4d0c54c691b6083c24dd726`; no repeat correction requested.
- User implementation approval: pending, no approval recorded.

## Context

EA defaults to isolated solution state while the portal integrates multiple services.

## Proposed direction

No enterprise-wide customer data plane selected; compare declared deployment/isolation patterns.

## Alternatives

Corporate control plane plus isolated tools; approved multi-tenant product; per-solution deployment.

## Evidence needed before decision

Threat model, residence/retention, backup/keys, queues/indexes, operations and exception rationale.

## Consequences and current disposition

Proposed; no isolation exception granted. The proposal must account for operating cost, security/isolation, compatibility and rollback before adoption. Relevant findings belong in [review status](../reviews/status.md), and revisions must be reviewed against their exact commit. No accepted implementation decision is inferred from a draft document or a merged documentation PR.

## Current-priority record disposition

The general isolated-solution-store recommendation does not make that store authoritative for the reviewed HubSpot-first P1/P2 records:

- HubSpot is the authoritative source for Resources files and metadata. Portal indexes, previews and caches are derived and follow source withdrawal, deletion and access revocation.
- The proposal workflow is authoritative only for a pre-issuance draft, approval binding and command/reconciliation state. After complete matching readback, HubSpot is authoritative for the issued proposal revision, structured BOM, price snapshot, validity, associations, status and private artifact. No local copy may compete as the issued business record.
- Application-local grants authorize portal actions. Direct/native HubSpot access is allowed only when provider permissions enforce the same approved audience and record scope; otherwise access stays behind the portal adapter.
- Portal recovery restores scoped grants, projections, tombstones and command evidence into quarantine, then reconciles with current HubSpot state. It cannot restore a deleted HubSpot Resource or recreate an issued proposal. HubSpot deletion/restore/export fidelity and policy bounds are first-use gates.

This disposition implements the already reviewed HubSpot-first product direction. It does not select native HubSpot quotes versus another supported HubSpot representation, a topology, retention values or a provider exception. A route that cannot preserve the complete HubSpot record or required lifecycle behavior remains blocked.

## Author revision 1 response

Recommend corporate navigation/public catalog plus isolated solution/environment state. Explicit partner/customer/solution/workspace authorities, placement and three-axis restore/support tests apply. Select topology before R09 or sensitive SaaS import; RLS/schema/vendor organization IDs alone prove neither restore nor failure isolation. No exception is granted.

Incorporated design: [authority-and-lifecycle.md](../authority-and-lifecycle.md). Decision gate: OD-01/07 in [open decisions](open-decisions.md). Acceptance mapping and evidence are in the [finding register](../reviews/author-revision-1.md).
