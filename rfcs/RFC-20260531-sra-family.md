# RFC｜SRA Family

RFC ID: RFC-20260531-025
Status: Candidate
Date: 2026-05-31
Target System: VCA Style Research / Art Bible / Visual Pipeline Governance
Proposal Type: Style Research / Module Candidate
Reviewer: Gavin / Alice

## Title

SRA Family Candidate

## Source Audit

```text
audits/AUDIT-SRA-FAMILY-001-sra-family-repository-audit.md
```

## Summary

This RFC proposes a repository definition and boundary for the SRA family of concepts, including:

- SRA
- SRA Clean
- SRA Safe

SRA has appeared repeatedly in visual research discussions but has not yet been formally classified in the VCA Repository.

## Core Problem

SRA has naming and layer ambiguity.

It may be interpreted as:

- Semi-real Anime direction
- Art Bible module
- Style research category
- VCAVS candidate
- prompt safety / sensitivity variant
- VCA visual pipeline modifier

This RFC prevents SRA from silently drifting into VCAVS, VCL, Runtime, or Art Bible without audit.

## Proposed Classification Candidate

SRA should initially be treated as:

```text
Style Research / Art Bible Module Candidate
```

not as:

```text
VCAVS package
VCL code
Runtime
Character Anchor
Presence theory
```

## Definition Candidate｜SRA

SRA is a visual research direction concerned with semi-real anime balance, where anime character appeal is preserved while rendering, lighting, anatomy, and material behavior move toward semi-real or cinematic plausibility.

SRA should preserve:

- anime character appeal
- semi-real lighting behavior
- controlled facial stylization
- believable material logic
- commercial illustration quality
- reduced AI-feeling

SRA should avoid:

- full photorealism
- cosplay realism
- over-rendered CG feeling
- generic AI beauty face
- excessive adultization
- uncontrolled detail density

## Definition Candidate｜SRA Clean

SRA Clean is a cleaner and safer execution direction of SRA, emphasizing reduced visual noise, lower artifact risk, cleaner facial structure, controlled detail density, and stronger commercial deliverability.

SRA Clean may support:

- artifact reduction
- cleaner silhouette
- lower HF texture noise
- reduced AI-feeling
- stronger subject readability

SRA Clean should not mean:

- low detail
- bland rendering
- loss of character charm
- generic clean anime face

## Definition Candidate｜SRA Safe

SRA Safe is a safety-conscious and delivery-conscious SRA variant that avoids risky sexualization, over-provocative posing, fetish framing, unclear age presentation, and client-delivery risks.

SRA Safe may support:

- healthy character presentation
- commercial-safe body language
- reduced sensitivity risk
- stable character appeal without adult framing

SRA Safe should not mean:

- removing beauty
- removing charm
- making the character visually boring
- suppressing all sensuality or personality

## Boundary Candidate

SRA is not:

- VCAVS itself
- VCL command
- Runtime
- Character DNA Anchor
- Appearance Anchor
- PGS Presence theory
- VPB worldbuilding
- generic anime style
- generic semi-real style

## Relationship to Semi-real Anime

SRA is related to Semi-real Anime but should be treated as a controlled VCA research direction rather than a broad art label.

Semi-real Anime is a broad style space.

SRA is a governed production/research subset focusing on anime appeal plus semi-real cinematic and commercial control.

## Relationship to Anime Gravure

SRA may overlap with Anime Gravure when the work involves semi-real body rendering, photographic lighting, or healthy commercial sensuality.

However, Anime Gravure is not identical to SRA.

Anime Gravure emphasizes photography, pose, atmosphere, and character appeal.

SRA emphasizes semi-real anime balance and render control.

## Relationship to Art Bible

SRA may become an Art Bible module after audit.

If registered as Art Bible module, it should store:

- purpose
- boundary
- do / do-not rules
- visual risk
- prompt sensitivity notes
- example routes

It should not store long unstable prompts as canon.

## Relationship to VCAVS

SRA should not directly become VCAVS unless decomposed into reproducible VCL mappings.

Possible future VCAVS packages may use SRA-inspired mappings, but SRA itself is broader than one package.

## Relationship to VCL

SRA should not become a VCL code unless specific visual control commands are extracted and audited.

## Risk

- Definition drift into generic semi-real anime
- Confusion with VCAVS package
- Confusion with safety policy
- Over-cleaning that reduces charm
- Over-realism that damages anime appeal
- Reuse as a vague prompt word without governance

## Recommended Decision

Candidate only.

Proceed to audit before registration.

## Proposed Registry Direction

If audit passes, SRA should enter one of:

```text
registry/style-research.md
```

or

```text
registry/art-bible-modules.md
```

The repository should not place SRA directly into VCAVS or VCL unless further decomposition is performed.

## Audit Checklist

- [ ] Confirm SRA definition
- [ ] Confirm SRA Clean definition
- [ ] Confirm SRA Safe definition
- [ ] Confirm boundary against VCAVS / VCL / Runtime
- [ ] Confirm relationship to Semi-real Anime
- [ ] Confirm relationship to Anime Gravure
- [ ] Decide registry destination
- [ ] Avoid silent registration as style package

## Final Decision

Pending audit.
