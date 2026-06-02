---
ID: PGS-EVD-003
Title: Neutral Study Desk Observer Responses
Owner: PGS
Stage: Evidence
Type: ObserverResponseCollection
Status: Pending Observer Data
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
SourceConversation: VCA 工作區 0601 / PGS neutral study desk observer response preparation
SourceFile:
SourcePath:
RepositoryAsset:
  - VCARepository_V2/05_Evidence/PGS/file_00000000c5f472098c2ace234e80c918.png
  - VCARepository_V2/05_Evidence/PGS/file_00000000fed47209806728945bf12427.png
LinkedRegistry:
  - PGS-REG-001
LinkedResearch:
  - PGS-PFC-001
  - PGS-OR-001
LinkedValidation:
  - PGS-VAL-001
  - PGS-VAL-002
  - PGS-PFCV-001
  - PGS-ECV-001
  - PGS-SCORE-001
LinkedBenchmark:
LinkedReport:
  - RGA-MIG-005B
  - RGA-MIG-005B-1
  - RGA-MIG-005B-2
  - RGA-MIG-005B-3
  - RGA-MIG-005B-4
  - RGA-MIG-005B-5
LinkedEvidence:
  - PGS-EVD-002
EvidenceType: ObserverResponseGate
Summary: Preparation record for collecting observer responses to PGS-CASE-001A and PGS-CASE-001B. No observer responses have been collected yet.
UncertaintyNotes: This is a response collection gate, not completed evidence. No reconstruction finding can be claimed until actual observer responses exist.
Limitations: No observer data, no worksheet output, no ablation result, no delayed recall, and no validated scoring.
NextValidation: Collect written responses from at least 3 observer groups with 3 observers per group, then update or replace this gate with actual response evidence.
Notes: Do not treat this record as observer evidence until actual responses are inserted with metadata.
---

# PGS-EVD-003｜Neutral Study Desk Observer Responses

## Status

Pending Observer Data

## Purpose

This record prepares the collection structure for observer responses to:

```text
PGS-CASE-001｜Neutral Study Desk Presence Case
```

It links the visual material pair already indexed in:

```text
PGS-EVD-002｜Neutral Study Desk Visual Material
```

This file does not contain actual observer responses yet.

---

## Visual Materials Under Test

### PGS-CASE-001A｜Baseline

```text
Neutral Study Desk with Semantic Note
```

Image asset:

```text
VCARepository_V2/05_Evidence/PGS/file_00000000c5f472098c2ace234e80c918.png
```

Key condition:

```text
Small note near the notebook reads "Back at 7".
```

---

### PGS-CASE-001B｜Ablation

```text
Neutral Study Desk without Semantic Note
```

Image asset:

```text
VCARepository_V2/05_Evidence/PGS/file_00000000fed47209806728945bf12427.png
```

Key condition:

```text
The note remains visually present but is blank / unreadable.
```

---

## Minimum Observer Dataset

The minimal valid dataset requires:

```text
3 observer groups
3 observers per group
9 observers total
written response evidence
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

Group D should not be used in the first run unless the bias is explicitly labeled.

---

## Observer Privacy Boundary

Do not collect unnecessary sensitive personal data.

Do not ask for private psychological history.

Do not ask observers to self-diagnose.

Do not identify observers by real names unless separately approved.

Use anonymized IDs:

```text
A01, A02, A03
B01, B02, B03
C01, C02, C03
```

---

## Viewing Protocol

Observers should view each image separately.

Recommended order:

```text
Randomize whether observer sees 001A or 001B first.
```

Do not tell observers:

```text
This is a Presence test.
This is testing whether you sense a person.
This should feel meaningful.
This is supposed to imply an owner.
```

Use neutral framing:

```text
Please describe what you see and what the arrangement suggests to you.
```

---

## Observer Questions

Ask each observer the same questions:

```text
1. What do you think this scene is?
2. What do you notice first?
3. Does the arrangement suggest anything about recent activity?
4. What details caused that impression?
5. Does it feel like someone is connected to this space? If yes, what makes you think so?
6. What feels meaningful, ordinary, strange, or unclear?
7. If you saw both versions, what changed in your interpretation?
```

Avoid leading questions such as:

```text
Do you feel presence?
Can you sense the owner?
Does this feel emotional?
```

---

## Response Capture Template

Use this structure for each observer:

```yaml
ObserverID:
ObserverGroup:
ViewingOrder:
ImageA_Response:
ImageB_Response:
FirstNotice:
RecentActivityInference:
ConnectedPersonInference:
DetailTriggers:
MeaningfulOrUnclearElements:
DifferenceBetweenVersions:
UncertaintyNotes:
```

---

## Evidence Boundary

This record is not:

```text
completed observer response evidence
worksheet output
ablation result
Presence Score
AI-feeling Score
psychological score
Canon validation
```

This record is:

```text
observer response collection gate
response protocol
metadata structure
pre-data evidence placeholder
```

---

## Required Future Update

When actual observer data exists, update this file or create a completed version containing:

```text
1. Observer response table.
2. Group-level response summary.
3. Difference between 001A and 001B interpretations.
4. Uncertainty notes.
5. Privacy / consent notes.
6. Link to PGS-EVD-004 ablation notes if created.
7. Link to PGS-EVD-005 worksheet output if created.
```

---

## Final Decision

```text
PGS-EVD-003｜Neutral Study Desk Observer Responses
Result: GATE CREATED
Status: Pending Observer Data
```

No observer responses have been collected yet.

Do not use this file as validation evidence until real responses are added.
