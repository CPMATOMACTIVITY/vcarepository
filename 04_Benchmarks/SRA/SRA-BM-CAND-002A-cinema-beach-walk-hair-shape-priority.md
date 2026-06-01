# SRA-BM-CAND-002A｜Cinema Beach Walk (Hair Shape Priority)

Status: Register Candidate  
Category: SRA Benchmark Candidate  
Score: 9.04  
Source Route: A5 + B5 + E3 + F2 + G1 + X3 + X5  
Context: Zero latent beach-walk test; strengthened with Hair Shape Priority.
Migration Source: `SRA/benchmarks/SRA-BM-CAND-002A_Cinema_Beach_Walk_Hair_Shape_Priority.md`
Migration Record: `audits/FS-MIG-001-benchmark-folder-consolidation.md`

---

## Benchmark Function

This benchmark candidate tests whether a cinematic beach-walk gravure image can maintain both SRA appeal and cinema presence when hair detail is controlled as a large visual mass rather than many individual strands.

Core visual target:

- Japanese summer cinema
- Premium Japanese gravure
- Sunset rim light
- Kodak Portra skin latitude
- Candid framing
- Hand / limb phantom prevention
- Commercial delivery safety

---

## Key Finding

Hair Shape Priority improved both appeal and cinematic realism at the same time.

Earlier beach versions showed stronger AI contamination because the hair became a high-frequency detail field. After applying the rule that hair should read first as shape, not as individual strands, the image became cleaner, more cinematic, and more emotionally readable.

This is an important SRA case because it is one of the first tests where:

- Character Appeal increased
- Cinema Presence increased
- AI Contamination decreased

simultaneously.

---

## Hair Rule｜Hair is a Shape, Not Hair

Viewer perception order should be:

1. Head shape
2. Hair mass
3. Flow direction
4. Hair strands

Hair strands must not dominate the first read.

Hair should behave as a photographic shape under light, wind, motion blur, and focus falloff. It should not become a dense AI hair-strand texture field.

---

## Hair Density Boundary

Recommended range:

- Hair HF Density target: 5.5–6.8 / 10
- Avoid: 8.0+ HF strand density
- Avoid: every strand independently sharp
- Avoid: tangled high-frequency hair mesh
- Avoid: hair becoming the visual subject before face / silhouette

Acceptable:

- large hair silhouette
- readable wind direction
- rim-light edge glow
- limited strand accents near the face
- soft dissolve on outer hair edges
- motion softness and exposure contamination

---

## Validated Improvements

Compared with the previous beach test:

- Hair became a clearer mass shape
- Viewer attention returned to the face and shoulder line
- Cinema presence increased
- Character appeal did not collapse
- Wedding latent drift was reduced
- AI illustration residue decreased

---

## Remaining Risks

- Beach + sunset + white dress may still trigger Wedding Latent Drift.
- G1 candid framing may reduce direct character appeal if over-applied.
- Back/shoulder gravure framing must remain healthy, natural, and cinematic, not fetishized.
- Hands remain in low-detail regions and require X3-level checking.

---

## Boundary

This benchmark is for SRA cinematic gravure validation, not for:

- Presence canon
- pure anime key visual
- fashion illustration benchmark
- SSR action splash benchmark

It should be used when evaluating whether anime gravure can move closer to real photographic cinema without losing character appeal.

---

## Promotion Requirement

To move beyond Register Candidate:

1. Re-test with at least 3 independent zero-latent beach-walk generations.
2. Confirm Hair Shape Priority remains stable.
3. Confirm no hand / limb phantom issues.
4. Confirm Wedding Latent Drift stays below acceptable threshold.
5. Confirm score remains 9.0+ across repeated trials.

Target for Freeze consideration: stable 9.1+ with reduced AI illustration residue.
