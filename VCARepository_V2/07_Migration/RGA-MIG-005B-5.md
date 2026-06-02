---
ID: RGA-MIG-005B-5
Title: PGS First Case Visual Material Creation
Owner: Governance
Stage: Migration
Type: MIG
Status: Completed
Version: 1.1
Created: 2026-06-01
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005B
  - RGA-MIG-005B-1
  - RGA-MIG-005B-2
  - RGA-MIG-005B-3
  - RGA-MIG-005B-4
  - PGS-REG-001
  - PGS-PFCV-001
  - PGS-EVD-001
  - PGS-EVD-002
  - PGS-WORKSHEET-TEMPLATE-001
  - PGS-OBSERVER-RESPONSE-TEMPLATE-001
  - PGS-SCORE-001
  - GOV-TRUTH-001
  - GOV-REPO-VERIFY-001
  - GOV-SCORE-001
  - GOV-CANON-001
Notes: Updated after baseline and ablation visual materials were generated and indexed as PGS-EVD-002. PNG binaries are not stored by this record; local session paths and generation IDs are recorded in PGS-EVD-002.
---

# RGA-MIG-005B-5｜PGS First Case Visual Material Creation

## Status

Completed

## Purpose

This record documents the first PGS visual material creation step for:

```text
PGS-CASE-001｜Neutral Study Desk Presence Case
```

Required variants:

```text
PGS-CASE-001A｜Neutral Study Desk with Semantic Note
PGS-CASE-001B｜Neutral Study Desk without Semantic Note
```

---

## Completion Summary

Both required visual material variants were generated and reviewed.

The visual material pair has been indexed in:

```text
VCARepository_V2/05_Evidence/PGS/PGS-EVD-002-neutral-study-desk-visual-material.md
```

---

## Baseline Material

```text
PGS-CASE-001A｜Neutral Study Desk with Semantic Note
```

Baseline local file path:

```text
/mnt/data/ghostwriter_images/generated/a_cozy_indoor_study_desk_scene_in_warm_late_aftern_1.png
```

Generation ID:

```text
a16931a3-f657-4ac4-adf6-2cc3ec705c3f
```

Key condition:

```text
Small note near the notebook reads "Back at 7".
```

---

## Ablation Material

```text
PGS-CASE-001B｜Neutral Study Desk without Semantic Note
```

Ablation local file path:

```text
/mnt/data/ghostwriter_images/generated/a_cozy_indoor_study_workspace_scene_lit_by_warm_la_1.png
```

Generation ID:

```text
0efb1063-00c7-4ce3-a5b2-7b39c32d22d6
```

Key condition:

```text
The note remains visually present but is blank / unreadable.
```

---

## Controlled Pair Check

```text
Result: PASS as controlled ablation material candidate
Controlled Pair Precision: Good, not perfect
```

The pair is suitable for first pilot material because:

```text
1. The semantic note cue is readable in 001A.
2. The semantic note cue is removed / unreadable in 001B.
3. The main desk layout remains close across both variants.
4. The notebook, pen, tea cup, lamp, chair cloth, plant, pen cup, and books remain present.
5. Lighting direction and atmosphere remain broadly consistent.
6. No visible person, face, body part, brand, private data, or overt emotional manipulation appears.
```

---

## Deviation Notes

Minor generation drift exists between variants, including small changes in desk space, note placement, and lighting detail.

This is acceptable for first pilot material.

For formal observer testing, a stricter image-edit / mask method is recommended to ensure only the semantic note cue changes.

---

## Evidence Boundary

Visual material creation is not the same as observer evidence.

This step does not create:

```text
observer response
worksheet output
ablation result
Presence Score
AI-feeling Score
psychological score
Canon validation
```

---

## Next Evidence Records

Future records should include:

```text
PGS-EVD-003｜Neutral Study Desk Observer Responses
PGS-EVD-004｜Neutral Study Desk Ablation Notes
PGS-EVD-005｜Neutral Study Desk Worksheet Output
```

Only create these after actual observer data and worksheet outputs exist.

---

## Final Decision

```text
RGA-MIG-005B-5｜PGS First Case Visual Material Creation
Result: COMPLETED
Status: Completed
```

PGS-CASE-001A and PGS-CASE-001B visual materials are ready for future observer response collection.
