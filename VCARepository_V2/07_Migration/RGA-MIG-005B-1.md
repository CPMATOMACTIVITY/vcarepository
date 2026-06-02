---
ID: RGA-MIG-005B-1
Title: PGS First Case Selection
Owner: Governance
Stage: Migration
Type: PILOT
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-005B
  - PGS-REG-001
  - PGS-PFCV-001
  - PGS-EVD-001
  - PGS-WORKSHEET-TEMPLATE-001
  - PGS-OBSERVER-RESPONSE-TEMPLATE-001
  - PGS-SCORE-001
  - GOV-CLIENT-001
  - GOV-SCORE-001
  - GOV-CANON-001
Notes: First safe standalone case selection plan for PGS minimal valid dataset pilot. This file does not collect observer data or create evidence results.
---

# RGA-MIG-005B-1｜PGS First Case Selection

## Status

Register

## Purpose

This record selects the safest first case direction for the PGS Minimal Valid Dataset Pilot.

It defines case requirements, exclusion boundaries, and the recommended first-case type before any observer data is collected.

This file does not create observer evidence, worksheet output, Presence score, or validation result.

---

## Required Case Properties

The first PGS standalone case should be:

```text
safe
non-client
non-proprietary
low emotional manipulation risk
simple enough for free observer description
structured enough to contain multiple pattern fields
suitable for ablation
usable without private personal context
```

---

## Excluded Case Types

Do not use the following for the first pilot:

```text
client project material
private personal images
highly emotional companion character material
medical / distress / risk-related material
romantic attachment material
political persuasion material
religious manipulation material
commercial ad persuasion material
confidential production material
```

Reason:

The first dataset should test reconstruction behavior, not emotional vulnerability, private identity, or persuasion response.

---

## Recommended First Case Type

Recommended first case:

```text
Neutral Room / Object Arrangement Case
```

Candidate description:

```text
A quiet study desk or small room corner with a few objects arranged in a way that suggests a person, routine, or memory, but without showing a person directly.
```

Why this case is suitable:

```text
1. It has visual pattern.
2. It has spatial pattern.
3. It can carry relational hints without using a human face.
4. It can include semantic cues such as notes or object labels if needed.
5. It is safe for observer reconstruction testing.
6. It allows ablation by removing one object, note, or semantic cue.
```

---

## Pattern Fields Expected

### External Pattern Fields

```text
Visual Pattern: object arrangement, light, material, color grouping
Spatial Pattern: desk / room layout, object distance, placement logic
Relational Pattern: implied owner / absent person / routine
Semantic Pattern: optional note, book title, object meaning
Temporal Pattern: signs of recent use or repeated habit
```

### Internal Pattern Fields

Potential observer-side activations:

```text
memory of study rooms
personal work habits
cultural memory of desks / notes / lamps
symbolic memory of care, study, loneliness, routine, or presence
personal history with similar spaces
```

---

## First Ablation Recommendation

Recommended first ablation:

```text
Remove or blur the semantic note / written clue while keeping visual and spatial arrangement stable.
```

Purpose:

```text
Test whether observer reconstruction depends mainly on semantic cue or on spatial / visual / relational pattern.
```

Alternative ablation:

```text
Remove one relational object while keeping lighting and layout stable.
```

---

## Observer Group Design

Minimum dataset requires:

```text
3 observer groups
3 observers per group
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

Group D is not recommended for the first run because it may introduce strong personal-history bias.

---

## Required Evidence Outputs When Data Exists

When actual case material and observer responses exist, create:

```text
05_Evidence/PGS/PGS-EVD-002-neutral-room-case-worksheet-output.md
05_Evidence/PGS/PGS-EVD-003-neutral-room-case-observer-responses.md
05_Evidence/PGS/PGS-EVD-004-neutral-room-case-ablation-notes.md
```

Do not create these evidence records before actual data exists.

---

## Scoring Boundary

This pilot must not produce:

```text
Presence Score
AI-feeling Score
psychological score
Canon-level measurement claim
```

Allowed outputs after data collection:

```text
qualitative reconstruction notes
observer response clusters
field contribution notes
reconstruction depth observations
ablation comparison notes
uncertainty notes
```

---

## Final Case Selection

Selected first case direction:

```text
Neutral Room / Object Arrangement Case
```

Status:

```text
Selected as first pilot case direction.
Actual case material not yet created.
Observer data not yet collected.
Evidence records not yet created.
```

---

## Next Step

Recommended next item:

```text
RGA-MIG-005B-2｜PGS First Case Material Design
```

Goal:

```text
Define the actual neutral room / object arrangement case and its first ablation variant.
```

---

## Final Decision

```text
RGA-MIG-005B-1｜PGS First Case Selection
Result: PASS
Status: Register
```

First PGS case direction is selected, but no evidence has been collected yet.
