---
ID: RGA-MIG-005D-5C
Title: Decompose SRA-BM-CAND-003 Benchmark Family
Owner: Governance
Stage: Migration
Type: DECOMPOSITION
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005D
  - RGA-MIG-005D-5
  - SRA-REG-001
  - XF-REG-001
  - VCAVS-REG-001
  - VCL-REG-001
  - GOV-SCORE-001
  - GOV-CANON-001
  - GOV-MUTATION-001
SourcePath:
  - registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
Notes: Decomposition plan for SRA-BM-CAND-003. This file does not migrate child benchmark, validation, or evidence records yet.
---

# RGA-MIG-005D-5C｜Decompose SRA-BM-CAND-003 Benchmark Family

## Status

Register

## Purpose

This record decomposes the dense legacy candidate:

```text
SRA-BM-CAND-003｜Summer Resort Hair / Fabric / XF5 Benchmark Candidate
```

into separate V2 migration targets.

The source record mixes SRA benchmark candidates, XF5 / XF7 validation or evidence notes, ranking notes, VCAVS Premium Graphic risk, and provisional scores.

Therefore, it must not be migrated as one fat benchmark file.

---

## Source Record

```text
registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
```

Source status:

```text
Candidate / Candidate+
```

Core topic:

```text
Summer resort SRA benchmark family testing hair mass control, fabric shape control, fish-scale prevention, cinematic resort lighting, and Premium Graphic commercial layout risk.
```

---

## Decomposition Reason

The source record contains multiple different record types:

```text
1. SRA benchmark candidates.
2. XF5 / XF7 isolation and control findings.
3. Evidence-style observations.
4. Ranking notes.
5. Failure / comparison references.
6. VCAVS Premium Graphic risk notes.
7. Provisional scores.
```

These cannot all live inside one `04_Benchmark/SRA` record without violating V2 benchmark architecture.

---

## Source Subtests

Identified subtests:

```text
SRA-BM-CAND-003R1｜Hair Shape Recovery
SRA-BM-CAND-003R2｜Hair Mass Priority Pass
SRA-BM-CAND-003R3｜Fabric Shape Priority + XF5 Fish Scale Prevention
SRA-BM-CAND-003ZL1｜Beach Chair Zero Latent + VCAVS Premium Graphic Style
SRA-BM-CAND-003ZL2｜Beach Chair + XF5 Reinforced Pass
XF5-ISO-01｜Fish Scale Prevention Isolation Test
XF7-HS-01A / XF7-HS-01B｜Strong Frequency Suppression + Hair Shape Test
```

---

## Decomposition Target A｜SRA-BM-CAND-003R3

### Proposed Record

```text
VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-003R3-summer-resort-fabric-shape-xf5.md
```

### Classification

```text
SRA Benchmark Candidate / Candidate+
```

### Reason

R3 is identified in the source as:

```text
Best Fish-scale / Fabric Control
Best Overall Benchmark Candidate
```

### Purpose

Test whether Fabric Shape Priority + XF5 Fish Scale Prevention can reduce transparent fabric micro-texture flooding while preserving commercial resort SRA quality.

### Boundary

This record should remain an SRA benchmark candidate, not XF validation proof.

XF5 contribution should be referenced but not validated inside the benchmark record.

---

## Decomposition Target B｜SRA-BM-CAND-003R2

### Proposed Record

```text
VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-003R2-hair-mass-priority-pass.md
```

### Classification

```text
SRA Benchmark Candidate / Hair Mass Control Candidate
```

### Reason

R2 is identified in the source as:

```text
Best Hair Mass Control
```

### Purpose

Test whether Hair Mass Priority can convert long silver anime hair from strand flooding into readable hairstyle mass, grouped ribbon-like shapes, and controlled hair-end behavior.

### Boundary

This is an SRA hair-mass benchmark, not a general hair system canon claim.

---

## Decomposition Target C｜XF5-ISO-01

### Proposed Record Options

Option 1:

```text
VCARepository_V2/03_Validation/XF/XF5-ISO-01-fish-scale-prevention-isolation-test.md
```

Option 2:

```text
VCARepository_V2/05_Evidence/XF/XF5-ISO-01-fish-scale-prevention-evidence.md
```

### Classification

```text
XF Validation / Candidate Evidence
```

### Reason

The source describes XF5-ISO-01 as an isolation test asking whether XF5 has independent fish-scale reduction ability.

The source finding says the effect is partial and estimated at 40–50%, but this must remain provisional.

### Boundary

Do not store XF5 isolation findings inside the SRA benchmark body.

Route XF5 to XF validation or XF evidence after separate XF audit.

