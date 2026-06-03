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
SourcePath:
  - conversation: Premium Graphic Character / VA Freeze / 2026-06-03
---

# VA-USE-001｜Visual Architecture Usage Matrix

## Working Model

```text
VA0 = Raw Information
VA1 = Cleaned Information
VA2 = Structured Character / Structured Image
VA3 = Architecture Reconstruction
VA4 = Flat Shape Reconstruction
VA5 = Symbolize / Symbol Construction
```

This matrix is a frozen v0.1 working model.

Operational levels may evolve only through future validation. They must not redefine the core VA definition.

---

## VA0｜Raw Information

```text
Full information state.
The character or image depends on many contents to read.
```

Typical information:

```text
complete character
complete background
complete costume
complete props
complete decoration
complete material language
complete lighting treatment
complete story context
```

VA0 is not wrong. It is simply high-information.

---

## VA1｜Cleaned Information

```text
Initial cleanup.
Obvious noise is reduced, but the original information structure mostly remains.
```

VA1 removes or reduces:

```text
obvious clutter
unmotivated particles
minor noise
excess texture filler
small distracting information
```

VA1 is cleaner than VA0 but is not yet structurally controlled.

---

## VA2｜Structured Character / Structured Image

```text
Non-essential information is controlled.
The character or image still reads as a complete subject.
Hierarchy becomes clear.
```

VA2 does not require background deletion.

In Character VA:

```text
character remains complete
details are controlled
main / medium / small information hierarchy appears
identity information remains readable
```

In Full Image VA:

```text
background may exist
props may exist
story information may exist
but non-primary information supports the subject instead of competing with it
```

VA2 is the level where a character or image becomes structured, readable, and controlled while still remaining recognizable as a complete image.

---

## VA3｜Architecture Reconstruction

```text
Further remove unnecessary detail.
Keep only necessary parts.
Reconstruct body or image through geometry.
Enlarge required character / image DNA.
Control small detail size.
```

VA3 begins to shift from rendering the subject to constructing the subject through architecture.

Typical operations:

```text
merge costume layers into large shapes
reduce facial and surface information
turn hair into shape mass
turn props into identity nodes
turn background into low-frequency support or graphic structure
```

---

## VA4｜Flat Shape Reconstruction

```text
Rebuild the character or image as flat shapes.
Maximize edge simplification.
Approach animation-level shape control.
```

VA4 still reads as a character or full image, but most information is carried by:

```text
flat shapes
clean silhouettes
large color blocks
simple edge logic
low line-frequency
high shape readability
```

VA4 is not VA5. VA4 is still image / character construction, not full symbolization.

---

## VA5｜Symbolize / Symbol Construction

```text
Symbolize the character or image.
Use minimum information and simple geometry while preserving identity.
```

VA5 is not just VA4 with fewer details.

VA5 shifts from:

```text
Character / image rendering
```

to:

```text
Symbol construction
```

Typical operations:

```text
convert required DNA into icons
remove full rendering logic
remove non-essential anatomical / material / background information
preserve only the minimum readable identity set
```

VA5 requires thumbnail readability testing.

---

## Usage Notes

VA levels are not style labels.

They describe information quantity, information reduction, and information role control.

The same VA level can be used with different Character Styles, Visual Styles, XF levels, commercial purposes, and background functions.

## Non-Freeze Note

Architecture Pattern labels such as Flow, Triangle, Monolith, and Mountain are not part of this frozen usage matrix.

They remain candidate observations only.
