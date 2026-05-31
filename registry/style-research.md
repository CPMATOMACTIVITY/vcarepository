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

---

## STYLE-RESEARCH-00003｜Shape Discipline and Fantasy Drift Research

Status: Register / not Freeze
Source Conversation: `2026-05-31｜Yu Taijun / Mu Guiying Japanese Prestige Style Test`
Related Research: `STYLE-RESEARCH-00002｜Premium Graphic Character Style Research`

## Definition

Shape Discipline and Fantasy Drift Research studies the failure and recovery pattern that occurs when a historical character is pushed toward a prestige illustrative style before the character archetype has been sufficiently locked.

The research began as a test of Japanese prestige illustration direction for Yu Taijun and Mu Guiying. The test showed that a desired reference feeling can be misread as surface decoration, paper texture, calligraphy, ink splashes, ornamental costume, and mythic fantasy atmosphere. These surface features may produce attractive images, but they can also overwrite the intended character archetype.

## Core Principle

```text
Character Identity before Style Identity
```

A character image should first preserve the intended archetype, role, and identity logic. Style should support character readability. Style should not replace the character with a generic visual archetype such as fantasy maiden, holy empress, celestial priestess, or decorative mythic icon.

## Key Finding

The research separated style language from shape language.

```text
Style Language ≠ Shape Language
```

A style reference may contain useful shape logic, but AI generation often extracts the wrong layer. It may copy surface markers such as ink texture, paper grain, calligraphy, and decorative linework while missing the more important shape logic: mass hierarchy, silhouette authority, ornament suppression, and controlled information reduction.

## Confirmed Research Concepts

### Shape Discipline

Shape Discipline is the use of large readable masses, silhouette control, reduced ornament frequency, and detail reduction resilience to protect character appeal and archetype readability.

It is not a new style by itself. It is a governance principle that may inform VCL, VCAVS, Art Bible modules, or future runtime controls after separate audit.

### Fantasy Drift

Fantasy Drift occurs when a character with a concrete archetype is overwritten by a generic prestige-fantasy archetype. In the test, a military heroine could drift into a fantasy maiden, and an elder war matriarch could drift into a holy empress or mythic priestess.

Fantasy Drift is especially likely when prestige, mythic, Japanese historical, ink-wash, paper, gold ornament, calligraphy, and ceremonial language are stacked without strong archetype protection.

## Validation Summary

### Yu Taijun Test

The Yu Taijun test showed that elder authority can survive mythic illustration treatment better than young military hero identity. The image produced a strong decorative mythic portrait feeling, but it also moved away from political and military realism toward sacred authority.

Finding:

```text
Elder authority characters may tolerate mythic portrait drift, but military-political realism can be weakened by holy-empress bias.
```

### Mu Guiying Failed Mythic Test

The first Mu Guiying test failed because the character became a decorative fantasy maiden / celestial warrior rather than a young female military commander. The result was visually interesting but failed archetype integrity.

Finding:

```text
A beautiful image can fail if the intended archetype is overwritten.
```

### Mu Guiying Shape Discipline Recovery Test

The later Mu Guiying test recovered part of the commander archetype by restoring spear presence, military stance, black-white-red mass structure, and reduced background overload. However, it remained only a partial pass because hair strands, armor segmentation, modern anime beauty face, and decorative brush energy still weakened full shape discipline.

Finding:

```text
Shape recovery requires reduction, not additional prestige decoration.
```

## Major Drift Patterns

### Surface-Style Extraction Drift

Surface-Style Extraction Drift occurs when AI generation extracts visible surface cues from a target direction while missing the structural logic. It may reproduce ink, paper, calligraphy, gold accents, brush splashes, or ornamental costume while failing to preserve the intended shape discipline.

### Fantasy Maiden Drift

Fantasy Maiden Drift occurs when a female military or historical character becomes a generic ethereal beauty, celestial priestess, or passive mythic heroine. This usually weakens action identity, leadership presence, and hero-object integration.

### Holy Empress Drift

Holy Empress Drift occurs when an elder or sovereign historical character becomes overly sacred, divine, or ceremonial. It may be visually strong but can weaken human political authority and realism.

