# FS-ALIAS-001｜Legacy Path Alias Policy

Status: Register
Date: 2026-06-01
Type: Repository Migration Safety Policy
Related Governance: GOV-FS-001, GOV-FS-002, GOV-FS-003, GOV-REG-004
Related Records:

- `audits/FS-AUDIT-001-repository-structure-and-naming-audit.md`
- `audits/FS-MAP-001-legacy-to-canonical-folder-map.md`
- `audits/FS-AUDIT-002-governance-folder-consolidation-audit.md`

---

## Purpose

Define how legacy repository paths remain discoverable after future folder migration.

This policy prevents:

- broken internal references;
- lost historical records;
- duplicated registry entries;
- silent path mutation;
- confusion between old and canonical folder structures.

This document does **not** authorize immediate file movement.

---

## Core Principle

```text
No migration without alias.
No deletion without archive.
No rename without trace.
```

Any future path migration must preserve the old path relationship in a visible alias record.

---

## Alias Record Requirement

Every moved or renamed file must have an alias entry containing:

| Field | Requirement |
|---|---|
| Old Path | Original repository path before migration. |
| New Path | Canonical target path after migration. |
| Migration Date | Date when file was moved or renamed. |
| Migration Reason | Why the move occurred. |
| Status | Active / Alias / Redirect / Archived / Superseded. |
| Source Record | Audit or governance record authorizing the move. |
| Notes | Any risk or compatibility notes. |

---

## Alias Status Definitions

### Active

The current canonical file.

### Alias

A record that points from an old path to the new canonical path.

### Redirect

A stub file left at the old path that tells readers where the canonical file now lives.

### Archived

A historical file no longer active but preserved for traceability.

### Superseded

A file replaced by a newer canonical record.

---

## Migration Safety Rules

### FS-ALIAS-R01｜No Hard Delete During Migration

Files must not be deleted during migration unless:

1. The file is confirmed duplicate or obsolete;
2. A replacement path exists;
3. INDEX.md is updated;
4. The deletion is recorded in an alias / archive record.

---

### FS-ALIAS-R02｜Redirect Stub Preferred for High-Reference Files

If a file is likely referenced by old conversations, INDEX.md, or other records, keep a redirect stub at the old path.

Stub format:

```md
# Redirect

This file has moved.

Canonical path:
`new/path/file.md`

Migration record:
`audits/FS-ALIAS-001-legacy-path-alias-policy.md`
```

---

### FS-ALIAS-R03｜INDEX Update Required

Every migration affecting tracked records must update INDEX.md in the same migration batch or immediately after.

If not updated, the moved record becomes Untracked under GOV-FS-003.

---

### FS-ALIAS-R04｜Migration Must Preserve Status

File movement must not silently change status.

Example:

```text
Candidate file moved to Registry folder
```

is not enough to make it Register or Freeze.

Lifecycle status must remain explicit.

---

### FS-ALIAS-R05｜Layer Movement Requires Function Audit

A file may move folders only after deciding its function:

```text
Governance
Registry
Research
Case
Benchmark
Evidence
Runtime
Archive
Sandbox
```

Do not move by filename alone.

---

## Legacy Path Alias Table Template

```text
| Old Path | New Path | Date | Status | Reason | Source |
|---|---|---|---|---|---|
| legacy/path/file.md | canonical/path/file.md | YYYY-MM-DD | Alias | Migration to canonical FS | FS-MAP-001 |
```

---

## Initial High-Risk Alias Candidates

### Governance

| Old Path | Candidate Canonical Path | Risk |
|---|---|---|
| `governance/` | `00_Governance/` | High: active governance folder. |
| `docs/governance/` | `00_Governance/` or `02_Research/` | High: contains governance core candidates. |

### Benchmarks

| Old Path | Candidate Canonical Path | Risk |
|---|---|---|
| `benchmarks/` | `04_Benchmarks/` | Medium: general benchmark records. |
| `SRA/benchmarks/` | `04_Benchmarks/SRA/` | High: SRA benchmark split. |

### Registry

| Old Path | Candidate Canonical Path | Risk |
|---|---|---|
| `registry/` | `01_Registry/` | High: active registry folder. |
| `registry/sra/AUDIT-RECOVERY-*` | `05_Evidence/Audits/Recovery/` | High: audit content inside registry. |
| `registry/vcavs/AUDIT-RECOVERY-*` | `05_Evidence/Audits/Recovery/` | High: audit content inside registry. |
| `registry/vpb/AUDIT-RECOVERY-*` | `05_Evidence/Audits/Recovery/` | High: audit content inside registry. |

### Evidence / Tests

| Old Path | Candidate Canonical Path | Risk |
|---|---|---|
| `audits/` | `05_Evidence/Audits/` | High: many records indexed. |
| `reviews/` | `05_Evidence/Reviews/` | Medium: freeze review records. |
| `tests/` | `05_Evidence/Tests/` or `02_Research/Tests/` | Medium: mixed plans and run evidence. |

---

## Recommended Migration Workflow

### Step 1｜Create Migration Audit

Every migration batch needs a migration audit record.

Example:

```text
FS-MIG-001-governance-folder-migration.md
```

---

### Step 2｜Create Alias Table

List all old paths and new paths before moving.

---

### Step 3｜Move / Copy Files

Prefer copy + redirect stub for high-risk files.

Avoid delete-first migrations.

---

### Step 4｜Update INDEX.md

Update all tracked paths.

---

### Step 5｜Validate References

Search old path references and update where needed.

---

## Decision

FS-ALIAS-001 establishes the safety policy required before any folder migration.

Status: Register

Not Freeze: actual alias table will evolve as migration batches are approved.

---

## Next Recommended Work

1. `GOV-LIFE-001｜Repository Lifecycle Governance Consolidation`
2. `GOV-NGS-001｜Namespace Governance Consolidation`
3. `HSD-AUDIT-ROOT-001｜Original HSD Definition Audit`
4. README transitional folder update
