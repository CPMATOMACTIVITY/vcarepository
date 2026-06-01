---
ID: RGA-MIG-004C
Title: Benchmark Migration Architecture
Owner: Governance
Stage: Migration
Type: AUDIT
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-004
  - RGA-MIG-003R
  - SRA-REG-001
  - RGA-008
SourcePath:
  - 04_Benchmarks/SRA/INDEX.md
  - audits/FS-MIG-001-benchmark-folder-consolidation.md
  - VCARepository_V2/04_Benchmark/README.md
Notes: Benchmark architecture audit before V2 benchmark migration. No benchmark records migrated in this file.
---

# RGA-MIG-004C｜Benchmark Migration Architecture

## Status

Register / Architecture Pass

## Purpose

This document defines how benchmark records should migrate into VCARepository_V2 without becoming evidence dumps, registry duplicates, or theory notes.

This file does not migrate benchmark records. It defines placement, boundary, metadata, and pilot strategy.

---

## Evidence Summary

### Evidence 1｜SRA Benchmark Index

Existing canonical SRA benchmark folder:

```text
04_Benchmarks/SRA/
```

The SRA benchmark index states that this folder is the canonical location for SRA benchmark and SRA-PG benchmark records.

It also records legacy redirects from:

```text
benchmarks/
SRA/benchmarks/
```

into:

```text
04_Benchmarks/SRA/
```

### Evidence 2｜SRA Benchmark Folder Consolidation

The benchmark consolidation pilot defines the migration policy:

```text
No migration without alias.
No deletion without archive.
No rename without trace.
```

It states that legacy files are replaced with redirect stubs, not deleted.

It also states that benchmark folders should not contain:

```text
SRA registry definitions
audits
general theory notes
generated image assets unless explicitly indexed
runtime definitions
```

---

## Benchmark Identity

A benchmark is a repeatable test case or comparison case designed to evaluate a system, visual rule, style package, recovery method, or production behavior.

A benchmark is not:

```text
Registry definition
Theory note
Raw evidence dump
Image asset folder
Runtime module
Long prompt bank
General audit report
```

---

## V2 Benchmark Placement Rule

Benchmark records belong in:

```text
VCARepository_V2/04_Benchmark/{Owner}/
```

Example:

```text
VCARepository_V2/04_Benchmark/SRA/SRA-BM-001.md
```

Owner namespace should follow the system being benchmarked.

---

## Benchmark vs Validation vs Evidence

### Benchmark

```text
04_Benchmark
```

Defines the repeatable case, scenario, target, comparison conditions, and expected evaluation purpose.

### Validation

```text
03_Validation
```

Defines the method or protocol used to test a claim.

### Evidence

```text
05_Evidence
```

Stores actual outputs, worksheet results, observer responses, images, comparisons, failure logs, or run results.

---

## Benchmark Metadata Standard

Each migrated benchmark record should include:

```yaml
ID:
Title:
Owner:
Stage: Benchmark
Type: BM
Status:
Version:
Created:
LastUpdated:
LinkedRegistry:
LinkedValidation:
LinkedEvidence:
SourcePath:
BenchmarkPurpose:
Scenario:
ControlVariables:
ExpectedObservation:
FailureModes:
Notes:
```

---

## Benchmark Migration Rule

Each benchmark migration must follow:

```text
1. Identify canonical owner.
2. Confirm benchmark identity.
3. Separate benchmark from evidence.
4. Preserve SourcePath.
5. Create V2 benchmark record.
6. Create or update legacy mapping.
7. Do not delete V1 source unless archive policy allows it.
```

---

## SRA Benchmark Pilot Recommendation

SRA benchmark family should be the first V2 benchmark pilot because:

```text
1. SRA already has canonical benchmark folder work.
2. SRA has active benchmark records.
3. SRA clearly separates Registry from Benchmark after SRA identity audit.
4. SRA benchmark migration can test linkage among Registry, Benchmark, Validation, and Evidence.
```

Recommended pilot:

```text
RGA-MIG-004C-1｜SRA Benchmark Pilot Migration
```

Candidate first records:

```text
SRA-BM-01-seaside-golden-hour.md
SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
SRA-PG-02-daylight-shape-recovery.md
```

---

## Required V2 SRA Benchmark Structure

```text
04_Benchmark/SRA/
├─ SRA-BM-001.md
├─ SRA-BM-002.md
└─ SRA-PG-BM-001.md
```

or preserve legacy IDs if they already carry trace value:

```text
04_Benchmark/SRA/SRA-BM-01-seaside-golden-hour.md
04_Benchmark/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
04_Benchmark/SRA/SRA-PG-02-daylight-shape-recovery.md
```

Recommended decision:

```text
Preserve existing benchmark IDs during migration.
```

Reason:

Avoid identity drift and preserve traceability.

---

## Benchmark Evidence Boundary

Benchmark records may reference evidence but should not store bulk evidence.

Allowed inside benchmark record:

```text
Benchmark purpose
Scenario definition
Control variables
Expected observation
Failure modes
Linked evidence IDs
Source path
```

Not allowed inside benchmark record:

```text
Large image dumps
Unindexed generated outputs
Observer raw responses
Long production prompts
Unrelated audit commentary
Registry redefinitions
```

---

## Legacy Redirect Policy

Existing V1 benchmark consolidation introduced redirect stubs.

V2 benchmark migration should preserve:

```text
No migration without alias.
No deletion without archive.
No rename without trace.
```

Legacy paths should be mapped in:

```text
07_Migration/Legacy-Mapping/
```

---

## Migration Cautions

1. Do not promote benchmark candidates to Freeze or Canon automatically.
2. Do not treat benchmark records as validation results.
3. Do not treat evidence images as benchmark records.
4. Do not collapse SRA benchmark records back into SRA registry.
5. Do not delete legacy benchmark paths without archive policy.
6. Do not rename IDs unless identity mapping is explicit.

---

## Final Decision

```text
RGA-MIG-004C｜Benchmark Migration Architecture
Result: PASS
Status: Register
```

Benchmark migration architecture is ready.

Recommended next item:

```text
RGA-MIG-004C-1｜SRA Benchmark Pilot Migration
```
