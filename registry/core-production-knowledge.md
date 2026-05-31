# Core Production Knowledge Registry

Status: Register / not Freeze
Date: 2026-05-31
System: VCA Core Production Knowledge

## Purpose

This registry stores practical VCA production knowledge, including artifact definitions, quality-control principles, and production review rules.

Core Production Knowledge is not a VCAVS package, not a VCL code, and not a character record.

## Governance

Entries must enter through:

```text
Candidate → RFC → Audit → Register → Freeze → Canon
```

## ARTIFACT-00001｜Fish Scale Artifact

Status: Freeze
Source RFC: `rfcs/RFC-20260531-fish-scale-artifact.md`
Source Audit: `audits/2026-05-31-fish-scale-artifact-audit.md`
Source Freeze Review: `reviews/2026-05-31-fish-scale-artifact-freeze-review.md`

Definition:

Fish Scale Artifact is an unwanted AI-generated texture artifact characterized by dense, repeated, irregular micro-patterns that resemble scale-like, glitter-like, or broken-surface texture pollution.

Boundary:

This is not intentional armor texture, textile weave, cultural ornament, creature design, engraving, or purposeful material detail.

It should be identified only when the pattern is unwanted, not required by design or material logic, and increases visual noise or AI-feeling.

Related Research:

- HF Research
- HSD Research
- Detail Hierarchy Truth Framework
- Commercial Delivery Failure Rule
- X5 Commercial Delivery Safety

## FRAMEWORK-00001｜Detail Hierarchy Truth Framework

Status: Freeze
Source RFC: `rfcs/RFC-20260531-detail-hierarchy-truth-framework.md`
Source Audit: `audits/2026-05-31-detail-hierarchy-truth-framework-audit.md`
Source Freeze Review: `reviews/2026-05-31-detail-hierarchy-truth-framework-freeze-review.md`

Definition:

Detail Hierarchy Truth Framework states that premium visual quality is not equal to total detail amount. Premium visual quality comes from controlled detail hierarchy.

Core Principle:

```text
Primary subject
↓
Secondary subject
↓
Supporting props / costume
↓
Background
↓
Atmosphere / negative space
```

Boundary:

This framework is not minimalism, anti-detail theory, low-quality simplification, anti-realism, or anti-ornament.

It does not say fewer details are always better. It says detail must support subject priority, composition, material logic, and commercial readability.

Related Research:

- Fish Scale Artifact
- HF Research
- HSD Research
- Commercial Delivery Failure Rule
- X5 Commercial Delivery Safety
- Cinematic Focus Runtime

## RULE-00001｜Commercial Delivery Failure Rule

Status: Freeze
Source RFC: `rfcs/RFC-20260531-commercial-delivery-failure-rule.md`
Source Audit: `audits/2026-05-31-commercial-delivery-failure-rule-audit.md`
Source Freeze Review: `reviews/2026-05-31-commercial-delivery-failure-rule-freeze-review.md`

Definition:

Commercial Delivery Failure Rule states that if an output cannot be delivered to a client or used commercially due to visible production risk, it must be treated as failed regardless of aesthetic strengths.

Boundary:

This rule is not an aesthetic preference rule and should not reject all imperfect research images. It applies when a defect creates delivery risk, client-facing risk, or commercial quality loss.

Related Research:

- Fish Scale Artifact
- Detail Hierarchy Truth Framework
- X5 Commercial Delivery Safety
- Runtime Commercial Safety
- AI Decontamination

## RESEARCH-00001｜HSD Research

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-hsd-research.md`
Source Audit: `audits/2026-05-31-hsd-research-audit.md`

Definition:

HSD Research studies how hierarchy and density settings affect visual stability, commercial appeal, and AI-feeling across outputs.

Boundary:

HSD is not a direct style package, not VCAVS, not VCL, and not a single universal setting. It is a production control concept that requires context-aware use.

Related Research:

- Detail Hierarchy Truth Framework
- HF Research
- Fish Scale Artifact
- Commercial Delivery Failure Rule
- Cinematic Focus Runtime

## RESEARCH-00002｜HF Research

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-hf-research.md`
Source Audit: `audits/2026-05-31-hf-research-audit.md`

