# ADR-0001: Documentation Authority

| Field | Value |
|---|---|
| Stable ID | `ADR-0001` |
| Status | `Blocked` |
| Accountable owner | `jorlyscfg` |
| Approver | `jorlyscfg` |
| Decision date | 2026-07-30 |
| Approval date | Not recorded; approval gates remain open. |
| Supersedes | None recorded |
| Superseded by | None recorded |

This ADR records owner decisions but remains `Blocked`: explicit authorized review of its alternatives/consequences and a final approval date are incomplete.

## Context

RentalRadar has two inspectable Project Atlas Markdown references and a planning note. `jorlyscfg` accepted only bounded intention/principle claims; architecture, stack, and engineering implementation claims remain deferred.

Without an explicit authority rule, repository presence could be mistaken for approval. The governance chain therefore needs a decision that separates evidence from authority and blocks unsupported approvals.

## Decision

**Decision:** `jorlyscfg` is product owner and documentation authority. `docs/` is canonical. Git plus visible per-document version/history governs revisions. Review occurs quarterly and after material changes. Contributors and AI may propose; only `jorlyscfg` may approve, reject, or supersede.

The decision also enforces these rules:

1. Source files and planning notes are evidence inputs, not authority by default.
2. Every adopted claim is linked to its source location or owner-provided evidence and an explicit owner disposition.
3. Missing ownership, evidence, governance controls, or approval metadata blocks approval.
4. Rejected and deferred claims remain visible and MUST NOT appear as approved requirements.
5. Supersession preserves history and links both the replaced and replacement records.

## Owner and Decision Rights

| Responsibility | Required record | Current state |
|---|---|---|
| Decide documentation authority | Accountable owner identity | `jorlyscfg` |
| Review evidence and conflicts | Reviewer identity and completed review evidence | `jorlyscfg`; reference reviews completed 2026-07-30 |
| Approve or reject this ADR | Authorized approver under approved governance | `jorlyscfg`; final ADR approval blocked |
| Supersede this ADR | Authorized owner plus replacement ADR link and rationale | `jorlyscfg`; no replacement exists |

Authorship or textual inspection does not confer any of these rights.

## Evidence

- [Engram maintainer decision #1233](engram://observation/1233) — independent authority for the governance rules and bounded Project Atlas intention baseline recorded here; it does not approve this ADR's alternatives/consequences.
- [Documentation governance contract](../documentation-governance.md) — `Approved` with owner, canonical location, versioning, cadence, and decision rights.
- [Decision-gap register](../decision-gaps.md) — `DG-002` and `DG-003` record completed owner resolutions.
- [Foundational architecture review](../reference-reviews/foundational-architecture-v1.md) — only intention/principle claims are accepted.
- [Engineering constitution review](../reference-reviews/engineering-constitution-v1.md) — only intention/principle claims are accepted.
- [Change design](../../design.md) — defines the evidence-before-authority approach.

Owner evidence is the independent `jorlyscfg` maintainer decision dated 2026-07-30 in [Engram #1233](engram://observation/1233). It does not evidence review of this ADR's alternatives and consequences.

## Options Considered

| Option | Consequence | Current disposition |
|---|---|---|
| Treat repository references as authoritative by default | Fast, but imports unreviewed claims and hides decision ownership | Rejected by `jorlyscfg` |
| Let each document author self-declare authority | Low coordination cost, but fragments decision rights and conflict resolution | Not selected |
| Require accountable owner disposition and traceable evidence | Preserves provenance, blocks unsupported adoption, and makes authority reviewable | Selected by `jorlyscfg` |
| Defer all authority decisions | Avoids false approval, but blocks downstream governed publication | Rejected for governance rules; retained for unapproved technical claims |

## Consequences

If approved:

- Authority becomes explicit, evidence-linked, and auditable.
- Reference claims require claim-level owner disposition before adoption.
- Missing prerequisites stop downstream approval rather than becoming assumptions.
- Governance work adds review overhead and requires named accountable people.
- Superseded decisions remain discoverable instead of being silently overwritten.

While this ADR remains `Blocked`, the recorded governance rules are owner decisions, but the ADR itself is not an approved prerequisite for publication.

## Supersession

This ADR has no recorded predecessor or successor. Any future superseding ADR MUST:

- link this ADR and the replacement in both directions;
- preserve this record and its evidence;
- identify the accountable owner, approver, approval date, and rationale; and
- state which authority rules changed and their effective boundary.

## Approval Gates

This ADR MUST NOT become `Approved` unless all gates pass:

- [x] A real accountable owner is assigned.
- [x] Documentation governance is approved with source-of-truth, versioning, cadence, and decision rights.
- [x] The owner reviews `DG-002` and `DG-003` and records resolution evidence.
- [x] Both Markdown reference reviews contain actual owner dispositions for any claim proposed for adoption.
- [ ] Consequences and alternatives are reviewed by the authorized reviewer.
- [x] Supersession fields are complete and internally consistent.
- [ ] The authorized approver and approval date are recorded.

Until then, status remains `Blocked`; reviewed intention/principle claims are accepted, but technical claims and first-slice publication are not approved.

## Revision History

| Date | Revision | Change | Author |
|---|---|---|---|
| 2026-07-30 | 1 | Created generation-3 draft authority proposal; no owner decision or approval recorded. | Implementation executor |
| 2026-07-30 | 2 | Recorded the maintainer's authority decision and bounded reference dispositions; kept Blocked status for unmet consequence-review gates. Evidence: Engram #1233. | `jorlyscfg` (maintainer decision) |
