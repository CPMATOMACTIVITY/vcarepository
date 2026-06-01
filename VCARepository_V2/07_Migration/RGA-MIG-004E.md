---
ID: RGA-MIG-004E
Title: Archive Policy Refinement
Owner: Governance
Stage: Migration
Type: POLICY
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-004
  - RGA-MIG-004C-F1
  - RGA-MIG-004D
  - GOV-MUTATION-001
  - GOV-REPO-VERIFY-001
Notes: Archive policy for VCARepository_V2. This file defines archive rules only and does not move files.
---

# RGA-MIG-004E｜Archive Policy Refinement

## Status

Register

## Purpose

This document defines how VCARepository_V2 should archive deprecated, superseded, rejected, historical, or legacy-only records without deleting traceability.

Archive does not mean deletion.

Archive means the record is removed from active working layers while preserving source, context, and reason.

---

## 1. Archive Placement Rule

Archive records belong in:

```text
VCARepository_V2/99_Archive/
```

Recommended subfolders:

```text
99_Archive/Deprecated/
99_Archive/Superseded/
99_Archive/Rejected/
99_Archive/Historical/
99_Archive/Legacy-Redirects/
```

Current existing archive folders:

```text
99_Archive/Deprecated/
99_Archive/Superseded/
99_Archive/Rejected/
```

Future folders may be added when needed.

---

## 2. Archive Categories

### Deprecated

Use when a record is no longer recommended for active use, but is not formally wrong.

Example:

```text
Old naming convention replaced by new naming convention.
```

### Superseded

Use when a newer record replaces an older one.

Required field:

```yaml
SupersededBy:
```

### Rejected

Use when a proposal, candidate, or RFC has been reviewed and should not be used.

Required field:

```yaml
RejectionReason:
```

### Historical

Use when a record is historically important but should not govern current behavior.

Example:

```text
Early definition that explains system evolution but is no longer primary.
```

### Legacy Redirect

Use when a legacy path should point to a new V2 destination.

Legacy redirect records should not contain full duplicated content.

They should contain the new path and migration decision.

---

## 3. Required Archive Metadata

Every archive record should include:

```yaml
ID:
Title:
Owner:
Stage: Archive
Type:
Status:
Version:
Created:
LastUpdated:
OriginalPath:
ArchiveReason:
ArchiveCategory:
SupersededBy:
Related:
MigrationRecord:
Notes:
```

Fields may be left blank only if not applicable.

---

## 4. No Deletion Without Archive

Core rule:

```text
No deletion without archive.
```

Before any old file is deleted or replaced, the migration must confirm:

```text
1. A V2 destination exists, or the file is formally rejected.
2. A mapping or archive record exists.
3. The reason is documented.
4. The source path remains traceable.
```

This follows:

```text
GOV-MUTATION-001
GOV-REPO-VERIFY-001
```

---

## 5. Legacy Folder Policy

Legacy folders may remain active references during migration.

Examples:

```text
04_Benchmarks/SRA/
benchmarks/
SRA/benchmarks/
registry/pgs/
registry/vpb/
registry/vcavs/
```

A legacy folder should not be deleted merely because a V2 copy exists.

It must first receive one of the following decisions:

```text
Keep as source reference
Convert to redirect-only
Archive as Historical
Archive as Superseded
Delete after archive approval
```

---

## 6. Archive vs Legacy Mapping

### Legacy Mapping

Lives in:

```text
07_Migration/Legacy-Mapping/
```

Purpose:

```text
Map V1 source path to V2 destination path.
```

### Archive

Lives in:

```text
99_Archive/
```

Purpose:

```text
Preserve inactive / deprecated / superseded / rejected records.
```

Mapping does not automatically mean archive.

Archive does not automatically mean deletion.

---

## 7. Candidate Archive Triggers

A file may enter archive review when:

```text
1. It is replaced by a newer V2 record.
2. It is a duplicate of migrated content.
3. It contains outdated definitions.
4. It uses deprecated naming.
5. It is a rejected RFC.
6. It is a historical candidate no longer active.
7. It is a redirect stub.
8. It belongs to an old folder structure after V2 migration.
```

---

## 8. Archive Decision Workflow

Recommended workflow:

```text
1. Identify archive candidate.
2. Check V2 destination or rejection decision.
3. Determine archive category.
4. Create archive metadata record.
5. Update legacy mapping if needed.
6. Only then consider deleting or replacing old file.
```

---

## 9. Current Known Archive Candidates

Do not archive these automatically. They require review.

```text
04_Benchmarks/SRA/ after V2 benchmark mapping review
benchmarks/ redirect stubs
SRA/benchmarks/ redirect stubs
Historical SRA semi-real anime definition candidates
Old governance recovery index files after atomic migration
Old VPB production-facing definition if superseded by perception-first definition
```

---

## 10. Governance Cautions

Archive policy must not be used to hide errors.

Archive policy must not be used to erase research history.

Archive policy must not silently delete sources.

Archive policy must preserve learning from mistakes, terminology drift, and earlier candidate definitions.

---

## 11. Final Decision

```text
RGA-MIG-004E｜Archive Policy Refinement
Result: PASS
Status: Register
```

Archive policy is ready for controlled archive pilot.

Recommended next item:

```text
RGA-MIG-004E-1｜Archive Folder Completion
```

Then:

```text
RGA-MIG-004E-2｜First Archive Pilot
```

Recommended first archive pilot candidate:

```text
Historical SRA semi-real anime definition candidate
```

Reason:

It was already identified as historical candidate and should be preserved without confusing current SRA = Shape Recovery Architecture.
