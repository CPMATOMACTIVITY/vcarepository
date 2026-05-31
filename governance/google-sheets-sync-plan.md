# Google Sheets Sync Plan

ID: GOV-SHEET-SYNC-PLAN-01
Status: Register / not Freeze
Date: 2026-05-31
System: VCA Repository Governance

## Purpose

This plan defines how GitHub records should be synchronized into Google Sheets without creating source-of-truth conflicts.

Google Sheets is a dashboard and read model. GitHub remains the source of truth.

## Source of Truth Rule

```text
GitHub = Source of Truth
Google Sheets = Read Model / Dashboard / Index
```

If GitHub and Google Sheets conflict, GitHub wins.

## Sync Direction

Approved sync direction:

```text
GitHub
↓
Google Sheets
```

Google Sheets manual edits may be used as notes or proposed changes only. They do not override GitHub.

## Sync Scope

The first sync should include index rows for:

- Systems
- Governance
- Registry files
- RFCs
- Audits
- Templates
- Register-level records
- Freeze Candidate records

## Recommended Google Sheet Tabs

Suggested tabs:

```text
01_Governance
02_Systems
03_Registry_Index
04_RFC_Index
05_Audit_Index
06_Freeze
07_Templates
08_Core_Production_Knowledge
09_Runtime
10_Anchor
11_Character
12_PGS_Research
13_VCAVS
14_VCL
```

If existing sheet tabs already differ, map these categories to the nearest existing tabs instead of creating duplicate tabs.

## Recommended Fields

Google Sheets rows should store only lightweight index data:

- ID
- Name
- System
- Category
- Status
- Version
- Summary
- Boundary Summary
- Source GitHub Path
- Source RFC
- Source Audit
- Last Updated
- Next Action
- Notes

Google Sheets should not store full long-form definitions, full audits, long prompts, or canon records.

## Batch Sync Rule

Use batch update where possible.

Avoid:

- repeated per-cell reads
- repeated metadata scans
- high-frequency API polling
- treating Google Sheets as a full database

Preferred sync:

```text
Read GitHub index / registry files
Prepare rows locally
Batch write rows to Google Sheets
```

## Conflict Handling

If a Google Sheet row differs from GitHub:

1. Treat the Sheet value as stale or a note.
2. Check the corresponding GitHub record.
3. If a real change is needed, create GitHub RFC / Audit / Registry update.
4. Batch sync back to Google Sheets.

## No Silent Mutation

The following must never be changed by Google Sheets alone:

- ID
- Name
- Definition
- Boundary
- Mapping
- Status
- Version
- Freeze state
- Canon state

## First Sync Priority

First sync should prioritize:

1. `INDEX.md`
2. `registry/core-production-knowledge.md`
3. `registry/runtime-registry.md`
4. `registry/research-hypothesis.md`
5. `registry/character-registry.md`
6. `registry/anchor-registry.md`
7. `registry/vcl-registry-v0.1.md`
8. `registry/vcavs-package-registry-v0.1.md`
9. `governance/`
10. `templates/`

## Current Status

This plan is Register-level and should be tested during the first Google Sheets sync before Freeze.
