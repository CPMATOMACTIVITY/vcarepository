# RFC｜Character Registry

RFC ID: RFC-20260531-005
Status: Candidate
Date: 2026-05-31
Target System: Character Registry
Proposal Type: Registry Candidate
Reviewer: Gavin / Alice

## Title

Character Registry Candidate

## Summary

This RFC proposes creating a Character Registry for VCA-related character records. Character Registry must be separated from Character DNA Anchor, Appearance Anchor, Archetype, VCAVS, VCL, Runtime, VPB, and PGS.

The purpose is to store character-level records without silently mixing identity, appearance, role, visual style package, and runtime state.

## Reason / Problem

Character-related records have appeared repeatedly in VCA research, especially around Alice / Atlas, Character DNA, Appearance Anchor, Archetype, and companion roles.

Without a Character Registry, character records may be mixed into Anchor Registry, Runtime Registry, VCAVS packages, or PGS / VPB systems.

## Existing Records Affected

Potential future records:

```text
registry/character-registry.md
registry/anchor-registry.md
registry/runtime-registry.md
systems/vca-definition.md
```

## Proposed Candidate Direction

Character Registry should store character-level records as a composition of identity, appearance, archetype, and related anchors.

A character record should not itself be a VCAVS package or VCL command.

## Candidate Character Record Fields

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

## Boundary Candidate

Character Registry answers:

```text
Who is this character-level subject record?
```

Character DNA Anchor answers:

```text
What identity pattern must remain stable?
```

Appearance Anchor answers:

```text
What appearance pattern must remain stable?
```

VCAVS answers:

```text
Which predefined VCL package is used?
```

Runtime answers:

```text
What is the system doing right now?
```

## Risk

- Character records may absorb appearance anchors and become too rigid.
- Character records may absorb runtime roles and become inconsistent.
- Character records may absorb VCAVS packages and confuse identity with style.
- Client character content must not be automatically added due to client project exclusion rules.

## Compatibility

Compatible extension. Does not modify existing frozen VCA / VCAVS / VCL records.

## Audit Checklist

- [ ] Confirm Character Registry purpose
- [ ] Define boundary versus Anchor Registry
- [ ] Define boundary versus Runtime Registry
- [ ] Define boundary versus VCAVS / VCL
- [ ] Confirm client project exclusion rule applies
- [ ] Decide whether Alice can enter Register and under what status
- [ ] Avoid silent mutation of existing VCA records

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
