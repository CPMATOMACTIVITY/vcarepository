# VPOS Governance Pack v0.1

Status: Register
Date: 2026-06-01
System: VPOS｜Visual Presence Operating System / Operating Layer
Related Records:
- `registry/pgs-subject-taxonomy-v1.md`
- `registry/pgs-pattern-reinterpretation-framework-v1.md`
- `rfcs/RFC-20260601-character-registry-v0.2.md`
- `registry/vcavs-validation-framework.md`

## Purpose

VPOS Governance Pack v0.1 defines execution safeguards for image / artwork generation when analysis, subject architecture, character pattern, VCAVS package, and validation layers are all active.

The goal is to prevent analysis, metadata, style packages, or test labels from leaking into the artwork unless the intended Subject is explicitly an analysis image.

## Problem Background

Recent execution failures showed repeated cases of:

- Meta Layer Leakage
- Subject Misclassification
- Analysis Override
- Test Report generation instead of test material
- Metadata appearing in artwork
- Character success being confused with VCAVS success

The repeated pattern was:

```text
Analysis Layer
↓
Output Layer contamination
```

or:

```text
Research task
↓
Analysis board
```

instead of:

```text
Research task
↓
Pure test material / artwork
```

## VPOS-PXA｜Pre-Execution Audit

Status: Register

Before important generation, the system must confirm:

```text
1. What is the intended Subject?
2. What is the output type?
3. What must remain in Analysis Layer only?
4. What is allowed to appear in the Output Layer?
5. Which collapse risks are active?
```

### Required Checks

- Subject Audit
- Character Pattern Audit
- VCAVS / VCL Audit
- Translation Audit
- Collapse Risk Audit
- Metadata Budget Audit
- Analysis Leakage Check

## VPOS-MLP-01｜Meta Layer Protection

Status: Register

### Definition

Analysis Layer and Output Layer must remain separate.

Analysis Layer may contain:

- reasoning
- audits
- pattern stacks
- PASS / FAIL notes
- score discussions
- research labels
- diagrams
- validation comments

Output Layer may contain:

- character
- scene
- composition
- lighting
- style implementation
- props / environment if allowed

Analysis Layer content must not become visible artwork content unless the Subject is explicitly an analysis image.

## VPOS-MLP-02｜Subject-Consistent Metadata Principle

Status: Register

Metadata visibility depends on Subject type, not on whether analysis happened.

```text
Analysis Subject → metadata may be visible
Artwork Subject → metadata must be hidden
```

### Metadata includes

- labels
- headings
- scores
- PASS / FAIL
- audit result
- character DNA labels
- pattern charts
- research diagrams
- location / time / style captions unless explicitly requested

## VPOS-SL-01｜Subject Lock

Status: Register

Before generation, the output type must be locked.

Allowed output types:

```text
Artwork
Analysis Board
Research Visualization
Comparison Board
Test Material
Prompt Sheet
```

If output type is:

```text
Artwork
```

then:

```text
Metadata Budget = 0
```

If output type is:

```text
Test Material
```

then metadata should also be 0 unless labels are explicitly required for the test.

## Metadata Budget Rule

### Artwork Subject

```text
Metadata Budget = 0
```

Forbidden:

- text
- title
- labels
- annotations
- score
- PASS / FAIL
- audit labels
- pattern names
- infographic blocks
- comparison tables

### Analysis Board Subject

```text
Metadata Budget = allowed
```

Allowed:

- labels
- diagrams
- notes
- score / rating if permitted by the relevant governance
- comparison panels

### Test Material Subject

Default:

```text
Metadata Budget = 0
```

Exception:

Labels may appear only if the test specifically requires labels as part of the material.

## No Analysis Board Rule

Status: Freeze within PPH context / Register in broader VPOS context

Primitive Pattern tests must not generate analysis boards unless explicitly requested.

Forbidden in pure test material:

- title
- panel labels
- observation text
- result summary
- heatmap
- PASS / FAIL
- theory diagram
- conclusion block

Reason:

```text
Analysis Board contaminates Primitive Observation.
```

## Collapse Risks Covered

VPOS Governance Pack tracks the following execution risks:

- Meta Layer Leakage
- Analysis Override
- Subject Misclassification
- Artwork becoming report / infographic
- Test material becoming analysis board
- VCAVS Override
- Character Pattern Override
- Beauty Latent Override
- Subject Priority Collapse

## Execution Chain

Recommended pre-generation chain:

```text
Subject Lock
↓
Metadata Budget
↓
Analysis Layer Exclusion
↓
Character / Subject Pattern Check
↓
VCAVS / VCL Implementation Check
↓
Generation
↓
Post-Execution Audit
```

## Post-Execution Audit

After generation, evaluate separately:

```text
Subject Validation
Character Validation
VCAVS Validation
Artwork Validation
Metadata Leakage Validation
```

Do not treat one success as success of all layers.

Example:

```text
Character Pattern PASS
VCAVS Package FAIL
```

is possible and must be recorded as such.

## Status

Register / not Freeze.

Reason:

The need is strongly supported by repeated execution failures, but the governance pack requires further successful application before Freeze promotion.
