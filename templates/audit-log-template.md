# Audit Log Template

Status: TEMPLATE
System: VCA Repository

Use this template to record an audit decision for registry items, governance rules, system definitions, or revisions.

---

## Audit ID

AUDIT-YYYYMMDD-XXX

## Target Record

Registry ID, file path, or proposal title.

```text
Example:
registry/vcavs-package-registry-v0.1.md
VCAVS-00001｜Tokyo Gravure
GOV-SHEET-QUOTA-01
```

## Target System

- VCA
- VPB
- PGS
- VCAVS
- VCL
- Runtime
- Lock
- Governance
- Other

## Audit Type

- Definition Audit
- Boundary Audit
- Naming Audit
- Registry Audit
- Mapping Audit
- Governance Audit
- Risk Audit
- Canon Review

## Current Status

Candidate / Register / Freeze / Canon / Deprecated / Archived

## Proposed Status

Candidate / Register / Freeze / Canon / Deprecated / Archived / Reject

## Summary of Finding

Short summary of the audit outcome.

## Evidence Reviewed

List conversation sources, generated outputs, GitHub files, spreadsheet rows, or test cases.

## Checks

### Definition

- Clear / Unclear / Drift risk

### Boundary

- Clear / Unclear / Overlap risk

### Naming

- Stable / Needs revision / Conflicts with existing namespace

### Reproducibility

- Reproducible / Partially reproducible / Not reproducible

### Risk

- Low / Medium / High

### Compatibility

- Compatible / Requires migration / Supersedes old entry / Conflicts

## Decision

Write the final audit decision.

## Required Follow-up

List next required actions.

## No Silent Mutation Check

- [ ] Existing frozen/canon content preserved
- [ ] Revision candidate created if needed
- [ ] Old version retained or archived
- [ ] Change reason recorded

## Audit Date

YYYY-MM-DD

## Reviewer

Gavin / Alice / Atlas / Other
