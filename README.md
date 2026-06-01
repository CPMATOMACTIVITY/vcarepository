# VCA Repository

Private working repository for Visual Control Architecture and related research systems.

## Purpose

This repository stores structured research records, governance definitions, versioned registry entries, benchmarks, audits, and control-layer records for VCA-related work.

## Navigation

Use `INDEX.md` as the current repository navigation and source of truth.

`INDEX.md` tracks:

- frozen baselines;
- active registry files;
- governance records;
- benchmark locations;
- audit records;
- migration records;
- next recommended work.

## Source of Truth

GitHub is the primary source of truth.

Google Sheets may be used as a secondary dashboard / index, but it must not replace GitHub registry records.

If GitHub and Google Sheets conflict, GitHub wins.

## Transitional Structure Notice

This repository is currently in a controlled transition from legacy folders to canonical folder governance.

Do not rely on folder names alone.

Some legacy folders remain active for compatibility and traceability, while newer canonical folders are being introduced through audited migration records.

The current governing records include:

- `governance/repository-structure-and-naming-governance.md`
- `audits/FS-AUDIT-001-repository-structure-and-naming-audit.md`
- `audits/FS-MAP-001-legacy-to-canonical-folder-map.md`
- `audits/FS-ALIAS-001-legacy-path-alias-policy.md`
- `audits/CONTENT-AUDIT-001-repository-content-layer-audit.md`

## Current Canonical / Transitional Areas

### Legacy active folders

These folders still contain active records and should not be deleted or bulk-moved without migration records:

- `registry/` — legacy active registry folder.
- `systems/` — system definitions and boundaries.
- `governance/` — active governance records.
- `rfcs/` — candidate proposals and RFC records.
- `audits/` — audit decision records and migration records.
- `reviews/` — freeze review records.
- `tests/` — test plans and run records.
- `templates/` — RFC and audit templates.

### Canonical pilot folders

The first canonical benchmark pilot has been created:

- `04_Benchmarks/SRA/` — canonical location for SRA benchmark records.

Legacy SRA benchmark paths remain as redirect stubs under:

- `benchmarks/`
- `SRA/benchmarks/`

Migration record:

- `audits/FS-MIG-001-benchmark-folder-consolidation.md`

## Status Language

- **Candidate**: Proposed item or revision. Requires audit before registration.
- **Audit**: Review of consistency, conflict, evidence, boundary, risk, or governance status.
- **Register**: Recorded research item or candidate direction. Not yet stable.
- **Freeze**: Working baseline. Stable enough to preserve and reuse, but not fully proven.
- **Canon**: Validated and promoted reference. Requires stronger evidence, explicit scope, and audit.
- **Archive**: Historical, deprecated, superseded, rejected, or inactive record preserved for traceability.

When a user says `Freeze`, it is a request for status judgment, not automatic promotion.

## Repository Principles

- No silent mutation.
- No migration without alias.
- No deletion without archive.
- No rename without trace.
- Concept ≠ Case ≠ Benchmark ≠ Evidence ≠ Governance.
- Observed phenomenon does not automatically validate terminology.
- INDEX.md is the single source of truth for tracked repository records.

## Current State

The repository began as a minimal skeleton and is now under controlled governance expansion.

Future entries should be added through versioned updates, audit records, migration records, or explicit registry updates rather than silent mutation.
