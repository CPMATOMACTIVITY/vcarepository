---
ID: RGA-MIG-005D
Title: Additional Benchmark Family Migration Plan
Owner: Governance
Stage: Migration
Type: PLAN
Status: Candidate
Version: 0.1
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005
  - RGA-MIG-004C
  - RGA-MIG-004C-1
  - RGA-MIG-004C-R
  - RGA-MIG-004C-F1
  - RGA-MIG-005C-R3
  - XF-REG-001
  - HSD-REG-001
  - SRA-REG-001
  - VCAVS-REG-001
  - VCL-REG-001
  - CHAR-REG-001
  - GOV-CANON-001
  - GOV-SCORE-001
  - GOV-MUTATION-001
Notes: Plan for additional benchmark family migration after SRA benchmark pilot. No benchmark records migrated in this file.
---

# RGA-MIG-005D｜Additional Benchmark Family Migration Plan

## Status

Candidate

## Purpose

This document plans the next benchmark-family migration wave after the successful SRA Benchmark Pilot Migration.

The purpose is to expand V2 benchmark coverage beyond SRA while preserving the benchmark / validation / evidence / registry separation defined in:

```text
RGA-MIG-004C｜Benchmark Migration Architecture
RGA-MIG-004C-R｜Benchmark Migration Review
```

This file does not migrate benchmark records.

---

## 1. Benchmark Migration Principle

Benchmark records belong in:

```text
VCARepository_V2/04_Benchmark/{Owner}/
```

Benchmark records define:

```text
repeatable case
scenario
control variables
expected observation
failure modes
linked registry / validation / evidence
```

Benchmark records must not become:

```text
registry definitions
evidence dumps
raw generated image folders
validation result records
prompt banks
Canon claims
```

---

## 2. Current Benchmark Baseline

Already completed:

```text
RGA-MIG-004C｜Benchmark Migration Architecture
RGA-MIG-004C-1｜SRA Benchmark Pilot Migration
RGA-MIG-004C-R｜Benchmark Migration Review
RGA-MIG-004C-F1｜Benchmark Legacy Mapping Backfill
```

Current active V2 benchmark folder:

```text
VCARepository_V2/04_Benchmark/SRA/
```

Pilot migrated:

```text
SRA-BM-01｜Seaside Golden Hour
SRA-BM-CAND-002A｜Cinema Beach Walk Hair Shape Priority
SRA-PG-02｜Daylight Shape Recovery
```

---

## 3. Candidate Benchmark Families

Recommended candidate families:

```text
1. XF Benchmark Family
2. HSD Benchmark Family
3. VCAVS / VCL Package Benchmark Family
4. Character Registry Identity Continuity Benchmark Family
5. SRA Additional Benchmark Expansion
```

---

## 4. Candidate Family A｜XF Benchmark Family

### Purpose

Test XF as a control / cleanup / exclusion-related system if applicable under current V2 definitions.

### Required Audit Questions

```text
1. What exact XF behavior is benchmarkable?
2. Is XF a registry system, control layer, cleanup layer, or exclusion filter?
3. Which XF records already exist in V2?
4. Are there existing visual comparisons or test cases?
5. Does XF benchmark belong under 04_Benchmark/XF or should it remain validation-only?
```

### Candidate V2 Destination

```text
04_Benchmark/XF/
```

### Migration Gate

Do not migrate XF benchmarks until current XF registry definition and boundary are rechecked.

Expected next record:

```text
RGA-MIG-005D-1｜XF Benchmark Family Audit
```

---

## 5. Candidate Family B｜HSD Benchmark Family

### Purpose

Test HSD as a hair silence / density / high-frequency control-related system if applicable under current V2 definitions.

### Required Audit Questions

```text
1. Is HSD benchmarkable as hair silence control, high-frequency density control, or visual silence mechanism?
2. What is the difference between HSD and BSD benchmarks?
3. How should HSD benchmark relate to SRA and XF?
4. Are there existing HSD comparison cases?
5. Does HSD require validation protocols before benchmark migration?
```

### Candidate V2 Destination

```text
04_Benchmark/HSD/
```

### Migration Gate

Do not migrate HSD benchmarks until HSD / BSD / SRA boundary is checked.

Expected next record:

```text
RGA-MIG-005D-2｜HSD Benchmark Family Audit
```

---

## 6. Candidate Family C｜VCAVS / VCL Package Benchmark Family

### Purpose

Test whether VCAVS packages and VCL mappings produce repeatable visual behavior.

### Candidate Benchmark Targets

```text
VCAVS-00001｜Tokyo Gravure
VCAVS-00002｜Japanese Summer Cinema
VCAVS-00003｜Anime Gravure Cinema
VCAVS-00004｜Japanese Fashion Editorial
VCAVS-00005｜Cinematic Documentary
VCAVS-00006｜Tokyo Night Gravure
VCAVS-00007｜Premium SSR Character Poster
VCAVS-00008｜Healthy Sexy
```

