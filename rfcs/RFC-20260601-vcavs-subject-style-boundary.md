# RFC-20260601｜VCAVS Subject–Style Boundary

Status: Candidate
Date: 2026-06-01
System: VCA｜Visual Control Architecture
Related Records:
- `governance/vcl-vcavs-governance.md`
- `registry/vcavs-package-registry-v0.1.md`

## Purpose

This RFC clarifies that the principle **Visual Style ≠ Subject** applies to repository VCAVS records even when VCAVS is defined as a predefined VCL package / module mapping.

## Background

The repository currently defines:

```text
VCAVS = VCA Visual Style = Predefined VCL Package.
```

The current freeze baseline also states that VCAVS stores reusable VCL mappings and is not character DNA, presence, worldbuilding, runtime, or long prompt.

Recent research clarified a stronger boundary:

```text
Visual Style does not define what the Subject is.
Visual Style defines how the Subject is visually expressed / perceived.
```

This RFC does not replace the repository definition of VCAVS as a predefined VCL package. Instead, it adds a boundary requirement to every VCAVS package:

```text
VCAVS packages must remain Subject-independent.
```

## Proposed Revision

Add the following governance rule to VCAVS:

### Subject–Style Separation Rule

VCAVS, even as a predefined VCL package, must not define the Subject.

VCAVS may define:

- visual language
- VCL mapping
- lighting / film / composition / commercial safety tendencies
- visual constraints and boundaries
- implementation route for a reusable visual expression package

VCAVS must not define:

- character identity
- character DNA
- civilization identity
- relationship subject
- emotional subject
- world subject
- narrative identity
- canon lore

## Architecture

Recommended interpretation:

```text
Subject
↓
Pattern Stack / Character or Civilization DNA
↓
Visual Style Language / visual intent
↓
VCAVS package as reusable VCL implementation
↓
VCL execution
↓
Artwork
```

## Example

Incorrect:

```text
VCAVS-00001 Tokyo Gravure = Yang Guifei in Tokyo.
```

Correct:

```text
Subject = Yang Guifei
Character Pattern Stack = Attraction + Presence + Voluptuous + Abundance + Imperial Confidence + Fragility
VCAVS-00001 Tokyo Gravure = visual expression package used to present the Subject
```

## Risk

If the rule is not added, VCAVS names such as `Tokyo Gravure`, `Healthy Sexy`, or `Commercial Military Hero` may be misread as Subject definitions rather than visual expression packages.

This may cause:

- Location replacement mistakes
- Character DNA loss
- Profile / style override
- Subject priority collapse
- Cosplay-like object transplantation instead of pattern reinterpretation

## Status

Candidate. Requires audit before updating frozen VCAVS governance or registry files.
