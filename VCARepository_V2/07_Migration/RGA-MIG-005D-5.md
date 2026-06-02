---
ID: RGA-MIG-005D-5
Title: SRA Additional Benchmark Expansion Audit
Owner: Governance
Stage: Migration
Type: AUDIT
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005D
  - RGA-MIG-004C
  - RGA-MIG-004C-1
  - RGA-MIG-004C-R
  - RGA-MIG-004C-F1
  - SRA-REG-001
  - VCAVS-REG-001
  - VCL-REG-001
  - XF-REG-001
  - GOV-SCORE-001
  - GOV-CANON-001
  - GOV-MUTATION-001
SourcePath:
  - 04_Benchmarks/SRA/INDEX.md
  - 04_Benchmarks/SRA/SRA-PG-01-premium-graphic-recovery.md
  - 04_Benchmarks/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
  - registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
Notes: Audit for additional SRA benchmark expansion after first SRA benchmark pilot. No benchmark records migrated in this file.
---

# RGA-MIG-005D-5｜SRA Additional Benchmark Expansion Audit

## Status

Register / Audit Pass

## Purpose

This audit evaluates additional SRA benchmark candidates for future V2 benchmark migration.

This file does not migrate benchmark records.

It classifies candidate SRA benchmark records and decides which should proceed to controlled migration, which should remain observation / boundary references, and which require decomposition before migration.

---

## 1. Source Scope

Reviewed sources:

```text
04_Benchmarks/SRA/INDEX.md
04_Benchmarks/SRA/SRA-PG-01-premium-graphic-recovery.md
04_Benchmarks/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
```

The current pre-V2 canonical SRA benchmark index lists:

```text
SRA-PG-01｜Premium Graphic Recovery
SRA-PG-02｜Daylight Shape Recovery
SRA-PG-02R2｜Shape Dominance Overshoot
```

SRA-BM-01, SRA-BM-CAND-002A, and SRA-PG-02 have already been migrated through the first V2 SRA benchmark pilot.

---

## 2. Candidate Review｜SRA-PG-01

### Source

```text
04_Benchmarks/SRA/SRA-PG-01-premium-graphic-recovery.md
```

### Source Status

```text
Register / Benchmark Candidate / not Freeze / not Canon
```

### Function

SRA-PG-01 tests whether SRA can gain clarity from Premium Graphic principles without collapsing into typography, magazine layout, moodboard design, or poster text.

Core relationship:

```text
SRA + Premium Graphic Character Style influence = Anime Identity + Cinematic Plausibility + Shape Discipline
```

### Value

This record is valuable because it preserves two important findings:

```text
Hair Density ≠ Anime Identity
Typography ≠ Premium Graphic
```

It also records that shape-first logic can reduce AI noise and detail democracy.

### Risks

```text
1. Alice-specific dependency.
2. Potential contamination between SRA benchmark and Character Registry evidence.
3. Risk of silently becoming VCAVS package.
4. Provisional scoring is present and must remain non-canon.
```

### Classification

```text
Active Benchmark Candidate
```

### Migration Recommendation

Proceed to controlled migration as a V2 SRA benchmark record.

Recommended V2 destination:

```text
VCARepository_V2/04_Benchmark/SRA/SRA-PG-01-premium-graphic-recovery.md
```

Required metadata:

```text
LinkedRegistry: SRA-REG-001, VCAVS-REG-001
LinkedEvidence: blank until evidence records are created
Status: Register / Benchmark Candidate
Notes: Alice-specific source context must be disclosed
```

Do not promote to Freeze.

Do not convert to VCAVS package.

---

## 3. Candidate Review｜SRA-PG-02R2

### Source

```text
04_Benchmarks/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
```

### Source Status

```text
Register / Observation Benchmark / not Freeze / not Canon
```

### Function

SRA-PG-02R2 tests the boundary where shape dominance becomes too strong.

Core finding:

```text
Shape ↑ → Anime Presence ↓
```

It demonstrates that SRA-PG sweet spot is not pure SRA and not full Premium Graphic overshoot.

### Value

This is valuable as a boundary marker, not as an endpoint benchmark.

It introduces:

```text
SRA-PG-RISK-01｜Shape Dominance Overshoot
```

### Risks

```text
1. May be mistaken as ideal SRA-PG target.
2. Strong shape dominance may reduce SRA-cinematic presence.
3. Alice presence reduction makes it unsuitable as a character benchmark endpoint.
4. Provisional scores are observation notes only.
```

### Classification

```text
Observation Benchmark / Boundary Reference
```

### Migration Recommendation

Proceed to controlled migration as a V2 observation benchmark, not as success benchmark.

Recommended V2 destination:

```text
VCARepository_V2/04_Benchmark/SRA/SRA-PG-02R2-shape-dominance-overshoot.md
```

Required metadata:

```text
Stage: Benchmark
Type: BM / ObservationBenchmark
Status: Register
FailureModes: Shape Dominance Overshoot, Anime Presence Reduction, Alice Fidelity Reduction
Notes: Boundary marker only, not endpoint target
```

Do not promote to Freeze.

Do not use as ideal target.

---

## 4. Candidate Review｜SRA-BM-CAND-003

### Source

```text
registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
```

### Source Status

```text
Candidate / Candidate+
```

