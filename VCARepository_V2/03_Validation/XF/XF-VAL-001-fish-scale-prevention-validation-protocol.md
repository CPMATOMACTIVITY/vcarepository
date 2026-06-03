---
ID: XF-VAL-001
Title: Fish Scale Prevention Validation Protocol
Owner: XF
Stage: Validation
Type: Protocol
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
LinkedRegistry:
  - XF-REG-001
LinkedEvidence:
  - XF5-ISO-01
LinkedBenchmark:
  - SRA-BM-CAND-003R3
Purpose: Test whether XF5 reduces fish-scale / mesh / triangle micro-pattern artifacts across multiple material contexts.
TestSubjects:
  - transparent fabric
  - water reflection
  - armor surface
  - mecha shell
  - long hair overlap
  - background sparkle / bokeh
ControlVariables:
  - XF5 on/off
  - Fabric Shape Priority on/off
  - Hair Mass Priority on/off
  - Background Frequency Collapse on/off
ComparisonDesign:
  - Base version without XF5
  - XF5-only version
  - XF5 + Shape/Fabric control version
ExpectedObservation: XF5 should reduce fish-scale / mesh / triangle micro-patterns, but may require shape/fabric controls for stable high-risk scenes.
FailureModes:
  - fish-scale texture remains
  - mesh / triangle pattern rebounds
  - surface becomes plastic or dead
  - frequency reduction damages material readability
  - effect depends entirely on non-XF controls
ScoreBoundary: No numerical effectiveness score may be treated as validated without controlled evidence set.
Limitations: Protocol is defined before full evidence execution. Existing 40–50% XF5 estimate remains provisional.
NextValidation: Execute controlled comparison sets and create linked evidence records.
Notes: This protocol validates fish-scale prevention boundaries only. It does not validate shape recovery.
---

# XF-VAL-001｜Fish Scale Prevention Validation Protocol

## Status

```text
Register / Validation Protocol / not result / not Canon
```

## Purpose

This validation protocol tests whether XF5 reduces fish-scale, mesh, and triangle micro-pattern artifacts across multiple material contexts.

It converts the provisional XF5-ISO-01 evidence finding into a formal test structure.

This record is a protocol only.

It does not contain validation results.

---

## Source Evidence

Linked evidence:

```text
XF5-ISO-01｜Fish Scale Prevention Isolation Evidence
```

Source finding:

```text
XF5 has independent effect, but only partial.
Estimated effectiveness: 40–50%.
```

Boundary:

```text
40–50% remains a provisional observation estimate.
```

It is not a validated measurement.

---

## Test Question

```text
Does XF5 reduce fish-scale / mesh / triangle micro-pattern artifacts independently, and under what conditions does it fail?
```

---

## Test Subjects

Recommended first test subjects:

```text
transparent fabric
water reflection
armor surface
mecha shell
long hair overlap
background sparkle / bokeh
```

---

## Comparison Design

Minimum comparison set:

```text
1. Base version without XF5
2. XF5-only version
3. XF5 + Shape/Fabric control version
```

Optional expanded comparison:

```text
4. Shape/Fabric control only
5. XF5 + Hair Mass Priority
6. XF5 + Background Frequency Collapse
```

---

## Control Variables

```text
XF5 on/off
Fabric Shape Priority on/off
Hair Mass Priority on/off
Background Frequency Collapse on/off
material type
lighting condition
composition density
surface transparency
```

---

## Expected Observation

XF5 is expected to reduce fish-scale / mesh / triangle micro-pattern artifacts.

However, high-risk scenes may require combination with:

```text
Fabric Shape Priority
Hair Mass Priority
Background Frequency Collapse
```

---

## Failure Modes

Fail or mark limitation if:

```text
fish-scale texture remains
mesh / triangle pattern rebounds
surface becomes plastic or dead
frequency reduction damages material readability
effect depends entirely on non-XF controls
visual quality improves but artifact is not actually reduced
```

---

## Evidence Requirement

A valid XF-VAL-001 execution requires:

```text
1. At least one baseline output.
2. At least one XF5-only output.
3. At least one XF5 + shape/fabric-control output.
4. Linked visual evidence record.
5. Failure notes.
6. Limitation notes.
7. No unexplained numerical score.
```

---

## Score Boundary

Do not claim:

```text
validated XF5 score
universal fish-scale prevention
Canon effectiveness
formal percentage reduction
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

This protocol validates fish-scale prevention behavior only.

It does not validate:

```text
shape hierarchy recovery
hair mass reconstruction
SRA identity preservation
character fidelity
commercial quality
```

Critical boundary:

```text
Frequency / artifact reduction is not equivalent to shape recovery.
```

---

## Governance Notes

```text
Do not promote XF5 to Freeze from this protocol alone.
Do not treat this protocol as evidence.
Do not treat existing XF5-ISO-01 estimate as validated score.
Do not use SRA-BM-CAND-003R3 as sole proof of XF5.
Create evidence records only after controlled runs exist.
```

---

## Recommended Next Step

```text
RGA-MIG-005D-1A-2｜Create XF-VAL-002 Frequency Compression vs Shape Recovery Validation Protocol
```
