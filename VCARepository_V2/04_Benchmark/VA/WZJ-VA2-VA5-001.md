---
ID: WZJ-VA2-VA5-001
Title: Wang Zhaojun VA2-VA5 Benchmark Evidence
Owner: VA
Stage: Benchmark
Type: EvidenceBenchmark
Status: Candidate Evidence
Version: 0.1
Created: 2026-06-03
LastUpdated: 2026-06-03
Related:
  - VA-REG-001
  - VA-DEF-001
  - VA-BND-001
  - VA-USE-001
  - VA-VAL-001
Character: Wang Zhaojun
Scope: Character VA
ArchitecturePatternCandidate: Flow / Waterfall
Freeze: false
SourcePath:
  - conversation: Premium Graphic Character / Wang Zhaojun VA2-VA5 tests / 2026-06-03
Notes: First VA character ladder benchmark evidence. Architecture Pattern remains candidate only.
---

# WZJ-VA2-VA5-001｜Wang Zhaojun VA2-VA5 Benchmark Evidence

## Status

```text
Candidate Evidence / Benchmark / not Freeze / not Canon
```

This benchmark records the first successful VA character ladder test using Wang Zhaojun.

It supports VA-VAL-001 but does not redefine VA.

---

## Purpose

Validate whether VA can be applied as a character information quantity and information organization control system.

Primary question:

```text
Can the same character be moved through VA2, VA3, VA4, and VA5 while preserving identity?
```

Secondary question:

```text
Can information reduction be separated from visual style, character sheet format, and generic detail reduction?
```

---

## Test Conditions

### Character

```text
Wang Zhaojun
```

### Scope

```text
Character VA
```

### Controlled Format

The successful VA2 test required:

```text
single character
no character sheet layout
no analysis panels
no text labels
no palette panels
controlled or plain background as test condition
```

This prevented Character Sheet Pollution.

---

## Architecture Pattern Candidate

Observed candidate:

```text
Flow / Waterfall
```

Reason:

```text
long hair flow
white-blue vertical body flow
quiet side-facing head
pipa as vertical identity node
cold elegant mood
```

Boundary:

```text
This is not frozen taxonomy.
Flow / Waterfall remains Architecture Pattern Candidate only.
```

---

## VA2 Result

### Status

```text
Pass
```

### Definition Supported

```text
VA2 = Structured Character / Structured Image
```

### What Was Preserved

```text
complete character readability
black long hair
white-blue main costume shape
pipa
quiet face / cold elegant identity
small gold identity accents
```

### What Was Reduced Or Removed

```text
complex background
character sheet layout
excess head ornament
excess gold pattern
excess tassels
fragmented hair strands
excess costume layering
unnecessary illustration noise
```

### Why It Passed

The character remained Wang Zhaojun while non-essential information was controlled.

The result stayed as a complete character, not a symbol.

This validates the VA2 stopping point:

```text
clean and structured, but still a full character.
```

---

## VA3 Result

### Status

```text
Partial Pass / Candidate
```

### Definition Supported

```text
VA3 = Architecture Reconstruction
```

### Observed Direction

```text
further detail removal
body begins to be rebuilt through geometry
hair becomes a large Flow shape
white-blue body becomes vertical architecture
pipa becomes identity node
facial and costume information reduced
```

### Boundary

Some outputs remained between VA2 and VA3 because they still retained too much character-illustration information.

### Required Next Control

```text
further reduce costume layer description
merge hair into larger flow mass
simplify pipa without deleting it
reduce hand and facial information
control small detail size
```

---

## VA4 Result

### Status

```text
Pass Candidate
```

### Definition Supported

```text
VA4 = Flat Shape Reconstruction
```

### Observed Direction

```text
flat shape character behavior
maximum edge simplification tendency
low line frequency
large color shape readability
black hair as flat flow mass
white-blue body as flat vertical shape
pipa as simplified prop shape
```

### Boundary

VA4 still reads as a character.

VA4 is not VA5.

If pipa, hand, face, and costume information remain too naturalistic, the result stays closer to VA4 and does not become VA5.

---

## VA5 Result

### Status

```text
Candidate Success / requires R2
```

### Definition Supported

```text
VA5 = Symbolize / Symbol Construction
```

### Minimum Character Set Observed

```text
black large hair mass
white-blue vertical body
pipa symbol
side-facing quiet head
small gold identity node
```

### Key Finding

```text
VA5 is not VA4 with fewer details.
VA5 shifts from character rendering to symbol construction.
```

### What Must Be Removed Or Transformed

```text
complete facial features
hand and finger detail
complete pipa string set
costume folds
costume layer description
hair strands
natural shading
ornamental patterns
```

### What Must Remain

```text
black flow hair mass
white-blue vertical body symbol
pipa symbol
quiet side-facing head
small gold identity node
cold elegant identity
```

### Next Required Pass

```text
WZJ-VA5-R2｜Symbol Construction Pass
```

---

## Key Evidence Findings

### EF-01｜VA Can Be Observed

The test demonstrated that VA is observable through progressive information reduction and reconstruction.

### EF-02｜VA2 Is Not Background Deletion

The successful VA2 pass used controlled background conditions, but this is a test control, not VA definition.

Background belongs to VA and should be tested separately in Full Image VA.

### EF-03｜Character Sheet Pollution Is A Real Failure Mode

Several failed attempts produced character sheet or analysis layout instead of VA result.

This confirmed that format pollution can invalidate VA testing.

### EF-04｜VA5 Requires Symbol Construction

VA5 could not be achieved by simply asking for less detail.

It required symbolization of character DNA.

### EF-05｜Architecture Pattern Is Still Candidate

Flow / Waterfall is useful as an observation label for Wang Zhaojun, but it is not validated taxonomy.

---

## Failure Modes Observed

### FM-01｜Character Sheet Pollution

Symptoms:

```text
layout panels
analysis labels
color palette blocks
multi-view presentation
benchmark sheet format
```

Effect:

```text
invalidates single-character VA test
```

### FM-02｜Under-Reduction

Symptoms:

```text
complete illustration remains
pipa too detailed
costume too layered
hair too strand-based
background / layout still descriptive
```

Effect:

```text
result remains VA0 / VA1 / VA2 instead of moving to VA3+
```

### FM-03｜Over-Reduction

Symptoms:

```text
pipa disappears
hair identity disappears
white-blue body relationship disappears
character becomes generic elegant woman symbol
```

Effect:

```text
identity loss
```

---

## Reuse Guidance

For future WZJ VA tests, specify:

```text
Character: Wang Zhaojun
Scope: Character VA
Level: VA2 / VA3 / VA4 / VA5
Format: single character only
No character sheet
No text
No analysis panels
No palette panel
```

For VA5, use:

```text
black large hair mass
white-blue vertical body
pipa symbol
side-facing quiet head
small gold identity node
minimum facial information
symbol construction
```

---

## Governance Notes

```text
Do not promote this benchmark to Freeze yet.
Do not treat Flow / Waterfall as official VAStyle.
Do not use this single character case to define all VA.
Use as first VA ladder benchmark evidence only.
```
