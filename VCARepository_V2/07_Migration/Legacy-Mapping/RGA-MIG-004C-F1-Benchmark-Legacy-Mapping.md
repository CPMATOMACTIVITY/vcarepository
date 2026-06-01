---
ID: RGA-MIG-004C-F1
Title: Benchmark Legacy Mapping Backfill
Owner: Governance
Stage: Migration
Type: MAP
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-004C
  - RGA-MIG-004C-1
  - RGA-MIG-004C-R
  - SRA-REG-001
Notes: Centralized legacy-to-V2 mapping for SRA benchmark pilot records.
---

# RGA-MIG-004C-F1｜Benchmark Legacy Mapping Backfill

## Status

Register

## Purpose

This file records the benchmark legacy mapping from the pre-V2 benchmark location to the V2 benchmark layer.

It prevents dual canonical benchmark locations from creating future confusion.

---

## Mapping Rule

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

# SRA Benchmark Pilot Mapping

## SRA-BM-01｜Seaside Golden Hour

```yaml
V1_Source: 04_Benchmarks/SRA/SRA-BM-01-seaside-golden-hour.md
Previous_Legacy_Source: benchmarks/SRA-BM-01-seaside-golden-hour.md
V2_Destination: VCARepository_V2/04_Benchmark/SRA/SRA-BM-01-seaside-golden-hour.md
Owner: SRA
Stage: Benchmark
Status: Candidate
MigrationDecision: Migrated to V2 benchmark layer without status promotion.
Notes: Candidate benchmark for anime identity preservation under semi-real cinematic photography logic and fashion editorial drift risk.
```

## SRA-BM-CAND-002A｜Cinema Beach Walk Hair Shape Priority

```yaml
V1_Source: 04_Benchmarks/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
Previous_Legacy_Source: SRA/benchmarks/SRA-BM-CAND-002A_Cinema_Beach_Walk_Hair_Shape_Priority.md
V2_Destination: VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
Owner: SRA
Stage: Benchmark
Status: Register Candidate
MigrationDecision: Migrated to V2 benchmark layer without status promotion.
Notes: Register Candidate benchmark for hair shape priority in cinematic beach-walk SRA testing.
```

## SRA-PG-02｜Daylight Shape Recovery

```yaml
V1_Source: 04_Benchmarks/SRA/SRA-PG-02-daylight-shape-recovery.md
Previous_Legacy_Source: benchmarks/SRA-PG-02-daylight-shape-recovery.md
V2_Destination: VCARepository_V2/04_Benchmark/SRA/SRA-PG-02-daylight-shape-recovery.md
Owner: SRA
Stage: Benchmark
Status: Candidate
MigrationDecision: Migrated to V2 benchmark layer without status promotion.
Notes: Candidate benchmark for testing whether SRA-PG recovery remains effective under daylight conditions.
```

---

## Legacy Folder Relationship

Previous benchmark consolidation created:

```text
04_Benchmarks/SRA/
```

as the pre-V2 canonical benchmark folder.

V2 now uses:

```text
VCARepository_V2/04_Benchmark/SRA/
```

as the active V2 benchmark layer.

## Mapping Decision

```text
04_Benchmarks/SRA/
= V1 consolidated benchmark source / legacy canonical source

VCARepository_V2/04_Benchmark/SRA/
= V2 active benchmark layer
```

Do not delete `04_Benchmarks/SRA/` until archive / redirect policy is finalized.

---

## Governance Rules

```text
No migration without alias.
No deletion without archive.
No rename without trace.
```

Benchmark records must not silently promote themselves to Freeze or Canon.

Actual visual outputs must be stored in 05_Evidence and linked through LinkedEvidence.

---

## Follow-up

Recommended next item:

```text
RGA-MIG-004D｜Evidence Indexing Strategy
```

Reason:

Benchmark migration now has mapping. The next unresolved issue is how actual evidence records should be indexed across systems, not only PGS.
