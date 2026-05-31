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

---

## STYLE-RESEARCH-00002｜Premium Graphic Character Style Research

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-premium-graphic-vcl-vcavs-candidate.md`
Source VCL Audit: `audits/2026-05-31-premium-graphic-vcl-category-revision-audit.md`
Source VCAVS Audit: `audits/2026-05-31-premium-graphic-character-style-vcavs-register-audit.md`
Linked VCL: `P｜Premium Graphic`, `P1`, `P2`, `P3`, `P4`
Linked VCAVS: `VCAVS-REGISTER｜Premium Graphic Character Style`

## Definition

Premium Graphic Character Style Research studies a low-render-frequency, shape-first commercial graphic character direction. Its purpose is to identify when a character image becomes premium through shape dominance, limited palette, flat graphic rendering, and large readable surface blocks rather than through SSR effects, cinematic lighting, luxury illustration detail, or character-sheet rendering.

This research record is broader than the VCAVS package. The VCAVS package stores only the reusable VCL mapping. This research record stores the observed style logic, failure modes, archetype behavior, and validation notes that led to the VCL / VCAVS registration.

## Core Principle

```text
Primary Shape Dominance before Illustration Detail
```

Premium Graphic succeeds when the image reads first as a small number of dominant graphic masses. Hair, clothing, props, and body shapes must support primary mass readability before they function as illustrated detail.

The research refined the original idea of `Graphic Shape Hierarchy` into `Shape Dominance Hierarchy`. The distinction is important: hierarchy alone is insufficient if secondary shapes remain too active. The primary shape must dominate.

## Confirmed VCL Extraction

The research produced the following Register / not Freeze VCL controls:

```text
P1｜Shape Dominance Hierarchy
P2｜Limited Premium Palette
P3｜Flat Graphic Rendering
P4｜Graphic Surface Block
```

These four controls are considered the Premium Graphic core at Register level.

The following controls were intentionally excluded from the Premium Graphic core after audit:

```text
Icon Prop Readability
Commercial Poster Readability
```

Icon prop readability may require a future object / prop governance layer. Commercial poster readability may belong to composition, delivery, or VCAVS package function language rather than Premium Graphic core.

## Validation Summary

### Himeko Test

The Himeko test initially failed because the image drifted into Luxury Character Sheet Drift. The generated images relied on hair rendering, costume detail, gold ornament, and poster layout instead of primary shape dominance.

After multiple refinements, Himeko reached Conditional Pass when the character was reduced to major masses such as red hair mass, black cape mass, white dress mass, and red inner mass. However, mature female fashion-character subjects remain high risk because they easily return to luxury anime rendering and character-sheet logic.

Finding:

```text
Long-proportion female characters can enter Premium Graphic, but require strong anti-luxury and anti-sheet control.
```

### Sun Wukong Mascot Test

The Sun Wukong mascot test produced the clearest shape pass. The image succeeded because it used readable primary masses such as head, scarf, staff, and body. This confirmed that mascot and iconic-character archetypes naturally support shape-first logic.

Finding:

```text
Mascot archetypes enter Shape Dominance Hierarchy more easily than fashion-character archetypes.
```

### Acheron Test

The Acheron test produced a strong conditional pass because the umbrella and sword created natural primary icon shapes. The visual style succeeded without relying on luxury rendering. The subject showed that an iconic hero character can sit between mascot and full character illustration.

Finding:

```text
Iconic hero characters with strong primary objects can stabilize Premium Graphic style.
```

### Yang Guifei Chinese Heroine Test

The Yang Guifei test showed insufficient character DNA, but the style itself passed. This is important because VCAVS is not character DNA. The test confirmed that a Chinese heroine archetype can support the Premium Graphic visual style even when identity fidelity is weak.

Finding:

```text
Style pass and Character DNA pass must be evaluated separately.
```

## Major Drift Patterns

### Luxury Character Sheet Drift

Luxury Character Sheet Drift occurs when a Premium Graphic attempt becomes a polished character design sheet or luxury anime poster. It usually introduces hair shine, fabric rendering, gold ornament density, costume detail, typography, back views, color swatches, or infographic panels.

Observed path:

```text
Character
↓
Setting Sheet
↓
Luxury Rendering
↓
Detail Accumulation
```

This is currently the most important failure mode for mature female and fashion-character subjects.

### Character Illustration Drift

Character Illustration Drift occurs when the image remains a normal anime character illustration rather than becoming shape-first graphic language. It may still look good, but the primary silhouette is supported by many small illustrated elements instead of dominant masses.

### Poster Layout Drift

Poster Layout Drift occurs when typography, film-release graphics, or promotional layout make the image appear graphic while the character itself remains too illustrative. Poster layout should not be treated as proof of Premium Graphic style.

### Character DNA Confusion

Character DNA Confusion occurs when a subject fails likeness or identity but passes style. This does not invalidate VCAVS style validation because VCAVS is not character DNA. Character fidelity should be handled by Character Registry, Character Lock, or separate DNA systems.

## Relationship to VCAVS

The linked VCAVS package is:

```text
VCAVS-REGISTER｜Premium Graphic Character Style
```

Mapping:

```text
P1 + P2 + P3 + P4 + X5
```

The VCAVS package stores the reusable VCL mapping only. It must not store long prompts, character DNA, archetype-specific repair instructions, or the full research theory.

## Relationship to VCL

Premium Graphic Style Research informed the P｜Premium Graphic VCL category. VCL stores only concrete visual control codes.

The research supports P1 being defined as Shape Dominance Hierarchy rather than generic Graphic Shape Hierarchy.

## Relationship to Character Systems

This research does not solve character DNA fidelity.

For example, Yang Guifei can pass Premium Graphic style while failing as Yang Guifei. Himeko can partially pass style while still requiring character identity repair. These should not be treated as VCAVS failures unless the visual style itself fails.

## Boundary

Premium Graphic Character Style Research is not:

- VCAVS package itself
- VCL code itself
- long prompt
- runtime
- character DNA
- worldbuilding
- poster typography system
- prop readability system
- mecha governance system
- generic flat anime style
- generic mascot style

## Risks

- Over-broad use of Premium Graphic as a vague style label.
- Confusion between style pass and character DNA pass.
- Mature female characters drifting into Luxury Character Sheet Drift.
- Poster typography being mistaken for graphic style.
- Mascot success being over-generalized to full character illustration.
- Premature Freeze before more zero-latent validation.

## Current Follow-up

- Continue zero-latent validation for mature female fashion-character subjects.
- Keep Character DNA evaluation separate from VCAVS style evaluation.
- Monitor whether P1 requires future wording refinement.
- Consider separate research for Graphic Mascot if mascot cases continue to behave differently from long-proportion characters.
- Do not Freeze `VCAVS-REGISTER｜Premium Graphic Character Style` until additional stability evidence exists.
