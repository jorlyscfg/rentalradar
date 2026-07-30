# ADR-0001: Documentation Authority

| Field | Value |
|---|---|
| Stable ID | `ADR-0001` |
| Status | `Draft` |
| Accountable owner | Unassigned |
| Approver | Not recorded |
| Approval date | Not recorded |
| Supersedes | None recorded |
| Superseded by | None recorded |

This ADR is a reviewable proposal. It records no owner decision and grants no authority to the Project Atlas references.

## Context

RentalRadar has two inspectable Project Atlas Markdown references and a planning note. Their content includes product, architecture, stack, and engineering claims, but no accountable owner has accepted those claims for RentalRadar. Documentation ownership, canonical locations, versioning, review cadence, and decision rights are also unresolved.

Without an explicit authority rule, repository presence could be mistaken for approval. The governance chain therefore needs a decision that separates evidence from authority and blocks unsupported approvals.

## Decision

**Proposed decision — not approved:** A document or claim becomes authoritative only when an accountable owner records an explicit disposition supported by reviewable evidence under the approved [documentation governance contract](../documentation-governance.md).

If approved by a real owner, the decision MUST enforce these rules:

1. Source files and planning notes are evidence inputs, not authority by default.
2. Every adopted claim is linked to its source location or owner-provided evidence and an explicit owner disposition.
3. Missing ownership, evidence, governance controls, or approval metadata blocks approval.
4. Rejected and deferred claims remain visible and MUST NOT appear as approved requirements.
5. Supersession preserves history and links both the replaced and replacement records.

## Owner and Decision Rights

| Responsibility | Required record | Current state |
|---|---|---|
| Decide documentation authority | Accountable owner identity | Unassigned |
| Review evidence and conflicts | Reviewer identity and completed review evidence | Not recorded |
| Approve or reject this ADR | Authorized approver under approved governance | Not recorded |
| Supersede this ADR | Authorized owner plus replacement ADR link and rationale | Not recorded |

Authorship or textual inspection does not confer any of these rights.

## Evidence

- [Documentation governance contract](../documentation-governance.md) — `Blocked` pending real governance values.
- [Decision-gap register](../decision-gaps.md) — `DG-002` and `DG-003` record missing authority and governance roles.
- [Foundational architecture review](../reference-reviews/foundational-architecture-v1.md) — all claims remain non-authoritative.
- [Engineering constitution review](../reference-reviews/engineering-constitution-v1.md) — all claims remain non-authoritative.
- [Change design](../../design.md) — defines the evidence-before-authority approach.

No owner-provided approval evidence exists.

## Options Considered

| Option | Consequence | Current disposition |
|---|---|---|
| Treat repository references as authoritative by default | Fast, but imports unreviewed claims and hides decision ownership | Rejected by the proposed decision; not an approved owner disposition |
| Let each document author self-declare authority | Low coordination cost, but fragments decision rights and conflict resolution | Not selected |
| Require accountable owner disposition and traceable evidence | Preserves provenance, blocks unsupported adoption, and makes authority reviewable | Proposed; pending owner decision |
| Defer all authority decisions | Avoids false approval, but blocks downstream governed publication | Current safe state while prerequisites are missing |

## Consequences

If approved:

- Authority becomes explicit, evidence-linked, and auditable.
- Reference claims require claim-level owner disposition before adoption.
- Missing prerequisites stop downstream approval rather than becoming assumptions.
- Governance work adds review overhead and requires named accountable people.
- Superseded decisions remain discoverable instead of being silently overwritten.

While this ADR remains `Draft`, none of these proposed rules constitutes an owner-approved governance decision.

## Supersession

This ADR has no recorded predecessor or successor. Any future superseding ADR MUST:

- link this ADR and the replacement in both directions;
- preserve this record and its evidence;
- identify the accountable owner, approver, approval date, and rationale; and
- state which authority rules changed and their effective boundary.

## Approval Gates

This ADR MUST NOT become `Approved` unless all gates pass:

- [ ] A real accountable owner is assigned.
- [ ] Documentation governance is approved with source-of-truth, versioning, cadence, and decision rights.
- [ ] The owner reviews `DG-002` and `DG-003` and records resolution evidence.
- [ ] Both Markdown reference reviews contain actual owner dispositions for any claim proposed for adoption.
- [ ] Consequences and alternatives are reviewed by the authorized reviewer.
- [ ] Supersession fields are complete and internally consistent.
- [ ] The authorized approver and approval date are recorded.

Until then, status remains `Draft`; no reference claim is approved and no first documentation slice is selected.

## Revision History

| Date | Revision | Change | Author |
|---|---|---|---|
| 2026-07-30 | 1 | Created generation-3 draft authority proposal; no owner decision or approval recorded. | Implementation executor |
