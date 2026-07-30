# Design: Governed Documentation Baseline

## Technical Approach

Create a small, Markdown-only evidence chain inside the active OpenSpec change. The two converted Markdown reference files and `todos los documentos a crear.md` remain immutable inputs, never sources of authority by default. Owner-reviewed records progressively establish product scope, reference authority, governance, decision gaps, and one first slice. No application stack, runtime, or implementation architecture is introduced.

## Architecture Decisions

| Option | Tradeoff | Decision and rationale |
|---|---|---|
| Edit converted Markdown references | Convenient, but destroys source fidelity and blurs provenance | Keep the faithful Markdown conversions unchanged; record review findings in separate Markdown files so rollback and audit remain possible. |
| One consolidated document | Fewer files, but mixes evidence, decisions, and approvals | Use linked, purpose-specific artifacts so each approval and blocker is independently reviewable. |
| Treat references as authoritative until rejected | Fast, but imports unverified claims | Default every claim to non-authoritative until an accountable owner accepts it with traceable evidence. |
| Select several roadmap documents | Broad coverage, but violates the bounded discovery goal | Select exactly one first slice: **RentalRadar Product Charter Baseline**; defer every other candidate. |
| Automated document pipeline | Adds unsupported tooling and process boundaries | Use proportional manual structural review because the workspace has no runner or formatter. |

## Approval and Blocking Flow

```text
Immutable inputs -> authority reviews -> product brief + decision gaps
                                      -> governance ADR
all required owners/evidence approved -> first-slice gate -> publish selection
missing owner/field/evidence, unresolved prerequisite, or count != 1 -> BLOCKED
```

Drafts may be reviewed independently. The product brief cannot become `Approved` with missing required fields, owner, approver, or date. Reference claims remain non-authoritative when inaccessible, incomplete, conflicted, or ownerless. The first-slice record becomes `Approved` only after governance and every linked prerequisite are approved; otherwise it records blockers and remains `Blocked`.

## File Changes

| File | Action | Description |
|---|---|---|
| `openspec/changes/documents-to-create/artifacts/product-brief.md` | Create | Product boundary, success measures, exclusions, owner, approval. |
| `openspec/changes/documents-to-create/artifacts/reference-reviews/foundational-architecture-v1.md` | Create | Provenance and claim disposition for the architecture Markdown reference. |
| `openspec/changes/documents-to-create/artifacts/reference-reviews/engineering-constitution-v1.md` | Create | Provenance and claim disposition for the constitution Markdown reference. |
| `openspec/changes/documents-to-create/artifacts/decision-gaps.md` | Create | Owner-addressable unresolved decisions and blockers. |
| `openspec/changes/documents-to-create/artifacts/documentation-governance.md` | Create | Owners, source-of-truth map, versioning, cadence, and decision rights. |
| `openspec/changes/documents-to-create/artifacts/adrs/ADR-0001-documentation-authority.md` | Create | Approval rules for evidence, authority, and supersession. |
| `openspec/changes/documents-to-create/artifacts/first-slice.md` | Create | Sole selected slice and deferred alternatives. |
| Both root-level `Project_Atlas_*.md` reference files | Preserve | Read-only evidence inputs; never modify, replace, or relocate after conversion. |

## Content Contracts

- Every governed artifact: title, stable ID, status (`Draft`, `Blocked`, `Approved`, `Rejected`, `Deferred`, `Superseded`), owner, approver, approval date, evidence links, and revision history.
- Product brief: target users, problem, geography, outcome, measurable success criteria, exclusions, decision-gap links, and approval.
- Reference review: exact source path/name, stated version/currency, access state, reviewer, accountable owner, disposition, accepted/rejected/deferred claims, conflicts, and blockers. Accepted claims cite their source location or owner-provided extract.
- Decision gap: `DG-NNN`, claim/question, source, impact, owner, status, blocking scope, resolution evidence, and ADR link.
- Governance/ADR: source-of-truth locations, ownership, review cadence, versioning, decision rights; ADR decision, owner, evidence, status, consequences, and supersession link.
- First slice: exactly one `selected` entry—**RentalRadar Product Charter Baseline**—with owner, approved prerequisite links, acceptance boundary, and approval. All other candidates are explicitly `Deferred`.

## Validation Strategy

| Layer | Validation |
|---|---|
| Structural | Manual checklist confirms files, required headings/fields, allowed statuses, unique IDs, valid relative links, and exactly one selected slice. |
| Content | Owners verify scope completeness, claim dispositions, conflicts, and evidence; no unreviewed claim appears as approved. |
| Workflow | Exercise happy path plus missing-field, missing-owner, inaccessible-reference, unsupported-ADR, unresolved-prerequisite, and zero/multiple-selection blocking scenarios. |

## Threat Matrix

N/A — no routing, shell, subprocess, VCS/PR automation, executable-file classification, or process-integration boundary is introduced.

## Migration / Rollout

Roll out in dependency order: templates/drafts, authority reviews, brief and gaps, governance ADR, then first-slice approval. Stop at any blocker. Rollback removes newly created artifacts or marks approved decisions `Superseded`; converted Markdown references and the original planning input remain untouched. Later work requires a separate change.

## Open Questions

- [ ] Who is the accountable product owner and who owns each Markdown reference authority decision?
- [ ] What review cadence and approver role will govern the baseline after publication?
