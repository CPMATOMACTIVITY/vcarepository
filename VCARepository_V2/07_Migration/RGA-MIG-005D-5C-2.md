---
ID: RGA-MIG-005D-5C-2
Title: Migrate SRA-BM-CAND-003R2 Benchmark Candidate
Owner: Governance
Stage: Migration
Type: MIG
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005D-5C
  - SRA-BM-CAND-003R2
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
  - VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-003R2-hair-mass-priority-pass.md
Notes: Controlled migration of the R2 subtest from SRA-BM-CAND-003. R2 is hair-mass benchmark candidate only, not full family migration and not fabric/fish-scale endpoint.
---

# RGA-MIG-005D-5C-2｜Migrate SRA-BM-CAND-003R2 Benchmark Candidate

## Status

Register

## Purpose

This migration creates the V2 benchmark record for:

```text
SRA-BM-CAND-003R2｜Hair Mass Priority Pass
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
SRA-BM-CAND-003R2｜Hair Mass Priority Pass
```

---

## Destination Record

Created:

```text
VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-003R2-hair-mass-priority-pass.md
```

Destination status:

```text
Candidate+
```

---

## Migration Decision

SRA-BM-CAND-003R2 is migrated as:

```text
SRA Benchmark Candidate / Hair Mass Control Candidate
```

It is not migrated as:

```text
Freeze
Canon
Full SRA-BM-CAND-003 family
Fabric / fish-scale endpoint
XF validation proof
Evidence summary
```

---

## Why R2 Was Migrated

R2 is identified in the source as:

```text
Best Hair Mass Control
```

It is valuable because it shows that direct result-based Hair Mass Priority is more effective than abstract wording for controlling long anime hair.

---

## R2 vs R3 Boundary

R2 is strongest for:

```text
Hair Mass Control
```

R3 is stronger for:

```text
Fabric Shape Control
Fish Scale Prevention
Overall SRA-BM-CAND-003 benchmark value
```

Therefore:

```text
R2 should remain a hair-mass benchmark candidate.
R3 should remain the stronger overall fabric/fish-scale candidate.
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
3. Do not treat R2 as full SRA-BM-CAND-003 migration.
4. Do not treat R2 as solving transparent fabric / fish-scale risk.
5. Do not use VCAVS Premium Graphic commercial uplift as proof of VCAVS package quality.
6. Keep scores provisional.
```

---

## Follow-up Required

Create or update legacy mapping:

```text
RGA-MIG-005D-5C-2-F1｜SRA-BM-CAND-003R2 Legacy Mapping
```

Next decomposition item:

```text
RGA-MIG-005D-5C-XF｜Route XF5 / XF7 Findings Audit
```

---

## Final Decision

```text
RGA-MIG-005D-5C-2｜Migrate SRA-BM-CAND-003R2 Benchmark Candidate
Result: PASS
Status: Register
```

SRA-BM-CAND-003R2 has been migrated into V2 benchmark layer as the second decomposed SRA-BM-CAND-003 benchmark candidate.
