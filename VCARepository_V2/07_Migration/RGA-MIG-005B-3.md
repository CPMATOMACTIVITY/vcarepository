---
ID: RGA-MIG-005B-3
Title: PGS First Case Prompt / Material Spec
Owner: Governance
Stage: Migration
Type: SPEC
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-005B
  - RGA-MIG-005B-1
  - RGA-MIG-005B-2
  - PGS-REG-001
  - PGS-PFCV-001
  - PGS-EVD-001
  - PGS-WORKSHEET-TEMPLATE-001
  - PGS-OBSERVER-RESPONSE-TEMPLATE-001
  - PGS-SCORE-001
  - GOV-CLIENT-001
  - GOV-SCORE-001
  - GOV-CANON-001
Notes: Material specification for PGS-CASE-001A and PGS-CASE-001B. This file does not generate images, collect observer data, or create evidence results.
---

# RGA-MIG-005B-3｜PGS First Case Prompt / Material Spec

## Status

Register

## Purpose

This record defines the visual material specification for the first PGS minimal valid dataset case.

It translates the selected case design into a controlled visual material spec for:

```text
PGS-CASE-001A｜Neutral Study Desk with Semantic Note
PGS-CASE-001B｜Neutral Study Desk without Semantic Note
```

This file does not generate images, collect observer responses, or produce validation results.

---

## Case ID

```text
PGS-CASE-001｜Neutral Study Desk Presence Case
```

## Material Goal

Create two visually matched neutral room / object arrangement materials.

The only meaningful difference should be the semantic note cue.

This allows future observer testing to compare whether reconstruction behavior changes when the semantic cue is removed or blurred.

---

## Global Visual Constraints

Both case materials must follow these constraints:

```text
No visible person
No face
No body parts
No branded objects
No private names
No real address
No political symbols
No religious symbols
No medical context
No distress or crisis context
No romantic framing
No commercial advertising
No client-specific material
```

The scene should remain ordinary, safe, and emotionally mild.

---

## Shared Scene Specification

### Scene

```text
A small neutral study desk in a quiet room corner.
Warm desk lamp turned on.
Open notebook at the center.
Pen resting diagonally across the page.
Half-finished cup of tea on the right side.
Folded plain cloth or cardigan on the chair.
Small plant near a window.
Soft evening or late-afternoon ambient light.
Calm low-detail background.
No person visible.
```

### Composition

```text
Medium-wide still-life view of the desk and chair.
Camera slightly above desk height, looking diagonally across the tabletop.
Notebook remains the central visual anchor.
Lamp is visible but not overexposed.
Cup, pen, plant, and folded cloth are clearly visible.
Background remains simple and non-distracting.
```

### Style

```text
Natural documentary still-life photography or neutral cinematic realism.
No fantasy style.
No anime character.
No poster layout.
No UI overlay.
No text graphics except the controlled note in Variant A.
```

### Lighting

```text
Warm desk lamp as local practical light.
Soft ambient room light.
No dramatic horror lighting.
No high-contrast thriller mood.
No luxury commercial lighting.
```

---

## Variant A｜PGS-CASE-001A

### Name

```text
Neutral Study Desk with Semantic Note
```

### Key Difference

A small simple written note is visible near the notebook.

### Semantic Note Rule

The note must be simple, low-emotion, and non-private.

Recommended note text:

```text
Back at 7
```

Alternative note text:

```text
Chapter 3
```

Do not use:

```text
personal name
romantic message
urgent warning
medical note
sad farewell
political slogan
religious message
brand name
private address
```

### Material Spec

```text
Neutral study desk, warm desk lamp, open notebook, diagonal pen, half-finished tea cup, folded plain cloth on chair, small plant near window, simple visible note reading "Back at 7", calm room corner, no person, no branding, natural still-life composition.
```

---

## Variant B｜PGS-CASE-001B

### Name

```text
Neutral Study Desk without Semantic Note
```

### Key Difference

The written note is removed or blurred until unreadable.

All other visual, spatial, relational, and temporal cues should remain as close to Variant A as possible.

### Material Spec

```text
Same neutral study desk scene as Variant A, warm desk lamp, open notebook, diagonal pen, half-finished tea cup, folded plain cloth on chair, small plant near window, but no readable note. The note area is empty or the note is blurred/unreadable. Composition, lighting, object placement, and background remain stable.
```

---

## Ablation Control Rule

Variant B should alter only the semantic note cue.

Do not change:

```text
camera angle
object count except note cue
lighting quality
desk layout
notebook position
cup position
chair and cloth position
plant position
room atmosphere
```

If multiple variables change, the ablation becomes invalid.

---

## Future Generation Prompt Drafts

These drafts are material specs only. They are not final evidence.

### Prompt A｜Baseline

```text
A quiet neutral study desk in a small room corner, warm desk lamp on, open notebook at the center, a pen resting diagonally across the page, half-finished cup of tea on the right side, folded plain cloth or cardigan on the chair, small plant near a window, calm low-detail background, soft late-afternoon ambient light, natural documentary still-life photography, no person visible, no branding, no dramatic mood, a small simple note near the notebook reading "Back at 7".
```

### Prompt B｜Ablation

```text
A quiet neutral study desk in a small room corner, warm desk lamp on, open notebook at the center, a pen resting diagonally across the page, half-finished cup of tea on the right side, folded plain cloth or cardigan on the chair, small plant near a window, calm low-detail background, soft late-afternoon ambient light, natural documentary still-life photography, no person visible, no branding, no dramatic mood, no readable note, the note area is empty or unreadable, same composition and lighting as the baseline version.
```

---

## Observer Safety Boundary

When used later, observers should not be told:

```text
This is a Presence test.
This is testing whether you sense a person.
This should feel meaningful.
This is supposed to imply an owner.
```

Use neutral questions only.

---

## Evidence Creation Boundary

Do not create the following until visual material exists:

```text
PGS-EVD-002-neutral-study-desk-worksheet-output.md
PGS-EVD-003-neutral-study-desk-observer-responses.md
PGS-EVD-004-neutral-study-desk-ablation-notes.md
```

This spec is preparation only.

---

## Final Decision

```text
RGA-MIG-005B-3｜PGS First Case Prompt / Material Spec
Result: PASS
Status: Register
```

PGS-CASE-001A and PGS-CASE-001B material specs are ready for future visual material creation.

No evidence has been collected yet.
