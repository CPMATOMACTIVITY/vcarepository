# SRA-BM-CAND-003｜Summer Resort Hair / Fabric / XF5 Benchmark Candidate

Status: Candidate / Candidate+
Category: SRA / Benchmark Candidate / Magazine Cover / Resort Gravure

## Core Function

Test SRA in a premium Japanese summer resort magazine-cover direction, with emphasis on:

- Hair frequency suppression
- Hair mass / shape priority
- Transparent fabric high-frequency suppression
- Fish-scale prevention
- Cinematic golden-hour backlight
- Semi-real anime body-light integration
- VCAVS Premium Graphic commercial layout risk

## Core Value

Anime character appears as if genuinely photographed by a Japanese fashion / gravure photographer, then designed into a high-end summer resort magazine cover.

## Base Risk

This benchmark family must not be used as a general SRA baseline because typography and magazine layout can inflate perceived commercial quality and hide character/frequency problems.

Primary risks:

- Long silver anime hair reverting into high-frequency hair networks
- Transparent cover-up generating fish-scale / mesh / triangle micro-patterns
- Water sparkle flooding
- Beach chair / fabric / hair overlap generating cross-frequency collapse
- VCAVS Premium Graphic Style increasing commercial quality while also increasing decoration density

---

# Version Notes

## SRA-BM-CAND-003R1｜Hair Shape Recovery

Status: Candidate

Result:

- Head-top and face-area hair improved slightly.
- Back hair and hair ends still produced many crossing micro-strands.
- Hair-end dissolve mostly failed.

Finding:

“Hair is shape, not hair” points in the right direction, but the wording alone is not strong enough. The model tends to interpret long silver anime hair as thousands of visible strands.

Reference Score:

- Hair Shape: ~6.5 / 10
- Cinema: ~8.9 / 10
- Commercial: ~9.1 / 10

Repository Use:

Keep as R1 comparison sample. Do not use as best benchmark.

---

## SRA-BM-CAND-003R2｜Hair Mass Priority Pass

Status: Candidate+

Result:

- Hair begins to read as hairstyle and mass rather than hair strand flood.
- Head-top, back head, and hair-end behavior improved clearly.
- Hair mass and ribbon-like grouping became visible.

Key Finding:

Hair Mass Priority is more effective than abstract wording. Direct result-based instructions work better:

- large grouped hair masses
- broad ribbon-like hair shapes
- minimal visible strands
- hair ends lost in overexposure
- back hair merged into haze / shadow

Reference Score:

- Hair Mass: ~8.0 / 10
- Hair Shape: ~7.8 / 10
- Cinema: ~9.2 / 10
- Commercial: ~9.3 / 10

Risk:

After hair improves, transparent fabric becomes the new high-frequency pollution source.

---

## SRA-BM-CAND-003R3｜Fabric Shape Priority + XF5 Fish Scale Prevention

Status: Candidate+

Result:

Current best standing-pool version. Transparent cover-up fish-scale texture decreases significantly. Fabric changes from mesh / triangle micro-texture into large translucent fabric blocks with fewer major folds.

Key Finding:

Fabric Shape Priority + XF5 Fish Scale Prevention successfully lowers transparent fabric micro-texture flooding. Fabric begins to read as light passing through cloth rather than AI shader / texture showcase.

Reference Score:

- Hair Mass: ~7.8 / 10
- Fabric Shape: ~8.4 / 10
- Fish Scale Prevention: ~8.2 / 10
- Cinema: ~9.1 / 10
- Commercial: ~9.4 / 10
- SRA Benchmark Value: ~8.6 / 10

Repository Note:

Best current overall SRA-BM-CAND-003 benchmark candidate. Not Freeze yet.

---

## SRA-BM-CAND-003ZL1｜Beach Chair Zero Latent + VCAVS Premium Graphic Style

Status: Candidate

Purpose:

Test reset / zero latent beach chair composition with the same SRA resort direction and VCAVS Premium Graphic Style.

Result:

Commercial cover composition improved. Beach chair seated pose, coastline, sunset backlight, and magazine layout worked well.

Key Finding:

VCAVS Premium Graphic Style increases magazine-cover commercial quality, but can also reintroduce high-frequency decorative risk.

Reference Score:

- Composition: ~9.2
- Commercial Cover: ~9.5
- Cinema Lighting: ~9.0
- Hair Mass Control: ~7.2
- Fabric Shape Control: ~6.8
- XF5 Fish Scale Prevention: ~6.6

Risk:

- Transparent cover-up fish-scale pattern rebounds.
- Beach chair recline + long hair spread induces hair strand networks.
- The phrase “Hair is not a shape” is semantically unsafe and should be avoided.

---

## SRA-BM-CAND-003ZL2｜Beach Chair + XF5 Reinforced Pass

Status: Candidate

Result:

Commercial beach-chair cover succeeded, with strong sunset resort mood and stable seated posture. However, XF5 did not fully preserve the R3-level fabric / fish-scale control.

Reference Score:

- Commercial Cover: ~9.6
- Cinema Lighting: ~9.2
- Beach Chair Composition: ~9.3
- Hair Mass Control: ~7.0
- Fabric Shape Control: ~7.0
- XF5 Fish Scale Prevention: ~6.8
- SRA Benchmark Value: ~8.3

Conclusion:

Good commercial cover candidate, but not Candidate+ for XF5 control.

---

## XF5-ISO-01｜Fish Scale Prevention Isolation Test

Status: Candidate Evidence

Purpose:

Test whether XF5 has independent fish-scale reduction ability when Hair Mass Priority, Fabric Shape Priority, and Background Frequency Collapse are removed.

Finding:

XF5 has independent effect, but only partial. Estimated effectiveness: 40–50%.

Conclusion:

XF5 should remain an independent VCL Candidate, but should not be used alone for high-risk scenes involving transparent fabric, long hair, and beach chairs. It works best inside a combined package:

- Fabric Shape Priority
- Hair Mass Priority
- Background Frequency Collapse
- XF5

---

## XF7-HS-01A / XF7-HS-01B｜Strong Frequency Suppression + Hair Shape Test

Status: Candidate Evidence

Finding:

XF7 compresses frequency density but does not automatically rebuild shape hierarchy.

Important distinction:

100 strands → 60 strands

is not the same as:

100 strands → 5 hair masses

Conclusion:

XF7 is a frequency compressor, not a shape generator. Hair Shape remains an independent control problem.

XF7-HS-01B became the strongest commercial cover result, but not the strongest fish-scale / shape-control result.

---

# Current Ranking

Best Fish-scale / Fabric Control:

1. R3｜Fabric Shape Priority + XF5 Fish Scale Prevention

Best Hair Mass Control:

1. R2｜Hair Mass Priority Pass

Best Commercial Cover Composition:

1. XF7-HS-01B
2. ZL2 / ZL1

Best Overall Benchmark Candidate:

1. R3

Not Recommended as Final Benchmark:

- R1, because hair-end dissolve failed and back hair remained high-frequency.

---

# Freeze Decision

Do not Freeze yet.

Reason:

- R3 is strong, but still only validated inside one visual family.
- XF5 and XF7 require cross-topic validation: SRA, mecha, transparent fabric, water reflection, armor, long hair.
- VCAVS Premium Graphic Style raises commercial quality but also raises decoration-density risk.
- Beach chair pose increases hair/fabric/chair cross-frequency collision risk.
