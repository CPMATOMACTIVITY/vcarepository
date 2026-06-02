---
ID: RGA-MIG-005D-5A
Title: Migrate SRA-PG-01 Benchmark Candidate
Owner: Governance
Stage: Migration
Type: MIG
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005D-5
  - SRA-REG-001
  - VCAVS-REG-001
  - SRA-PG-01
  - GOV-SCORE-001
  - GOV-CANON-001
  - GOV-MUTATION-001
SourcePath:
  - 04_Benchmarks/SRA/SRA-PG-01-premium-graphic-recovery.md
  - benchmarks/SRA-PG-01-premium-graphic-recovery.md
DestinationPath:
  - VCARepository_V2/04_Benchmark/SRA/SRA-PG-01-premium-graphic-recovery.md
Notes: Controlled migration of SRA-PG-01 into V2 benchmark layer. Duplicate check completed. No status promotion.
---

# RGA-MIG-005D-5A｜Migrate SRA-PG-01 Benchmark Candidate

## Status

Register

## Purpose

This migration creates the V2 benchmark record for:

```text
SRA-PG-01｜Premium Graphic Recovery
```

The record is migrated as a Register / Benchmark Candidate.

No status promotion is performed.

---

## Duplicate Check

### V2 Target Path Check

Checked target path:

```text
VCARepository_V2/04_Benchmark/SRA/SRA-PG-01-premium-graphic-recovery.md
```

Result before creation:

```text
Not Found
```

Meaning:

```text
No existing V2 benchmark record was present at the target path.
```

### Repository Search Check

Search found existing legacy / source locations:

```text
benchmarks/SRA-PG-01-premium-graphic-recovery.md
04_Benchmarks/SRA/SRA-PG-01-premium-graphic-recovery.md
```

Interpretation:

```text
These are V1 / pre-V2 source or redirect paths.
They are not duplicate V2 benchmark records.
```

### Duplicate Decision

```text
No V2 duplicate found.
Safe to create V2 benchmark record.
```

---

## Source Record

Primary source:

```text
04_Benchmarks/SRA/SRA-PG-01-premium-graphic-recovery.md
```

Legacy source:

```text
benchmarks/SRA-PG-01-premium-graphic-recovery.md
```

---

## Destination Record

Created:

```text
VCARepository_V2/04_Benchmark/SRA/SRA-PG-01-premium-graphic-recovery.md
```

Destination status:

```text
Register / Benchmark Candidate
```

---

## Migration Decision

SRA-PG-01 is migrated as:

```text
Active Benchmark Candidate
```

It is not migrated as:

```text
Freeze
Canon
VCAVS package
Evidence record
Validation result
```

---

## Governance Preservation

The V2 record preserves the following boundaries:

```text
1. Provisional scores are observation notes only.
2. Alice-specific context is disclosed.
3. SRA-PG-01 must not become VCAVS package without separate audit.
4. VCAVS Premium Graphic mapping must not be mutated from this benchmark alone.
5. This benchmark must not be used as universal SRA proof.
```

---

## Follow-up Required

Create or update benchmark legacy mapping:

```text
RGA-MIG-005D-5A-F1｜SRA-PG-01 Legacy Mapping
```

Future recommended tests:

```text
1. Non-Alice SRA-PG test.
2. Outdoor daylight SRA-PG test.
3. Pure SRA vs SRA-PG comparison.
4. Typography Drift A/B test.
```

---

## Final Decision

```text
RGA-MIG-005D-5A｜Migrate SRA-PG-01 Benchmark Candidate
Result: PASS
Status: Register
```

SRA-PG-01 has been migrated into V2 benchmark layer without duplication or status promotion.
