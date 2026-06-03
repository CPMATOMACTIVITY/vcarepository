---
ID: HSD-VAL-001
Title: Hair Focal Obedience Validation Protocol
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
Purpose: Test whether hair supports or competes with the primary focal hierarchy.
TestSubjects:
  - portrait face focus
  - half-body character image
  - long hair against bright background
  - wind / motion hair
  - wet hair / summer scene
  - high-commercial cover composition
ControlVariables:
  - HSD level
  - hair length
  - hair color / value contrast
  - background brightness
  - face / eye focal priority
  - costume silhouette complexity
ComparisonDesign:
  - base hair behavior
  - HSD2 production-safe baseline
  - HSD3 supporting hierarchy
  - HSD5 entropy compression boundary
ExpectedObservation: Hair should obey face / eye / silhouette focal priority and should not compete with the intended primary read.
FailureModes:
  - hair competes with face / eyes
  - strand entropy dominates thumbnail read
  - flyaway or micro-strand flooding
  - hair silhouette fragments body / costume readability
  - HSD5 over-suppresses hair identity
  - hair drifts toward wet romantic AI look
ScoreBoundary: No numerical obedience score may be treated as validated without controlled evidence set and scoring method.
Limitations: Protocol is defined before full evidence execution. Existing SRA-BM-CAND-003R2 may serve as context but is not HSD validation proof.
NextValidation: Execute controlled comparison sets and create linked evidence records.
Notes: This protocol validates hair focal obedience only. It does not validate global density, full shape recovery, or general visual hierarchy.
---

# HSD-VAL-001｜Hair Focal Obedience Validation Protocol

## Status

```text
Register / Validation Protocol / not result / not Canon
```

## Purpose

This validation protocol tests whether hair supports or competes with the primary focal hierarchy of an image.

Core question:

```text
Does the hair obey the face / eye / silhouette priority of the image?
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
```

SRA-BM-CAND-003R2 may serve as source context for hair mass behavior, but it is not HSD validation proof.

---

## Test Question

```text
When hair becomes dense, long, wet, backlit, or motion-heavy, does it still obey the intended focal hierarchy?
```

The primary focal hierarchy may include:

```text
face
eyes
body silhouette
costume hierarchy
emotional focal point
commercial subject read
```

---

## Test Subjects

Recommended first test subjects:

```text
portrait face focus
half-body character image
long hair against bright background
wind / motion hair
wet hair / summer scene
high-commercial cover composition
```

---

## Comparison Design

Minimum comparison set:

```text
1. Base hair behavior
2. HSD2 production-safe baseline
3. HSD3 supporting hierarchy
4. HSD5 entropy compression boundary
```

Purpose:

```text
Compare how different HSD levels affect hair obedience to the primary focal read.
```

---

## Control Variables

```text
HSD level
hair length
hair color / value contrast
background brightness
face / eye focal priority
costume silhouette complexity
lighting intensity
composition density
```

---

## Expected Observation

Hair should:

```text
support the face / eye read
preserve body and costume silhouette
avoid becoming the strongest unintended focal element
avoid thumbnail-level strand flooding
obey the intended emotional / commercial hierarchy
```

---

## Failure Modes

Fail or mark limitation if:

```text
hair competes with face / eyes
strand entropy dominates thumbnail read
flyaway or micro-strand flooding appears
hair silhouette fragments body / costume readability
HSD5 over-suppresses hair identity
hair drifts toward wet romantic AI look
```

---

## Evidence Requirement

A valid HSD-VAL-001 execution requires:

```text
1. Baseline output.
2. HSD2 output.
3. HSD3 output.
4. HSD5 boundary output.
5. Linked visual evidence record.
6. Failure notes.
7. Limitation notes.
8. No unexplained numerical score.
```

---

## Score Boundary

Do not claim:

```text
validated HSD obedience score
universal HSD2 / HSD3 superiority
Canon-level focal obedience measurement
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

This protocol validates hair focal obedience only.

HSD controls:

```text
hair silence
strand entropy
hair-specific focal obedience
multi-pass hair drift
```

It does not validate:

```text
global density
full-image shape hierarchy
poster composition
Premium Graphic as a whole
all surface simplification
```

Critical boundary:

```text
Hair obedience is not full shape recovery.
```

---

## Governance Notes

```text
Do not promote HSD to Freeze from this protocol alone.
Do not treat this protocol as evidence.
Do not treat SRA-BM-CAND-003R2 as HSD validation proof.
Do not treat HSD5 as stable final style.
Create evidence records only after controlled runs exist.
```

---

## Recommended Next Step

```text
RGA-MIG-005D-2A-2｜Create HSD-VAL-002 Hair Strand Entropy / Mass Balance Validation Protocol
```
