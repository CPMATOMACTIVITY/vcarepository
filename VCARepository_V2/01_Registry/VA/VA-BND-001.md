---
ID: VA-BND-001
Title: Visual Architecture Boundary
Owner: VA
Stage: Registry
Type: BND
Status: Freeze
Version: 0.1
Created: 2026-06-03
LastUpdated: 2026-06-03
Related:
  - VA-REG-001
  - VA-DEF-001
  - VA-USE-001
  - XF-BND-001
SourcePath:
  - conversation: Premium Graphic Character / VA Freeze / 2026-06-03
  - Art Module Bible v1.pdf
---

# VA-BND-001｜Visual Architecture Boundary

## Boundary Summary

VA controls image information quantity and information organization.

VA must not be reduced to a style label, a detail reduction rule, or a character-only method.

---

## Positive Scope

VA controls:

```text
image information quantity
information role
information hierarchy
information reduction
information preservation
information merging
information simplification
information symbolization
character information
background information
object / prop information
composition information
space information
story / context information
negative space
```

---

## Negative Scope

VA is not:

```text
visual style
render style
Premium Graphic
XF
T Density
character design alone
background deletion
detail reduction only
prompt style
format such as character sheet or poster
```

---

## Background Rule

Frozen correction:

```text
Background is part of VA.
```

White background or no-background output is only a test control condition.

It is not the definition of VA.

VA does not require background deletion. VA requires the background role to be identified and controlled.

---

## Background Functional Types

### Narrative Background

```text
Provides story information.
```

Examples:

```text
frontier
palace
battlefield
grassland
Great Wall
snowfield
city
```

### Atmospheric Background

```text
Provides mood, air, season, or emotional temperature.
```

Examples:

```text
snow mist
cold air
sunset
rain haze
soft color space
```

### Graphic Background

```text
Provides composition, layout, color blocks, or design structure.
```

Examples:

```text
circle
pillar
geometric block
negative space
brand background
flat graphic shape
```

### Noise Background

```text
Non-functional visual interference.
```

Examples:

```text
random AI scenery
excess particles
unmotivated flowers
repeated decoration
meaningless architecture
texture filler
```

Frozen rule:

```text
Functional backgrounds may be preserved and controlled.
Noise backgrounds should be removed or reduced.
```

---

## VA / XF Boundary

VA is not XF.

```text
VA = information quantity and information role control.
XF = visual organization, shape hierarchy, high-frequency competition, readability, and visual priority order.
```

XF must not be redefined as VA.

VA must not be redefined as XF.

---

## VAStyle Boundary

VAStyle taxonomy is not frozen.

Labels such as:

```text
Flow
Triangle
Monolith
Mountain
Circle
Spiral
Cross
```

remain Architecture Pattern Candidates only.

They must not be used as official taxonomy until broader validation.

---

## Failure Modes

### FM-01｜Background Deletion Fallacy

Incorrect:

```text
VA = delete background
```

Correct:

```text
VA = identify background function and control background information quantity.
```

### FM-02｜Detail Reduction Fallacy

Incorrect:

```text
VA = less detail is always better
```

Correct:

```text
VA = reduce or transform information only until the character / image remains valid.
```

### FM-03｜Character-Only Fallacy

Incorrect:

```text
VA only applies to characters
```

Correct:

```text
VA applies to characters and full images.
```

### FM-04｜VAStyle Overclaim

Incorrect:

```text
Flow / Triangle / Monolith / Mountain are frozen VAStyle types
```

Correct:

```text
They are Architecture Pattern Candidates only.
```

### FM-05｜Definition Drift

Incorrect:

```text
If a result does not match the definition, invent VA2.5 / old VA / new VA to preserve the claim.
```

Correct:

```text
First admit the classification may be wrong, then re-test.
```
