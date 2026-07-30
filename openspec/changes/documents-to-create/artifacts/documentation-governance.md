# RentalRadar Documentation Governance

| Field | Value |
|---|---|
| Stable ID | `RR-GOV-001` |
| Status | `Blocked` |
| Owner | Unassigned |
| Approver | Not recorded |
| Approval date | Not recorded |

This record defines the governance contract, not approved governance values. It MUST remain `Blocked` until accountable people approve every required control below with traceable evidence.

## Governance Contract

| Control | Required record | Current value | Blocking condition |
|---|---|---|---|
| Ownership | Accountable owner and named delegate or escalation path for each governed document class | Not recorded | No real owner is assigned. |
| Source of truth | Approved canonical location for each document class, including how non-canonical copies are identified | Not approved | No location has owner approval. |
| Versioning | Approved version identifier, change-history rule, and compatibility or migration policy | Not approved | No versioning policy has owner approval. |
| Review cadence | Approved review interval or event trigger, reviewer role, overdue handling, and review evidence | Not approved | No cadence or reviewer is assigned. |
| Decision rights | Roles permitted to propose, review, approve, reject, supersede, and resolve conflicts | Not approved | No decision-rights model has owner approval. |

Placeholders, repository presence, and textual inspection do not satisfy this contract.

## Source-of-Truth Registry Template

Complete one row for every governed document class. Do not infer authority from a filename or current location.

| Document class | Canonical location | Accountable owner | Version rule | Review cadence | Approval evidence | Status |
|---|---|---|---|---|---|---|
| Project Atlas reference authority | Pending owner decision | Unassigned | Pending owner decision | Pending owner decision | Not available | `Blocked` |
| Product discovery baseline | Pending owner decision | Unassigned | Pending owner decision | Pending owner decision | Not available | `Blocked` |
| Architecture decision records | Pending owner decision | Unassigned | Pending owner decision | Pending owner decision | Not available | `Blocked` |

## Versioning Contract

Before approval, the owner MUST record:

- the version identifier and when it changes;
- how revisions are retained and linked to evidence;
- whether a change is compatible, requires migration, or supersedes a prior record;
- who may publish a new version; and
- how stale or conflicting copies are marked non-authoritative.

No versioning scheme is selected by this draft.

## Review Cadence Contract

Before approval, the owner MUST record:

- a time-based cadence, event-based triggers, or both;
- the accountable reviewer role and escalation path;
- the evidence that closes a review; and
- the status applied when review is overdue or prerequisites are missing.

No cadence or reviewer assignment is selected by this draft.

## Decision Rights Contract

| Action | Required authority | Current assignment |
|---|---|---|
| Propose | Role authorized to submit a reviewable change with evidence | Not recorded |
| Review | Named reviewer role independent enough for the decision's risk | Not recorded |
| Approve or reject | Accountable decision owner with explicit approval evidence | Not recorded |
| Supersede | Accountable owner who links the replacement and preserves history | Not recorded |
| Resolve authority conflicts | Explicit escalation or arbitration role | Not recorded |

The implementation executor, textual reviewer, repository contributor, or document author is not an approver unless a real assignment is recorded separately.

## Approval Gates

This record MUST NOT become `Approved` unless all gates pass:

- [ ] Every governed document class has a real accountable owner.
- [ ] Every canonical source-of-truth location is explicitly approved.
- [ ] Versioning and history rules are approved.
- [ ] Review cadence, reviewer role, and overdue behavior are approved.
- [ ] Decision and conflict-resolution rights are approved.
- [ ] [`ADR-0001`](./adrs/ADR-0001-documentation-authority.md) records owner-approved authority rules and evidence.
- [ ] Real approver identity and approval date are recorded.

## Current Blockers

- Documentation owners and approvers are unassigned.
- Canonical source-of-truth locations are not approved.
- Versioning, review cadence, and decision rights are unresolved in [DG-003](./decision-gaps.md#dg-003-documentation-governance-roles).
- Project Atlas reference authority remains unresolved in [DG-002](./decision-gaps.md#dg-002-reference-ownership-and-authority).

## Evidence

- [Decision-gap register](./decision-gaps.md)
- [Foundational architecture review](./reference-reviews/foundational-architecture-v1.md)
- [Engineering constitution review](./reference-reviews/engineering-constitution-v1.md)
- [Documentation authority ADR](./adrs/ADR-0001-documentation-authority.md)
- [Change design](../design.md)

## Revision History

| Date | Revision | Change | Author |
|---|---|---|---|
| 2026-07-30 | 1 | Created generation-3 blocked governance contract; no owner, policy, decision right, or approval assigned. | Implementation executor |
