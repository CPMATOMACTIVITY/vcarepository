# Audit｜Character Registry Definition v0.2

Status: Register Decision
Date: 2026-06-01
Audited RFC: `rfcs/RFC-20260601-character-registry-v0.2.md`
Related Registry: `registry/character-registry.md`

## Audit Question

Should Character Registry Definition v0.2 be accepted as a Register-level revision direction for the Character Registry framework?

## Current Baseline

Character Registry v0.1 is currently Register / not Freeze.

It stores character-level subject records as identity, appearance, archetype, and related anchor references.

This is safe and useful for basic identity management, but insufficient for newer research cases involving:

- character translation across worlds / visual styles
- character pattern preservation
- subject type differentiation
- facial pattern differentiation
- collapse risk detection

## Evidence From Recent Research

### Yang Guifei

Recent testing showed that Yang Guifei cannot be preserved by costume, location, or generic beauty alone.

Required preservation layers include:

- Attraction
- Presence
- Voluptuous / body abundance
- Abundance / life vitality
- Imperial Confidence
- Fragility

This requires Character Pattern Stack support.

### Wu Zetian

Initial testing showed that Wu Zetian risks collapsing into generic queen / luxury woman unless Authority, Intelligence, Legitimacy, Presence, and Loneliness are defined as pattern layers.

### Alice

Alice is better described as a Relationship Subject first and Character Subject second. This requires Subject Type support beyond simple character identity.

### Zaku Musume

Zaku Musume requires Character + Civilization-linked subject handling. It cannot be preserved by object features alone.

### Facial Pattern Isolation Test

When costume, background, hair, and props were removed, Yang Guifei, Wu Zetian, Alice, and Zaku Musume collapsed toward a Generic Premium Female Face.

This supports the need for Facial Pattern Layer and Character Facial Collapse risk fields.

## Findings

### Finding 1｜v0.1 is correct but incomplete

The current Character Registry v0.1 should not be rejected. It remains valid as a basic identity / anchor registry.

However, v0.1 does not sufficiently support pattern-based character reconstruction.

### Finding 2｜Subject Type is required

Character Registry must support Subject Type because some characters are not purely Character Subjects.

Examples:

```text
Alice = Relationship Subject first
Zaku Musume = Character + Civilization-linked Subject
Yang Guifei = Character Subject with civilization / impermanence secondary layer
```

### Finding 3｜Character Pattern Stack is required

Archetype alone is insufficient.

A character may require multiple pattern layers to avoid reduction into a generic label.

### Finding 4｜Facial Pattern Layer is required

Facial identity cannot be left to Beauty Latent. A dedicated Facial Pattern Layer is required to reduce Character Facial Collapse.

### Finding 5｜Translation Rules are required

Character translation research shows that a character may persist across visual styles or worlds only if non-object patterns are preserved.

### Finding 6｜Collapse Risk fields are required

New risks should be recorded at the character level, including:

- Beauty Latent Collapse
- Character Facial Collapse
- Pose Shortcut Collapse
- Body Shortcut Collapse
- Costume Dependency
- Location Replacement Error
- Style / VCAVS Override
- Analysis Latent Leakage

## Decision

Accept `Character Registry Definition v0.2` as:

```text
Status: REGISTER
```

It is not yet Freeze.

## Reason

The RFC is supported by multiple research cases, but the revised schema has not yet been fully applied to live character entries.

Recommended next step is to create one or more v0.2 character entry drafts, beginning with:

```text
CP-TG02｜Yang Guifei / Imperial Radiance
CP-WZT01｜Wu Zetian / Authority Subject Candidate
CHAR-ALICE-001 v0.2 revision candidate
```

## Boundary

This audit does not update `registry/character-registry.md` directly.

No existing Freeze / Register entry is silently mutated.

A future registry update should reference this audit and the RFC.
