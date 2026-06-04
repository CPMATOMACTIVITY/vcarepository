---
ID: VA-USE-001
Title: Visual Architecture Usage Matrix
Owner: VA
Stage: Registry
Type: USE
Status: Freeze
Version: 0.1
Created: 2026-06-03
LastUpdated: 2026-06-03
Related:
  - VA-REG-001
  - VA-DEF-001
  - VA-BND-001
  - VA-VAL-001
  - XF-USE-001
SourcePath:
  - conversation: Premium Graphic Character / VA Freeze / 2026-06-03
  - Art Module Bible v1.pdf
Notes: VA usage levels define information reduction and reconstruction levels. VAStyle / Architecture Pattern taxonomy is not frozen.
---

# VA-USE-001｜Visual Architecture Usage Matrix

## Working Model

```text
VA0 = Raw Information
VA1 = Cleaned Information
VA2 = Structured Character / Structured Image
VA3 = Architecture Reconstruction
VA4 = Flat Shape Reconstruction
VA5 = Symbolize
```

## Status

```text
Freeze, working model.
```

VA levels describe information reduction and reconstruction levels.

They do not describe visual style, rendering style, lighting, or VAStyle taxonomy.

---

## VA0｜Raw Information

### Definition

```text
Complete or near-complete information state.
```

The character or image relies on large amounts of visible content to be readable.

### Typical Information State

```text
full character detail
full costume detail
full props
full background
full atmosphere
full story context
full texture / decoration tendency
```

### Use Case

```text
Exploration
Raw illustration
Reference-heavy design
Early character / image discovery
```

### Risk

```text
information flooding
weak hierarchy
AI auto-completion
background or decoration competition
```

---

## VA1｜Cleaned Information

### Definition

```text
Obvious noise and interference are cleaned, but the original information structure mostly remains.
```

VA1 is cleaner than VA0 but not yet strongly structured.

### Typical Operation

```text
Remove obvious noise
Reduce artifact detail
Reduce redundant small elements
Keep most character / image content
```

### Use Case

```text
Basic cleanup
Early production correction
Before deeper VA compression
```

### Risk

```text
still too close to raw illustration
structure remains weak
background / prop / decoration may still compete
```

---

## VA2｜Structured Character / Structured Image

### Definition

```text
Non-essential information is controlled.
The character or image still exists as a full readable form.
Primary / secondary / support information becomes clear.
```

VA2 is not background deletion.

Background may exist if it supports narrative, atmosphere, graphic structure, or composition.

### Character VA2

The character remains a complete character.

```text
face readable
main hair readable
main costume readable
core prop readable
identity nodes preserved
small decorative excess reduced
```

### Full Image VA2

The whole image remains complete but structured.

```text
main subject dominant
background supporting, not competing
props controlled
composition readable
information hierarchy visible
```

### Typical Operation

```text
Reduce background competition
Reduce decorative excess
Merge repeated details
Simplify surface / costume / prop detail
Preserve core identity
Enlarge essential DNA where needed
```

### Use Case

```text
Premium Graphic character base
Clean character illustration
Commercial readable character image
Structured poster or KV base
```

### Risk

```text
under-reduction: still VA0 / VA1
background over-deletion: losing world or atmosphere
over-reduction: jumping into VA3
```

---

## VA3｜Architecture Reconstruction

### Definition

```text
Detail is further removed.
Only necessary information remains.
The body, subject, or full image begins to be reconstructed through architecture and geometry.
DNA elements are enlarged according to importance.
Small details are size-controlled.
```

### Character VA3

```text
character still readable
body reconstructed by large shapes
core DNA enlarged
secondary details minimized
identity props simplified
```

### Full Image VA3

```text
composition becomes architecture-led
background may become atmospheric or graphic structure
story information becomes implied rather than described
major shapes lead the image
```

### Typical Operation

```text
Merge costume layers into major shapes
Simplify props into readable architecture
Reduce face / surface detail
Enlarge character DNA elements
Control small details to prevent competition
```

### Use Case

```text
Architecture character
Shape-first poster
Premium Graphic simplification
High readability character / image design
```

### Risk

```text
character appeal loss
DNA over-compression
becoming generic graphic form
```

