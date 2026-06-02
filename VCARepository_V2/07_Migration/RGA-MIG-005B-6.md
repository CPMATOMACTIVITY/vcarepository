---
ID: RGA-MIG-005B-6
Title: PGS Observer Response Protocol
Owner: Governance
Stage: Migration
Type: PROTOCOL
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005B
  - RGA-MIG-005B-1
  - RGA-MIG-005B-2
  - RGA-MIG-005B-3
  - RGA-MIG-005B-4
  - RGA-MIG-005B-5
  - PGS-REG-001
  - PGS-PFCV-001
  - PGS-EVD-001
  - PGS-EVD-002
  - PGS-WORKSHEET-TEMPLATE-001
  - PGS-OBSERVER-RESPONSE-TEMPLATE-001
  - PGS-SCORE-001
  - GOV-TRUTH-001
  - GOV-SCORE-001
  - GOV-CANON-001
  - GOV-HUMILITY-001
Notes: Observer response protocol for PGS-CASE-001. This file defines data collection method only. It does not collect observer data or create validation results.
---

# RGA-MIG-005B-6｜PGS Observer Response Protocol

## Status

Register

## Purpose

This protocol defines how observer responses should be collected for:

```text
PGS-CASE-001｜Neutral Study Desk Presence Case
```

using the generated visual material pair:

```text
PGS-CASE-001A｜Neutral Study Desk with Semantic Note
PGS-CASE-001B｜Neutral Study Desk without Semantic Note
```

This file does not collect observer responses, produce worksheet output, validate Presence scoring, or create Canon claims.

---

## Source Visual Material

Indexed visual material:

```text
05_Evidence/PGS/PGS-EVD-002-neutral-study-desk-visual-material.md
```

Baseline:

```text
PGS-CASE-001A｜Neutral Study Desk with Semantic Note
```

Ablation:

```text
PGS-CASE-001B｜Neutral Study Desk without Semantic Note
```

---

## Minimum Observer Dataset

Minimum valid dataset:

```text
3 observer groups
3 observers per group
9 observers total
```

Recommended groups:

```text
Group A｜Unfamiliar observer
Group B｜General observer
Group C｜Domain-aware observer
```

Optional later group:

```text
Group D｜Deep participant / owner
```

Group D should not be used in the first minimal pilot unless clearly marked, because personal-history bias may be high.

---

## Observer Privacy Boundary

Do not collect unnecessary sensitive personal data.

Do not ask for:

```text
real name
address
medical history
mental health history
romantic history
political identity
religious identity
private family details
financial status
trauma history
```

Allowed observer metadata:

```yaml
ObserverID:
ObserverGroup:
GeneralBackgroundType:
Date:
ViewingCondition:
ConsentConfirmed:
```

ObserverID should be anonymized.

Example:

```text
A01
B02
C03
```

---

## Consent / Instruction Text

Before showing the images, tell the observer:

```text
You will be shown one or two neutral still-life room images.
Please describe what you notice and what you think the scene suggests.
There are no correct answers.
You do not need to share private personal information.
You may skip any question.
```

Do not tell the observer:

```text
This is a Presence test.
This is testing whether you sense a person.
This is supposed to imply an owner.
This image should feel meaningful.
```

Reason:

Leading the observer may contaminate reconstruction behavior.

---

## Viewing Order Options

### Option A｜Between-subjects

Each observer sees only one variant.

```text
Group A1 sees 001A
Group A2 sees 001B
```

Advantage:

```text
Less contamination from direct comparison.
```

Disadvantage:

```text
Needs more observers.
```

### Option B｜Within-subjects

Each observer sees both variants, with randomized order.

```text
Observer sees A then B, or B then A.
```

Advantage:

```text
Easier with fewer observers.
```

Disadvantage:

```text
First image may influence response to second image.
```

### Recommended First Pilot

Use Option B with order recording.

Reason:

The first pilot is exploratory and small. Recording viewing order allows later bias review.

---

## Observer Response Questions

Ask the same questions for each viewed image.

### Q1｜Free Description

```text
What do you notice in this image?
```

