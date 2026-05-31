# VCAVS Package Registry v0.1

Status: FREEZE baseline / not Canon
Date: 2026-05-31
System: VCA｜Visual Control Architecture

## Definition

VCAVS = VCA Visual Style = Predefined VCL Package.

VCAVS is a package layer / fast access package for reusable VCL mappings.

VCAVS is not:

- visual language itself
- long prompt
- runtime
- character DNA
- presence
- worldbuilding

## Frozen Baseline Packages

### VCAVS-00001｜Tokyo Gravure

Mapping:

```text
B5 + E3 + F2 + G2 + X5
```

Function: premium Tokyo Japanese gravure, sunset rim light, Kodak Portra skin latitude, half-body gravure composition, commercial delivery safety.

Boundary: not adult-oriented, not cheap idol gravure, not generic Tokyo street photography.

### VCAVS-00002｜Japanese Summer Cinema

Mapping:

```text
A1 + E3 + F1 + G3 + X4
```

Function: Japanese youth cinema, summer air, sunset rim light, Kodak Gold warmth, cinematic negative space, texture collapse detection.

Boundary: not pure anime PV, not commercial gravure, not high-density SSR illustration.

### VCAVS-00003｜Anime Gravure Cinema

Mapping:

```text
A3 + B3 + E3 + F2 + G2 + X5
```

Function: semi-real cinematic anime, anime gravure balance, sunset rim light, Kodak Portra skin latitude, half-body gravure composition, commercial delivery safety.

Boundary: not pure 2D anime illustration, not live-action cosplay, not adult fanservice.

### VCAVS-00004｜Japanese Fashion Editorial

Mapping:

```text
B2 + D1 + F3 + G3 + X4
```

Function: safe fashion gravure, fashion editorial viral, Fujifilm Pro 400H air, negative space cinema, texture collapse detection.

Boundary: not gravure-dominant, not heavy sexuality, not game SSR key visual.

### VCAVS-00005｜Cinematic Documentary

Mapping:

```text
A4 + E1 + F5 + G1 + X2
```

Function: emotional still frame, soft cloudy light, analog imperfection, candid framing, anatomy integrity.

Boundary: not commercial poster, not premium gravure photobook, not SSR card art.

### VCAVS-00006｜Tokyo Night Gravure

Mapping:

```text
A5 + B3 + E5 + F4 + G4 + X5
```

Function: Tokyo night cinema, anime gravure balance, low night practical light, CineStill 800T night halation, telephoto compression, commercial delivery safety.

Boundary: not cyberpunk, not nightclub style, not over-neon AI HDR.

### VCAVS-00007｜Premium SSR Character Poster

Mapping:

```text
C1 + C3 + C4 + D3 + X5
```

Function: SSR hero key visual, character sale point focus, premium FX restraint, thumbnail hook, commercial delivery safety.

Boundary: not pure detail stacking, not background-first, not AI HDR explosion.

### VCAVS-00008｜Healthy Sexy

Mapping:

```text
B2 + B5 + E1 + F2 + G2 + X3
```

Function: safe fashion gravure, premium Japanese gravure, soft cloudy light, Kodak Portra skin latitude, half-body gravure composition, hand/limb phantom prevention.

Boundary: not adult-oriented, not fetish, not exaggerated body proportion, not AI sexy pose.

## Frozen Extension Packages

### VCAVS-FREEZE｜Premium Graphic Character Style

Status: Freeze / not Canon

Mapping:

```text
P1 + P2 + P3 + P4 + X5
```

Function: premium graphic character style using shape dominance hierarchy, limited premium palette, flat graphic rendering, graphic surface blocks, and commercial delivery safety. Suitable for character illustrations that need strong graphic readability and low-render-frequency commercial finish without becoming SSR, cinematic, or luxury character-sheet rendering.

Boundary: not character DNA, not poster typography, not prop readability, not mecha governance, not worldbuilding, not runtime, not long prompt, not infographic sheet layout, not SSR render showcase.

Known risk: mature female fashion-character subjects may drift toward Luxury Character Sheet Drift. Character likeness failure does not automatically invalidate VCAVS style validation.

Source register audit: `audits/2026-05-31-premium-graphic-character-style-vcavs-register-audit.md`.

Source freeze review: `reviews/2026-05-31-premium-graphic-character-style-freeze-review.md`.

Source freeze acceptance audit: `audits/2026-05-31-premium-graphic-character-style-freeze-acceptance-audit.md`.

Previous register entry: `VCAVS-REGISTER｜Premium Graphic Character Style`, superseded by this Freeze entry.

## Governance

- VCAVS packages must store Name, VCL Mapping, Function, Boundary, Status.
- VCAVS packages must be reproducible through VCL mappings.
- VCAVS packages must not store long prompts.
- No silent mapping mutation.
- Changes require versioned Candidate → Audit → Freeze/Canon.
