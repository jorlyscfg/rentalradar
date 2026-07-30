# Tasks: Governed Documentation Baseline

## Review Workload Forecast

| Field | Value |
|---|---|
| Estimated changed lines | 430–560 |
| 400-line budget risk | High |
| Chained PRs recommended | Yes |
| Suggested split | PR 1 → PR 2 → PR 3 |
| Delivery strategy | auto-chain |
| Chain strategy | stacked-to-main |

Decision needed before apply: No
Chained PRs recommended: Yes
Chain strategy: stacked-to-main
400-line budget risk: High

### Suggested Work Units

| Unit | Goal | Likely PR | Focused test command | Runtime harness | Rollback boundary |
|---|---|---|---|---|---|
| 1 | Draft scope and reference-review templates | PR 1 — merges to `main` first | Manual read: required fields/statuses/links | N/A — Markdown-only records, no runtime | Remove product brief, gaps, and review drafts |
| 2 | Draft governance and ADR templates | PR 2 — merges to `main` after PR 1 | Manual read: governance/ADR contracts | N/A — no executable boundary | Remove governance and ADR drafts |
| 3 | Gate first-slice record and verify evidence chain | PR 3 — merges to `main` after PR 2 | Manual read: links, IDs, one selection | N/A — no runtime | Remove first-slice record; retain inputs |

## Phase 1: Draft Evidence Templates

- [x] 1.1 Create `artifacts/product-brief.md` as `Draft`; include all boundary fields, approval metadata, evidence links, revision history, and decision-gap links—no invented owner or approval.
- [x] 1.2 Create `artifacts/decision-gaps.md` with `DG-NNN`, claim, source, impact, owner, status, blocking scope, resolution evidence, and ADR link placeholders.
- [x] 1.3 Create both `artifacts/reference-reviews/*.md` templates with immutable Markdown path, currency, access, reviewer, owner, disposition, claims, conflicts, and blockers; default claims non-authoritative.

## Phase 2: Draft Governance Controls

- [x] 2.1 Create `artifacts/documentation-governance.md` as `Blocked` until real owners, source-of-truth locations, versioning, cadence, and decision rights are recorded.
- [x] 2.2 Create `artifacts/adrs/ADR-0001-documentation-authority.md` as `Draft`; require decision, owner, evidence, status, consequences, and supersession link before approval.
- [x] 2.3 Conduct owner review only when owners and evidence exist; record actual dispositions or blockers without approving Markdown reference claims by default.

## Phase 3: Gate First Slice and Validate

- [x] 3.1 Create `artifacts/first-slice.md` as `Blocked`; name only the designed candidate, defer alternatives, and require owner plus approved prerequisite links before approval.
- [x] 3.2 Manual negative review: missing brief field/owner, inaccessible Markdown reference, unsupported ADR, unresolved prerequisite, and zero/multiple selections remain `Blocked` and identify the prerequisite; see [executed results](./artifacts/validation/negative-scenarios.md).
- [x] 3.3 Manual structural read: verify required headings, allowed statuses, unique IDs, valid relative links, exactly one selected slice, and no unreviewed claim marked approved.

## Phase 4: Approval Boundary and Rollback

- [x] 4.1 Do not mark any record `Approved` until accountable owners provide real decisions, approvers, dates, and evidence; otherwise preserve `Draft`/`Blocked` states.
- [x] 4.2 Roll back by deleting newly created Markdown artifacts or marking real withdrawn decisions `Superseded`; never modify, replace, or relocate either root-level Markdown reference.
