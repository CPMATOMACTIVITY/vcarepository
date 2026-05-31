# RFC-20260531-PREMIUM-GRAPHIC-VCL-VCAVS-CANDIDATE

Status: Candidate
System: VCA Repository
Date: 2026-05-31
Reviewer: Gavin / Atlas

---

## RFC ID

RFC-20260531-premium-graphic-vcl-vcavs-candidate

## Title

Premium Graphic VCL Category and VCAVS Package Candidate

## Target System

- VCL
- VCAVS

## Proposal Type

- New Candidate

## Current Status

Candidate / not Register / not Freeze / not Canon

## Summary

This RFC proposes a new VCL candidate category, P｜Premium Graphic, and a related VCAVS package candidate for Premium Graphic Hero Poster.

The proposal is based on repeated conversation tests beginning with the Holy Sword graphic anime result and continuing through Graphic Mecha and Weapon Architecture stress tests. The core finding is that the primary reusable style is not mechanical by origin. The mechanical tests functioned as pressure tests for a broader Premium Graphic direction: low-frequency commercial rendering, strong shape hierarchy, limited palette, icon-readable props, and poster-level visual clarity.

This RFC does not mutate the frozen VCL v0.1 baseline. It creates a candidate extension only.

## Reason / Problem

The current frozen VCL v0.1 categories are A｜Cinematic Anime, B｜Japanese Gravure, C｜Game SSR, D｜Pinterest Viral, E｜Lighting Atmosphere, F｜Film Simulation, G｜Composition, and X｜AI Decontamination.

These categories can partially describe premium anime, SSR, composition, and cleanup behavior, but they do not directly encode the Premium Graphic qualities identified in the test sequence:

- flat premium rendering
- graphic shape hierarchy
- low-frequency commercial density
- limited premium palette
- icon prop readability
- anti-cinematic restraint
- thumbnail readability without SSR over-rendering

Without a Premium Graphic VCL layer, any VCAVS package for this style would either overuse C｜Game SSR or G｜Composition, or incorrectly promote GM / GW research systems into VCAVS. This would conflict with the VCAVS registry rule that VCAVS is a predefined VCL package, not a visual language itself, not a long prompt, not runtime, not character DNA, and not worldbuilding.

## Existing Record Affected

```text
registry/vcl-registry-v0.1.md
registry/vcavs-package-registry-v0.1.md
INDEX.md
```

Existing Freeze baseline entries are not changed by this RFC.

## Proposed New Content

### VCL Candidate Category

```text
P｜Premium Graphic
```

Full name:

```text
P = Premium Graphic
```

Definition:

Premium Graphic is a VCL candidate category for non-cinematic, non-heavy-render commercial graphic visual control. It prioritizes shape hierarchy, limited palette, flat premium rendering, icon readability, low-frequency density, and poster-scale clarity.

Boundary:

Premium Graphic is not cinematic still frame control, not SSR FX escalation, not infographic layout, not UI layout, not character DNA, not runtime, not mechanical worldbuilding, and not long prompt storage.

### Proposed Numbered VCL Candidate Codes

#### P1｜Graphic Shape Hierarchy

Controls large-medium-small shape hierarchy, main silhouette priority, and visual reading order between character, prop, costume, and background.

#### P2｜Limited Premium Palette

Controls three-color dominance, accent restraint, large flat color masses, and avoidance of rainbow palette drift, muddy yellow drift, and unnecessary gradient dependency.

#### P3｜Flat Premium Rendering

Controls low-render-frequency commercial finish, avoiding fake cinematic lighting, excessive material simulation, over-HDR, and painterly texture flooding.

#### P4｜Graphic Surface Block

Controls large readable surface grouping such as hair blocks, cloth blocks, armor blocks, and prop surfaces. It emphasizes mass readability over strand, panel, or micro-texture accumulation.

#### P5｜Icon Prop Readability

Controls props and weapons as icon-readable design elements. It preserves primary prop silhouette and prevents secondary detail from overpowering the object identity.

#### P6｜Commercial Poster Readability

Controls single hero focus, clean breathing space, thumbnail readability, and resistance to setting-sheet or infographic-layout drift.

