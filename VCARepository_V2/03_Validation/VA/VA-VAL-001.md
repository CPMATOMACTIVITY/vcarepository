---
ID: VA-VAL-001
Title: Visual Architecture Validation Baseline
Owner: VA
Stage: Validation
Type: VAL
Status: Freeze
Version: 0.1
Created: 2026-06-03
LastUpdated: 2026-06-03
Related:
  - VA-REG-001
  - VA-DEF-001
  - VA-BND-001
  - VA-USE-001
Evidence:
  - WZJ-VA2-single-character-pass
  - WZJ-VA3-VA5-candidate-series
  - Art Module Bible v1.pdf
Notes: First validation baseline for Visual Architecture. WZJ benchmark files are planned for follow-up PR and are referenced here as conversation-derived evidence names only.
---

# VA-VAL-001｜Visual Architecture Validation Baseline

## Status

```text
Freeze / Validation Baseline / v0.1
```

This file records the first validated findings for VA after the VA core registry intake.

It does not replace VA-REG-001, VA-DEF-001, VA-BND-001, or VA-USE-001.

Benchmarks and future evidence records should reference this validation baseline rather than redefining VA.

---

## Validated Findings

### VF-01｜VA Core Identity

```text
VA = Visual Architecture.
```

Validated finding:

```text
VA is a control system for image information quantity and information organization.
```

VA controls what information remains, what information is reduced, what information is merged, what information is simplified, what information is symbolized, what information is preserved, and what information is enlarged as character / image DNA.

---

### VF-02｜VA Is Not Visual Style

Validated finding:

```text
VA is not a visual style.
```

VA must not be confused with:

```text
Premium Graphic
Anime
Flat Illustration
SSR
national style illustration
render style
format such as character sheet or poster
```

Premium Graphic may be produced through VA, Character Style, Visual Style, XF, Detail Ratio, and commercial / editorial intent, but Premium Graphic is not VA.

---

### VF-03｜VA Is Not Detail Reduction Only

Validated finding:

```text
VA is not detail reduction only.
```

VA is not simply making information less.

VA uses multiple operations:

```text
Remove
Reduce
Merge
Simplify
Symbolize
Preserve
Enlarge
```

The goal is not to delete information until the image is empty.

The goal is to control information until the character or full image remains readable, valid, and visually organized.

---

### VF-04｜VA Has Character Scope And Full Image Scope

Validated finding:

```text
VA applies to both Character VA and Full Image VA.
```

Character VA controls character-body information.

Full Image VA controls the full frame, including:

```text
character
background
props
composition
space
lighting
color blocks
narrative context
visual focus
foreground / midground / background
negative space
```

---

### VF-05｜Background Is Part Of VA

Validated finding:

```text
Background is part of VA.
```

White background or no background is a test control condition only.

It is not the definition of VA.

Background may serve different functions:

```text
Narrative Background
Atmospheric Background
Graphic Background
Noise Background
```

VA does not require background deletion.

VA requires background function to be identified and information quantity to be controlled.

---

### VF-06｜VA / XF Boundary

Validated finding:

```text
VA and XF are different layers.
```

VA controls information quantity and information role.

XF controls visual organization, shape hierarchy, high-frequency competition, readability, and visual priority order.

Working boundary:

```text
VA = decides what information exists and how much it is reduced / transformed.
XF = organizes the visual priority and readability of existing information.
```

---

### VF-07｜VA0–VA5 Working Matrix Is Usable

Validated finding:

```text
VA0–VA5 is usable as a working matrix.
```

Current frozen working model:

```text
VA0 = Raw Information
VA1 = Cleaned Information
VA2 = Structured Character / Structured Image
VA3 = Architecture Reconstruction
VA4 = Flat Shape Reconstruction
VA5 = Symbolize / Symbol Construction
```

This matrix is v0.1 and may evolve only through future validation.

---

## Case Validation Notes

### CV-01｜WZJ VA2 Single Character Pass

Observed validation:

```text
Wang Zhaojun VA2 single-character test passed.
```

Reason:

```text
the character remained complete
non-essential information was removed or controlled
character-sheet layout pollution was avoided
background was controlled as a test condition
identity information remained readable
```

This supports the VA2 definition:

```text
Structured Character / Structured Image
```

---

### CV-02｜WZJ VA3 Direction Candidate

Observed validation:

```text
Wang Zhaojun VA3 direction is partially validated.
```

The result began to show:

```text
further detail removal
body reconstruction through geometry
hair as large Flow shape
pipa as identity node
reduced costume and facial information
```

Status:

```text
Candidate / requires broader repetition
```

---

### CV-03｜WZJ VA4 Candidate Pass

Observed validation:

```text
Wang Zhaojun VA4 direction is a pass candidate.
```

The result began to show:

```text
Flat Shape Character behavior
maximum edge simplification tendency
reduced line frequency
large color-shape readability
```

Status:

```text
Candidate / requires benchmark file
```

---

### CV-04｜WZJ VA5 Candidate Evidence

Observed validation:

```text
Wang Zhaojun VA5 found candidate direction.
```

Minimum character set observed:

```text
black large hair mass
white-blue vertical body
pipa symbol
side-facing quiet head
small gold identity node
```

Key finding:

```text
VA5 is not VA4 with fewer details.
VA5 shifts from rendering to symbol construction.
```

Status:

```text
Candidate / requires WZJ-VA5-R2 Symbol Construction Pass
```

---

## Non-Validated / Not Frozen

### NV-01｜VAStyle Taxonomy

Not validated:

```text
VAStyle taxonomy is not frozen.
```

The following remain Architecture Pattern Candidates only:

```text
Flow
Triangle
Monolith
Mountain
Circle
Spiral
Cross
```

Current observations such as:

```text
Wang Zhaojun = Flow / Waterfall candidate
Mu Guiying = Triangle candidate
Qin Shi Huang = Monolith candidate
Genghis Khan = Mountain candidate
```

must not be treated as official taxonomy.

---

### NV-02｜Fixed VA Level For Premium Graphic

Not validated:

```text
Premium Graphic does not yet have a fixed VA level.
```

Premium Graphic can occur across different VA levels depending on Character Style, Visual Style, XF, Detail Ratio, commercial purpose, and background control.

---

## Validation Boundaries

The following must not be promoted from this validation baseline alone:

```text
VAStyle official taxonomy
character-specific architecture patterns
fixed Premium Graphic VA level
VA5 universal symbol recipe
```

---

## Next Required Validation

Recommended next validation units:

```text
VA-VAL-002｜WZJ VA2-VA5 Benchmark Validation
VA-VAL-003｜Mu Guiying VA Ladder Validation
VA-VAL-004｜Qin Shi Huang VA Reconstruction Validation
VA-VAL-005｜Full Image VA Background Function Validation
```

---

## Registry Reference

```text
VA-REG-001
```
