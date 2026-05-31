# Research Integrity Governance

Status: FREEZE baseline
Date: 2026-05-31
Scope: VCA / VPB / PVOS / Runtime / Validation / Scoring

## Purpose

This governance record protects the repository from false precision, unsupported scoring, and silent promotion of observations into measurement, theory, Freeze, or Canon.

## RI-01｜Observation Does Not Equal Measurement

Observation, trend, visual judgement, relative comparison, and repeated impression must not be treated as measurement by default.

Allowed observation language:

```text
A appears more stable than B.
Graphic density appears to increase visual noise.
Mass hierarchy appears to reduce fish-scale risk.
```

Disallowed measurement language unless a measurement protocol exists:

```text
A = 8.42
B = 7.31
Fish Scale Score = 2.4
```

## RI-02｜No Measurement, No Score

No formal score may be recorded unless the following exist:

1. a defined metric;
2. an observable variable;
3. a calculation or rating method;
4. a reproducibility rule;
5. a record of who or what performed the measurement.

Until then, the record must be marked as Observation, Hypothesis, or Audit Note.

## RI-03｜False Precision Prohibition

Decimal or exact-looking values without measurement basis are prohibited as research evidence.

Examples:

```text
8.42
7.63
91.7%
```

If these values were used only for visualization, they must be labelled:

```text
Observation Visualization Only
Not Formal Score
Not VSP Evidence
```

## RI-04｜Unknown Means Unknown

When evidence is insufficient, the repository must use explicit uncertainty language:

```text
Unknown
Not yet verified
Requires measurement foundation
Requires repeatable validation
```

The repository must not fill unknowns with plausible numbers or unsupported certainty.

## RI-05｜Research Before Reporting

Research priority order:

```text
Truth
↓
Observation
↓
Hypothesis
↓
Measurement
↓
Theory
↓
Report
```

Report readability must never override research integrity.

## RI-06｜Audit / Scoring Separation

Audit records may contain:

- observations;
- trends;
- comparative ranking;
- failure modes;
- candidate hypotheses.

Scoring records require:

- metric definitions;
- measurement method;
- reproducibility method;
- formal protocol reference.

Audit and scoring must not be merged silently.

## RI-07｜Evidence Status Requirement

Every new research record should include an Evidence Status field.

Allowed values:

```text
Observation
Hypothesis
Measurement Draft
Measured
Validated
Canon
Deprecated
Archive
```

Freeze may preserve a working baseline, but Freeze alone does not mean measurement-validated.

## RI-08｜Legacy Score Handling

Any existing score, rating, or numeric comparison created before a formal scoring protocol must be treated as legacy material unless it has a valid measurement basis.

Required label:

```text
Legacy Audit Score / Observation Visualization Only
```

Legacy scores must not be used as Canon evidence.

## Canon Statement

```text
Truth before conclusion.
Conclusion before score.
Score after measurement.
```

## Repository Impact

This governance applies to all future VCA / VPB / PVOS / Runtime research records. It does not delete existing observations, but it prevents unsupported numerical scores from being treated as evidence.