---

## VA4｜Flat Shape Reconstruction

### Definition

```text
The character or image is rebuilt as flat shapes.
Edges are simplified to a high degree.
The result approaches animation-level shape control.
```

VA4 remains image / character, not yet symbol-only.

### Character VA4

```text
hair becomes flat shape
body becomes flat shape
props become simplified flat objects
face information is minimal but readable
edge complexity is strongly reduced
```

### Full Image VA4

```text
background becomes flat shape environment or graphic support
space is simplified
color blocks dominate
lighting is simplified into shape logic
```

### Typical Operation

```text
Flatten shapes
Simplify edges
Remove local rendering detail
Replace surface description with shape language
Preserve thumbnail readability
```

### Use Case

```text
Animation-style shape control
Flat graphic character
High-control premium design
Icon-adjacent character visual
```

### Risk

```text
emotional softness loss
character personality loss
overshooting into VA5 too early
```

---

## VA5｜Symbolize

### Definition

```text
The character or image is symbolized.
Identity is preserved through minimum information and simple geometry.
```

VA5 is not VA4 with slightly less detail.

VA5 shifts from rendering to symbol construction.

### Character VA5

```text
minimum character set
symbolic hair / body / prop / color relationship
facial detail mostly removed
identity prop becomes icon
64px readability target
```

### Full Image VA5

```text
image becomes symbol system
background may become one graphic field
story becomes icon-like implication
composition becomes simple sign structure
```

### Typical Operation

```text
Symbolize props
Symbolize body structure
Symbolize background or atmosphere
Preserve only identity-critical marks
Remove naturalistic detail
Test thumbnail readability
```

### Use Case

```text
Icon system
Logo-adjacent character
Mascot-like symbolic reduction
Visual identity extraction
```

### Risk

```text
identity collapse
generic symbol
loss of character / world specificity
VA5 mistaken as best endpoint
```

---

## Scope Usage

Each VA test or benchmark must specify scope:

```text
Character VA
Full Image VA
```

### Character VA Use

Use when testing character information reduction independently.

Recommended control condition:

```text
single character
controlled or plain background
no character sheet layout
no analysis panels
```

### Full Image VA Use

Use when testing poster, scene, KV, SSR, cinematic frame, or commercial visual.

Must include:

```text
background function
composition role
foreground / midground / background hierarchy
narrative / atmosphere / graphic background status
```

---

## Background Function Usage

Background must be classified before VA judgment:

```text
Narrative Background
Atmospheric Background
Graphic Background
Noise Background
```

Usage rule:

```text
Do not delete background by default.
Decide its function first.
Then remove, reduce, merge, simplify, symbolize, preserve, or enlarge according to VA level.
```

---

## Operation Usage

When applying VA, specify operation mode:

```text
Remove
Reduce
Merge
Simplify
Symbolize
Preserve
Enlarge
```

Examples:

```text
VA2: Reduce background frequency, preserve identity prop.
VA3: Merge costume layers into large shapes, enlarge DNA element.
VA4: Simplify edges and flatten body shapes.
VA5: Symbolize identity prop and reduce face detail.
```

---

## Architecture Pattern Usage

VAStyle / Architecture Pattern taxonomy is not frozen.

Current terms such as:

```text
Flow
Triangle
Monolith
Mountain
Circle
Spiral
Cross
```

may be used only as Candidate tags.

They must not be treated as official taxonomy.

---

## Relationship With XF Usage

VA levels do not replace XF levels.

VA controls information quantity and transformation.

XF controls visual organization.

Typical combined use:

```text
VA2 + XF5  = production-level structured readability
VA3 + XF7  = hero poster architecture clarity
VA4 + XF14 = art-direction / brand poster flat shape control
VA5 + XF14 = symbolic identity with strict visual organization
```

These are usage candidates, not fixed rules.

---

## Governance Notes

All future VA benchmarks must state:

```text
VA Scope
VA Level
Background Function
Operation Mode
Character / Full Image Target
Validation Status
```

Do not redefine VA inside benchmark files.

Reference:

```text
VA-REG-001
VA-DEF-001
VA-BND-001
VA-USE-001
```
