# REG-GOV-001｜Registry Lifecycle Semantics

Status: Register
Date: 2026-05-31

## Purpose

Define the core lifecycle states used by the VCA / VPB / PGS repository system.

This document prevents misuse of Register, Freeze, and Canon during research, governance, and repository updates.

## Core States

| State | Meaning | Stability | Usage |
|---|---|---|---|
| Register | Record or establish an entry. The concept enters the system but is not yet verified. | Low to medium | Research tracking, candidate ideas, active investigation |
| Freeze | Stabilize the current version as a working baseline. | Medium to high | Prevent semantic drift and support future references |
| Canon | Verified and accepted as an official core rule or system truth. | Very high | Long-term governance, constitutional reference, system law |

## Register

Register means a concept, observation, rule, architecture, or research direction has officially entered the repository.

Register does not mean the entry is true, final, validated, or production-safe.

Register entries may include:

- New research ideas
- New theories
- New observations
- Candidate workflows
- Pending validation items
- Open architectural questions

## Freeze

Freeze means the current version of an entry is stable enough to serve as a working reference.

Freeze does not mean permanent truth.

Freeze is a version stabilization action used to prevent:

- Concept drift
- Silent mutation
- Context pollution
- Uncontrolled reinterpretation

Freeze entries may later be reopened, refined, split, deprecated, or promoted.

## Canon

Canon means an entry has passed enough validation, consistency checks, and governance review to function as an official system truth.

Canon should be rare and must not be used casually.

Canon requires:

- Long-term consistency
- Multi-case validation when applicable
- No major contradiction with existing Canon
- Clear governance boundary
- Reproducible reasoning or evidence

## Normal Lifecycle

Register → Research / Validation → Audit → Freeze → Long-term Verification → Canon

## Governance Note

When the user says "Freeze", the assistant must not automatically force Freeze status. The correct state must be judged according to evidence and system maturity.

Possible outcomes include:

- Keep as Register
- Mark as Candidate
- Freeze
- Reject or reopen
- Promote to Canon only if strongly justified
