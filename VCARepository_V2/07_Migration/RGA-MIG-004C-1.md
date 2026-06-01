---
ID: RGA-MIG-004C-1
Title: SRA Benchmark Pilot Migration
Owner: Governance
Stage: Migration
Type: MIG
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-004C
  - SRA-REG-001
  - VCAVS-REG-001
  - HSD-REG-001
  - XF-REG-001
SourcePath:
  - 04_Benchmarks/SRA/SRA-BM-01-seaside-golden-hour.md
  - 04_Benchmarks/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
  - 04_Benchmarks/SRA/SRA-PG-02-daylight-shape-recovery.md
Notes: First V2 benchmark migration pilot. Benchmark records migrated without promoting status or moving raw evidence.
---

# RGA-MIG-004C-1｜SRA Benchmark Pilot Migration

## Status

Register

## Purpose

This migration pilots V2 benchmark placement using selected SRA benchmark records.

It tests whether SRA benchmark records can live under:

```text
VCARepository_V2/04_Benchmark/SRA/
```

without becoming registry duplicates, evidence dumps, or validation result records.

---

## Migrated Benchmark Records

```text
VCARepository_V2/04_Benchmark/SRA/SRA-BM-01-seaside-golden-hour.md
VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
VCARepository_V2/04_Benchmark/SRA/SRA-PG-02-daylight-shape-recovery.md
```

---

## Source Records

```text
04_Benchmarks/SRA/SRA-BM-01-seaside-golden-hour.md
04_Benchmarks/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
04_Benchmarks/SRA/SRA-PG-02-daylight-shape-recovery.md
```

---

## Migration Decisions

### SRA-BM-01

Migrated as Candidate Benchmark.

Status was not upgraded.

### SRA-BM-CAND-002A

Migrated as Register Candidate Benchmark.

Status was not upgraded.

### SRA-PG-02

Migrated as Candidate Benchmark.

Status was not upgraded.

---

## Benchmark Boundary Preserved

These records define benchmark scenarios, purposes, control variables, expected observations, and failure modes.

They do not store:

```text
raw image evidence
bulk generated outputs
observer responses
registry definitions
validation results
Canon claims
```

---

## Architecture Result

The pilot confirms that V2 benchmark records can follow this model:

```text
04_Benchmark/SRA = benchmark cases
03_Validation/SRA = validation protocols
05_Evidence/SRA = actual outputs / visual proof / test evidence
01_Registry/SRA = SRA definition and registry identity
```

---

## Follow-up Required

1. Create legacy mapping entries for migrated SRA benchmarks.
2. Decide whether the old `04_Benchmarks/SRA/` folder becomes legacy canonical source or is mapped into V2.
3. Migrate additional SRA benchmark records only after this pilot is reviewed.
4. Link future visual evidence through `LinkedEvidence`, not by dumping images into benchmark files.

---

## Final Decision

```text
RGA-MIG-004C-1｜SRA Benchmark Pilot Migration
Result: PASS
Status: Register
```

Benchmark pilot migration is successful enough to proceed to benchmark migration review.

Recommended next item:

```text
RGA-MIG-004C-R｜Benchmark Migration Review
```
