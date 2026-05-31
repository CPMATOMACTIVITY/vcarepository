# VCA-HSD｜Hair Silence Density System

**Status:** Freeze  
**Module Family:** VCA Density / Silence Control Layer  
**Module Type:** Visual Entropy Control / Focal Obedience Control  
**Related Module:** BSD｜Big Shape / Background / Base Silence Density  
**Not Style:** true  
**Not VCAVS Package:** true  

---

## 1. Core Definition

HSD is not a simple hair detail level.

HSD defines the relationship between hair noise and the visual focal hierarchy of an image.

In VCA terms:

> HSD controls whether hair serves the character, the focal point, and the atmosphere, or whether it becomes an independent noise source that competes with the subject.

The core evaluation is not:

> Is the hair beautiful?

The core evaluation is:

> Does the hair obey the focal hierarchy?

---

## 2. Layer Position

HSD belongs to the same control-layer family as BSD.

Recommended parent layer:

```text
VCA Density / Silence Control Layer
├─ BSD｜Big Shape / Background / Base Silence Density
├─ HSD｜Hair Silence Density
├─ ASD｜Armor Silence Density（Candidate）
├─ CSD｜Cloth Silence Density（Candidate）
└─ LSD｜Lighting Silence Density（Candidate）
```

HSD is a sibling module to BSD, not a sub-module of BSD.

BSD primarily controls large-shape, background, base-form, and global density behavior.  
HSD controls hair-specific noise, strand entropy, hair-to-focal obedience, and multi-pass hair drift.

---

## 3. HSD Level Registry v0.1

### HSD 0｜Hair Dominance Collapse

Hair becomes the visual subject.

Symptoms:

- excessive strands
- edge overload
- highlight noise
- spaghetti hair
- focal collapse
- recursive AI strand amplification

Use:

- generally not recommended
- failure state for commercial production

---

### HSD 1｜Controlled Hair Focus

Hair remains one of the major visual attractions.

Characteristics:

- high beauty appeal
- controlled but active strands
- suitable for idol visual, beauty close-up, SSR impact
- visually attractive in short-pass workflows

Risk:

- tends to drift toward HSD 0 under multi-pass refinement
- localized strand detail may expand into global strand noise

---

### HSD 2｜Balanced Hero Hair

Commercial equilibrium zone.

Characteristics:

- strong hair mass
- readable silhouette
- controlled strands
- good hero readability
- highest pass survivability
- stable for commercial production

Primary use:

- production-safe baseline
- hero key visual
- anime game visual
- multi-pass commercial workflow

Limitation:

- often still too active for quiet high-end artbook atmosphere
- may feel like hero hair rather than supporting hair

---

### HSD 3｜Supporting Hair Hierarchy

Artistic sweet point.

Characteristics:

- hair obeys the character and focal hierarchy
- hair becomes silhouette support and atmosphere flow
- reduced detail pressure
- stronger character presence
- higher quietness and premium anime feeling

Primary use:

- Japanese artbook illustration
- cinematic anime still
- emotional character visual
- high-end illustrious atmosphere

Risk:

- AI may compensate for perceived lack of detail in later passes
- tends to drift back toward HSD 2 unless controlled

---

### HSD 4｜Minimal Hair Suppression

Suppression-oriented low-noise hair state.

Characteristics:

- strong mass flattening
- low strand visibility
- atmosphere-dominant hair
- useful for temporary detail reduction

Use:

- suppression pass
- atmosphere test
- entropy reduction

Risk:

- not stable as final output
- may trigger AI detail compensation
- may weaken character identity

---

### HSD 5｜Entropy Compression Mode

HSD 5 is not a final visual style.

It is a detail suppression layer used to compress visual entropy.

Purpose:

- reduce strand inflation
- calm latent noise
- suppress recursive hair detail
- reset over-rendered hair
- reduce AI premium-detail addiction
- lower global detail pressure through hair-noise suppression

Risk:

- destroys presence if used as final state
- may cause weak silhouette
- may trigger random compensation detail in later passes

Recommended use:

- temporary suppression pass only

---

## 4. Key Findings

### Finding 01｜Hair Noise = Attention Noise

Hair noise is not merely texture detail.

In anime-style visuals, hair occupies a large visual area and can become the strongest attention-noise source.

When uncontrolled, hair competes with face, eyes, body silhouette, costume hierarchy, and emotional presence.

---

### Finding 02｜Hair Obedience > Hair Beauty

Hair should not be evaluated as an isolated object.

The higher-level question is:

> Does the hair serve the character?

A less detailed hair design can be more premium if it protects the focal point and strengthens character presence.

---

### Finding 03｜Anime Hair Flattening = Focal Noise Reduction

Anime hair is often flattened not only for production efficiency, but also because simplified hair reduces focal interference.

Flattened hair can protect:

- face readability
- eye focus
- character silhouette
- emotional clarity
- composition hierarchy

---

