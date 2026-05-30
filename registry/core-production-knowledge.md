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

Status: Register / Freeze Candidate
Source RFC: `rfcs/RFC-20260531-fish-scale-artifact.md`
Source Audit: `audits/2026-05-31-fish-scale-artifact-audit.md`

Definition:

Fish Scale Artifact is an unwanted AI-generated texture artifact characterized by dense, repeated, irregular micro-patterns that resemble scale-like, glitter-like, or broken-surface texture pollution.

Boundary:

This is not intentional armor texture, textile weave, cultural ornament, creature design, engraving, or purposeful material detail.

It should be identified only when the pattern is unwanted, not required by design or material logic, and increases visual noise or AI-feeling.

Production Impact:

- visual noise
- reduced premium feeling
- increased AI-feeling
- commercial delivery risk

Commercial Review Rule Candidate:

If this artifact is clearly visible and affects the main subject or commercial surface quality, the output should be treated as a delivery-risk candidate.

Related Research:

- HF Research
- HSD Research
- Detail Hierarchy Truth Framework
- Commercial Delivery Failure Rule
- X5 Commercial Delivery Safety

Required Follow-up:

- Connect to Commercial Delivery Failure Rule.
- Connect to Detail Hierarchy Truth Framework.
- Connect to HF / HSD research after those entries are registered.
- Conduct final Freeze review before promotion.

## FRAMEWORK-00001｜Detail Hierarchy Truth Framework

Status: Register / Freeze Candidate
Source RFC: `rfcs/RFC-20260531-detail-hierarchy-truth-framework.md`
Source Audit: `audits/2026-05-31-detail-hierarchy-truth-framework-audit.md`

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

Failure Symptoms:

- all areas having similar detail density
- background competing with subject
- decorative noise overpowering face or silhouette
- fake micro-detail filling empty areas
- texture density becoming the image focus
- subject losing commercial readability
- viewer attention becoming scattered

Related Research:

- Fish Scale Artifact
- HF Research
- HSD Research
- Commercial Delivery Failure Rule
- X5 Commercial Delivery Safety
- Cinematic Focus Runtime

Required Follow-up:

- Connect to HF / HSD research after those entries are registered.
- Connect to Commercial Delivery Failure Rule.
- Conduct final Freeze review before promotion.
