# Style Research Registry

Status: Register / not Freeze
Date: 2026-05-31
System: VCA Style Research / Art Bible / Visual Pipeline Governance

## Purpose

This registry stores style research records that are important to VCA visual production but are not yet VCAVS packages, VCL codes, or runtime entries.

Style Research records may later inform Art Bible modules, VCAVS packages, or VCL expansions, but they must not be silently converted into those layers.

## Governance

Entries must enter through:

```text
Candidate → RFC → Audit → Register → Freeze → Canon
```

## STYLE-RESEARCH-00001｜SRA Family

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-sra-family.md`
Source Audit: `audits/2026-05-31-sra-family-rfc-audit.md`
Source Repository Audit: `audits/AUDIT-SRA-FAMILY-001-sra-family-repository-audit.md`

Definition:

SRA's primary goal is not to increase realism.

SRA's primary goal is to preserve Anime Identity while increasing semi-real or cinematic plausibility.

Core Principle:

```text
Anime Identity Preservation inside Semi-real Rendering
```

## SRA Core

SRA is a visual research direction concerned with preserving anime character identity, appeal, and stylization while increasing semi-real lighting, anatomy, material behavior, and cinematic plausibility.

SRA should preserve:

- anime character appeal
- recognizable anime identity
- controlled facial stylization
- semi-real lighting behavior
- believable material logic
- commercial illustration quality
- reduced AI-feeling

SRA should avoid:

- full photorealism
- cosplay realism
- movie-real person replacement
- over-rendered CG feeling
- generic AI beauty face
- loss of anime identity
- excessive adultization
- uncontrolled detail density

## SRA Clean

SRA Clean is SRA with stronger AI-contamination reduction and commercial readability control.

It may support:

- artifact reduction
- cleaner silhouette
- lower HF texture noise
- reduced AI-feeling
- stronger subject readability

It should not mean:

- low detail
- bland rendering
- loss of character charm
- generic clean anime face

## SRA Safe

SRA Safe is SRA with stronger commercial delivery safety, healthy presentation, and reduced sensitivity risk.

It may support:

- healthy character presentation
- commercial-safe body language
- reduced sensitivity risk
- stable character appeal without adult framing

It should not mean:

- removing beauty
- removing charm
- removing personality
- making the character visually boring

## Boundary

SRA is not:

- VCAVS package
- VCL code
- Runtime
- Character DNA Anchor
- Appearance Anchor
- PGS Presence theory
- VPB worldbuilding
- generic anime style
- generic semi-real style

## Relationship to Other Systems

### Semi-real Anime

Semi-real Anime is a broad style space.

SRA is a governed production/research subset focused on anime identity preservation inside semi-real rendering.

### Anime Gravure

SRA may overlap with Anime Gravure when semi-real body rendering, photographic lighting, or healthy commercial sensuality are involved.

Anime Gravure emphasizes photography, pose, atmosphere, and character appeal.

SRA emphasizes anime identity preservation under semi-real rendering pressure.

### Art Bible

SRA may later become an Art Bible module after separate audit.

### VCAVS

SRA is broader than a single VCAVS package.

Future VCAVS packages may use SRA-inspired VCL mappings, but SRA itself should not be treated as VCAVS.

### VCL

SRA should not become a VCL code unless specific visual control commands are extracted and audited.

## Risks

- Definition drift into generic semi-real anime
- Confusion with VCAVS package
- Confusion with safety policy
- Over-cleaning that reduces charm
- Over-realism that damages anime appeal
- Reuse as a vague prompt word without governance

## Current Follow-up

- Add visual examples and benchmark references when available.
- Audit whether SRA should later become an Art Bible module.
- Do not create VCAVS mapping without separate Candidate / Audit.
- Do not Freeze until more example-based validation exists.
