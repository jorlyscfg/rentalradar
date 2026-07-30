## Exploration: Documentation Platform Plan

### Current State
`todos los documentos a crear.md` was read completely. It proposes a 200–300-page Project Atlas platform specification across 20 areas, from product vision through ADRs, so implementation agents can work from defined principles, component responsibilities, and contracts. The workspace currently contains only that Spanish planning note, two binary DOCX references that could not be text-inspected, and the OpenSpec bootstrap. There is no implemented system, selected stack, source code, main specification, test tooling, or active change.

The note is a useful coverage checklist, not an executable documentation plan: it does not define the RentalRadar product boundary, target users, geography, data-source rights, ownership, domain vocabulary, component scope, or acceptance criteria. Consequently, its listed architecture is aspirational rather than verified.

### Affected Areas
- `todos los documentos a crear.md` — source planning note; it should remain the input, not become an implicit architecture decision.
- `Project_Atlas_Documento_Fundacional_de_Arquitectura_v1.docx` — named foundational reference requiring owner-reviewed extraction before it can be treated as authoritative.
- `Project_Atlas_Engineering_Constitution_v1.docx` — named governance reference requiring owner-reviewed extraction before it can establish engineering rules.
- `openspec/config.yaml` — records the documentation-only baseline and requires stack and architecture selection before implementation-oriented work.
- `openspec/specs/` — empty source-of-truth specification area; future approved baseline specifications belong here, not in a single monolithic plan.

### Approaches
1. **Staged decision-first documentation** — Establish a concise product charter, terminology, engineering constitution, and decision log; then document validated domain/data contracts and architecture incrementally by delivery slice.
   - Pros: Resolves assumptions before they spread; keeps documents reviewable and traceable; limits drift; fits the 400-line review budget through chained slices.
   - Cons: Does not immediately produce the proposed full suite; requires product and architecture decision workshops first.
   - Effort: Medium

2. **Produce the complete platform specification up front** — Author the full 20-section, 200–300-page suite from the planning note and the two references.
   - Pros: Creates a single extensive reference quickly if all assumptions are already approved elsewhere.
   - Cons: The available evidence does not support its product or architecture claims; high duplication and drift risk; large reviews obscure unresolved decisions; DOCX references are not yet inspectable.
   - Effort: High

3. **Document only the two existing references** — Treat the DOCX files as the baseline and create a light index around them.
   - Pros: Lowest initial authoring cost; preserves existing material.
   - Cons: Their contents and authority have not been verified; it leaves product, data, security, and operational contracts undefined.
   - Effort: Low

### Recommendation
Use the staged decision-first approach. First approve the product charter and a documentation governance model (owners, authority, versioning, review cadence, and ADR policy). Next decide the data acquisition and legal boundary, canonical domain model, quality/error policy, and only the architectural capabilities justified by those decisions. Build the remaining sections as small, linked OpenSpec baseline specifications and ADRs rather than a single 200–300-page document.

Recommended dependency order:
1. Product vision, users, geography, success metrics, and scope exclusions.
2. Documentation authority: extract/review the two DOCX references; define ownership, templates, versioning, and ADR decision rights.
3. Data-source inventory, licensing/terms, privacy/retention, collection cadence, and compliance risk.
4. Domain glossary, canonical entities, identifiers, provenance, and data-quality/error-handling policy.
5. Architecture decisions: batch versus event-driven flows, graph use cases, entity-resolution thresholds and human review, tenancy/security boundaries, and API consumers.
6. Platform contracts: connectors, scraping standards, event/data schemas, MCP and agent permission model, observability, deployment, and incident/rollback operations.
7. Roadmap and implementation-slice documents, each linked to ADRs and verifiable acceptance criteria.

The plan needs explicit limits: a graph, event system, Hermes control plane, agent skills, and MCP specification should be documented only after a concrete use case and owner justify them. Scraping is not a default capability; it depends on source permission, rate limits, robots/terms review, jurisdiction, and operational accountability.

### Risks
- Product and architecture names from Project Atlas may be imported into RentalRadar without validating that the goals, users, and constraints match.
- Writing the proposed suite before decisions are made will turn assumptions into costly documentation debt and create contradictory sources of truth.
- The binary DOCX references cannot currently be source-inspected, so their contents, currency, and authority remain unverified.
- Entity resolution, source collection/scraping, provenance, privacy, security, and MCP/agent permissions create high legal, safety, and data-quality risk if deferred.
- A 200–300-page up-front deliverable materially exceeds the review budget unless decomposed into independently reviewable chained slices.

### Ready for Proposal
No — not for producing the documentation suite. The next proposal should be a bounded discovery and governance change that confirms product scope, reviews the two reference documents, records the prerequisite ADRs, and defines the first small documentation slice. After those decisions, a separate proposal can create the approved baseline documents in chained, reviewable units.
