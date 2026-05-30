# VCA Definition

Status: FREEZE name / working baseline definition
Date: 2026-05-31
System: VCA｜Visual Control Architecture

## Official Name

VCA = Visual Control Architecture.

This name must not be changed silently. Any future naming or definition revision must enter Candidate Revision and follow the governance flow.

## Definition

VCA is the visual control architecture for AI-assisted image generation and visual production.

It manages how a subject, character, civilization, world, or concept is translated into stable visual output through identity control, style-package access, visual command execution, runtime context, and quality risk control.

## Core Function

VCA controls:

- visual identity stability
- appearance anchoring
- style package access through VCAVS
- concrete visual execution through VCL
- runtime context for generation
- AI artifact / delivery risk control
- output reproducibility

## Boundary

VCA is not:

- a single prompt
- a single style
- a single image
- pure worldbuilding
- pure presence theory
- pure narrative theory

VCA interacts with VPB and PGS, but it does not replace them.

## Internal Working Layers

Current working structure:

```text
Subject / DNA / Appearance / Archetype
↓
VCAVS｜Predefined VCL Package
↓
VCL｜Visual Command Language
↓
Runtime｜Current task / execution context
↓
Generation / Artwork
```

## Related Records

- `registry/vcl-registry-v0.1.md`
- `registry/vcavs-package-registry-v0.1.md`
- `governance/vcl-vcavs-governance.md`

## Governance Notes

VCA definition must obey terminology stability. If future research expands the architecture, the new interpretation must be proposed as a versioned Candidate Revision rather than directly overwriting this file.
