# AUDIT-ANCHOR-001｜Facial DNA Anchor Audit

Audit ID: AUDIT-ANCHOR-001
Date: 2026-05-31
Status: Register / Working Audit
Target System: VCA Anchor / Character Identity
Reviewer: Gavin / Alice

## Purpose

Audit whether Facial DNA Anchor should exist as an independent anchor concept in the VCA Repository, or remain only as part of Character DNA Anchor / Appearance Anchor.

This audit responds to Repository Gap findings and LP-04 Face Similarity Drift concerns.

## Current Repository Context

The repository already contains:

- `ANCHOR-CHAR-01｜Character DNA Anchor`
- `ANCHOR-APP-01｜Appearance Anchor`
- `ANCHOR-ALICE-DNA-001｜Alice Character DNA Anchor`
- `ANCHOR-ALICE-APP-001｜Alice Appearance Anchor`
- `RESEARCH-CHAR-00001｜Character Lock Research`
- `RESEARCH-00003｜Latent Pollution Research`
- `RESEARCH-00004｜Replacement Workflow Research`
- `RUN-20260531-LP04-001｜Face Similarity Drift Historical Baseline`
- `RUN-20260531-LP04-002｜Controlled Face Diversity Test Design`

## Problem

Character DNA Anchor preserves overall character identity.

Appearance Anchor preserves recognizable external appearance.

However, LP-04 Face Similarity Drift shows a more specific problem:

```text
Unrelated characters may converge into similar facial structures, expressions, or charm patterns.
```

This suggests a need to distinguish facial identity from general appearance.

## Candidate Definition

Facial DNA Anchor is a proposed anchor layer that preserves the stable, recognizable facial identity pattern of a character or subject.

It may include:

- face shape
- eye shape
- brow pattern
- nose / mouth relationship
- expression tendency
- charm pattern
- age impression
- facial asymmetry or uniqueness
- facial recognition signature

## Boundary

Facial DNA Anchor is not:

- full Character DNA Anchor
- full Appearance Anchor
- hairstyle alone
- costume
- lighting
- pose
- VCAVS style
- beauty score
- generic attractive face pattern

It should not replace Character DNA Anchor or Appearance Anchor.

## Relationship Model

Recommended structure:

```text
Character DNA Anchor
↓
Facial DNA Anchor
+
Appearance Anchor
↓
Character Lock / Replacement Workflow
```

Facial DNA Anchor should function as a sub-anchor or dedicated anchor for face recognition and same-face prevention.

## Evidence

### LP-04 Face Similarity Drift

Historical baseline recorded that unrelated female subjects may converge toward similar attractive anime/semi-real faces.

This directly supports the need for a face-specific anchor layer.

### Character Lock Research

Character Lock Research identified that character identity can be diluted by latent influence, reference weakness, or multi-pass drift.

Facial identity is one of the most sensitive areas of that drift.

### Alice Records

Alice currently has Character DNA and Appearance anchors, but the face-specific identity layer is not explicitly separated.

## Risk

### Risk 1｜Anchor Explosion

If every visual sub-feature becomes an anchor, the registry may become too fragmented.

### Risk 2｜Over-constrained Face

Too rigid a Facial DNA Anchor may reduce healthy expression variation.

### Risk 3｜Confusion with Beauty Standard

Facial DNA Anchor must preserve identity, not enforce generic beauty or attractiveness.

## Audit Finding

Facial DNA Anchor is justified as a distinct anchor concept, but should be introduced carefully.

It should be registered as a general anchor concept first, then later applied to individual characters such as Alice only if needed.

## Recommended Decision

Register Candidate recommended.

Do not Freeze.

## Recommended New Record

```text
ANCHOR-FACE-DNA-01｜Facial DNA Anchor
Status: Register / not Freeze
```

## Recommended Follow-up

1. Create RFC for Facial DNA Anchor.
2. Audit RFC before registry update.
3. Add `ANCHOR-FACE-DNA-01` to `registry/anchor-registry.md` if accepted.
4. Later decide whether Alice needs `ANCHOR-ALICE-FACE-001`.
5. Connect Facial DNA Anchor to LP-04 Face Similarity Drift tests.

## No Silent Mutation Check

- [x] Existing Character DNA Anchor preserved
- [x] Existing Appearance Anchor preserved
- [x] Alice anchors preserved
- [x] No automatic Alice facial anchor created
- [x] No Freeze promoted
