# RentalRadar Documentation Governance

| Field | Value |
|---|---|
| Stable ID | `RR-GOV-001` |
| Status | `Approved` |
| Owner | `jorlyscfg` |
| Approver | `jorlyscfg` |
| Decision date | 2026-07-30 |
| Approval date | 2026-07-30 |

Independent maintainer decision [Engram #1233](engram://observation/1233) approves the complete governance contract below. ADR-0001 records the required authority rules and evidence but remains separately blocked from final ADR approval.

## Governance Contract

| Control | Required record | Current value | Blocking condition |
|---|---|---|---|
| Ownership | Accountable owner for every governed class | `jorlyscfg` | Satisfied. |
| Source of truth | Approved canonical location | `docs/`; repository-root references are evidence inputs only | Satisfied. |
| Versioning | Version identifier and retained history | Git plus a visible version and revision history in every document | Satisfied. |
| Review cadence | Interval, material-change trigger, reviewer, overdue handling | Quarterly and after material changes; `jorlyscfg` reviews; overdue records become `Blocked` | Satisfied. |
| Decision rights | Propose, review, approve, reject, supersede, resolve conflicts | Contributors/AI may propose; only `jorlyscfg` decides | Satisfied. |

Placeholders, repository presence, and textual inspection do not satisfy this contract.

## Source-of-Truth Registry Template

Complete one row for every governed document class. Do not infer authority from a filename or current location.

| Document class | Canonical location | Accountable owner | Version rule | Review cadence | Approval evidence | Status |
|---|---|---|---|---|---|---|
| Project Atlas reference authority | `docs/` | `jorlyscfg` | Git + visible version/history | Quarterly + material change | [Owner reviews](./reference-reviews/foundational-architecture-v1.md) | `Approved` |
| Product discovery baseline | `docs/` | `jorlyscfg` | Git + visible version/history | Quarterly + material change | [Product brief](./product-brief.md) | `Blocked` |
| Architecture decision records | `docs/` | `jorlyscfg` | Git + visible version/history | Quarterly + material change | [ADR-0001](./adrs/ADR-0001-documentation-authority.md) | `Blocked` |

## Versioning Contract

Before approval, the owner MUST record:

- the version identifier and when it changes;
- how revisions are retained and linked to evidence;
- whether a change is compatible, requires migration, or supersedes a prior record;
- who may publish a new version; and
- how stale or conflicting copies are marked non-authoritative.

Approved rule: Git records repository history; every canonical document also displays its version and revision history. A replacement uses an explicit supersession link rather than erasing history.

## Review Cadence Contract

Before approval, the owner MUST record:

- a time-based cadence, event-based triggers, or both;
- the accountable reviewer role and escalation path;
- the evidence that closes a review; and
- the status applied when review is overdue or prerequisites are missing.

Approved rule: `jorlyscfg` reviews quarterly and whenever a material change occurs. Missing or overdue review blocks current approval until evidence is recorded.

## Decision Rights Contract

| Action | Required authority | Current assignment |
|---|---|---|
| Propose | Submit a reviewable change with evidence | Contributors and AI |
| Review | Inspect evidence and record findings | Contributors/AI may assist; `jorlyscfg` is accountable reviewer |
| Approve or reject | Record final disposition | Only `jorlyscfg` |
| Supersede | Link replacement and preserve history | Only `jorlyscfg` |
| Resolve authority conflicts | Record controlling disposition | Only `jorlyscfg` |

The implementation executor, textual reviewer, repository contributor, or document author is not an approver unless a real assignment is recorded separately.

## Approval Gates

This record MUST NOT become `Approved` unless all gates pass:

- [x] Every governed document class has a real accountable owner.
- [x] Every canonical source-of-truth location is explicitly approved.
- [x] Versioning and history rules are approved.
- [x] Review cadence, reviewer role, and overdue behavior are approved.
- [x] Decision and conflict-resolution rights are approved.
- [x] [`ADR-0001`](./adrs/ADR-0001-documentation-authority.md) records owner-approved authority rules and evidence.
- [x] Real approver identity and approval date are recorded.

## Current Blockers

None. ADR-0001's separate consequence-review gate does not invalidate these approved governance controls.

## Evidence

- [Engram maintainer decision #1233](engram://observation/1233) — `jorlyscfg` approved ownership/authority, `docs/`, Git plus visible version/history, quarterly/material-change review, exclusive decision rights, and the bounded Project Atlas baseline.
- [Decision-gap register](./decision-gaps.md)
- [Foundational architecture review](./reference-reviews/foundational-architecture-v1.md)
- [Engineering constitution review](./reference-reviews/engineering-constitution-v1.md)
- [Documentation authority ADR](./adrs/ADR-0001-documentation-authority.md)
- [Change design](../design.md)

## Revision History

| Date | Revision | Change | Author |
|---|---|---|---|
| 2026-07-30 | 1 | Created generation-3 blocked governance contract; no owner, policy, decision right, or approval assigned. | Implementation executor |
| 2026-07-30 | 2 | Recorded the independent maintainer decision approving ownership, `docs/`, Git/version history, cadence, and decision rights. Evidence: Engram #1233. | `jorlyscfg` (maintainer decision) |
