# Zero Latent VCAVS Admission Rule

Status: Candidate Governance Rule
System: VCA Repository
Date: 2026-05-31
Reviewer: Gavin / Atlas

---

## Rule ID

GOV-VCAVS-ZL-001

## Title

Zero Latent Reproducibility Requirement for VCAVS Admission

## Definition

A style candidate may be added to VCAVS only when the target visual style can be reproduced from a zero latent start.

Zero latent means the generation or validation run must not rely on a previous successful image, previous composition, hidden prompt residue, character sheet carryover, reference-board contamination, or latent continuation from an earlier output.

## Purpose

VCAVS is a reusable predefined VCL package. Therefore a VCAVS entry must prove that its mapping can reproduce the intended style from the mapping itself, not from accidental carryover or prior image memory.

This rule prevents false registration caused by successful refinement after multiple contaminated generations.

## Requirement

Before a candidate can enter VCAVS Register status, it must pass at least one zero latent validation run for the stated target style.

For Freeze consideration, the style must pass multiple zero latent validations across the required archetype set defined by the candidate audit.

## Applies To

- New VCAVS candidates
- VCAVS revision candidates
- Style package candidates derived from VCL mapping
- Candidate styles created from conversation tests

## Does Not Apply To

- Research hypotheses
- Runtime experiments
- Character-specific repair tests
- Iterative image correction inside a single art task
- Visual analysis records that are not seeking VCAVS admission

## Boundary

This rule does not require every image generation to start from zero latent. It applies only when a style is being considered for VCAVS admission, Register, Freeze, or Canon review.

A refinement result can be used as research evidence, but it cannot be treated as VCAVS reproducibility proof unless the same style can later be reproduced from zero latent.

## Validation Standard

A zero latent VCAVS validation should record:

```text
Candidate name
VCL mapping
Archetype tested
Zero latent declaration
Prompt / command summary
Result image or result description
Pass / Conditional Pass / Fail
Observed drift
Reviewer note
```

## Pass Condition

A zero latent run passes when the generated result shows the intended style language without relying on prior output carryover.

For Premium Graphic candidates, this means the result must demonstrate the target visual language through:

```text
shape hierarchy
limited palette
flat graphic rendering
large surface block
clear anti-drift behavior
```

## Fail Condition

A run fails when the result only reaches the target style after iterative correction, hidden reference contamination, previous-image carryover, or non-zero latent refinement.

Observed failure modes include:

```text
Luxury Character Sheet Drift
Poster Layout Drift
Infographic Sheet Drift
SSR Render Drift
Prop / Weapon Overfocus
```

## Relationship to Current Premium Graphic Candidate

The current `VCAVS-CANDIDATE｜Premium Graphic Character Style` cannot be added to VCAVS Register until it demonstrates reproducibility from zero latent.

The Himeko refinement result may be considered a useful direction-finding result, but it is not sufficient for VCAVS admission unless a zero latent run can reproduce the style.

## Governance Impact

This rule strengthens VCAVS admission and does not mutate existing frozen VCAVS entries.

Future VCAVS Candidate audits must explicitly state whether zero latent validation has passed.

## Status Recommendation

Register / not Freeze after audit.

## Next Required Audit

Create an audit record for this governance rule before adding it to the governance index or applying it as a Register-level rule.
