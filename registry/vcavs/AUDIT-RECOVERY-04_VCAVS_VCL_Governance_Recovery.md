# AUDIT-RECOVERY-04｜VCAVS / VCL Governance Recovery

Status: Updated to Repository  
Date: 2026-05-31  
Decision Authority: Alice / VCA Research Governance  
Repository Area: VCAVS / VCL / Visual Style Governance

---

## 1. Audit Purpose

This document recovers and stabilizes scattered VCAVS / VCL governance research items from recent VCA workspace discussions.

The purpose is to prevent terminology drift between:

```text
Visual Style
VCL
VCAVS
Prompt
Runtime
Character DNA
Presence
Worldbuilding
Subject
```

This recovery also stores the frozen v0.1 VCL category registry, numbered code registry, VCAVS package registry, and expansion governance rule.

No item in this recovery is promoted to Canon.

---

## 2. Governance Decision Summary

| Item | Decision | Notes |
|---|---|---|
| VCL Registry v0.1 Category Registry | Freeze | Frozen as governance baseline, not Canon. |
| VCAVS Definition Drift Correction | Freeze | VCAVS is a predefined VCL Package / Package Layer. |
| VCL Numbered Code Registry v0.1 | Freeze | Frozen as baseline registry, not Canon. |
| VCAVS Package Registry v0.1 | Freeze | Frozen as baseline package registry, not Canon. |
| VCL / VCAVS Expansion Proposal Rule | Freeze | Governance baseline for future expansion. |
| Style ≠ Subject Principle | Freeze | Required across VCAVS and repository governance. |
| Visual Style ≠ Character Principle | Freeze | Required to prevent identity/style conflation. |
| VCAVS Package ≠ Long Prompt Rule | Freeze | VCAVS must store reproducible VCL mappings, not prompts. |
| VCAVS use-case variants | Register | Future direction only; not yet formalized. |

No Canon promotion is authorized.

---

## 3. Core Definitions

### VCL

**Decision:** Freeze

VCL means:

```text
VCA Visual Command Language
```

VCL is the execution layer containing concrete visual command codes.

VCL controls reusable visual language components such as:

```text
Cinematic Anime
Japanese Gravure
Game SSR
Pinterest Viral
Lighting Atmosphere
Film Simulation
Composition
AI Decontamination
```

VCL is not the whole style system, not a prompt, and not a character registry.

---

### VCAVS

**Decision:** Freeze

VCAVS means:

```text
VCA Visual Style
```

But its corrected technical definition is:

```text
VCAVS = Predefined VCL Package / Package Layer / Fast Access Package
```

VCAVS stores reusable VCL mappings.

Example:

```text
VCAVS-00001｜Tokyo Gravure = B5 + E3 + F2 + G2 + X5
```

VCAVS is not:

```text
The visual language itself
The entire style body
Prompt
Runtime
Character DNA
Presence
Worldbuilding
Subject
```

---

## 4. Style Governance Principles

### GOV-VS-01｜Style ≠ Subject

**Decision:** Freeze

A visual style must not be confused with the subject being depicted.

Examples:

```text
Tokyo Gravure = visual package / style package
Girl in Tokyo = subject + setting
Yang Guifei = subject / character / historical-mythic identity
Premium Graphic Style = visual treatment
```

The same subject can be rendered through different VCAVS packages.

The same VCAVS package can be applied to different subjects if boundaries are respected.

---

### GOV-VS-02｜Visual Style ≠ Character

**Decision:** Freeze

VCAVS must not replace Character Registry.

Character identity should be governed by:

```text
Archetype
Presence Layer
Character DNA
Facial DNA Anchor
Body DNA Anchor
Motion Signature
Appearance Anchor
```

VCAVS only governs visual treatment.

A character can change visual style while retaining identity.

A style can be reused without inheriting a character identity.

---

### GOV-VS-03｜VCAVS Package ≠ Long Prompt

**Decision:** Freeze

VCAVS packages must store:

```text
Name
VCL Mapping
Function
Boundary
Status
```

VCAVS packages must not store long prompts.

Long prompts belong to production execution, not registry definition.

---

## 5. VCL Category Registry v0.1

**Decision:** Freeze / Baseline Registry / Not Canon

Frozen categories:

