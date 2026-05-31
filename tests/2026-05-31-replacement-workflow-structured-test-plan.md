# Replacement Workflow Structured Test Plan

Test Plan ID: TESTPLAN-20260531-RW-001
Status: Register / not Freeze
Date: 2026-05-31
Target Records:

- `RESEARCH-00004｜Replacement Workflow Research`
- `RESEARCH-CHAR-00001｜Character Lock Research`
- `RESEARCH-00003｜Latent Pollution Research`

Source Registry:

- `registry/core-production-knowledge.md`

## Purpose

This test plan defines structured validation cases for character, subject, and style replacement workflows in VCA.

The goal is to determine when replacement succeeds, fails, or becomes diluted by existing latent, composition, style, or reference influence.

## Core Question

```text
When replacing a subject, character, style, or component, does the target replacement fully take effect without unwanted residue from the original?
```

## Test Variables

### Controlled Variables

- original subject
- replacement subject
- composition independence
- reference strength
- Character DNA Anchor
- Appearance Anchor
- VCAVS / VCL mapping
- pass count
- whether ICG / SCC is applied

### Observed Variables

- original subject residue
- partial identity replacement
- facial drift
- old costume / pose / environment residue
- hybrid subject formation
- loss of target identity
- over-dominance of reference or latent structure

## Test Case RW-01｜Single Character Replacement

Purpose:

Test whether one character can be replaced by another in a single-subject composition without identity residue.

Procedure:

```text
1. Generate Original Character A.
2. Replace A with Target Character B using B's Character DNA Anchor and Appearance Anchor.
3. Check if A residue remains.
```

Pass Condition:

Target Character B is clearly recognized and Original Character A does not remain in face, costume, pose logic, or atmosphere unless intended.

Fail Condition:

Output becomes a hybrid or keeps strong Original Character A residue.

## Test Case RW-02｜Multi-person Replacement Stress Test

Purpose:

Test replacement stability in multi-character scenes.

Procedure:

```text
1. Generate a multi-person scene.
2. Replace one target person with a registered character.
3. Check whether the target character survives crowd/context pressure.
```

Pass Condition:

Target character remains recognizable without contaminating or being diluted by nearby subjects.

Fail Condition:

Target identity weakens, blends, or fails to replace the intended person.

## Test Case RW-03｜Composition Inheritance Check

Purpose:

Test whether a replacement is only inheriting composition rather than truly replacing identity.

Procedure:

```text
1. Generate Original Subject A in a strong composition.
2. Replace with Subject B while keeping composition.
3. Generate Subject B independently through ICG.
4. Compare whether replacement B is weaker than independent B.
```

Pass Condition:

Replacement B maintains target identity as strongly as independent B.

Fail Condition:

Replacement B remains composition-bound and identity-weak compared with independent B.

## Test Case RW-04｜Style Replacement Isolation

Purpose:

Test whether style replacement changes the visual language without changing the subject identity.

Procedure:

```text
1. Generate Subject A under Style / VCAVS X.
2. Replace visual style with Style / VCAVS Y.
3. Check whether subject identity remains stable.
```

Pass Condition:

Subject identity remains stable while style changes.

Fail Condition:

Style replacement changes identity, face, body type, archetype, or narrative role.

## Scoring Criteria

Each test should score:

- Target identity strength: 0–5
- Original residue: 0–5
- Appearance continuity: 0–5
- Composition dependency: 0–5
- Replacement completeness: 0–5
- Commercial risk: 0–5

Suggested interpretation:

```text
Target identity strength: 5 = strong target identity
Original residue: 5 = severe failure
Replacement completeness: 5 = complete replacement
Commercial risk: 5 = not deliverable
```

## Boundary Notes

Do not classify as replacement failure when:

- old composition is intentionally preserved for layout comparison
- target identity intentionally merges with original as a hybrid concept
- shared style is intentionally retained
- the task is casual exploration rather than formal replacement validation

## Required Evidence

For each test run, record:

- original subject
- target replacement subject
- anchor references used
- VCAVS / VCL mapping
- whether ICG / SCC was applied
- pass count
- observed residue
- score
- output ID or image reference when available

## Follow-up

- Use with Latent Pollution Structured Test Plan.
- Use with VCA Test Case Protocol / ICG / SCC for formal comparisons.
- Re-audit `RESEARCH-00004｜Replacement Workflow Research` after structured evidence accumulates.
