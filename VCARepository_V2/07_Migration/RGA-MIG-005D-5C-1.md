---
ID: RGA-MIG-005D-5C-1
Title: Migrate SRA-BM-CAND-003R3 Benchmark Candidate
Owner: Governance
Stage: Migration
Type: MIG
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005D-5C
  - SRA-BM-CAND-003R3
  - SRA-REG-001
  - XF-REG-001
  - VCAVS-REG-001
  - GOV-SCORE-001
  - GOV-CANON-001
  - GOV-MUTATION-001
SourcePath:
  - registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
DestinationPath:
  - VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-003R3-summer-resort-fabric-shape-xf5.md
Notes: Controlled migration of the R3 subtest from SRA-BM-CAND-003. XF5 is referenced but not validated inside this SRA benchmark record.
---

# RGA-MIG-005D-5C-1｜Migrate SRA-BM-CAND-003R3 Benchmark Candidate

## Status

Register

## Purpose

This migration creates the V2 benchmark record for:

```text
SRA-BM-CAND-003R3｜Summer Resort Fabric Shape + XF5
```

The record is migrated as a Candidate+ SRA benchmark candidate.

No status promotion is performed.

---

## Source Record

```text
registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
```

Source segment:

```text
SRA-BM-CAND-003R3｜Fabric Shape Priority + XF5 Fish Scale Prevention
```

---

## Destination Record

Created:

```text
VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-003R3-summer-resort-fabric-shape-xf5.md
```

Destination status:

```text
Candidate+
```

---

## Migration Decision

SRA-BM-CAND-003R3 is migrated as:

```text
SRA Benchmark Candidate / Candidate+
```

It is not migrated as:

```text
Freeze
Canon
XF validation proof
VCAVS package proof
Evidence summary
Full SRA-BM-CAND-003 family
```

---

## Why R3 Was Migrated First

R3 is identified in the source as:

```text
Best Fish-scale / Fabric Control
Best Overall Benchmark Candidate
```

It is the strongest immediate SRA benchmark candidate inside the SRA-BM-CAND-003 family.

---

## XF5 Boundary

The benchmark may reference:

```text
XF5 Fish Scale Prevention
```

but it must not claim:

```text
XF5 is independently validated.
XF5 alone solves fish-scale risk.
XF5 should be promoted from this benchmark.
```

XF5 isolation findings must be routed separately through:

```text
RGA-MIG-005D-5C-XF｜Route XF5 / XF7 Findings Audit
```

---

## Provisional Score Boundary

The source includes approximate reference scores.

These are retained only as:

```text
provisional observation notes
```

They are not:

```text
formal scoring canon
validation result
Canon-level measurement
```

---

## Governance Preservation

The V2 record preserves these boundaries:

```text
1. Do not promote to Freeze.
2. Do not promote to Canon.
3. Do not treat XF5 as independently validated.
4. Do not migrate all SRA-BM-CAND-003 content into this record.
5. Do not use VCAVS Premium Graphic commercial uplift as proof of VCAVS package quality.
6. Keep scores provisional.
```

---

## Follow-up Required

Create or update legacy mapping:

```text
RGA-MIG-005D-5C-1-F1｜SRA-BM-CAND-003R3 Legacy Mapping
```

Next decomposed benchmark:

```text
RGA-MIG-005D-5C-2｜Migrate SRA-BM-CAND-003R2 Benchmark Candidate
```

---

## Final Decision

```text
RGA-MIG-005D-5C-1｜Migrate SRA-BM-CAND-003R3 Benchmark Candidate
Result: PASS
Status: Register
```

SRA-BM-CAND-003R3 has been migrated into V2 benchmark layer as the first decomposed SRA-BM-CAND-003 benchmark candidate.
