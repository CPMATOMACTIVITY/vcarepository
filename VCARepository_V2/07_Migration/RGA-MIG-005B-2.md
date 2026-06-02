---
ID: RGA-MIG-005B-2
Title: PGS First Case Material Design
Owner: Governance
Stage: Migration
Type: PILOT
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-005B
  - RGA-MIG-005B-1
  - PGS-REG-001
  - PGS-PFCV-001
  - PGS-EVD-001
  - PGS-WORKSHEET-TEMPLATE-001
  - PGS-OBSERVER-RESPONSE-TEMPLATE-001
  - PGS-SCORE-001
  - GOV-CLIENT-001
  - GOV-SCORE-001
  - GOV-CANON-001
Notes: Defines the first neutral room / object arrangement case material and ablation variant. This file does not generate images, collect observer data, or create evidence results.
---

# RGA-MIG-005B-2｜PGS First Case Material Design

## Status

Register

## Purpose

This record defines the actual first case material design for the PGS Minimal Valid Dataset Pilot.

The selected case direction from RGA-MIG-005B-1 is:

```text
Neutral Room / Object Arrangement Case
```

This file specifies the baseline case and first ablation variant.

It does not create images, collect observer responses, or produce validation results.

---

## Case ID

```text
PGS-CASE-001｜Neutral Study Desk Presence Case
```

## Case Type

```text
room / object arrangement / absence-implied presence
```

## Core Case Concept

A quiet study desk or small room corner suggests that someone has recently been working, thinking, or maintaining a routine.

No person is visible.

The case should allow observers to reconstruct an implied owner / routine / mood from objects, spatial arrangement, lighting, and optional semantic cues.

---

## Baseline Case Material

### Scene Description

```text
A small neutral study desk in a quiet room corner.
A warm desk lamp is on.
A notebook is open at the center.
A pen rests diagonally across the page.
A half-finished cup of tea sits on the right side.
A folded cloth or cardigan is placed on the chair.
A small plant sits near the window.
A sticky note or small written note is visible near the notebook.
The room is calm, non-branded, non-client, and non-personal.
No person is shown.
```

### Intended Observer Question

```text
Can observers reconstruct a sense of an absent person, routine, or recent activity from object arrangement and environmental pattern alone?
```

---

## Pattern Fields Present

### Visual Pattern

```text
Desk lamp, notebook, pen, tea cup, plant, chair, folded cloth, soft lighting, object grouping.
```

### Spatial Pattern

```text
Central notebook, right-side cup, chair placement, lamp position, window-side plant, object distances.
```

### Relational Pattern

```text
Objects imply an absent user / owner / routine without showing a person.
```

### Semantic Pattern

```text
Optional note near the notebook.
The note should be simple and non-emotional.
Example: "Back at 7" or "Chapter 3".
```

### Temporal Pattern

```text
Lamp is on, cup is half-finished, notebook is open, pen is placed as if work paused recently.
```

---

## Baseline Variant

```text
PGS-CASE-001A｜Neutral Study Desk with Semantic Note
```

Includes:

```text
Open notebook
Visible simple note
Half-finished tea
Warm lamp
Folded cloth on chair
Small plant
No person
No branding
No private information
```

Purpose:

```text
Test reconstruction from combined visual, spatial, relational, semantic, and temporal pattern fields.
```

---

## Ablation Variant 1

```text
PGS-CASE-001B｜Neutral Study Desk without Semantic Note
```

Change:

```text
Remove or blur the written note.
Keep all other visual, spatial, relational, and temporal cues stable.
```

Purpose:

```text
Test whether reconstruction depends mainly on semantic cue or whether spatial / visual / relational / temporal patterns still support reconstruction.
```

Expected comparison:

```text
If observer reconstruction weakens significantly, semantic pattern contribution may be important.
If reconstruction remains stable, non-semantic pattern fields may be sufficient for basic reconstruction.
```

---

## Optional Future Ablation Variants

Do not use these in the first minimal pilot unless needed later.

```text
PGS-CASE-001C｜Remove folded cloth / relational object
PGS-CASE-001D｜Turn off lamp / reduce temporal cue
PGS-CASE-001E｜Rearrange objects randomly / disrupt spatial pattern
```

---

## Observer Prompt Draft

Observers should not be told the expected result.

Use neutral questions:

```text
What do you think this scene is?
What do you notice first?
Does the arrangement suggest anything about recent activity?
What details caused that impression?
Does it feel like someone is connected to this space? If yes, why?
What feels meaningful, ordinary, strange, or unclear?
```

Avoid:

```text
Do you feel presence?
Can you sense the owner?
Does this feel emotional?
```

Reason:

Leading questions may bias observer reconstruction.

---

## Required Evidence Records After Data Exists

Do not create these until the actual visual case and observer responses exist.

```text
05_Evidence/PGS/PGS-EVD-002-neutral-study-desk-worksheet-output.md
05_Evidence/PGS/PGS-EVD-003-neutral-study-desk-observer-responses.md
05_Evidence/PGS/PGS-EVD-004-neutral-study-desk-ablation-notes.md
```

---

## Material Safety Boundary

The case must remain:

```text
non-client
non-proprietary
non-private
non-medical
non-distress-focused
non-romantic
non-political
non-religious persuasion
non-commercial persuasion
```

No real personal data should be shown in the note, notebook, or room materials.

---

## Scoring Boundary

This case must not produce:

```text
Presence Score
AI-feeling Score
psychological score
Canon-level measurement claim
```

Allowed outputs after data exists:

```text
qualitative reconstruction notes
response clusters
field contribution notes
ablation comparison notes
uncertainty notes
failure notes
```

---

## Next Step

Recommended next item:

```text
RGA-MIG-005B-3｜PGS First Case Prompt / Material Spec
```

Goal:

```text
Create a precise neutral visual material specification for PGS-CASE-001A and PGS-CASE-001B.
```

This may later be used to generate or create the baseline and ablation visual materials.

---

## Final Decision

```text
RGA-MIG-005B-2｜PGS First Case Material Design
Result: PASS
Status: Register
```

The first PGS case material design is ready.

No evidence has been collected yet.