### Finding 04｜AI Detail Compensation Instinct

AI tends to add detail when it detects low-noise areas.

In HSD terms:

- too much hair noise causes recursive strand amplification
- too little hair noise causes detail compensation

Therefore, HSD is a dynamic equilibrium system, not a static style slider.

---

### Finding 05｜HSD 2 is Production-Stable

HSD 2 is not always the most artistic state, but it is the most stable commercial baseline.

Reason:

- enough mass for AI to preserve silhouette
- enough detail to prevent compensation
- not enough noise to trigger entropy explosion

---

### Finding 06｜HSD 3 is Artistic Peak

HSD 3 often gives the highest premium anime / artbook feeling.

Reason:

- hair stops competing with the subject
- focus returns to character presence
- hair becomes atmosphere, flow, and silhouette support

Risk:

- less stable in long multi-pass workflows
- needs anti-drift control

---

### Finding 07｜HSD 5 is an Entropy Tool

HSD 5 should be treated as an entropy compression pass, not as a final rendering target.

It is most useful when the image has accumulated too much hair noise after repeated passes.

---

## 5. Multi-pass Stability Map

| HSD | Visual Appeal | Pass Stability | Production Meaning |
|---|---:|---:|---|
| HSD 0 | Low / noisy | Very poor | Failure state |
| HSD 1 | Attractive short-term | Low | Short-pass beauty only |
| HSD 2 | High commercial | High | Stable production baseline |
| HSD 3 | Highest artistic | Medium | Premium but needs anti-drift |
| HSD 4 | Special / quiet | Low-medium | Temporary suppression |
| HSD 5 | Not final | Low as final | Entropy compression pass |

Recommended commercial safe zone:

```text
HSD 2.3 – HSD 2.8
```

Recommended artistic sweet point:

```text
HSD 3
```

Recommended entropy suppression pass:

```text
HSD 5
```

---

## 6. Dynamic HSD Pipeline

### PASS 1｜HSD 2.3–2.5 Base

Purpose:

- establish stable silhouette
- preserve readability
- create production-safe hierarchy
- avoid immediate entropy explosion

---

### PASS 2｜HSD 5 Suppression Pass

Purpose:

- compress detail entropy
- reduce strand inflation
- calm latent noise
- suppress over-rendered hair
- reduce visual aggression

Note:

This pass should not be treated as final output.

---

### PASS 3｜HSD 2.8–3 Recovery

Purpose:

- restore emotional hair flow
- restore focal-support strands
- recover character presence
- keep hair quiet enough to obey the focal hierarchy

Final target:

```text
HSD 2.8 – HSD 3
```

---

## 7. Practical Prompt Control

### HSD 2｜Balanced Hero Hair Prompt Core

```text
large readable hair masses, controlled strand detail, selective hair breakup near the face and silhouette, stable anime hair hierarchy, hair remains attractive but does not collapse into excessive strands
```

### HSD 3｜Supporting Hair Hierarchy Prompt Core

```text
hair serves the character focal point, simplified hair mass, calm silhouette, reduced strand noise, minimal breakup, hair supports face readability and emotional presence, no hair showcase
```

### HSD 5｜Entropy Compression Prompt Core

```text
extremely simplified hair mass, suppress individual strands, flatten hair noise, calm all hair edges, remove flyaway detail, reduce micro-line density, hair as quiet silhouette mass only
```

### Negative Control

```text
excessive hair strands, global strand density, metallic hair highlights, hair detail showcase, over-rendered hair, thousands of thin lines, tangled AI hair, hair competing with face, sharp hair everywhere, spaghetti hair, recursive flyaways
```

---

## 8. Boundary

HSD is not:

- a style
- a VCAVS package
- a character DNA system
- a full SRA replacement
- a universal quality score

HSD is:

- a hair-specific visual entropy control layer
- a focal obedience control tool
- a multi-pass stability control parameter
- a density/silence control module related to BSD

---

## 9. Relationship to Existing VCA Systems

### Relation to BSD

Same control-layer family.

BSD controls broad density and big-shape/background/base-form noise.  
HSD controls hair-specific density and hair-noise behavior.

### Relation to SRA

HSD can support SRA by reducing AI hair noise, strand overload, fish-scale-like texture risks, and over-rendering artifacts.

HSD is not SRA itself.

### Relation to X-series AI Decontamination

HSD supports AI decontamination by reducing one of the most common AI artifacts:

- hair strand inflation
- edge noise
- recursive detail amplification
- overpaint hair artifacts

---

## 10. Status Notes

Frozen based on the current conversation research cycle:

Observation → hypothesis → visual testing → definition correction → HSD level test → multi-pass stability test → production pipeline definition.

The following should remain open for future validation:

- cross-model behavior
- non-anime long hair cases
- short hair cases
- curly hair cases
- wet hair / wind hair / motion blur hair cases
- interaction with armor, cloth, and background silence-density modules
