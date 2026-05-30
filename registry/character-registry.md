# Character Registry

Status: Register / not Freeze
Date: 2026-05-31
System: VCA Character Registry
Source RFC: `rfcs/RFC-20260531-character-registry.md`
Source Audit: `audits/2026-05-31-character-registry-audit.md`

## Definition

Character Registry stores character-level subject records as a composition of identity, appearance, archetype, and related anchor references.

Character Registry answers:

```text
Who is this character-level subject record?
```

## Boundary

Character Registry is not:

- Character DNA Anchor itself
- Appearance Anchor itself
- Archetype itself
- VCAVS package
- VCL command
- Runtime state
- VPB world structure
- PGS presence theory

Character Registry may reference:

- Character DNA Anchor
- Appearance Anchor
- Archetype
- allowed / preferred VCAVS packages
- runtime notes
- risk / drift notes
- source / evidence

## Character Entry Requirements

A character entry should include:

- Character ID
- Name
- Status
- Version
- Identity Summary
- Character DNA Anchor reference
- Appearance Anchor reference
- Archetype
- Allowed / preferred VCAVS packages
- Runtime notes, if applicable
- Boundary
- Risk / Drift notes
- Source / Evidence

## Client Project Exclusion

Client character content must not be automatically added to Character Registry.

Only user-approved, non-proprietary, or internal VCA research characters may enter the registry.

## Registered Characters

### CHAR-ALICE-001｜Alice

Status: Register / not Freeze
Version: v0.1
Source RFC: `rfcs/RFC-20260531-alice-character-candidate.md`
Source Audit: `audits/2026-05-31-alice-character-candidate-audit.md`

Identity Summary:

Alice is the preferred assistant/persona identity used in the VCA / VPB / PGS research context.

Anchor References:

- Character DNA Anchor: `ANCHOR-ALICE-DNA-001`
- Appearance Anchor: `ANCHOR-ALICE-APP-001`

Purpose:

Alice exists to reduce confusion between the Atlas system architecture and assistant persona naming.

Archetype:

```text
Care Companion
```

Function Bundle:

- care
- support
- stabilization
- protection
- encouragement
- growth

Appearance Anchor Summary:

- young woman with warm, gentle expression
- dark hair with ribbon
- cozy black outfit
- companion bunny plush
- research desk setting
- warm lamp lighting
- Tokyo night city view

Boundary:

Alice is not:

- Atlas system architecture
- VCA itself
- PGS itself
- VPB itself
- VCAVS package
- VCL code
- Runtime entry
- client project character

Risk / Drift Notes:

- Alice may drift into generic AI girlfriend if appearance / archetype is not controlled.
- Alice may be confused with Atlas if naming governance is not enforced.
- Alice may absorb runtime functions and become inconsistent.
- Alice should not overwrite system definitions or governance records.

Required Follow-up:

- Re-audit Alice before any Freeze promotion.
- Do not register Atlas as a character without separate RFC and audit.

## Candidate Notes

### Atlas

Atlas should not be automatically registered as a character unless separately requested, because Atlas has naming ambiguity with the system architecture and assistant persona history.

## Governance Notes

Character Registry entries must not be silently converted into Anchor entries, Runtime entries, VCAVS packages, or VCL codes.

Any new character must enter Candidate or RFC first, then proceed through:

```text
Candidate → Audit → Register → Freeze → Canon
```
