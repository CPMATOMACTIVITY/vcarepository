---
ID: PGS-EVD-002
Title: Neutral Study Desk Visual Material
Owner: PGS
Stage: Evidence
Type: VisualMaterial
Status: Register
Version: 1.1
Created: 2026-06-02
LastUpdated: 2026-06-02
SourceConversation: VCA 工作區 0601 / RGA-MIG-005B PGS first case visual material creation
SourceFile:
  - /mnt/data/ghostwriter_images/generated/a_cozy_indoor_study_desk_scene_in_warm_late_aftern_1.png
  - /mnt/data/ghostwriter_images/generated/a_cozy_indoor_study_workspace_scene_lit_by_warm_la_1.png
RepositoryAsset:
  - VCARepository_V2/05_Evidence/PGS/file_00000000c5f472098c2ace234e80c918.png
  - VCARepository_V2/05_Evidence/PGS/file_00000000fed47209806728945bf12427.png
SourcePath:
  - ChatGPT generated visual material
  - Repository uploaded image assets
LinkedRegistry:
  - PGS-REG-001
LinkedResearch:
  - PGS-PFC-001
LinkedValidation:
  - PGS-PFCV-001
  - PGS-VAL-001
  - PGS-FIELD-001
  - PGS-SCORE-001
LinkedBenchmark:
LinkedReport:
  - RGA-MIG-005B-5
EvidenceType: VisualMaterialPair
Summary: Baseline and ablation visual materials for PGS-CASE-001 Neutral Study Desk Presence Case were generated, uploaded to the PGS evidence folder, and reviewed as a controlled pair.
UncertaintyNotes: Visual pair is suitable for pilot material, but not yet formal observer-test evidence.
Limitations: No observer responses, worksheet output, ablation-result data, delayed recall, or validated scoring exists yet. Controlled pair is good but not pixel-perfect.
NextValidation: Create observer response protocol run using PGS-WORKSHEET-TEMPLATE-001 and PGS-OBSERVER-RESPONSE-TEMPLATE-001.
Notes: This record indexes generated visual material, repository image assets, and controlled-pair review only. It does not claim Presence scoring or Canon validation.
---

# PGS-EVD-002｜Neutral Study Desk Visual Material

## Status

Register

## Purpose

This evidence record indexes the first generated visual material pair for:

```text
PGS-CASE-001｜Neutral Study Desk Presence Case
```

The pair is intended for future PGS observer reconstruction testing.

This record stores the visual material metadata, repository asset references, and controlled-pair review result. It does not store observer responses or validation results.

---

## Repository Image Assets

### PGS-CASE-001A｜Baseline Asset

```text
VCARepository_V2/05_Evidence/PGS/file_00000000c5f472098c2ace234e80c918.png
```

Repository SHA:

```text
e69c9d24d59f051a8d49462533b78e97af97b7ab
```

### PGS-CASE-001B｜Ablation Asset

```text
VCARepository_V2/05_Evidence/PGS/file_00000000fed47209806728945bf12427.png
```

Repository SHA:

```text
b26d9fd400ac07042ba7d870fd110cbffcbf1445
```

---

## Visual Material Pair

### PGS-CASE-001A｜Baseline

```text
Neutral Study Desk with Semantic Note
```

Local generated file path:

```text
/mnt/data/ghostwriter_images/generated/a_cozy_indoor_study_desk_scene_in_warm_late_aftern_1.png
```

Generated file label from session:

```text
溫馨書桌角落的午後光線.png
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

### PGS-CASE-001B｜Ablation

```text
Neutral Study Desk without Semantic Note
```

Local generated file path:

```text
/mnt/data/ghostwriter_images/generated/a_cozy_indoor_study_workspace_scene_lit_by_warm_la_1.png
```

Generated file label from session:

```text
溫馨書桌角落.png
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

## Controlled Pair Review

### Result

```text
PASS as controlled ablation material candidate
```

### Review Notes

The pair is suitable for first pilot material because:

```text
1. The semantic note cue is readable in 001A.
2. The semantic note cue is removed / unreadable in 001B.
3. The main desk layout remains close across both variants.
4. The notebook, pen, tea cup, lamp, chair cloth, plant, pen cup, and books remain present.
5. Lighting direction and atmosphere remain broadly consistent.
6. No visible person, face, body part, brand, private data, or overt emotional manipulation appears.
```

### Precision Note

```text
Controlled Pair Precision: Good, not perfect.
```

Minor generation drift exists between variants, including small changes in desk space, note placement, and lighting detail.

This is acceptable for first pilot material, but a stricter image-edit / mask method is recommended for formal observer testing.

---

## Evidence Boundary

This record is not:

```text
observer evidence
worksheet output
ablation result
Presence Score
AI-feeling Score
psychological score
Canon validation
```

This record is:

```text
visual material evidence index
repository image asset reference
controlled-pair material review
pre-observer-test preparation record
```

---

## Required Next Evidence Records

When actual data exists, create:

```text
PGS-EVD-003｜Neutral Study Desk Observer Responses
PGS-EVD-004｜Neutral Study Desk Ablation Notes
PGS-EVD-005｜Neutral Study Desk Worksheet Output
```

---

## Final Decision

```text
PGS-EVD-002｜Neutral Study Desk Visual Material
Result: PASS
Status: Register
```

The baseline and ablation visual materials are uploaded and ready for future observer response collection.
