---
ID: RGA-MIG-004
Title: Wave 2 Migration Plan
Owner: Governance
Stage: Migration
Type: PLAN
Status: Candidate
Version: 0.1
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-003R
  - RGA-MIG-003R-F1
  - RGA-MIG-003R-F2
  - RGA-008
Notes: Wave 2 planning after Wave 1 completion, legacy mapping backfill, and V2 master index update.
---

# RGA-MIG-004｜Wave 2 Migration Plan

## Status

Candidate

## Purpose

Wave 2 Migration defines the next controlled migration wave for VCARepository_V2 after Wave 1 completion.

Wave 2 should focus on complex systems that were intentionally excluded from Wave 1 because they require deeper identity audit, validation separation, benchmark governance, or evidence indexing.

---

## Preconditions

Wave 2 may begin only after the following are true:

```text
1. Wave 1 Review is complete.
2. Wave 1 Legacy Mapping Backfill exists.
3. V2 Master Index exists.
4. RGA-008 Registry Container Architecture is frozen.
5. No uncontrolled bulk migration is performed.
```

Current status:

```text
All preconditions satisfied for Wave 2 planning.
Actual Wave 2 migration requires per-system identity audit first.
```

---

## Wave 2 Candidate Scope

Recommended Wave 2 focus:

```text
1. PGS identity audit and staged migration plan
2. VPB / VPOS identity audit and staged migration plan
3. Benchmark migration architecture
4. Evidence indexing strategy
5. Archive policy refinement
```

Wave 2 should not attempt to migrate all PGS / VPB / VPOS / Benchmark material at once.

---

## Exclusion Rules

Wave 2 must not migrate:

```text
1. Client project material.
2. Unverified candidate theory as Freeze.
3. PGS Canon claims without validation.
4. VPB / VPOS content without identity separation.
5. Visual evidence without metadata.
6. Benchmarks without benchmark ownership and source evidence.
7. Archived or superseded material without archive decision.
```

---

## Wave 2A｜PGS Identity Audit

Goal:

```text
Determine the correct V2 structure for PGS before migration.
```

Audit questions:

```text
1. Is PGS primarily a Foundation system, Governance system, Validation system, or Research system?
2. How should Pattern Field Theory, Presence, Observer Reconstruction, and Validation Program be separated?
3. Which PGS records are Freeze, Register, Candidate, or research-only?
4. What belongs in Registry vs Research vs Validation vs Evidence?
```

Expected output:

```text
RGA-MIG-004A｜PGS Identity Audit
```

Possible future structure:

```text
01_Registry/PGS/
02_Research/PGS/
03_Validation/PGS/
05_Evidence/PGS/
```

Do not perform full PGS migration before identity audit.

---

## Wave 2B｜VPB / VPOS Identity Audit

Goal:

```text
Separate VPB and VPOS identities before migration.
```

Audit questions:

```text
1. VPB = Perception Blueprint or Visual / Perception Blueprint?
2. VPOS = Visual Operating Plan or Visual Operating System / Governance Pack?
3. Does VPB belong primarily to Registry, Research, or Production Protocol?
4. Does VPOS belong to Registry, Governance, or execution planning?
5. How do VPB / VPOS relate to VCA, VCAVS, Character Registry, and PGS?
```

Expected output:

```text
RGA-MIG-004B｜VPB / VPOS Identity Audit
```

Possible future structure:

```text
01_Registry/VPB/
01_Registry/VPOS/
02_Research/VPB/
02_Research/VPOS/
03_Validation/VPB/
03_Validation/VPOS/
```

Do not merge VPB and VPOS without audit.

---

## Wave 2C｜Benchmark Migration Architecture

Goal:

```text
Define how benchmarks should migrate into 04_Benchmark without becoming evidence dumps or registry duplicates.
```

Audit questions:

```text
1. What is a benchmark in V2?
2. How is Benchmark different from Validation?
3. How is Benchmark different from Evidence?
4. Should SRA benchmarks become first benchmark migration pilot?
5. How should benchmark images / outputs be linked to 05_Evidence?
```

Expected output:

```text
RGA-MIG-004C｜Benchmark Migration Architecture
```

Candidate pilot:

```text
SRA-BM family
```

Possible future structure:

```text
04_Benchmark/SRA/
05_Evidence/SRA/
03_Validation/SRA/
```

---

## Wave 2D｜Evidence Indexing Strategy

Goal:

```text
Define how generated images, visual proof, screenshots, comparison sheets, and test outputs should be indexed.
```

Audit questions:

```text
1. What metadata must every evidence record contain?
2. Should images be stored directly, linked, or summarized?
3. How should evidence link to Validation / Benchmark / Registry?
4. How should evidence handle image generation cases from conversations?
5. What is the boundary between Evidence and Report?
```

Expected output:

```text
RGA-MIG-004D｜Evidence Indexing Strategy
```

Possible required fields:

```yaml
ID:
Title:
Owner:
Stage: Evidence
Status:
SourceConversation:
SourceFile:
LinkedRegistry:
LinkedValidation:
LinkedBenchmark:
Notes:
```

---

## Wave 2E｜Archive Policy Refinement

Goal:

```text
Define what goes into 99_Archive and how legacy / superseded / rejected material is preserved without polluting active layers.
```

Audit questions:

```text
1. What qualifies as Deprecated?
2. What qualifies as Superseded?
3. What qualifies as Rejected?
4. What legacy folders should remain active references vs archive material?
5. Should archive entries require SourcePath and SupersededBy fields?
```

Expected output:

```text
RGA-MIG-004E｜Archive Policy Refinement
```

---

## Required Method

Each Wave 2 area must follow:

```text
1. Identity Audit
2. Source Mapping
3. Placement Decision
4. Container / Metadata Design
5. Pilot Migration
6. Review
7. Legacy Mapping Backfill
8. Index Update
```

---

## Success Criteria

Wave 2 is successful if:

```text
1. PGS identity is clarified without false canonization.
2. VPB and VPOS are separated correctly.
3. Benchmark migration has clear rules.
4. Evidence indexing does not become file dumping.
5. Archive policy prevents active-layer pollution.
6. Legacy mappings are maintained.
7. V2 master index is updated after each major step.
```

---

## Recommended Execution Order

```text
RGA-MIG-004A｜PGS Identity Audit
RGA-MIG-004B｜VPB / VPOS Identity Audit
RGA-MIG-004C｜Benchmark Migration Architecture
RGA-MIG-004D｜Evidence Indexing Strategy
RGA-MIG-004E｜Archive Policy Refinement
RGA-MIG-004R｜Wave 2 Review
```

---

## Final Decision

```text
RGA-MIG-004｜Wave 2 Migration Plan
Status: Candidate
```

Wave 2 planning is ready.

Do not begin full Wave 2 migration until the first Wave 2 identity audit is completed.
