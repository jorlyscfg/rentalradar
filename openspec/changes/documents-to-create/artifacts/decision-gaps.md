# RentalRadar Decision-Gap Register

| Field | Value |
|---|---|
| Stable ID | `RR-DG-REGISTER-001` |
| Status | `Draft` |
| Owner | Unassigned |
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
| Owner | Unassigned |
| Status | `Blocked` |
| Blocking scope | Product-brief approval and downstream first-slice approval. |
| Resolution evidence | Owner-approved answers recorded in the product brief; not yet available. |
| ADR link | Not assigned. |

### DG-002: Reference ownership and authority

| Contract field | Value |
|---|---|
| Claim or question | Who owns each Project Atlas Markdown reference, and which claims—if any—are authoritative for RentalRadar? |
| Source | [Architecture review](./reference-reviews/foundational-architecture-v1.md); [constitution review](./reference-reviews/engineering-constitution-v1.md) |
| Impact | Reference claims cannot be adopted as requirements or decisions. |
| Owner | Unassigned |
| Status | `Blocked` |
| Blocking scope | Reference authority, governance ADR, and downstream first-slice approval. |
| Resolution evidence | Owner-reviewed claim dispositions with cited evidence; not yet available. |
| ADR link | Planned `ADR-0001-documentation-authority`; not created in this work unit. |

### DG-003: Documentation governance roles

| Contract field | Value |
|---|---|
| Claim or question | Who owns documentation decisions, approval, versioning, review cadence, and supersession? |
| Source | [Change design](../design.md) |
| Impact | Governance controls and decision rights cannot be approved. |
| Owner | Unassigned |
| Status | `Blocked` |
| Blocking scope | Governance ADR and first-slice approval. |
| Resolution evidence | Approved governance record and ADR; not yet available. |
| ADR link | Planned `ADR-0001-documentation-authority`; not created in this work unit. |

## Revision History

| Date | Revision | Change | Author |
|---|---|---|---|
| 2026-07-30 | 1 | Created generation-2 register for unresolved product, reference-authority, and governance decisions. | Implementation executor |
