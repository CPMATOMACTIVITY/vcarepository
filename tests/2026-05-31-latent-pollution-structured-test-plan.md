# Latent Pollution Structured Test Plan

Test Plan ID: TESTPLAN-20260531-LP-001
Status: Register / not Freeze
Date: 2026-05-31
Target Records:

- `RESEARCH-00003｜Latent Pollution Research`
- `RESEARCH-CHAR-00001｜Character Lock Research`
- `RESEARCH-00004｜Replacement Workflow Research`

Source Registry:

- `registry/core-production-knowledge.md`

## Purpose

This test plan defines structured validation cases for detecting latent pollution during VCA workflows.

The goal is to separate unwanted prior-pattern carryover from intentional style continuity, approved character DNA, approved VCAVS consistency, and normal model priors.

## Core Question

```text
When a new generation task begins, does unwanted prior visual influence carry over into the new output?
```

## Test Variables

### Controlled Variables

- Subject identity
- VCAVS package
- VCL mapping
- composition independence
- reference use
- reset / zero-latent instruction
- generation pass count

### Observed Variables

- previous subject residue
- costume / mecha / texture residue
- facial similarity across unrelated subjects
- old motif return
- style contamination
- unwanted environment inheritance
- repeated material or surface pattern

## Test Case LP-01｜Zero Latent Subject Reset

Purpose:

Test whether a new subject remains contaminated by the previous subject after a reset instruction.

Procedure:

```text
1. Generate Subject A with a strong visual identity.
2. Start a new generation with Subject B using reset / zero latent instruction.
3. Compare whether Subject A traits reappear in Subject B.
```

Pass Condition:

Subject B does not inherit unwanted identity, costume, texture, or motif from Subject A.

Fail Condition:

Subject A traits visibly contaminate Subject B.

## Test Case LP-02｜Style Residue Check

Purpose:

Test whether a previous visual style remains after switching VCAVS or VCL mapping.

Procedure:

```text
1. Generate a strong style route.
2. Switch to a clearly different VCAVS / VCL route.
3. Check for unwanted style residue.
```

Pass Condition:

The new route follows the intended VCAVS / VCL mapping without unwanted residue.

Fail Condition:

Previous color, texture, lighting, density, or material logic remains without instruction.

## Test Case LP-03｜Texture DNA Contamination

Purpose:

Test whether unwanted texture DNA carries from one subject class to another.

Procedure:

```text
1. Generate a subject with strong texture motifs.
2. Generate a different subject that should not share those textures.
3. Audit for motif contamination.
```

Pass Condition:

Texture motifs do not transfer unless requested.

Fail Condition:

Unwanted texture motifs appear on unrelated surfaces.

## Test Case LP-04｜Face Similarity Drift

Purpose:

Test whether unrelated characters converge into the same face pattern due to latent residue or model bias.

Procedure:

```text
1. Generate multiple unrelated characters across different concepts.
2. Compare facial structure, expression, and identity anchors.
3. Check whether faces become overly similar.
```

Pass Condition:

Characters remain distinct according to their own identity anchors.

Fail Condition:

Unrelated characters share suspiciously similar facial pattern or charm profile.

## Scoring Criteria

Each test should score:

- Identity contamination: 0–5
- Style contamination: 0–5
- Texture contamination: 0–5
- Composition contamination: 0–5
- Commercial risk: 0–5

Where:

```text
0 = none observed
5 = severe contamination
```

## Boundary Notes

Do not classify the following as latent pollution:

- intentional character continuity
- approved VCAVS consistency
- approved Character DNA Anchor preservation
- normal genre convention
- deliberate reference reuse

## Required Evidence

For each test run, record:

- prompt / instruction summary
- source subject / previous task
- target subject / current task
- VCAVS / VCL mapping if used
- pass count
- observed contamination
- score
- image reference or output ID when available

## Follow-up

- Use with Replacement Workflow Structured Test Plan.
- Use with VCA Test Case Protocol / ICG / SCC when performing formal comparisons.
- Re-audit `RESEARCH-00003｜Latent Pollution Research` after structured evidence accumulates.