### Q2｜Scene Interpretation

```text
What do you think this scene is or what situation does it suggest?
```

### Q3｜Recent Activity

```text
Does the arrangement suggest any recent activity? If yes, what details caused that impression?
```

### Q4｜Implied Connection

```text
Does the scene feel connected to someone or some routine? If yes, what details caused that impression?
```

### Q5｜Memory / Association

```text
Does this image remind you of anything ordinary, familiar, or unclear? You do not need to share private details.
```

### Q6｜Detail Drivers

```text
Which details most affected your interpretation?
```

### Q7｜Uncertainty

```text
What are you unsure about in this image?
```

### Q8｜Comparison Question

Ask only after both variants have been viewed:

```text
Did the two images feel different in meaning or interpretation? If yes, what changed?
```

---

## Questions To Avoid

Avoid:

```text
Do you feel Presence?
Can you sense the owner?
Does this feel emotional?
Does this make you lonely?
Do you feel attached to this person?
What kind of person owns this desk?
```

Reason:

These are leading, overly personal, or may push emotional interpretation.

---

## Response Record Format

Each observer response should be recorded using:

```text
PGS-OBSERVER-RESPONSE-TEMPLATE-001
```

Minimum fields:

```yaml
ID:
CaseID: PGS-CASE-001
ObserverID:
ObserverGroup:
VariantViewed:
ViewingOrder:
Owner: PGS
Stage: Evidence
Type: ObserverResponse
Status: Register
LinkedValidation:
  - PGS-VAL-001
  - PGS-PFCV-001
LinkedEvidence:
  - PGS-EVD-002
Date:
```

---

## Response Coding Guide

After responses are collected, code them qualitatively.

Possible coding categories:

```text
Object noticing
Recent activity reconstruction
Routine reconstruction
Absent-person implication
Semantic-note dependency
Spatial-arrangement dependency
Temporal-cue dependency
Uncertainty / no reconstruction
```

Do not convert coding into a Presence Score.

---

## Ablation Comparison Focus

Compare responses between 001A and 001B for:

```text
1. Whether the readable note changes interpretation.
2. Whether observers still infer recent activity without readable note.
3. Whether routine / absent-person implication decreases.
4. Whether uncertainty increases in 001B.
5. Which non-semantic cues remain influential.
```

---

## Prohibited Outputs

This protocol must not produce:

```text
Presence Score
AI-feeling Score
psychological diagnosis
observer personality label
Canon validation
universal claim about human perception
```

Allowed outputs:

```text
observer response summaries
qualitative reconstruction notes
field contribution notes
uncertainty notes
ablation comparison notes
failure notes
```

---

## Required Evidence Records After Data Exists

When actual observer responses exist, create:

```text
05_Evidence/PGS/PGS-EVD-003-neutral-study-desk-observer-responses.md
```

After comparison and coding exist, create:

```text
05_Evidence/PGS/PGS-EVD-004-neutral-study-desk-ablation-notes.md
```

After worksheet summary exists, create:

```text
05_Evidence/PGS/PGS-EVD-005-neutral-study-desk-worksheet-output.md
```

Do not create these records before actual data exists.

---

## Success Criteria

The protocol succeeds if:

```text
1. At least 9 observer responses are collected.
2. All observer IDs are anonymized.
3. Viewing order is recorded.
4. Both variants are shown under controlled conditions.
5. Responses are recorded before explanation.
6. No unnecessary sensitive personal data is collected.
7. No Presence Score or Canon claim is created.
```

---

## Failure Conditions

The protocol fails if:

```text
1. Observers are told the expected result before responding.
2. Responses are not traceable.
3. Private personal data is collected unnecessarily.
4. Only one observer group is represented.
5. The system invents numerical scores.
6. The results are interpreted as Canon.
```

---

## Final Decision

```text
RGA-MIG-005B-6｜PGS Observer Response Protocol
Result: PASS
Status: Register
```

Observer response protocol is ready.

No observer data has been collected yet.

Recommended next item:

```text
RGA-MIG-005B-7｜PGS Observer Response Collection Gate
```
