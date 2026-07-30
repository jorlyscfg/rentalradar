# RentalRadar Decision-Gap Register

| Field | Value |
|---|---|
| Stable ID | `RR-DG-REGISTER-001` |
| Status | `Draft` |
| Owner | `jorlyscfg` |
| Approver | Not recorded |
| Approval date | Not recorded |

## DG-NNN Contract

Every gap uses a unique `DG-NNN` identifier and records: **Claim or question**, **Source**, **Impact**, **Owner**, **Status**, **Blocking scope**, **Resolution evidence**, and **ADR link**. A gap remains unresolved until accountable ownership and traceable resolution evidence exist. Placeholders are not approvals.

### DG-001: Product boundary and success definition

| Contract field | Value |
|---|---|
| Claim or question | Who are RentalRadar's target users, what problem is approved, which geography applies, what outcome is intended, and how is success measured? |
| Source | [Product brief](./product-brief.md) |
| Impact | The product boundary cannot be approved. |
| Owner | `jorlyscfg` |
| Status | `Blocked` |
| Blocking scope | Product-brief approval and downstream first-slice approval. |
| Resolution evidence | Problem, geography, and intended outcome recorded; target users/personas and measurable success criteria remain absent. |
| ADR link | Not assigned. |

### DG-002: Reference ownership and authority

| Contract field | Value |
|---|---|
| Claim or question | Who owns each Project Atlas Markdown reference, and which claims—if any—are authoritative for RentalRadar? |
| Source | [Architecture review](./reference-reviews/foundational-architecture-v1.md); [constitution review](./reference-reviews/engineering-constitution-v1.md) |
| Impact | Reference claims cannot be adopted as requirements or decisions. |
| Owner | `jorlyscfg` |
| Status | `Approved` |
| Blocking scope | None for reference review; technical implementation decisions remain deferred. |
| Resolution evidence | Owner-reviewed dispositions in both linked reviews, dated 2026-07-30. |
| ADR link | [ADR-0001](./adrs/ADR-0001-documentation-authority.md) |

### DG-003: Documentation governance roles

| Contract field | Value |
|---|---|
| Claim or question | Who owns documentation decisions, approval, versioning, review cadence, and supersession? |
| Source | [Change design](../design.md) |
| Impact | Governance controls and decision rights cannot be approved. |
| Owner | `jorlyscfg` |
| Status | `Approved` |
| Blocking scope | None for governance; ADR-0001 has a separate consequence-review blocker. |
| Resolution evidence | Approved governance record dated 2026-07-30 identifies owner, canonical location, versioning, cadence, and decision rights. |
| ADR link | [ADR-0001](./adrs/ADR-0001-documentation-authority.md) |

## Revision History

| Date | Revision | Change | Author |
|---|---|---|---|
| 2026-07-30 | 1 | Created generation-2 register for unresolved product, reference-authority, and governance decisions. | Implementation executor |
| 2026-07-30 | 2 | Applied the maintainer authority and bounded reference disposition; product blockers remain. Evidence: Engram #1233. | `jorlyscfg` (maintainer decision) |
