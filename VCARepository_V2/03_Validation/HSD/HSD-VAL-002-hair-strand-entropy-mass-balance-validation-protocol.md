---
ID: HSD-VAL-002
Title: Hair Strand Entropy / Mass Balance Validation Protocol
Owner: HSD
Stage: Validation
Type: Protocol
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
LinkedRegistry:
  - HSD-REG-001
  - HSD-BND-001
LinkedEvidence:
LinkedBenchmark:
  - SRA-BM-CAND-003R2
  - XF7-HS-01
Purpose: Test whether hair can move from strand entropy toward readable mass balance without losing anime identity or hairstyle recognition.
TestSubjects:
  - long silver anime hair
  - black hair in low-key lighting
  - wet hair
  - backlit hair
  - hair over transparent fabric
  - hair crossing costume edges
ControlVariables:
  - strand entropy level
  - hair mass priority
  - hero-strand-only rendering
  - HSD level
  - lighting contrast
  - background frequency
  - costume edge complexity
ComparisonDesign:
  - strand-flood baseline
  - mass-priority version
  - hero-strand-only version
  - HSD5 entropy-compression version
ExpectedObservation: Hair should reduce strand flooding and form readable mass groups while preserving hairstyle identity, anime appeal, and focal hierarchy.
FailureModes:
  - strand flood remains
  - hair mass becomes dead block
  - hairstyle identity is lost
  - hero strand disappears completely
  - HSD5 over-compresses hair appeal
  - frequency decreases but mass grouping does not form
ScoreBoundary: No numerical entropy or mass-balance score may be treated as validated without controlled evidence set and scoring method.
Limitations: Protocol is defined before full evidence execution. SRA-BM-CAND-003R2 and XF7-HS-01 are context, not validation proof.
NextValidation: Execute controlled comparison sets and create linked HSD evidence records.
Notes: This protocol validates hair strand entropy and mass balance only. It does not validate global density or full-image shape recovery.
---

# HSD-VAL-002｜Hair Strand Entropy / Mass Balance Validation Protocol

## Status

```text
Register / Validation Protocol / not result / not Canon
```

## Purpose

This validation protocol tests whether hair can move from strand entropy toward readable mass balance without losing anime identity or hairstyle recognition.

Core question:

```text
Can hair reduce strand flooding while preserving hairstyle identity and commercial anime appeal?
```

This record is a protocol only.

It does not contain validation results.

---

## Source Context

Linked context:

```text
HSD-REG-001｜Hair Silence Density System Registry Entry
HSD-BND-001｜HSD Boundary
SRA-BM-CAND-003R2｜Hair Mass Priority Pass
XF7-HS-01｜Strong Frequency Suppression + Hair Shape Evidence
```

SRA-BM-CAND-003R2 may serve as source context for Hair Mass Priority.

XF7-HS-01 may serve as boundary context showing that frequency compression alone is not shape or mass reconstruction.

Neither is HSD validation proof.

---

## Test Question

```text
When hair strand entropy is reduced, does the result become readable hair mass, or merely fewer chaotic strands?
```

The protocol tests the difference between:

```text
strand count reduction
```

and:

```text
mass balance / hairstyle readability
```

---

## Test Subjects

Recommended first test subjects:

```text
long silver anime hair
black hair in low-key lighting
wet hair
backlit hair
hair over transparent fabric
hair crossing costume edges
```

---

## Comparison Design

Minimum comparison set:

```text
1. Strand-flood baseline
2. Mass-priority version
3. Hero-strand-only version
4. HSD5 entropy-compression version
```

Purpose:

```text
Compare whether each control reduces entropy while preserving readable hairstyle mass and focal hierarchy.
```

---

## Control Variables

```text
strand entropy level
hair mass priority
hero-strand-only rendering
HSD level
lighting contrast
background frequency
costume edge complexity
hair color / value contrast
```

---

## Expected Observation

Hair should:

```text
reduce uncontrolled micro-strands
form readable large / medium hair masses
preserve hairstyle identity
retain selected hero strands when needed
support face / eye / silhouette priority
avoid becoming a dead block
```

---

## Failure Modes

Fail or mark limitation if:

```text
strand flood remains
hair mass becomes a dead block
hairstyle identity is lost
hero strand disappears completely
HSD5 over-compresses hair appeal
frequency decreases but mass grouping does not form
hair becomes less noisy but still competes with the face
```

---

## Evidence Requirement

A valid HSD-VAL-002 execution requires:

```text
1. Strand-flood baseline output.
2. Mass-priority output.
3. Hero-strand-only output.
4. HSD5 entropy-compression output.
5. Linked visual evidence record.
6. Failure notes.
7. Limitation notes.
8. No unexplained numerical score.
```

---

## Score Boundary

Do not claim:

```text
validated hair entropy score
validated hair mass score
universal HSD level ranking
Canon-level hair mass balance measurement
formal percentage improvement
```

unless a controlled evidence set and scoring method exist.

Allowed:

```text
provisional observation
candidate validation result
comparison-based limitation
failure-mode note
```

---

## HSD / XF / SRA Boundary

This protocol validates hair strand entropy and mass balance only.

HSD controls:

```text
hair-specific entropy
hair silence
mass / strand obedience
focal support
```

It does not validate:

```text
global density
full-image shape hierarchy
all surface simplification
commercial quality as a whole
```

Critical boundary:

```text
Fewer strands are not automatically better hair mass.
Frequency compression is not hair mass balance.
```

---

## Governance Notes

```text
Do not promote HSD to Freeze from this protocol alone.
Do not treat this protocol as evidence.
Do not treat SRA-BM-CAND-003R2 as HSD validation proof.
Do not treat XF7 frequency compression as HSD success.
Do not treat HSD5 as stable final style.
Create evidence records only after controlled runs exist.
```

---

## Recommended Next Step

```text
RGA-MIG-005D-2A-2｜Create HSD-VAL-002 Hair Strand Entropy / Mass Balance Validation Protocol
```