```text
A｜Cinematic Anime
B｜Japanese Gravure
C｜Game SSR
D｜Pinterest Viral
E｜Lighting Atmosphere
F｜Film Simulation
G｜Composition
X｜AI Decontamination
```

Governance:

```text
A/B/C/D/E/F/G/X are categories, not executable commands.
Numbered codes such as B5/E3/F2/G2/X5 are executable VCL codes.
VCAVS packages must call concrete VCL codes for reproducibility.
```

---

## 6. VCL Numbered Code Registry v0.1

**Decision:** Freeze / Baseline Registry / Not Canon

### A｜Cinematic Anime

```text
A1 Japanese Youth Cinema
A2 Anime Key Visual
A3 Semi-real Cinematic Anime
A4 Emotional Still Frame
A5 Tokyo Night Cinema
```

### B｜Japanese Gravure

```text
B1 Clean Youth Portrait
B2 Safe Fashion Gravure
B3 Anime Gravure Balance
B4 Commercial Gravure
B5 Premium Japanese Gravure
```

### C｜Game SSR

```text
C1 SSR Hero Key Visual
C2 Premium Card Illustration
C3 Character Sale Point Focus
C4 Premium FX Restraint
C5 Gacha Poster Impact
```

### D｜Pinterest Viral

```text
D1 Fashion Editorial Viral
D2 Soft Lifestyle Viral
D3 Thumbnail Hook
D4 Viral Negative Space
D5 Iconic Pose Capture
```

### E｜Lighting Atmosphere

```text
E1 Soft Cloudy Light
E2 Rain Humidity
E3 Sunset Rim Light
E4 Ocean Reflection Haze
E5 Low Night Practical Light
```

### F｜Film Simulation

```text
F1 Kodak Gold Warmth
F2 Kodak Portra Skin Latitude
F3 Fujifilm Pro 400H Air
F4 CineStill 800T Night Halation
F5 Analog Imperfection
```

### G｜Composition

```text
G1 Candid Framing
G2 Half-body Gravure Composition
G3 Negative Space Cinema
G4 Telephoto Compression
G5 Imperfect Cinematic Crop
```

### X｜AI Decontamination

```text
X1 Basic Artifact Check
X2 Anatomy Integrity
X3 Hand/Limb Phantom Prevention
X4 Texture Collapse Detection
X5 Commercial Delivery Safety
```

Governance note:

This freezes definitions and boundaries as v0.1 working baseline so VCAVS packages can be reproducibly rebuilt.

Future changes require versioned Candidate → Audit → Freeze / Canon, not silent mutation.

---

## 7. VCAVS Package Registry v0.1

**Decision:** Freeze / Baseline Package Registry / Not Canon

Frozen baseline packages:

```text
VCAVS-00001｜Tokyo Gravure
= B5 + E3 + F2 + G2 + X5

VCAVS-00002｜Japanese Summer Cinema
= A1 + E3 + F1 + G3 + X4

VCAVS-00003｜Anime Gravure Cinema
= A3 + B3 + E3 + F2 + G2 + X5

VCAVS-00004｜Japanese Fashion Editorial
= B2 + D1 + F3 + G3 + X4

VCAVS-00005｜Cinematic Documentary
= A4 + E1 + F5 + G1 + X2

VCAVS-00006｜Tokyo Night Gravure
= A5 + B3 + E5 + F4 + G4 + X5

VCAVS-00007｜Premium SSR Character Poster
= C1 + C3 + C4 + D3 + X5

VCAVS-00008｜Healthy Sexy
= B2 + B5 + E1 + F2 + G2 + X3
```

Required package fields:

```text
Name
VCL Mapping
Function
Boundary
Status
```

Governance:

```text
No silent mapping mutation.
No long prompt storage.
All package changes require versioned Candidate → Audit → Register → Freeze / Canon.
```

---

## 8. VCAVS / VCL Relationship

**Decision:** Freeze

Relationship:

```text
VCL = Execution Layer / Concrete visual command content
VCAVS = Package Layer / Reusable mapping preset
```

Example:

```text
VCL codes: B5 + E3 + F2 + G2 + X5
VCAVS package: VCAVS-00001｜Tokyo Gravure
```

VCAVS packages accelerate production by bundling VCL mappings.

They do not replace analysis, production intent, or character registry.

---

## 9. Expansion Governance

### GOV-EXP-01｜VCL / VCAVS Expansion Proposal Rule

**Decision:** Freeze