---

## Decomposition Target D｜XF7-HS-01A / 01B

### Proposed Record Options

```text
VCARepository_V2/05_Evidence/XF/XF7-HS-01-strong-frequency-suppression-hair-shape.md
```

or after audit:

```text
VCARepository_V2/03_Validation/XF/XF7-HS-01-strong-frequency-suppression-hair-shape.md
```

### Classification

```text
XF Candidate Evidence / Frequency Suppression Boundary
```

### Reason

The source finding says:

```text
XF7 compresses frequency density but does not automatically rebuild shape hierarchy.
```

Important distinction:

```text
100 strands → 60 strands
is not the same as
100 strands → 5 hair masses
```

### Boundary

XF7 should not be treated as a shape generator.

Hair Shape remains an independent control problem.

---

## Decomposition Target E｜SRA Ranking Summary

### Proposed Record

```text
VCARepository_V2/05_Evidence/SRA/SRA-BM-CAND-003-ranking-summary.md
```

### Classification

```text
Evidence Summary / Ranking Observation
```

### Purpose

Preserve the ranking notes from the source without embedding them directly into a benchmark record.

Ranking categories include:

```text
Best Fish-scale / Fabric Control
Best Hair Mass Control
Best Commercial Cover Composition
Best Overall Benchmark Candidate
Not Recommended as Final Benchmark
```

### Boundary

Ranking notes are not validated scoring canon.

They are evidence / observation summary only.

---

## Decomposition Target F｜R1 Failure / Comparison Reference

### Proposed Treatment

Do not migrate R1 as a final benchmark.

Possible future treatment:

```text
05_Evidence/SRA/SRA-BM-CAND-003R1-failure-reference.md
```

or

```text
99_Archive/Historical/SRA-BM-CAND-003R1-comparison-reference.md
```

### Reason

The source says R1 is not recommended as final benchmark because hair-end dissolve failed and back hair remained high-frequency.

### Boundary

R1 should remain comparison / failure reference, not active benchmark endpoint.

---

## Decomposition Summary

| Source Segment | V2 Target Layer | Decision |
|---|---|---|
| R3｜Fabric Shape Priority + XF5 | 04_Benchmark/SRA | First decomposed SRA benchmark candidate |
| R2｜Hair Mass Priority Pass | 04_Benchmark/SRA | Separate SRA benchmark candidate |
| XF5-ISO-01 | 03_Validation/XF or 05_Evidence/XF | Requires XF routing audit |
| XF7-HS-01A/B | 03_Validation/XF or 05_Evidence/XF | Requires XF routing audit |
| Ranking summary | 05_Evidence/SRA | Evidence summary, not score canon |
| R1 weak pass | 05_Evidence/SRA or 99_Archive/Historical | Failure / comparison reference |
| ZL1 / ZL2 | 04_Benchmark/SRA or 05_Evidence/SRA | Later audit after R3/R2 split |
```

---

## Governance Boundaries

Do not:

```text
1. Migrate SRA-BM-CAND-003 as one fat benchmark file.
2. Treat XF5 / XF7 findings as SRA benchmark conclusions.
3. Treat provisional scores as validated scoring.
4. Promote R3 or R2 to Freeze.
5. Use VCAVS Premium Graphic commercial uplift as proof of VCAVS package quality.
6. Hide failure cases such as R1.
7. Delete the source record before archive / mapping decisions.
```

Required:

```text
1. Preserve SourcePath.
2. Split benchmark / validation / evidence cleanly.
3. Create child migration records for each decomposed target.
4. Create legacy mapping after child migration.
5. Keep all score-like values provisional.
6. Route XF-related findings through XF audit before formal migration.
```

---

## Recommended Execution Order

```text
RGA-MIG-005D-5C-1｜Migrate SRA-BM-CAND-003R3 Benchmark Candidate
RGA-MIG-005D-5C-2｜Migrate SRA-BM-CAND-003R2 Benchmark Candidate
RGA-MIG-005D-5C-XF｜Route XF5 / XF7 Findings Audit
RGA-MIG-005D-5C-E1｜Create SRA-BM-CAND-003 Ranking Evidence Summary
RGA-MIG-005D-5C-R｜SRA-BM-CAND-003 Decomposition Review
```

---

## Final Decision

```text
RGA-MIG-005D-5C｜Decompose SRA-BM-CAND-003 Benchmark Family
Result: PASS
Status: Register
```

SRA-BM-CAND-003 is approved for decomposed migration only.

Recommended next item:

```text
RGA-MIG-005D-5C-1｜Migrate SRA-BM-CAND-003R3 Benchmark Candidate
```
