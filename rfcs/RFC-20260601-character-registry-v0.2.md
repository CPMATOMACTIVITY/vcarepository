# RFC-20260601｜Character Registry Definition v0.2

Status: Candidate
Date: 2026-06-01
System: VCA / VPB / PGS Character Architecture
Related Records:
- `registry/character-registry.md`
- `rfcs/RFC-20260531-character-registry.md`
- `audits/2026-05-31-character-registry-audit.md`
- `rfcs/RFC-20260601-vcavs-subject-style-boundary.md`

## Purpose

This RFC proposes Character Registry Definition v0.2.

The current Character Registry v0.1 safely stores character-level subject records as a composition of identity, appearance, archetype, and related anchor references. However, recent PGS / VPB / VCA research shows that character identity persistence across visual styles, worlds, and translations requires additional layers.

## Current v0.1 Definition

Current Character Registry v0.1 answers:

```text
Who is this character-level subject record?
```

It includes:

- Character ID
- Name
- Status
- Version
- Identity Summary
- Character DNA Anchor reference
- Appearance Anchor reference
- Archetype
- Allowed / preferred VCAVS packages
- Runtime notes
- Boundary
- Risk / Drift notes
- Source / Evidence

## Problem

v0.1 is useful for basic character registry and anchor management, but does not yet represent:

- Subject Type
- Character Pattern Stack
- Facial Pattern Layer
- Body / Presence Pattern notes
- Character Translation rules
- Pattern Reinterpretation boundaries
- Non-dependency rules
- Character Facial Collapse risks
- Beauty Latent risks
- validation cases

This makes v0.1 insufficient for characters such as Yang Guifei, Wu Zetian, Alice, or Zaku Musume when the goal is not only appearance preservation but character reconstruction across visual styles or worlds.

## Proposed v0.2 Definition

Character Registry stores character-level subject records as structured identity records composed of identity, subject type, archetype, pattern stack, facial pattern, body/presence pattern notes, anchors, appearance references, translation boundaries, and drift risks.

Character Registry v0.2 answers:

```text
Who is this character-level subject record?
```

and:

```text
What must be reconstructed for this character to remain itself across visual styles, worlds, and translations?
```

## Proposed v0.2 Entry Schema

A v0.2 character entry should include:

- Character ID
- Name
- Status
- Version
- Subject Type
- Identity Summary
- Core Function
- Archetype
- Character Pattern Stack
- Facial Pattern Layer
- Body Pattern notes
- Presence Pattern notes
- Character DNA Anchor reference
- Appearance Anchor reference
- Allowed / preferred VCAVS packages
- Visual Style Language / visual intent notes, if applicable
- Translation Rules
- Non-Dependency Rules
- Boundary
- Collapse Risks
- Risk / Drift notes
- Validation Cases
- Source / Evidence

## Subject Type

Character entries should identify whether the character is primarily:

```text
ST-01 Character Subject
ST-02 Civilization-linked Character Subject
ST-03 Relationship Subject
ST-04 Emotional-linked Character Subject
ST-05 World-linked Character Subject
```

Example:

```text
Alice = Relationship Subject first, Character Subject second.
Yang Guifei = Character Subject first, Civilization / Impermanence secondary.
Zaku Musume = Character + Civilization linked subject.
```

## Character Pattern Stack

Character identity should not be reduced to archetype alone.

Example:

```text
Yang Guifei / CP-TG02 candidate:
- Attraction
- Presence
- Voluptuous
- Abundance
- Imperial Confidence
- Fragility
```

## Facial Pattern Layer

A character entry should include facial pattern guidance when identity depends on facial reconstruction.

Example candidates:

```text
Yang Guifei:
- softened rounded facial presence
- nourished vitality
- gentle abundance
- mature attraction

Wu Zetian:
- concentrated gaze
- authority pressure
- intelligence
- decision presence

Alice:
- warmth
- low-threat acceptance
- care companion presence

Zaku Musume:
- plain determination
- reliability
- endurance
```

## Translation Rules

Translation rules describe how the character remains itself across visual styles, cultures, or worlds.

Example:

```text
Yang Guifei must not depend on Tang costume alone.
The character should preserve attraction, presence, voluptuous abundance, imperial confidence, and fragility across translations.
```

## Non-Dependency Rules

Character identity should not depend on a single shortcut.

Examples:

```text
Attraction ≠ Exposure
Attraction ≠ Back Pose
Voluptuous ≠ Bust Shortcut
Yang Guifei ≠ Tang costume
Wu Zetian ≠ generic queen costume
Zaku ≠ mono-eye object only
Zeon ≠ logo only
```

## Collapse Risks

Character entries should record likely collapse modes, such as:

- Beauty Latent Collapse
- Character Facial Collapse
- Pose Shortcut Collapse
- Body Shortcut Collapse
- Costume Dependency
- Location Replacement Error
- Style / VCAVS Override
- Analysis Latent Leakage when generating analysis-adjacent artwork

## Boundary

Character Registry v0.2 is not:

- Character DNA Anchor itself
- Appearance Anchor itself
- VCAVS package
- VCL command
- Runtime state
- full VPB world structure
- full PGS theory record

It may reference those systems through IDs and evidence links.

## Candidate Status

This RFC is Candidate. It should be audited before any update to `registry/character-registry.md`.

Recommended path:

```text
Candidate → Audit → Register → Freeze → Canon
```