Alice / Atlas may proactively propose new VCL codes or VCAVS package entries when:

```text
A recurring visual pattern appears
A tested combination becomes stable
A project need reveals a registry gap
A new production use case requires reproducible mapping
```

Proposal does not mean automatic registration.

New entries must first enter Candidate status.

Required proposal fields:

```text
Name
Purpose / Function
Boundary
Risk
Evidence / Use Case
Status
```

VCL additions must:

```text
Fit existing A/B/C/D/E/F/G/X categories
or trigger a new category audit
```

VCAVS additions must:

```text
Include reproducible VCL Mapping
Avoid long prompts
Define clear use case and boundary
```

Promotion path:

```text
Candidate → Audit → Register → Freeze → Canon
```

No silent mutation of existing frozen entries is allowed.

---

## 10. VCAVS Use-Case Variant Direction

### VCAVS-ARCH-01｜Use-Case-Based VCAVS Specifications

**Decision:** Register

Future VCA architecture direction:

```text
VCA / VCAVS should later be divided into different specifications or variants according to usage and application purpose.
```

Potential future variants:

```text
Character Marketing VCAVS
Narrative Screenshot VCAVS
Brand Campaign VCAVS
SNS Viral VCAVS
Figure / Collectible VCAVS
Client-Safe VCAVS
PGS-Aware VCAVS
```

Current status remains Register because the specification framework is not yet designed.

---

## 11. Conflict Prevention Rules

### GOV-CONFLICT-01｜VCAVS Must Not Override Character Registry

**Decision:** Freeze

When generating or analyzing a named character:

```text
Character Registry governs identity.
VCAVS governs visual treatment.
```

Do not allow style package to overwrite:

```text
Facial DNA Anchor
Archetype
Presence Signature
Appearance Anchor
Relationship Layer
```

---

### GOV-CONFLICT-02｜VCAVS Must Not Become Worldbuilding

**Decision:** Freeze

VCAVS may include visual atmosphere, but it must not define full world logic.

Worldbuilding belongs to World Layer / Genre / Narrative system.

---

### GOV-CONFLICT-03｜VCAVS Must Not Become Runtime

**Decision:** Freeze

VCAVS is not runtime decision logic.

Runtime may call VCAVS packages, but VCAVS itself is a registry package.

---

## 12. Repository Update Result

This recovery creates the following repository state:

```text
Freeze
├─ VCL Registry v0.1 Category Registry
├─ VCAVS Definition Drift Correction
├─ VCL Numbered Code Registry v0.1
├─ VCAVS Package Registry v0.1
├─ VCL / VCAVS Expansion Proposal Rule
├─ Style ≠ Subject Principle
├─ Visual Style ≠ Character Principle
├─ VCAVS Package ≠ Long Prompt Rule
├─ VCAVS / VCL Relationship Rule
├─ VCAVS Must Not Override Character Registry
├─ VCAVS Must Not Become Worldbuilding
└─ VCAVS Must Not Become Runtime

Register
└─ VCAVS-ARCH-01 Use-Case-Based VCAVS Specifications
```

No Canon promotion is authorized in this update.

---

## 13. Recommended Future Atomic Files

Recommended future split:

```text
registry/vcavs/
├─ VCL_Category_Registry_v0.1_FREEZE.md
├─ VCL_Numbered_Code_Registry_v0.1_FREEZE.md
├─ VCAVS_Definition_Drift_Correction_FREEZE.md
├─ VCAVS_Package_Registry_v0.1_FREEZE.md
├─ VCAVS_VCL_Relationship_FREEZE.md
├─ Style_Not_Subject_FREEZE.md
├─ Visual_Style_Not_Character_FREEZE.md
├─ Expansion_Proposal_Rule_FREEZE.md
├─ VCAVS_Conflict_Prevention_FREEZE.md
└─ Use_Case_Based_VCAVS_Specifications_REGISTER.md
```

This file acts as the recovery index. Separate atomic files may be created later if modular browsing is required.

---

## 14. Final Verdict

VCAVS / VCL Governance Recovery is accepted.

Current status:

```text
VCAVS / VCL is frozen as a baseline governance system, not Canon.
VCAVS is a package layer.
VCL is the execution layer.
Style must not be confused with subject, character, worldbuilding, runtime, or prompt.
Future expansion is allowed only through Candidate → Audit → Register → Freeze / Canon.
```