### Function

SRA-BM-CAND-003 tests SRA in a premium Japanese summer resort magazine-cover direction with emphasis on:

```text
Hair frequency suppression
Hair mass / shape priority
Transparent fabric high-frequency suppression
Fish-scale prevention
Cinematic golden-hour backlight
Semi-real anime body-light integration
VCAVS Premium Graphic commercial layout risk
```

### Value

This is a high-value benchmark family because it contains multiple sub-tests:

```text
R1｜Hair Shape Recovery
R2｜Hair Mass Priority Pass
R3｜Fabric Shape Priority + XF5 Fish Scale Prevention
ZL1｜Beach Chair Zero Latent + VCAVS Premium Graphic Style
ZL2｜Beach Chair + XF5 Reinforced Pass
XF5-ISO-01｜Fish Scale Prevention Isolation Test
XF7-HS-01A / 01B｜Strong Frequency Suppression + Hair Shape Test
```

Current ranking in source:

```text
Best Fish-scale / Fabric Control: R3
Best Hair Mass Control: R2
Best Commercial Cover Composition: XF7-HS-01B, ZL2 / ZL1
Best Overall Benchmark Candidate: R3
Not Recommended as Final Benchmark: R1
```

### Risks

```text
1. This record is too dense for direct one-file benchmark migration.
2. It mixes benchmark candidates, evidence notes, XF5 / XF7 findings, and ranking notes.
3. It involves VCAVS Premium Graphic commercial layout risk.
4. It includes provisional reference scores.
5. It may belong partly to SRA benchmark, partly to XF evidence / validation, and partly to VCAVS benchmark risk.
```

### Classification

```text
High-Value Benchmark Family / Requires Decomposition
```

### Migration Recommendation

Do not migrate as one benchmark record.

Decompose into at least three V2 records:

```text
04_Benchmark/SRA/SRA-BM-CAND-003R3-summer-resort-fabric-shape-xf5.md
04_Benchmark/SRA/SRA-BM-CAND-003R2-hair-mass-priority-pass.md
03_Validation/XF/XF5-ISO-01-fish-scale-prevention-isolation-test.md or 05_Evidence/XF/XF5-ISO-01-fish-scale-prevention-evidence.md
```

Optional future records:

```text
04_Benchmark/SRA/SRA-BM-CAND-003ZL2-beach-chair-xf5-reinforced-pass.md
05_Evidence/SRA/SRA-BM-CAND-003-ranking-summary.md
```

Do not migrate R1 as final benchmark.

R1 may be archived or retained as comparison / failure reference.

---

## 5. Classification Summary

| Source Record | Classification | Migration Decision |
|---|---|---|
| SRA-PG-01｜Premium Graphic Recovery | Active Benchmark Candidate | Migrate next as V2 SRA benchmark candidate |
| SRA-PG-02R2｜Shape Dominance Overshoot | Observation Benchmark / Boundary Reference | Migrate as boundary observation benchmark |
| SRA-BM-CAND-003｜Summer Resort Hair / Fabric / XF5 | High-Value Benchmark Family / Requires Decomposition | Do not migrate as one file; split into benchmark / validation / evidence records |
| SRA-BM-CAND-003R1 | Comparison / weak candidate | Do not migrate as final; possible failure reference |
| SRA-BM-CAND-003R2 | Hair mass benchmark candidate | Candidate for separate V2 benchmark |
| SRA-BM-CAND-003R3 | Best current overall benchmark candidate | Candidate for first decomposed V2 benchmark |
| XF5-ISO-01 | Candidate Evidence / Validation | Route to XF validation or evidence, not SRA benchmark body |
| XF7-HS-01A / 01B | Candidate Evidence / Commercial composition note | Route to XF / SRA evidence after audit |

---

## 6. Recommended Migration Sequence

Recommended next controlled migration sequence:

```text
RGA-MIG-005D-5A｜Migrate SRA-PG-01 Benchmark Candidate
RGA-MIG-005D-5B｜Migrate SRA-PG-02R2 Observation Benchmark
RGA-MIG-005D-5C｜Decompose SRA-BM-CAND-003 Benchmark Family
RGA-MIG-005D-5R｜SRA Additional Benchmark Expansion Review
```

---

## 7. Governance Boundaries

Do not:

```text
1. Promote any benchmark to Freeze or Canon.
2. Convert SRA-PG-01 into a VCAVS package.
3. Use SRA-PG-02R2 as an ideal endpoint.
4. Migrate SRA-BM-CAND-003 as one fat benchmark file.
5. Hide provisional scores as validated scores.
6. Put XF5 / XF7 evidence into SRA benchmark body without routing audit.
7. Use Alice-specific findings as universal SRA proof.
```

Required:

```text
1. Preserve SourcePath.
2. Preserve current status.
3. Link related registries.
4. Separate benchmark from validation and evidence.
5. Create legacy mapping after migration.
6. Keep scores clearly provisional.
```

---

## 8. Final Decision

```text
RGA-MIG-005D-5｜SRA Additional Benchmark Expansion Audit
Result: PASS
Status: Register
```

SRA additional benchmark expansion may proceed, but only as controlled migration.

Recommended next item:

```text
RGA-MIG-005D-5A｜Migrate SRA-PG-01 Benchmark Candidate
```
