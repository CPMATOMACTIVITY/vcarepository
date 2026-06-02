---
ID: RGA-MIG-005A
Title: SRA Visual Evidence Pilot
Owner: Governance
Stage: Migration
Type: PILOT
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-005
  - RGA-MIG-004D
  - RGA-MIG-004C-1
  - SRA-REG-001
  - SRA-BM-CAND-002A
  - SRA-PG-02
  - GOV-SCORE-001
  - GOV-CANON-001
Notes: First non-PGS evidence pilot scope for SRA. This file creates an evidence index plan, not a completed visual test result.
---

# RGA-MIG-005A｜SRA Visual Evidence Pilot

## Status

Register

## Purpose

This pilot defines the first non-PGS visual evidence indexing workflow for VCARepository_V2.

The goal is to test whether SRA visual outputs can be stored in `05_Evidence/SRA/` as metadata-linked evidence records rather than being placed inside benchmark, registry, or validation files.

---

## Evidence Pilot Boundary

This pilot does not claim that a new visual test has been completed.

This pilot does not create a validated SRA score.

This pilot does not promote any benchmark to Freeze or Canon.

This pilot creates the structure for the first SRA visual evidence record.

---

## Candidate Evidence Target

Recommended first evidence target:

```text
SRA-BM-CAND-002A｜Cinema Beach Walk Hair Shape Priority
```

Alternative target:

```text
SRA-PG-02｜Daylight Shape Recovery
```

Reason:

SRA-BM-CAND-002A already has a clear benchmark function, status, risk list, and promotion requirements. It is suitable for testing whether visual evidence can link to benchmark claims without becoming a benchmark itself.

---

## Required Evidence Links

The first SRA evidence record should link to:

```yaml
LinkedRegistry:
  - SRA-REG-001
LinkedBenchmark:
  - SRA-BM-CAND-002A
LinkedValidation:
  - optional future SRA validation protocol
LinkedEvidence:
  - none yet
```

---

## Proposed Evidence Destination

```text
VCARepository_V2/05_Evidence/SRA/SRA-EVD-001-cinema-beach-walk-hair-shape-priority.md
```

---

## Required Metadata

The evidence record should include:

```yaml
ID: SRA-EVD-001
Title: Cinema Beach Walk Hair Shape Priority Visual Evidence
Owner: SRA
Stage: Evidence
Type: VisualProof
Status: Register
Version:
Created:
LastUpdated:
SourceConversation:
SourceFile:
SourcePath:
LinkedRegistry:
LinkedResearch:
LinkedValidation:
LinkedBenchmark:
LinkedReport:
EvidenceType:
Summary:
UncertaintyNotes:
Limitations:
NextValidation:
Notes:
```

Optional visual-output metadata:

```yaml
ImageRef:
OutputRef:
PromptRef:
RunID:
SeedOrLatent:
ComparisonSet:
FailureMode:
ArchiveDecision:
```

---

## Evidence Evaluation Focus

The SRA visual evidence record should observe:

```text
1. Whether hair reads first as mass / shape before strands.
2. Whether face and shoulder line regain visual priority.
3. Whether AI hair-strand contamination is reduced.
4. Whether cinema presence improves without losing anime appeal.
5. Whether wedding latent drift remains controlled.
6. Whether hand / limb artifacts remain acceptable.
```

---

## Not Allowed

The evidence record must not:

```text
1. Store raw image output without metadata.
2. Claim SRA benchmark success without visual evidence.
3. Treat provisional scores as validated scoring.
4. Promote benchmark status.
5. Redefine SRA.
6. Become a long prompt bank.
7. Replace benchmark or validation records.
```

---

## Minimal Valid Evidence Record

A minimal first SRA visual evidence record requires:

```text
1. One source image or generated output reference.
2. Linked benchmark ID.
3. Linked registry ID.
4. Observed success / failure notes.
5. Limitation notes.
6. Next validation step.
```

---

## Recommended Execution Step

Next item:

```text
RGA-MIG-005A-1｜Create SRA-EVD-001 Evidence Record
```

Only execute this after an actual visual output source is identified or generated.

---

## Final Decision

```text
RGA-MIG-005A｜SRA Visual Evidence Pilot
Result: PASS
Status: Register
```

SRA visual evidence pilot structure is ready.

Do not create `SRA-EVD-001` until there is an actual visual output or evidence source to reference.
