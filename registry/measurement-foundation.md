# Measurement Foundation Registry

Status: Register / not Freeze
Date: 2026-05-31
System: VCA / VPB / PVOS Research Measurement Foundation

## Purpose

This registry defines the measurement foundation required before research observations can become formal scores, validated theory, or Canon.

This file exists because prior audits exposed a gap between observation and measurement. It prevents unmeasured observations from being treated as reproducible data.

## Governance

Entries must proceed through:

```text
Observation
↓
Hypothesis
↓
Measurement Draft
↓
Measured
↓
Validated
↓
Canon Candidate
```

No score may be created unless a measurement entry includes:

- definition;
- observable variables;
- measurement method;
- repeat protocol;
- failure conditions;
- evidence record format.

Related Governance:

- `governance/research-integrity.md`
- `registry/validation-protocols.md`

---

## MF-01｜Mass Measurement

Status: Measurement Draft
Evidence Status: Measurement Draft

Question:

> How can visual Mass be measured reproducibly?

Working Definition:

Mass refers to the visual weight, primary shape dominance, subject readability, and attention concentration of an image.

Candidate Observable Variables:

- primary subject area percentage;
- secondary mass area percentage;
- background / environment area percentage;
- silhouette readability;
- visual center concentration;
- negative space ratio;
- number of competing mass centers.

Candidate Measurement Methods:

1. Segment image into primary subject, secondary subject, graphic elements, and background.
2. Estimate or calculate area ratio for each layer.
3. Count visible competing mass centers.
4. Record whether primary mass can be identified without reading prompt context.
5. Compare results across repeated outputs with the same test condition.

Failure Conditions:

- no consistent segmentation possible;
- primary subject cannot be identified;
- graphic or background mass dominates despite prompt priority;
- evaluator cannot separate mass from detail density.

Current Status:

Not yet validated. Requires structured test set.

---

## MF-02｜Fish Scale Measurement

Status: Measurement Draft
Evidence Status: Measurement Draft

Question:

> How can Fish Scale Artifact be measured reproducibly?

Working Definition:

Fish Scale Artifact refers to unwanted repeated micro-patterns, texture uniformity, or scale-like high-frequency noise that increases visual pollution without material logic.

Candidate Observable Variables:

- repeated texture cluster count;
- high-frequency texture coverage percentage;
- density uniformity across image regions;
- pattern recurrence similarity;
- material-logic mismatch count;
- unwanted micro-detail concentration.

Candidate Measurement Methods:

1. Divide image into fixed regions.
2. Identify repeated high-frequency texture clusters.
3. Mark whether the texture has material justification.
4. Compare density variance between primary subject, costume, hair, background, and atmosphere.
5. Record recurrence across multiple outputs.

Failure Conditions:

- pattern is intended material detail;
- pattern belongs to armor, textile weave, engraving, or creature design;
- evaluator cannot distinguish artifact from designed ornament;
- image resolution is too low for texture assessment.

Current Status:

Not yet validated. Existing Fish Scale records remain observation / production knowledge until measured.

---

## MF-03｜Graphic Noise Measurement

Status: Measurement Draft
Evidence Status: Measurement Draft

Question:

> How can Graphic Noise be measured reproducibly?

Working Definition:

Graphic Noise refers to visual pollution caused by excessive or poorly controlled graphic elements, such as decorative shapes, UI blocks, CTA blocks, icons, frames, glows, or repeated layout ornaments.

Candidate Observable Variables:

- graphic element count;
- graphic coverage percentage;
- number of competing graphic focal points;
- overlap count between graphic elements and subject;
- text / CTA density;
- decorative shape density;
- readability interference count.

Candidate Measurement Methods:

1. Label each graphic element category: logo, tagline, CTA, QR, shape, frame, icon, UI, decoration.
2. Count total graphic elements.
3. Estimate or calculate graphic coverage percentage.
4. Count overlaps with primary subject or primary reading path.
5. Record whether text readability, composition clarity, or detail rhythm is degraded.

Failure Conditions:

- graphic elements are intentionally the main subject;
- poster design requires dense information by brief;
- no target hierarchy was defined before evaluation;
- evaluator uses aesthetic preference instead of observable interference.

Current Status:

Not yet validated. Existing Graphic Noise conclusions must remain observation-level.

---

## MF-04｜Structure Stability Measurement

Status: Measurement Draft
Evidence Status: Measurement Draft

Question:

> How can prompt structure stability be measured reproducibly?

Working Definition:

Structure Stability measures whether structured prompts produce more consistent outputs than unstructured prompts under comparable information content.

Candidate Observable Variables:

- character identity retention across runs;
- attribute retention rate;
- scene execution consistency;
- instruction omission count;
- unintended concept intrusion count;
- output variance across repeated generations;
- layer compliance rate.

Candidate Measurement Methods:

1. Create equivalent-content prompts in multiple structures.
2. Hold subject, model, aspect ratio, and generation condition constant where possible.
3. Generate repeated samples per structure.
4. Record retained attributes and omitted attributes.
5. Compare variance across structures using observation rankings before formal scoring.

Failure Conditions:

- prompt contents are not equivalent;
- generated samples are too few;
- seed / model / settings are changed without record;
- evaluator uses output beauty instead of structural compliance.

Current Status:

Not yet validated. TC-PS01 and TC-PS02 remain observation audits until repeatable metrics are implemented.

---

## MF-05｜Runtime Consistency Measurement

Status: Measurement Draft
Evidence Status: Measurement Draft

Question:

> How can Runtime consistency be measured across sessions, contexts, and repeated tasks?

Working Definition:

Runtime Consistency measures whether a system state, role, character behaviour, visual control rule, or workflow remains stable when transferred across prompts, conversations, test cases, or generation runs.

Candidate Observable Variables:

- rule retention across sessions;
- role behaviour compliance;
- drift event count;
- reset recovery success;
- cross-context consistency;
- repeated task output similarity;
- boundary violation count.

Candidate Measurement Methods:

1. Define runtime rule set before testing.
2. Run the same task across multiple sessions or contexts.
3. Record compliance and drift events.
4. Separate memory/context effects from runtime effects.
5. Compare against non-runtime baseline.

Failure Conditions:

- runtime definition changes during test;
- assistant/context memory contaminates test;
- baseline is not independent;
- drift is judged subjectively without event criteria.

Current Status:

Not yet validated. Runtime Registry remains Register / not Freeze unless separately reviewed.

---

## Current Work Queue

1. Convert MF-01 into a structured Mass Measurement protocol.
2. Convert MF-02 into a Fish Scale measurement protocol.
3. Convert MF-03 into a Graphic Noise measurement protocol.
4. Re-audit TC-PS01 / TC-PS02 under MF-04.
5. Re-audit Runtime records under MF-05.

## Registry Rule

Until MF entries are validated, related theories must use one of the following statuses:

```text
Observation
Hypothesis
Measurement Draft
```

They must not be marked as measurement-validated or Canon.
