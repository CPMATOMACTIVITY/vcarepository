---
ID: RGA-MIG-005D-5B-F1
Title: SRA-PG-02R2 Legacy Mapping
Owner: Governance
Stage: Migration
Type: MAP
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005D-5
  - RGA-MIG-005D-5B
  - SRA-PG-02R2
  - SRA-REG-001
  - VCAVS-REG-001
  - GOV-MUTATION-001
  - GOV-CANON-001
Notes: Legacy-to-V2 mapping for SRA-PG-02R2 Shape Dominance Overshoot observation benchmark. No deletion or status promotion.
---

# RGA-MIG-005D-5B-F1｜SRA-PG-02R2 Legacy Mapping

## Status

Register

## Purpose

This file records the legacy-to-V2 mapping for:

```text
SRA-PG-02R2｜Shape Dominance Overshoot
```

It prevents duplicate canonical locations and preserves traceability from earlier benchmark folders into the V2 benchmark layer.

---

## Mapping Summary

```yaml
RecordID: SRA-PG-02R2
Title: Shape Dominance Overshoot
Owner: SRA
Stage: Benchmark
Type: ObservationBenchmark
Status: Register / Observation Benchmark
```

---

## Legacy / Source Paths

### Original Legacy Source

```text
benchmarks/SRA-PG-02R2-shape-dominance-overshoot.md
```

### Pre-V2 Consolidated Benchmark Source

```text
04_Benchmarks/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
```

### V2 Destination

```text
VCARepository_V2/04_Benchmark/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
```

---

## Mapping Rule

```yaml
V1_Legacy_Source: benchmarks/SRA-PG-02R2-shape-dominance-overshoot.md
V1_Consolidated_Source: 04_Benchmarks/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
V2_Destination: VCARepository_V2/04_Benchmark/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
Owner: SRA
Stage: Benchmark
Type: ObservationBenchmark
Status: Register / Observation Benchmark
MigrationDecision: Migrated to V2 benchmark layer as boundary observation benchmark without status promotion.
Notes: Existing V1 / pre-V2 source paths are retained for traceability. They are not duplicate V2 records.
```

---

## Duplicate Check Result

The V2 target path did not exist before migration:

```text
VCARepository_V2/04_Benchmark/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
```

Repository search found only legacy / source paths:

```text
benchmarks/SRA-PG-02R2-shape-dominance-overshoot.md
04_Benchmarks/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
```

Decision:

```text
No V2 duplicate found.
```

---

## Governance Boundaries

This mapping does not:

```text
1. Delete legacy source files.
2. Promote SRA-PG-02R2 to Freeze.
3. Promote SRA-PG-02R2 to Canon.
4. Convert SRA-PG-02R2 into a VCAVS package.
5. Treat provisional assessment notes as validated scores.
6. Treat Shape Dominance Overshoot as the ideal SRA-PG endpoint.
7. Treat Alice-specific presence reduction as universal character proof.
```

---

## Future Archive / Redirect Decision

Legacy paths should remain available until a separate archive / redirect decision is made.

Current decision:

```text
Keep legacy source paths traceable.
Do not delete.
Do not mutate silently.
```

---

## Final Decision

```text
RGA-MIG-005D-5B-F1｜SRA-PG-02R2 Legacy Mapping
Result: PASS
Status: Register
```

SRA-PG-02R2 legacy mapping is complete.

Recommended next item:

```text
RGA-MIG-005D-5C｜Decompose SRA-BM-CAND-003 Benchmark Family
```