### AI Brush Noise Drift

AI Brush Noise Drift occurs when ink-wash or illustrative styles use brush splashes, hair strands, flying marks, paper cracks, and decorative noise to simulate high-end artistry. These additions can increase AI-feeling and reduce shape clarity.

## Relationship to VCAVS

This research is not yet a VCAVS package.

Potential future VCAVS checks may include:

```text
Archetype Integrity Check
Fantasy Drift Detection
Shape-before-Detail Check
Mass Dominance Check
Hero Object Integration Check
Detail Reduction Resilience Check
```

These checks require separate Candidate / RFC / Audit before becoming VCAVS entries.

## Relationship to VCL

This research may inform future VCL controls for:

```text
Shape Discipline
Mass Dominance
Ornament Suppression
Hero Object Integration
Fantasy Drift Prevention
```

However, this registry entry does not itself create new VCL codes.

## Relationship to Style Research

This entry supports and extends earlier Premium Graphic findings. Both directions confirm that premium character appeal often comes from primary shape dominance and controlled information reduction rather than detail accumulation.

Unlike Premium Graphic, this research is not limited to flat graphic commercial style. It applies to prestige historical illustration, ink-wash character poster direction, and mythic portrait direction.

## Boundary

Shape Discipline and Fantasy Drift Research is not:

- a VCAVS package
- a VCL code
- a runtime prompt
- a named artist imitation system
- a general Japanese style label
- a full historical realism system
- a character DNA anchor

The research must not be used as a shortcut to imitate a specific living artist. Its value is in the general visual principles of shape control, character protection, and drift detection.

## Risks

- Confusing Shape Discipline with a style label.
- Treating Fantasy Drift as always bad, even when mythic transformation is intentional.
- Over-correcting into bland low-detail art.
- Mistaking ink-wash surface effects for structural shape control.
- Treating a character DNA failure as a style failure without separate evaluation.
- Using living-artist names as runtime shortcuts instead of extracted general principles.

## Current Follow-up

- Test Shape Discipline on more Chinese historical heroes and heroines.
- Separate character archetype lock from style direction in future prompts.
- Audit whether Archetype Integrity Check should become a VCAVS validation item.
- Audit whether Hero Object Integration belongs to VCL, VCAVS, or a separate object / prop governance layer.
- Continue evaluating whether Shape Discipline is better stored as Art Bible principle, VCL extraction, or VCAVS check.

---

## STYLE-RESEARCH-00004｜Historical Ink and Wash

Status: Secondary Style Discovery / Register / not Freeze
Source Conversation: `2026-05-31｜Yu Taijun / Mu Guiying Japanese Prestige Style Test`
Parent Research: `STYLE-RESEARCH-00003｜Shape Discipline and Fantasy Drift Research`
Merged From: `STYLE-RESEARCH-00004｜Decorative Mythic Ink Portrait`, `STYLE-RESEARCH-00005｜Ink-Wash Heroic Character Poster`

## Definition

Historical Ink and Wash is a culturally rooted commercial visual style that uses ink rhythm, paper-space composition, limited mineral color, calligraphic structure, brush energy, and historical-cultural atmosphere to create premium visuals across character, architecture, object, poster, editorial, cultural branding, and IP subjects.

It is not limited to historical characters, martial subjects, or mythic portraiture. It may support mythic portrait visuals, heroic poster visuals, heritage posters, artbook covers, cultural packaging, game event visuals, editorial design, architectural culture posters, and premium cultural IP communication.

## Core Principle

```text
Historical-cultural atmosphere through ink rhythm, paper space, and controlled visual restraint
```

The style succeeds when ink, paper, calligraphic rhythm, limited color, and cultural atmosphere support the subject rather than replace it with generic ink-wash decoration.

## Mode A｜Mythic Portrait Mode

Mythic Portrait Mode presents a subject as a calm mythic-cultural icon within a designed paper field. It is useful for legendary figures, elder authority, divine figures, cultural symbols, heritage objects, and artbook chronicle presentation.

Visual behavior:

- parchment or beige paper atmosphere
- ink linework and fine illustrative contour
- muted gold, black, brown, and mineral accent colors
- calm frontal or three-quarter presentation
- icon-like dignity rather than action posing
- decorative but restrained calligraphy / seal / manuscript elements
- low literal background depth
- mythic or ceremonial atmosphere

Risk profile:

```text
Fantasy / Mythic Drift: High
Subject Identity Risk: Medium to High
Shape Discipline: Medium
Commercial Polish: High
Historical Realism: Low to Medium
```

## Mode B｜Heroic Poster Mode

Heroic Poster Mode uses ink-wash energy, black-white-red contrast, weapon-led or object-led composition, and simplified paper-space background to present a subject with stronger impact and commercial readability.

This mode is not limited to warriors. Weapon-led composition may generalize into object-led, architecture-led, vehicle-led, mascot-led, or product-led silhouette systems when the subject has a strong primary visual axis.

Visual behavior:

- white or pale paper-space background
- black, white, and red or limited mineral colors as primary impact colors
- weapon-led, object-led, architecture-led, or vertical / diagonal axis composition
- ink-wash brush energy with controlled flying marks
- subject-centered commercial poster framing
- simplified background rather than literal scene depth
- strong stance, strong silhouette, or strong cultural object dominance
- moderate detail with risk of segmentation overload

Risk profile:

```text
Fantasy / Archetype Drift: Medium
Subject Identity Risk: Medium
Shape Discipline: Medium
Commercial Polish: Medium to High
Primary Object Dependency: High
AI Brush Noise Risk: Medium to High
```

## Potential Future Modes

Future validation may add:

```text
Mode C｜Cultural Poster Mode
Mode D｜Architecture / Heritage Mode
Mode E｜Object / Product Chronicle Mode
```

These modes should not be added as governed subtypes until more examples exist.

## Visual Features

Historical Ink and Wash may include:

- ink rhythm and wash atmosphere
- paper-space composition
- limited mineral color palette
- calligraphic structure
- restrained seal / manuscript / typography elements
- brush energy used as composition support
- simplified literal background depth
- cultural atmosphere before literal realism
- subject-first readability

## Best Use

Historical Ink and Wash may support:

- historical or mythic characters
- martial heroes and heroines
- cultural architecture and heritage locations
- symbolic objects and premium products
- cultural IP posters
- artbook and editorial covers
- game event visuals
- museum-style commercial communication
- traditional culture branding

## Risks

- Surface Ink Noise.
- Cultural Ornament Overload.
- Subject Identity Loss.
- Brush Energy Overuse.
- Paper Texture Cliche.
- Calligraphy Decoration Drift.
- Generic mythic-cultural atmosphere replacing the intended subject.
- Mistaking ink-wash surface effects for structural shape control.

## VCAVS Notes

Historical Ink and Wash may pass commercial polish while failing subject identity. It should be evaluated separately from character DNA, architecture fidelity, object identity, or brand identity.

Suggested future checks:

```text
Subject Identity Check
Archetype / Subject Drift Detection
Surface Ink Noise Check
Primary Object / Axis Integration Check
Cultural Ornament Density Check
Brush Energy Support Check
```

These checks require separate Candidate / RFC / Audit before becoming VCAVS entries.

## Boundary

Historical Ink and Wash is not:

- Shape Discipline itself
- a named artist style
- strict historical realism
- generic wuxia ink style
- generic Chinese ink filter
- VCAVS package
- VCL code
- character DNA anchor
- architecture fidelity system
- brand identity system

## Relationship to Shape Discipline and Fantasy Drift Research

Historical Ink and Wash is a style research entry. Shape Discipline and Fantasy Drift Research is the broader control research that explains why this style may succeed or fail.

Historical Ink and Wash should use Shape Discipline when subject identity, silhouette, mass hierarchy, or commercial readability are important. However, it can intentionally allow mythic drift when the brief requires mythic-cultural transformation.

## Current Follow-up

- Validate with non-character subjects, especially architecture, heritage locations, symbolic objects, and cultural products.
- Test whether Mode B can stabilize object-led or architecture-led compositions without increasing brush noise.
- Audit whether Historical Ink and Wash should later become a governed style package.
- Keep subject identity evaluation separate from style pass / fail.
