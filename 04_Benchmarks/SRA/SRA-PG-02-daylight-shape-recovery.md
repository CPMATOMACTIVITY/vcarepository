# SRA-PG-02｜Daylight Shape Recovery

Status: Candidate Benchmark / not Register / not Freeze / not Canon
Date: 2026-05-31
System: SRA Family + VCAVS Premium Graphic Character Style
Migration Source: `benchmarks/SRA-PG-02-daylight-shape-recovery.md`
Migration Record: `audits/FS-MIG-001-benchmark-folder-consolidation.md`
Related Records:
- `04_Benchmarks/SRA/SRA-PG-01-premium-graphic-recovery.md`
- `registry/style-research.md` → `STYLE-RESEARCH-00001｜SRA Family`
- `registry/style-research.md` → `STYLE-RESEARCH-00002｜Premium Graphic Character Style Research`
- `registry/vcavs-package-registry-v0.1.md` → `VCAVS-REGISTER｜Premium Graphic Character Style`

## Purpose

This candidate benchmark tests whether SRA-PG recovery remains effective under daylight conditions.

SRA-PG-01 succeeded in a warm evening / candlelight / after-research dinner scene. However, that success may have been supported by low-key lighting, darkness, and warm practical light, which naturally suppress detail density.

SRA-PG-02 tests the harder condition:

```text
Daylight
+
Clear visibility
+
Shape discipline
+
Reduced AI noise
```

## Definition

`SRA-PG-02｜Daylight Shape Recovery` is a candidate benchmark for confirming whether VCAVS Premium Graphic principles can improve SRA clarity when the scene has more visible detail and less natural darkness.

Core question:

```text
Can Premium Graphic shape discipline reduce SRA detail noise in daylight without losing anime identity or cinematic plausibility?
```

## Core Principle

```text
Shape must remain readable even when daylight reveals detail.
```

## Target Visual Logic

The benchmark should test:

- large hair mass instead of fine hair density
- clothing as clear surface blocks
- readable silhouette under soft daylight
- simplified object count
- daylight exposure realism
- anime identity preservation
- reduced typography / layout drift

## Recommended VCL Influence

Primary controls:

```text
A3｜Semi-real Cinematic Anime
B2｜Safe Fashion Gravure / Fashion Editorial Safety
E1｜Soft Cloudy Light
F3｜Fujifilm Pro 400H Air
G1｜Candid Framing
P1｜Shape Dominance Hierarchy
P4｜Graphic Surface Block
X5｜Commercial Delivery Safety
```

P2 and P3 should remain restrained unless separately tested.

## Scene Direction

Suggested daylight test scene:

```text
A young adult anime woman in a quiet coastal café or sunlit apartment after morning research, wearing a simple cardigan or soft shirt, with notebook, coffee, and one clear companion object. Soft cloudy daylight enters from a large window. The background is calm, low-detail, and airy. Hair is treated as large clean shape masses with very limited loose strands.
```

## Success Signals

### Daylight Shape Recovery

Pass if the image shows:

- clear main hair mass
- low strand count
- simplified clothing surface blocks
- readable face / hair / clothing hierarchy
- object count controlled
- daylight softness without detail explosion

### SRA Preservation

Pass if the image preserves:

- anime face identity
- semi-real lighting plausibility
- gentle cinematic atmosphere
- emotional still-frame quality
- non-cosplay anime presence

### Premium Graphic Recovery

Pass if Premium Graphic appears through:

- shape dominance
- surface block readability
- palette restraint
- detail hierarchy

not through:

- typography
- magazine layout
- moodboard panels
- color swatches
- explanatory text

## Failure Signals

### Daylight Detail Explosion

Fail if daylight causes:

- excessive hair strands
- noisy fabric wrinkles
- object clutter
- background over-description
- democratic detail density

### Poster Layout Drift

Fail if the image adds:

- large titles
- graphic labels
- fake UI notes
- magazine layout text
- palette bars

### Anime Identity Loss

Fail if the subject becomes:

- photoreal human
- cosplay-like model
- generic pretty woman
- low-anime fashion portrait

### Flat Graphic Collapse

Fail if the image becomes:

- flat poster art
- non-cinematic graphic illustration
- loss of photographic light

## Benchmark Relationship

SRA-PG-01 asks:

```text
Can Premium Graphic Recovery work in a warm evening / low-key scene?
```

SRA-PG-02 asks:

```text
Can Premium Graphic Recovery survive daylight visibility?
```

## Provisional Status

```text
Candidate Benchmark
```

This item should not be promoted to Register until at least one daylight generation test demonstrates clear shape recovery without typography drift.

## Recommended Test Protocol

1. Generate a daylight SRA-PG image with zero latent from SRA-PG-01.
2. Avoid typography, poster layout, and moodboard design.
3. Compare against a pure SRA daylight version.
4. Evaluate hair mass ratio, object count, fabric surface block control, and anime identity retention.
5. Record whether daylight increases AI noise or whether Premium Graphic recovery remains stable.

## Governance Notes

- This benchmark is Candidate only.
- Do not update VCAVS Premium Graphic mapping based on this item without separate audit.
- Do not treat typography removal alone as Premium Graphic success.
- Promotion requires visual evidence from daylight tests.