### Required Audit Questions

```text
1. What makes a VCAVS package benchmark pass or fail?
2. Should benchmark test package repeatability, visual identity, commercial function, or drift resistance?
3. Should VCL code-level benchmarks be separate from VCAVS package benchmarks?
4. Should image evidence be stored in 05_Evidence/VCAVS instead of 04_Benchmark/VCAVS?
5. Should each VCAVS package have at least one benchmark case before Freeze review?
```

### Candidate V2 Destination

```text
04_Benchmark/VCAVS/
```

### Migration Gate

Do not migrate VCAVS benchmarks as package validation unless evidence and repeatability criteria exist.

Expected next record:

```text
RGA-MIG-005D-3｜VCAVS / VCL Benchmark Family Audit
```

---

## 7. Candidate Family D｜Character Registry Identity Continuity Benchmark Family

### Purpose

Test whether Character Registry records preserve identity continuity across appearance, scene, style, and relational changes.

### Possible Benchmark Types

```text
same-person recognition benchmark
Facial DNA Anchor stability benchmark
appearance variation benchmark
scene stress-test benchmark
archetype compatibility benchmark
relational continuity benchmark
```

### Required Audit Questions

```text
1. What is the minimum evidence for identity continuity?
2. How should visual outputs be linked to Character Registry without storing images directly in registry records?
3. Are Alice appearance anchor tests safe to benchmark, or should they remain internal evidence?
4. Should character identity benchmarks require third-party observer validation?
5. How to prevent client character material from entering general Character Registry benchmarks?
```

### Candidate V2 Destination

```text
04_Benchmark/Character/
```

### Migration Gate

Do not use client project characters as benchmark material.

Do not migrate Alice-specific image evidence as public benchmark without separate governance review.

Expected next record:

```text
RGA-MIG-005D-4｜Character Identity Benchmark Family Audit
```

---

## 8. Candidate Family E｜SRA Additional Benchmark Expansion

### Purpose

Continue SRA benchmark migration after the first SRA pilot.

### Candidate Sources

```text
SRA-PG-01｜Premium Graphic Recovery
SRA-PG-02R2｜Shape Dominance Overshoot
SRA-BM-CAND-003｜Summer Resort Hair Fabric XF5
other SRA benchmark candidates discovered in legacy folders
```

### Required Audit Questions

```text
1. Which SRA benchmarks are active candidates vs historical records?
2. Which should remain under SRA benchmark layer vs Archive / Historical?
3. Which have evidence outputs?
4. Which contain provisional scores needing GOV-SCORE caution?
5. Which require legacy mapping after migration?
```

### Candidate V2 Destination

```text
04_Benchmark/SRA/
```

### Migration Gate

Do not migrate all remaining SRA benchmarks in bulk.

Expected next record:

```text
RGA-MIG-005D-5｜SRA Additional Benchmark Expansion Audit
```

---

## 9. Benchmark Family Migration Method

Each family must follow:

```text
1. Family audit
2. Source search
3. Owner identity check
4. Benchmark vs validation vs evidence separation
5. Candidate record selection
6. Controlled pilot migration
7. Legacy mapping backfill
8. Review
9. Master index update if needed
```

---

## 10. Benchmark Record Metadata Requirement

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

## 11. Benchmark Promotion Boundary

Benchmark records must not promote themselves.

Status transitions require audit:

```text
Candidate → Register
Register → Freeze Candidate
Freeze Candidate → Freeze
Freeze → Canon only with strong validation and governance review
```

Benchmark score rules:

```text
Provisional scores must be clearly labeled.
No unexplained numerical scores.
No Canon-level score claims without protocol.
```

---

## 12. Recommended Execution Order

Recommended order:

```text
RGA-MIG-005D-5｜SRA Additional Benchmark Expansion Audit
RGA-MIG-005D-1｜XF Benchmark Family Audit
RGA-MIG-005D-2｜HSD Benchmark Family Audit
RGA-MIG-005D-3｜VCAVS / VCL Benchmark Family Audit
RGA-MIG-005D-4｜Character Identity Benchmark Family Audit
RGA-MIG-005D-R｜Additional Benchmark Family Migration Review
```

Reason:

SRA already has the strongest benchmark precedent and should be expanded before opening more uncertain families.

---

## 13. Exclusions

Do not migrate:

```text
client project benchmark material
unlinked generated images
raw prompt examples without benchmark identity
historical SRA definitions as active benchmarks
observer evidence as benchmark records
validation protocols as benchmark records
```

---

## 14. Final Decision

```text
RGA-MIG-005D｜Additional Benchmark Family Migration Plan
Result: PASS AS PLAN
Status: Candidate
```

Additional benchmark migration is ready for family-level audits.

Recommended next item:

```text
RGA-MIG-005D-5｜SRA Additional Benchmark Expansion Audit
```
