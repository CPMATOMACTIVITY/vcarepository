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

## Candidate Notes

### Alice

Alice may be proposed as a Character Registry Candidate because she is an internal VCA assistant/persona research subject with existing anchors and archetype references.

Alice is not registered by this file. She requires a separate character candidate record before registration.

### Atlas

Atlas should not be automatically registered as a character unless separately requested, because Atlas has naming ambiguity with the system architecture and assistant persona history.

## Governance Notes

Character Registry entries must not be silently converted into Anchor entries, Runtime entries, VCAVS packages, or VCL codes.

Any new character must enter Candidate or RFC first, then proceed through:

```text
Candidate → Audit → Register → Freeze → Canon
```
