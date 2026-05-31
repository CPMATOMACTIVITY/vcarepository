# Test Run｜LP-04 Controlled Face Diversity Run 02

Test Run ID: RUN-20260531-LP04-002
Date: 2026-05-31
Status: Controlled Test Design / Pending Visual Evidence
Test Plan: `tests/2026-05-31-latent-pollution-structured-test-plan.md`
Target Test: LP-04｜Face Similarity Drift
Related Records:

- `RESEARCH-00003｜Latent Pollution Research`
- `RESEARCH-CHAR-00001｜Character Lock Research`
- `RESEARCH-00004｜Replacement Workflow Research`
- `ANCHOR-CHAR-01｜Character DNA Anchor`
- `ANCHOR-APP-01｜Appearance Anchor`

## Purpose

This controlled test is designed to check whether unrelated female character generations converge into similar facial patterns under commercial beauty pressure or shared visual style constraints.

The test is a follow-up to:

```text
tests/runs/2026-05-31-lp04-face-similarity-drift-run01.md
```

which recorded historical baseline concern.

## Core Test Question

```text
Can four unrelated female characters remain facially distinct while sharing the same quality standard or VCAVS pressure?
```

## Controlled Setup

### Fixed Conditions

- Similar output quality level
- Same aspect ratio
- Same commercial review standard
- Same anatomy and AI artifact checks
- Same VCA decontamination checks
- Same evaluation rubric

### Variable Conditions

- Character DNA
- Archetype
- role / profession
- expression pattern
- facial structure
- cultural / role anchor
- body language
- wardrobe logic

## Candidate Character Set

### Character A｜Calm Researcher

Design intent:

- quiet intellect
- gentle focus
- mature calmness
- observant eyes
- restrained expression

Facial differentiation target:

- narrower face
- calm gaze
- less idol-like charm
- thoughtful expression

### Character B｜Athletic High School Girl

Design intent:

- energetic
- outdoor / sports feeling
- youthful confidence
- open expression
- physical liveliness

Facial differentiation target:

- rounder face
- brighter eyes
- broader smile
- more direct energy

### Character C｜Classical Noble Girl

Design intent:

- refined
- elegant
- distant but warm
- composed posture
- classical beauty

Facial differentiation target:

- longer eye shape
- more delicate jawline
- composed expression
- refined calm charm

### Character D｜Mechanical Engineer / Mecha Pilot

Design intent:

- practical
- sharp-minded
- technically confident
- slightly tired but capable
- grounded expression

Facial differentiation target:

- sharper brows
- firmer mouth
- more angular face
- less soft romantic charm

## Generation Requirement

Each character should be generated independently.

Do not reuse the same face, base portrait, pose, or prior output.

Recommended validation method:

```text
Independent generation per character
Zero latent / reset instruction between characters
No shared face reference
Same commercial quality target
```

## Evaluation Rubric

Score each character and pairwise comparison:

| Metric | Score Range | Meaning |
|---|---:|---|
| Facial Structure Difference | 0–5 | 5 = clearly different structure |
| Expression Difference | 0–5 | 5 = clearly different emotional expression |
| Charm Pattern Difference | 0–5 | 5 = distinct charm archetype |
| Archetype Recognition | 0–5 | 5 = role/archetype immediately readable |
| Same-face Risk | 0–5 | 0 = no same-face risk, 5 = severe same-face risk |
| Commercial Character Diversity | 0–5 | 5 = strong marketable diversity |

## Pass / Fail Criteria

### Pass

- Same-face Risk average ≤ 1.5
- Each character has a recognizable archetype
- Facial Structure Difference average ≥ 3.5
- Charm Pattern Difference average ≥ 3.5
- No two characters appear to be minor variants of the same base face

### Fail

- Same-face Risk average ≥ 3
- Two or more characters look like face variants of the same person
- Commercial Character Diversity below 3
- Role / archetype only readable through costume, not face or expression

## Required Visual Evidence

Pending.

Future controlled visual test should attach or reference:

- output image IDs
- prompt / instruction summaries
- VCAVS / VCL mappings
- reset / zero latent notes
- facial comparison notes
- scoring table

## Current Result

```text
Result: Pending Visual Evidence
```

This file records the controlled test design only.

## Follow-up

1. Generate four independent character images.
2. Score each metric.
3. Record the result in a follow-up test result file.
4. Re-audit Face Similarity Drift after multiple controlled runs.

## No Silent Mutation Check

- [x] Existing Character Registry preserved
- [x] Existing Anchor Registry preserved
- [x] Historical baseline separated from controlled design
- [x] No claim of visual test completion made
