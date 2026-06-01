---
ID: RGA-MIG-003
Title: Wave 1 Migration Plan
Owner: Governance
Stage: Migration
Status: Candidate
Version: 0.1
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-001
  - RGA-002
  - RGA-003
  - RGA-004
  - RGA-005
  - RGA-006
  - RGA-007
  - RGA-008
  - RGA-MIG-002R
Notes: First large-scale migration planning document after V2 skeleton completion and multi-system pilot review.
---

# RGA-MIG-003｜Wave 1 Migration Plan

## Status

Candidate

## Purpose

Wave 1 Migration defines the first controlled migration wave from V1 repository structure into VCARepository_V2.

This plan does not move all files at once. It selects stable, identity-clear systems and migrates them through V2 governance rules.

---

## Preconditions

Wave 1 may begin only after the following are true:

```text
1. V2 skeleton exists.
2. Governance Foundation RGA-001 through RGA-008 exists.
3. Registry Container Architecture is frozen.
4. Multi-System Pilot Review passes.
5. Source files are not deleted during migration.
```

Current status:

```text
All preconditions satisfied except final per-system source audit.
```

---

## Wave 1 Scope

Wave 1 should focus on systems with relatively clear identity and existing registry evidence.

Recommended Wave 1 systems:

```text
1. BSD
2. VCAVS / VCL
3. Character Registry core definitions
4. Governance atomic records
```

Do not include yet:

```text
PGS full migration
VPB / VPOS full migration
Large benchmark migration
Client project material
Unresolved historical candidates
```

Reason:

PGS, VPB, and VPOS have deeper theory / architecture dependencies and require separate identity audits before full migration.

---

## Migration Method

Each migrated system should follow this order:

```text
1. Identity Audit
2. Source File Mapping
3. Container Split
4. Registry Migration
5. Validation / Evidence Linkage
6. Legacy Mapping Entry
7. Migration Review
```

---

## Registry Container Requirement

All Wave 1 registry migrations must follow RGA-008:

```text
01_Registry/{Owner}/
├─ {OWNER}-DEF-###
├─ {OWNER}-BND-###
├─ {OWNER}-USE-###   optional
└─ {OWNER}-REG-###
```

REG records must not become fat registry documents.

---

## Wave 1A｜BSD Migration

Goal:

```text
Migrate BSD into V2 Registry Container Architecture.
```

Expected output:

```text
01_Registry/BSD/
├─ BSD-DEF-001.md
├─ BSD-BND-001.md
├─ BSD-USE-001.md
└─ BSD-REG-001.md
```

Required audit:

```text
BSD identity and relationship to HSD / XF / SRA.
```

Reason:

BSD is part of the same control-layer family already tested by XF and HSD.

---

## Wave 1B｜VCAVS / VCL Migration

Goal:

```text
Migrate existing VCAVS / VCL frozen registries into V2.
```

Expected output examples:

```text
01_Registry/VCAVS/VCAVS-DEF-001.md
01_Registry/VCAVS/VCAVS-BND-001.md
01_Registry/VCAVS/VCAVS-REG-001.md
01_Registry/VCAVS/VCL-REG-001.md
```

Required audit:

```text
VCAVS vs VCL separation.
VCAVS Package Registry vs VCL Code Registry.
Style Package vs Prompt vs Runtime boundary.
```

Reason:

VCAVS / VCL already have frozen baseline registries and are central to visual execution.

---

## Wave 1C｜Character Registry Core Migration

Goal:

```text
Migrate only core character registry definitions, not all character cases.
```

Candidate targets:

```text
Character Registry Definition v0.1
Character Layer Hierarchy
Facial DNA Anchor
Alice Archetype Lock
Alice Appearance Anchor
```

Required audit:

```text
Separate archetype, presence, DNA, appearance, scene, and relational layers.
```

Reason:

Character Registry has high retrieval value but must avoid mixing identity system with individual image evidence.

---

## Wave 1D｜Governance Atomic Record Migration

Goal:

```text
Split existing governance recovery records into atomic governance records only where necessary.
```

Candidate targets:

```text
Truth Over Answer
No Fabricated Score
No Silent Mutation
Evidence Before Canon
Repository Update Verification
Client Project Isolation
```

Required audit:

```text
Avoid duplicating existing RGA records.
```

---

## Exclusion Rules

Wave 1 must not migrate:

```text
1. Client project contents.
2. Unverified candidate theory as Freeze.
3. Redundant duplicate notes.
4. Historical drafts without current governance value.
5. Visual evidence without Evidence metadata.
6. PGS / VPB / VPOS full systems before identity audit.
```

---

## Required Legacy Mapping

Every migrated file must create or update a mapping record:

```text
07_Migration/Legacy-Mapping/
```

Mapping format:

```yaml
V1_Source:
V2_Destination:
Owner:
Stage:
Status:
MigrationDecision:
Notes:
```

---

## Success Criteria

Wave 1 is successful if:

```text
1. Each migrated system has clear DEF / BND / REG records.
2. USE records exist only where operational levels or usage matrices are needed.
3. No V1 files are deleted.
4. Legacy mappings exist.
5. INDEX / Governance references are updated after migration.
6. Retrieval is easier than V1.
```

---

## Recommended Execution Order

```text
RGA-MIG-003A｜BSD Identity Audit
RGA-MIG-003B｜BSD Registry Container Migration
RGA-MIG-003C｜VCAVS / VCL Identity Audit
RGA-MIG-003D｜VCAVS / VCL Registry Migration
RGA-MIG-003E｜Character Registry Core Identity Audit
RGA-MIG-003F｜Character Registry Core Migration
RGA-MIG-003R｜Wave 1 Review
```

---

## Final Decision

```text
RGA-MIG-003｜Wave 1 Migration Plan
Status: Candidate
```

Wave 1 planning is ready.

Do not begin large-scale migration until the first Wave 1 identity audit is completed.