Definition:

HF Research studies how high-frequency visual detail affects AI-feeling, material quality, commercial polish, and detail hierarchy.

Boundary:

HF is not anti-detail and not minimalism. It means high-frequency detail must be controlled according to material logic, visual priority, and commercial purpose.

Related Research:

- Detail Hierarchy Truth Framework
- HSD Research
- Fish Scale Artifact
- Commercial Delivery Failure Rule
- X5 Commercial Delivery Safety

## RESEARCH-CHAR-00001｜Character Lock Research

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-character-lock-research.md`
Source Audit: `audits/2026-05-31-character-lock-research-audit.md`

Definition:

Character Lock Research investigates methods for preserving character identity and appearance continuity across generation, replacement, multi-pass workflows, and reference-based edits.

Boundary:

Character Lock Research is not Character Registry itself, Character DNA Anchor itself, Appearance Anchor itself, VCAVS package, VCL code, or Runtime state by itself.

Historical Findings:

- character replacement can fail when latent influence overwhelms character lock
- multi-pass workflows may dilute character identity
- character lock strength must be evaluated separately from style or composition
- shared composition may hide true character-lock weakness

Related Records:

- Character Registry
- Anchor Registry
- Runtime Registry
- Drift-resistant Runtime
- Alice Character Records
- VCA Test Case Protocol
- Latent Pollution Research

## RESEARCH-00003｜Latent Pollution Research

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-latent-pollution-research.md`
Source Audit: `audits/2026-05-31-latent-pollution-research-audit.md`

Definition:

Latent Pollution Research investigates unwanted carryover from prior visual patterns, reference influence, style influence, or generation history into a new output.

Boundary:

Latent Pollution Research is not normal artistic consistency, deliberate style continuity, approved character DNA preservation, approved VCAVS consistency, or intentional reference use.

Candidate Symptoms:

- previous subject elements returning
- old mecha / costume / texture DNA remaining
- style residue after reset
- unwanted motif carryover
- character face similarity across unrelated subjects
- reference influence overpowering current intent
- visual pattern contamination between tests

Related Records:

- Character Lock Research
- Replacement Workflow Research
- Drift-resistant Runtime
- Character Registry
- Anchor Registry
- VCA Test Case Protocol
- Independent Comparative Generation

## RESEARCH-00004｜Replacement Workflow Research

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-replacement-workflow-research.md`
Source Audit: `audits/2026-05-31-replacement-workflow-research-audit.md`

Definition:

Replacement Workflow Research investigates the conditions under which replacement succeeds, fails, or becomes diluted by existing latent, composition, style, or reference influence.

Boundary:

Replacement Workflow Research is not Character DNA Anchor itself, Appearance Anchor itself, simple editing instruction, VCAVS package, VCL code, or general image editing.

Candidate Failure Modes:

- target character not replacing original subject
- identity diluted by original latent structure
- old pose / face / costume residue remaining
- replacement succeeds only partially
- multi-person scenes weakening character lock
- composition inheritance hiding true replacement weakness
- replacement output becoming a hybrid rather than the intended subject

Related Records:

- Character Lock Research
- Latent Pollution Research
- Character Registry
- Anchor Registry
- Drift-resistant Runtime
- VCA Test Case Protocol
- Independent Comparative Generation
- Shared Composition Collapse Prevention

## Current Follow-up

- Add structured test evidence for HSD and HF before any Freeze promotion.
- Re-audit Character Lock Research, Latent Pollution Research, and Replacement Workflow Research after structured replacement tests are recorded.
- Maintain item-by-item audit for future status changes.
