---
ID: XF-VAL-002
Title: Frequency Compression vs Shape Recovery Validation Protocol
Owner: XF
Stage: Validation
Type: Protocol
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
LinkedRegistry:
  - XF-REG-001
  - SRA-REG-001
LinkedEvidence:
  - XF7-HS-01
LinkedBenchmark:
  - SRA-BM-CAND-003R2
  - SRA-BM-CAND-003R3
Purpose: Test the difference between reducing visual frequency density and rebuilding shape hierarchy.
TestSubjects:
  - long anime hair
  - transparent fabric folds
  - water sparkle
  - armor detail
  - mecha panel lines
  - background foliage / crowd detail
ControlVariables:
  - XF7 on/off
  - explicit shape-control on/off
  - Hair Mass Priority on/off
  - Fabric Shape Priority on/off
  - density level
  - subject material type
ComparisonDesign:
  - Base high-frequency version
  - XF7-only frequency compression version
  - Shape-control-only version
  - XF7 + shape-control version
ExpectedObservation: XF7 may reduce visual frequency density, but should not be assumed to rebuild shape hierarchy unless evidence shows mass / form reconstruction beyond frequency reduction.
FailureModes:
  - frequency decreases but shape remains fragmented
  - strand count reduces but hair mass does not form
  - details are suppressed but silhouette is not improved
  - output becomes dead / over-cleaned
  - shape-control result is falsely attributed to XF7
ScoreBoundary: No numerical effectiveness score may be treated as validated without controlled evidence set and scoring method.
Limitations: Protocol is defined before full evidence execution. Existing XF7-HS-01 finding remains provisional.
NextValidation: Execute controlled comparison sets and create linked evidence records.
Notes: This protocol validates the boundary between frequency compression and shape recovery. It does not prove XF7 is a shape generator.
---

# XF-VAL-002｜Frequency Compression vs Shape Recovery Validation Protocol

## Status

```text
Register / Validation Protocol / not result / not Canon
```

## Purpose

This validation protocol tests the difference between:

```text
frequency compression
```

and:

```text
shape recovery
```

It converts the XF7-HS-01 boundary finding into a formal test structure.

This record is a protocol only.

It does not contain validation results.

---

## Source Evidence

Linked evidence:

```text
XF7-HS-01｜Strong Frequency Suppression + Hair Shape Evidence
```

Source finding:

```text
XF7 compresses frequency density but does not automatically rebuild shape hierarchy.
```

Important distinction:

```text
100 strands → 60 strands
is not the same as
100 strands → 5 hair masses
```

---

## Test Question

```text
Does XF7 only reduce density, or can it support shape recovery when paired with shape-control systems?
```

---

## Test Subjects

Recommended first test subjects:

```text
long anime hair
transparent fabric folds
water sparkle
armor detail
mecha panel lines
background foliage / crowd detail
```

---

## Comparison Design

Minimum comparison set:

```text
1. Base high-frequency version
2. XF7-only frequency compression version
3. Shape-control-only version
4. XF7 + shape-control version
```

The purpose is to isolate whether improvement comes from frequency compression, shape control, or their combination.

---

## Control Variables

```text
XF7 on/off
explicit shape-control on/off
Hair Mass Priority on/off
Fabric Shape Priority on/off
density level
subject material type
lighting condition
composition density
```

---

## Expected Observation

XF7 may reduce visual frequency density.

However, XF7 should not be assumed to rebuild shape hierarchy unless evidence shows:

```text
mass reconstruction
form grouping
silhouette improvement
hierarchy restoration
```

beyond simple frequency reduction.

---

## Failure Modes

Fail or mark limitation if:

```text
frequency decreases but shape remains fragmented
strand count reduces but hair mass does not form
details are suppressed but silhouette is not improved
output becomes dead / over-cleaned
shape-control result is falsely attributed to XF7
```

---

## Evidence Requirement

A valid XF-VAL-002 execution requires:

```text
1. Base high-frequency output.
2. XF7-only output.
3. Shape-control-only output.
4. XF7 + shape-control output.
5. Linked visual evidence record.
6. Failure notes.
7. Limitation notes.
8. No unexplained numerical score.
```

---

## Score Boundary

Do not claim:

```text
validated XF7 score
universal frequency compression success
shape recovery by XF7 alone
Canon effectiveness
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

## XF / SRA Boundary

This protocol validates the boundary between frequency compression and shape recovery.

XF may help with:

```text
frequency density reduction
micro-detail suppression
visual noise reduction
```

SRA / shape-control systems remain responsible for:

```text
shape hierarchy
mass reconstruction
form readability
visual structure restoration
```

Critical boundary:

```text
Frequency reduction is not equivalent to shape recovery.
```

---

## Governance Notes

```text
Do not promote XF7 to Freeze from this protocol alone.
Do not treat this protocol as evidence.
Do not treat XF7-HS-01 as validated score.
Do not claim XF7 is a shape generator without evidence.
Create evidence records only after controlled runs exist.
```

---

## Recommended Next Step

```text
RGA-MIG-005D-1B｜XF Evidence Index Review
```
