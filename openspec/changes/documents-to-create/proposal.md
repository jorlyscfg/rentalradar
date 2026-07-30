# Proposal: Documentation Discovery and Governance

## Intent

Establish a reversible, decision-first documentation baseline for RentalRadar. The current planning note and Project Atlas Markdown references do not yet confirm product scope, ownership, or technical authority; using them as an implementation blueprint would create unreviewed documentation debt.

## Scope

### In Scope
- Confirm a concise product-discovery brief: users, problem, geography, outcome, success measures, exclusions, and unresolved decisions.
- Owner-review both Markdown references; record their provenance, currency, authority, accepted content, and conflicts.
- Define documentation governance: owners, source-of-truth locations, versioning, review cadence, and ADR decision rights.
- Record prerequisite decisions and publish one small, approved first documentation slice linked to those decisions.

### Out of Scope
- Creating the proposed 20-document, 200–300-page documentation suite.
- Selecting or specifying an implementation stack, architecture, scraping, MCP, graph, agents, events, or control plane.
- Approving data collection, source licensing, privacy, security, entity resolution, or operational contracts.

## Capabilities

### New Capabilities
- `product-scope-discovery`: Records the approved RentalRadar product boundary and decision gaps.
- `documentation-governance`: Defines reference authority, ownership, ADR workflow, and the first governed documentation slice.

### Modified Capabilities
None; `openspec/specs/` has no existing capabilities.

## Approach

Use staged, owner-reviewed discovery. Preserve the planning note as input, not authority. Review the Markdown files before adopting any claim; log accepted, rejected, and deferred decisions. Produce only the smallest approved charter/governance slice. Assumption: no product or architecture decision is approved until an accountable owner records it. Unresolved technical topics remain explicit decision gaps.

## Affected Areas

| Area | Impact | Description |
|---|---|---|
| `openspec/changes/documents-to-create/` | New | Discovery, authority review, and decision artifacts. |
| `Project_Atlas_Documento_Fundacional_de_Arquitectura_v1.md` | Reviewed | Authority and applicable content assessed. |
| `Project_Atlas_Engineering_Constitution_v1.md` | Reviewed | Governance claims assessed. |
| `openspec/specs/` | New | Receives only approved baseline capabilities. |

## Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Reference ownership or authority remains unresolved | Med | Keep references non-authoritative and record the blocker. |
| Assumptions become requirements | Med | Require owner-approved ADRs and explicit deferrals. |
| Scope expands into the full suite | Med | Limit work to the first slice and chain later proposals. |

## Rollback Plan

Revert the new baseline artifacts and retain the original planning note and Markdown reference files unchanged. Mark withdrawn decisions as superseded; do not alter source references.

## Dependencies

- Accountable product and document owners for scope and Markdown reference authority review.
- Owner review of the accessible Markdown reference content.

## Success Criteria

- [ ] Product scope, exclusions, owners, and decision gaps are recorded and approved.
- [ ] Both Markdown references have a documented authority/provenance review.
- [ ] Governance and ADR workflow are approved; exactly one small baseline slice is identified for the next change.
