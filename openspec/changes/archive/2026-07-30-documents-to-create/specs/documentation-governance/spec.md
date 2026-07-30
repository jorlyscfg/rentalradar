# Documentation Governance Specification

## Purpose

Establish reviewable authority for the Project Atlas references, governed decision records, and exactly one approved first documentation slice.

## Requirements

### Requirement: Markdown Provenance and Authority Review

The system MUST review each named Project Atlas Markdown reference before adopting any claim. Each review SHALL record source identity, version or currency, access state, reviewer, accountable owner, authority disposition, accepted/rejected/deferred claims, and conflicts.

#### Scenario: Both references receive owner review

- GIVEN both Markdown references are accessible and an accountable owner is available
- WHEN their reviews are completed
- THEN each review MUST record provenance and an explicit authority disposition
- AND only owner-accepted claims MAY be adopted

#### Scenario: A reference cannot be reviewed

- GIVEN a Markdown reference is inaccessible, incomplete, or lacks an accountable owner
- WHEN authority review is attempted
- THEN the system MUST record the blocker and treat its claims as non-authoritative

### Requirement: Governed Documentation Decisions

The system MUST define documentation owners, source-of-truth locations, versioning, review cadence, and ADR decision rights. An ADR MUST identify its decision, accountable owner, evidence, status, and supersession state; it MUST NOT approve unreviewed reference claims.

#### Scenario: A decision is recorded through the ADR workflow

- GIVEN an accountable owner provides reviewable evidence
- WHEN the owner records an ADR decision
- THEN the ADR SHALL identify its authority and current status

#### Scenario: An ADR lacks authority or evidence

- GIVEN a proposed ADR has no accountable owner or reviewable evidence
- WHEN approval is requested
- THEN the system MUST block approval and record the missing prerequisite

### Requirement: Single Approved First Slice

The system MUST identify exactly one small first documentation slice, linked to its approved prerequisite decisions and owner. It MUST defer all other proposed documentation slices.

#### Scenario: One eligible slice is selected

- GIVEN governance and its prerequisite decisions are approved
- WHEN one owner-approved slice is selected
- THEN the system SHALL publish that slice as the sole first slice and link its decisions

#### Scenario: Slice selection is ambiguous or premature

- GIVEN zero or multiple slices are proposed, or prerequisites remain unapproved
- WHEN publication is requested
- THEN the system MUST block publication and record the selection or prerequisite blocker
