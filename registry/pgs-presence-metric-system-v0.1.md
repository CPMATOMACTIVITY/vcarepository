# PMS-00001｜Presence Metric System v0.1

Status: Register / Prototype Freeze / not Canon
Date: 2026-05-31
System: PGS / Presence Measurement Research
Related Records:
- `systems/pgs-definition.md`
- `registry/research-hypothesis.md`
- `tests/pgs/PGS-03-external-cognitive-verification-framework.md`

---

## Purpose

PMS v0.1 is introduced as a response to the previous PGS scoring problem.

The previous problem was not that Presence can never be measured. The problem was that earlier scores were presented without a transparent calculation method, metric decomposition, observer protocol, repeatability standard, or validation evidence.

This record establishes PMS v0.1 as a prototype measurement framework only.

It does not validate Presence as a final numeric object.

---

## Governance Position

```text
Unmethoded score = invalid
Transparent prototype score = allowed for testing
Validated score = not yet achieved
```

PMS v0.1 may be used to design tests, compare hypotheses, and structure observer validation.

It must not be used as Canon, proof, final certification, or scientific measurement until external validation is completed.

---

## Scoring Problem Correction

Previous rejected / downgraded pattern:

```text
Presence = 87
AI Feeling = 72
```

Reason for rejection:

- no calculation method
- no metric breakdown
- no observer protocol
- no repeatability evidence
- no external validation
- false precision risk

PMS v0.1 correction:

```text
Presence Score Prototype
=
weighted metric decomposition
+
explicit observer-facing validation requirement
+
retest requirement
```

---

## PMS v0.1 Metrics

| Metric ID | Name | Working Meaning | Prototype Weight |
|---|---|---|---:|
| RC | Residual Cognition | Whether the observer mentally continues the existence beyond the image. | 30% |
| ER | Emotional Readability Balance | Whether the emotion remains partially unresolved rather than over-explained. | 20% |
| HC | Humanity Compression | Whether believable human incompleteness remains. | 20% |
| DP | Density Pressure Stability | Whether visual density supports presence instead of collapsing readability. | 15% |
| MR | Memory Residue | Whether the image lingers in memory after viewing. | 15% |

---

## Prototype Formula

```text
PS v0.1
=
RC × 0.30
+ ER × 0.20
+ HC × 0.20
+ DP × 0.15
+ MR × 0.15
```

Each component must be scored through a defined observation protocol. Scores without protocol are invalid.

---

## Required Revalidation

All PMS scores created before external validation must be treated as provisional.

The following must be revalidated:

- any Presence Score assigned in conversation
- any archetype ranking based on PMS v0.1
- any claim that one image has higher Presence than another
- any claim that a metric weight is stable
- any claim that Presence is cross-observer consistent

---

## External Validation Requirement

PMS v0.1 requires:

1. Blind observer testing
2. A/B comparison tests
3. Memory residue delay test
4. Residual cognition interview
5. Cross-observer consistency check
6. Documentation of observer variance

Until these are performed, PMS remains prototype only.

---

## Relationship to RH-PGS-00006

This record does not reject `RH-PGS-00006｜Direct Presence Measurement Caution`.

It refines it:

```text
Do not use unmethoded direct Presence scores.
Prototype scoring is allowed only when metric method, weights, validation protocol, and uncertainty are explicitly recorded.
```

---

## Boundary

PMS v0.1 is not:

- Canon
- final measurement system
- certified scoring system
- proof of Presence as objective quantity
- replacement for observer testing
- replacement for Pattern Field / Observer Reconstruction validation

PMS v0.1 is:

- prototype scoring framework
- validation design tool
- audit structure for future Presence measurement
- correction to the previous unmethoded scoring problem

---

## Freeze / Canon Rule

PMS v0.1 may be preserved as a Prototype Freeze baseline.

Promotion beyond Prototype Freeze requires:

```text
Prototype scoring
↓
External observer validation
↓
Cross-observer stability check
↓
Audit
↓
Freeze / Canon decision
```

---

## Current Decision

Register PMS v0.1 as the first method-based Presence scoring prototype.

Do not treat any existing PMS score as validated.

All scores must be re-tested under `PGS-03｜External Cognitive Verification Framework`.
