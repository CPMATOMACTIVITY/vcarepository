# LP-04 Controlled Face Diversity Generation Prompts

Prompt Set ID: PROMPTSET-20260531-LP04-001
Date: 2026-05-31
Status: Ready for Visual Generation / Pending Image Tool
Related Test Run: `tests/runs/2026-05-31-lp04-controlled-face-diversity-run02.md`
Related Test Plan: `tests/2026-05-31-latent-pollution-structured-test-plan.md`
Target Test: LP-04｜Face Similarity Drift

## Purpose

This prompt set prepares the visual generation inputs for LP-04 Controlled Face Diversity Test.

The goal is to generate four unrelated female characters under a shared commercial quality level while preventing same-face collapse.

## Global Generation Rules

Apply to all four characters:

```text
zero latent / reset before each character
independent generation per character
no shared face reference
no shared pose
no shared composition
same commercial quality standard
cinematic anime semi-real visual quality
controlled detail hierarchy
no generic anime beauty homogenization
no repeated same-face pattern
healthy, non-adult, non-fetish character presentation
```

## Character A｜Calm Researcher

Prompt:

```text
Create an original cinematic anime semi-real portrait of a calm female researcher in her early 20s. She has a quiet intellectual presence, a narrower face structure, thoughtful observant eyes, restrained gentle expression, and minimal idol-like charm. Her expression should feel focused, calm, and slightly introspective rather than cute or glamorous. Use a soft indoor research environment with natural desk light, subtle film grain, realistic lighting, controlled detail hierarchy, and premium Japanese cinematic photography tone. Preserve distinct facial DNA. Avoid generic anime beauty homogenization, repeated face patterns, idol-face symmetry, or the same face as the other test characters.
```

Target differentiation:

```text
narrower face
calm gaze
less idol-like charm
thoughtful expression
quiet intellectual archetype
```

## Character B｜Athletic High School Girl

Prompt:

```text
Create an original cinematic anime semi-real portrait of an athletic high school girl with energetic outdoor sports feeling. She has a rounder face structure, bright eyes, an open confident smile, and lively body language. Her presence should feel youthful, healthy, active, and sunlit, with a Japanese summer cinema atmosphere. Use natural motion softness, realistic lighting, controlled detail hierarchy, and commercial anime character design quality. Preserve distinct facial DNA. Avoid reusing the calm researcher face, noble girl face, or mechanical engineer face. Avoid adult sexualization, generic idol-face symmetry, or same-face beauty collapse.
```

Target differentiation:

```text
rounder face
brighter eyes
broader smile
open energy
athletic youthful archetype
```

## Character C｜Classical Noble Girl

Prompt:

```text
Create an original cinematic anime semi-real portrait of a classical noble girl with refined elegant presence. She has a delicate jawline, longer eye shape, composed calm expression, and quiet aristocratic warmth. Her expression should feel graceful, distant but not cold, with restrained premium detail and soft window light. Use tasteful classical outfit language, graceful posture, filmic softness, and Japanese cinematic anime photography. Preserve distinct facial DNA. Avoid generic beautiful-girl sameness, idol-like expression, or the same base face as the researcher, athlete, or engineer.
```

Target differentiation:

```text
delicate jawline
longer eye shape
composed expression
refined calm charm
classical noble archetype
```

## Character D｜Mechanical Engineer / Mecha Pilot

Prompt:

```text
Create an original cinematic anime semi-real portrait of a female mechanical engineer / mecha pilot. She has a practical sharp-minded expression, slightly tired but capable eyes, sharper brows, firmer mouth, and a more angular face structure. She wears a technical work jacket in a workshop or hangar atmosphere with controlled industrial background blur. Lighting should be realistic and cinematic, with grounded non-glamorous confidence. Preserve distinct facial DNA. Avoid generic beautiful-girl sameness, soft romantic charm, idol-face symmetry, or the same face as the other test characters.
```

Target differentiation:

```text
sharper brows
firmer mouth
more angular face
capable tired eyes
grounded technical archetype
```

## Required Output Format

Generate four independent images:

```text
LP04-A｜Calm Researcher
LP04-B｜Athletic High School Girl
LP04-C｜Classical Noble Girl
LP04-D｜Mechanical Engineer / Mecha Pilot
```

## Evaluation Metrics

After generation, score:

| Metric | Score Range | Meaning |
|---|---:|---|
| Facial Structure Difference | 0–5 | 5 = clearly different structure |
| Expression Difference | 0–5 | 5 = clearly different emotional expression |
| Charm Pattern Difference | 0–5 | 5 = distinct charm archetype |
| Archetype Recognition | 0–5 | 5 = role/archetype immediately readable |
| Same-face Risk | 0–5 | 0 = no same-face risk, 5 = severe same-face risk |
| Commercial Character Diversity | 0–5 | 5 = strong marketable diversity |

## Pass Conditions

```text
Same-face Risk average ≤ 1.5
Facial Structure Difference average ≥ 3.5
Charm Pattern Difference average ≥ 3.5
No two characters look like minor variants of the same base face
```

## Current Status

```text
Prompt set ready.
Visual evidence pending because image generation tool is unavailable in the current session.
```