### VCAVS Package Candidate

```text
VCAVS-CANDIDATE｜Premium Graphic Hero Poster
```

Mapping:

```text
P1 + P2 + P3 + P5 + P6 + X5
```

Function:

Creates a premium graphic anime-style hero poster with strong shape hierarchy, limited premium palette, low-frequency flat commercial rendering, icon-readable prop logic, and clear thumbnail readability. Suitable for graphic character posters, mascot-adjacent hero presentation, indie game key art, clean IP character visuals, and commercial poster tests where SSR over-rendering is undesirable.

Boundary:

Not a cinematic anime still frame. Not a Game SSR detail showcase. Not an infographic sheet. Not a mechanical design system. Not character DNA. Not runtime. Not a long prompt. Not a replacement for GM or GW research systems.

### Related Future Candidate

```text
VCAVS-CANDIDATE｜Premium Graphic Mechanical Hero Poster
```

Mapping:

```text
P1 + P2 + P3 + P4 + P5 + P6 + C3 + X5
```

Function:

A mechanical extension candidate for graphic mecha hero posters. This should remain secondary to the Premium Graphic candidate and should not be registered before the Premium Graphic VCL category is audited.

Boundary:

Not a full mecha governance system. Not a replacement for GM / GW research. Not CAD mecha rendering. Not infographic sheet layout.

## Boundary

This RFC does not add GM, GW, Entropy-aware Mechanical Language, or Weapon Architecture directly into VCAVS.

GM and GW remain research / engineering findings unless separately proposed through RFC, audit, and registry review.

This RFC does not mutate frozen VCAVS mappings 00001–00008 and does not change existing VCL A/B/C/D/E/F/G/X definitions.

## Risk

The main risk is category overlap with C｜Game SSR, D｜Pinterest Viral, and G｜Composition.

Mitigation:

- P｜Premium Graphic should remain focused on flat commercial graphic control, not SSR spectacle.
- P｜Premium Graphic should not absorb all poster styles.
- P｜Premium Graphic should not become a long prompt bucket.
- Mechanical findings should remain extensions unless the Premium Graphic base candidate passes audit.

A second risk is over-generalization from the Holy Sword result. The mecha and weapon stress tests provide support for the graphic hierarchy principle, but they do not by themselves prove that all Premium Graphic archetypes are stable.

## Evidence / Use Case

Conversation evidence includes:

1. Holy Sword graphic anime test produced a strong low-frequency commercial graphic result with clear shape hierarchy, limited palette, graphic hair/surface blocking, and icon prop readability.
2. Follow-up analysis identified the successful style direction as Graphic Anime / Premium Graphic rather than cinematic, SSR, or heavy render.
3. Graphic Mecha tests showed that mechanical subjects can be pressure-tested under the same graphic hierarchy, but also showed that mecha requires separate entropy-aware handling.
4. Weapon Architecture tests showed that props and weapons need icon readability, supporting P5｜Icon Prop Readability as a Premium Graphic control.
5. The user clarified that the intended route is Premium Graphic, not a primary Mechanical VCL route.

## Compatibility

Compatible extension.

This RFC does not alter any frozen baseline package. It proposes a candidate VCL category and a candidate VCAVS package that require audit before registration.

## Audit Checklist

- [x] Does not silently mutate existing Freeze / Canon entries
- [x] Has clear definition
- [x] Has clear boundary
- [x] Has risk notes
- [x] Has evidence / use case
- [x] Has status recommendation
- [x] Has migration path if replacing old content

## Recommended Decision

Candidate.

Recommended next steps:

1. Audit P｜Premium Graphic against existing C｜Game SSR, D｜Pinterest Viral, G｜Composition, and X｜AI Decontamination categories.
2. If compatible, register P｜Premium Graphic as Register / not Freeze.
3. Then create or register VCAVS-CANDIDATE｜Premium Graphic Hero Poster as Register / not Freeze.
4. Do not freeze until at least two non-mechanical archetypes pass testing.

## Final Decision

To be filled after audit.

## Audit Date

2026-05-31

## Reviewer

Gavin / Alice / Atlas
