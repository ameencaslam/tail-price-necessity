# Supplementary Table 3: Verdict Summary

Table 3 summarises reported verdicts bearing on the Law of Tail-Price
Necessity, organised by topic: origin and falsification of earlier
formulations, certificate instruments, explicit visibility, composition,
contract-change gains, hardware effects, and the final held-out tests.
The assumption audit is tabulated in
[coverage-audit.md](coverage-audit.md), and preregistered predictions
in [prediction-registry.md](prediction-registry.md). Round identifiers
are retained as provenance labels for the underlying experiments.

Notation: G/G′ = gain vs named baseline at matched error. R = win ratio
in descriptor/certification tests (large-win thresholds R≥3 there,
R≥10 in original law). eps = RMSE target (audit phase). τ = error
operating point in law-testing phase (RMSE≤0.02, max-error≤0.10, ≥90%
held-out); τ* = crossover tolerance where G=1. Q = views/queries for
amortisation. Mid-programme τ also denoted a certification threshold;
context distinguishes.

## Excavation and convergence

- Foundational assumptions excavated from physics/perception/math/
  computation; most modern techniques already break the naive form of
  their assumption. Memory/DRAM wall, sparse-first, footprint, temporal,
  local-BRDF, RGB/polarisation, wave-optics, exact-value, triangle-mesh,
  and operator-solve candidates killed or bounded.
- Convergent pattern recorded repeatedly from chain 4: surviving
  candidates are the same move: represent discontinuity explicitly,
  treat smooth remainder coarsely; wins exactly where scene/output
  factorises or contract changes; construction, systematic error,
  identity, or reconstruction re-imports cost. Gift axioms (reciprocity,
  scale, memorylessness, rotation/translation, étendue): breaking adds a
  parameter, never removes cost.
- Answer-entropy meta-law formalised chain 11 and killed as predictive
  law: storage form is Shannon rate-distortion/counting, tautological
  until R(eps) derived from scene statistics; matched marginal entropy
  ~1.0 while exact bits span 8..262144; fixed 64 bits, query time spans
  238×. Survives only as Pareto diagnostic (audit row 61, sole [S]).
- Observer/task branch (chain 17): contract-change wins quantified
  detection up to 3732× fewer probes, foveation 3–6× samples,
  measurement 1.7–76×, relight rank 5–30: all collapsing under prior
  violation or when dense image also required. Composition re-imports/
  multiplies same factorisation.
- Excavation rounds added fluorescence, straight-line propagation,
  dispersion, birefringence, open-loop consumer, classical-computation,
  pupil-swim rows; rounds 9–10 later produced no new row (saturation).

## Earlier formulation: circularity and first tests

- Convergent law judged **circular as stated**: factorisation / contract
  change / re-import are post-hoc absorbers. Sufficiency already falsified
  (factorisation present but uncollectable in multiple rows); operator
  descriptors had to be admitted to save wording.
- Repaired Law L: necessity only, frozen contract + baseline + accounting,
  closed catalogue of 12 blind-measured structural descriptors, large win
  = R≥10 sustained or exponent gap ≥0.25. Retrospective: 39 bounded rows,
  0 violations: consistency, not prediction, thresholds post-hoc.
- Composition clause corrected immediately: count×unit multiplies
  (measured G_comp=6.25=0.94·G_A·G_B); Amdahl for disjoint terms, product
  for count-unit terms.
- Chain 27 prospective held-out test: necessity predictions 6/6 held, no
  falsifier fired; caveats low-surprise, thresholds not sharp, toy models.
- Chain 28: **Law L violated as frozen** in the tight-error
  explicit-integral regime (analytic/integral candidate family; the
  violation is scoped to that family and error regime, not a general
  in-contract coarse-error counterexample). Generic-dictionary descriptor repair refuted, R misses >44× on
  3/4 families (predicted <0.32, actual 15.8–132). Candidate exactness in
  a dimension invisible to generic dictionary; law downgraded to
  representation-relative.
- Chain 29: representation-native catalogue provisionally passes 3/4
  families; catalogue completeness load-bearing: new mechanism = new
  law version + new held-out test.
- Chain 30: catalogue round 2 fails 2/5 families; would-be missing
  mechanism (analytic tensor Gauss, R up to 65.2, no crossing) found
  post-hoc. Verdict: no clean violation, pricing not trustworthy.

## Catalogue and descriptor-pricing falsifications
- Catalogue versions v2/v2.1/v2.2 fail held-out 3/5, 3/5, 2/5. Necessity
  (crossing decisions) repeatedly survived; pricing magnitudes did not.
  Analytic-mechanism pricing at dimension ≥4 killed outright chain 34.
- First win-without-crossing chain 34 (R=3.012, marginal), **confirmed
  chain 35: R=9.247, exponent gap 1.263, 4 seed batches R 9.246–9.250.**
  Necessity as frozen false for that class. Second instance chain 36
  R=3.321; chain 37 R=4.264 and R=3.314 designed-no-crossing.
- Amortisation descriptors: successive forms killed on accuracy or probe
  tax; one probe descriptor passed within 1.28× break-even prediction;
  flip statement never validated generally; line closed chain 41.
- Sharing descriptor confirmed with repairs (flip gate, bias-safe forms
  killed, pair-density confirmed); no new descriptor: sharing is a
  composition of existing descriptors.
- Lesson recorded: central pricing is wrong functional for necessity;
  wins come from upper tail of R; one stopping level ~2.9× R, larger
  than typical distance to threshold.

## Tail-certification era and Law L′
- Asymmetric tail form: certify no-crossing only if win probability below
  threshold **and** tail quantile R_tail(q98.5)<3. Early pooled record
  strong (0 false certifications across dozens, specificity rising), but
  fragile: small safety-margin changes decertify most certificates.
- Chain 42 safety failure: 2 false certifications in 16 (12.5%) for one
  instrument form; demoted to priced-risk, not safe certificate.
- Chain 42 composition attack succeeds: antithetic R=4.00 + memoisation
  R=3.70 compose R=12.12. Binary thresholds cannot express necessity for
  composed candidates; certificates do not transfer across candidate
  classes.
- **Law L′ defined chain 42:** regime-indexed tail-certified necessity
  only, priced probability/abstention near boundary, central pricing dead
  at dimension ≥4, sufficiency false, threshold regime-relative and never
  quotable as probability (win risk under-priced ~2× pooled).
- Restricted successor forms: safety failure again chain 44 (false
  certifications inside cap, one R_actual=34.0); priced-risk operating
  point survives chain 45 (17 certifications, 0 false, claimed rate
  unproven); rendering-native transfer killed chain 46 (4/11 false,
  risk understated ~10×).
- Chain 48 anisotropic counterexample: certified no-crossing by both
  descriptors, anisotropic win R=8.93 (independently verified 8.67).
  Falsifies that package for descriptor-driven anisotropic class; not
  abstract priced-risk necessity.

## Instrument succession v2–v6
- Anisotropic-aware successor confirmed chains 49–52: false certifications
  0/68 pooled, max certified R rising 2.498→2.936→2.955: margins
  shrinking. **Falsified chain 53:** intermediate caustic certified at
  predicted probability 0, exact R=3.507, fresh-seed verify 3.829.
  Descriptor blindness structural; no threshold prices it. Population
  semantics exposed: issued-draw scoring flatters edge exactness;
  population false certifications 4/18 at edge.
- Lean protocol instruments: first passing safety+calibration+specificity+
  coverage together (chain 55) killed on practicality: certification
  cost binding, break-even ~1216 queries; lean forms break-even ~197–551 queries (range across forms).
  Calibration kills resolved as small-n; cost remained the constraint.
- Chain 61 lean instrument **falsified antisymmetric**: sharp polarisation
  false certifications 3/20 (verified R 3.289/3.685), odd-cusp population
  false 2/30 (R up to 4.276). Downgraded to population-safe in tested
  non-antisymmetric regimes only.
- Cancellation-gate succession: v1 killed (false R 4.003/5.556); v2
  abstention passes strong-correlation, weak-correlation hole confirmed
  exact chain 65 (R=3.572); v3 killed chain 67 by positive-correlation
  drift (R=3.690, sole failing clause corr≤0); v4 exercised then
  **falsified chain 71** at corr+0.945 (R=3.331): boundary was not a
  boundary; v5 clean-unexercised then killed chain 73 via immateriality
  conjunct (R_pop=3.662); **v6 licensed in tested scope chain 74**
  (unconditional ceiling clause, exercised at win strength, false
  certifications 0/21 pooled across the exercised cells),
  bound-clean second class chain 77, where the combined instrument
  (v6 + override + even-release) was the form exercised. Deployable safety not licensed
  generally; tensor arm unexercised, selection-informed.
- Analytic class: motion-blur integral hunt false certifications
  systematic R 11.4–1079.6; glossy/multi-bounce/scanline descriptor forms
  falsified repeatedly; **chain 75 analytic uncertifiability declared**
  at τ=0.02: priced-risk only, frontier rounds closed.
- Canonical lesson: every gate conjunct left unpriced becomes the hole
  v3 correlation clause, v4 boundary, v5 materiality.

## Descriptor families and scoped licences
- Priced-cap exact certificates licensed in narrow scope (16/16, then
  near-boundary/unselected clean; cap-aware exact certificates 12/12
  loaded chain 82). Descriptor line closed licensed-in-scope chain 80;
  deployable safety unlicensed. Win-proximity line closed chain 81.
- Family hunts falsified systematic forms: glitter (false 8/25, replicated
  17/41 pooled, rank inversion), thin-film, hair (supply-closed: no loaded test instances could be constructed,
  so the hair result is unloaded, not a falsification), sheen
  (coordinate-scoped only), HDR environment, elliptical weighted average (15/22), alpha,
  volume, clearcoat boundary (6e-3,1e-2], grating. Known-structure
  exact-cost covariates licensed family-scoped only (glitter known-flake,
  HDR, alpha, support-aware subsurface, grating, wood-grain), each
  narrowing on next axis: early-stop, coordinate, hunt class, Q,
  descriptor-charged candidate class.
- Chain 94 EWA covariate falsified closed (false 1/24 despite exact hunt
  pricing): exact-cost licences are class-complete or nothing.
- Chain 95 certificate slot formally closed. Pattern: certificate form
  survives only where hunt cost is exactly priceable **and** candidate
  class is descriptor-charged.

## Explicit visibility case study
Explicit-V factorises binary visibility exactly; smooth remainder sampled.

- Early: matched-quality gains M4 6.6×, M16 8.9×, M64 2.8×, M256 0.91×,
  M1024 0.13× at RMSE 1e-3; pieces/px exponent 0.99 in occluder count M.
  Bounded small-M/tight-error; equal-size hybrid never beats best pure
  form by derivation.
- Tight-error exponent wins: vs reservoir sampling G=2.0/18/137/~10516 at
  eps 1e-2/3e-3/1e-3/1e-4 (scene A), G=52 at 1e-3 (128 lights); general
  geometry G 105–128 at 1e-3; end-to-end G≥10 below eps~7e-4. Coarse
  error ties/loses everywhere. Per-frame budget contract remains
  sampling regime.
- Temporal baselines: G=8.81 eps0.001, 22.7 eps1e-4 (moving); glossy
  motion 61× eps0.001; resolution strengthening kills per-view gain
  (11.9→1.30 as W 32→256 at eps0.001), bake form survives longer.
- Instancing/merged/streaming/linked forms restore large-M tight-error
  gains (G 5.27 M16384, ceilings M* tens of thousands, distributional
  seed variance 20–40%, point ceilings retired). Clustering fatal:
  geometric clustering G=0.977; disc joint ceiling M*~9.93M.
- Production-proxy coarse crossover: τ*≈0.0112 first proxy, ~0.0070 at
  512² vs spatial-reservoir/SVGF, ~0.006 at 1024². Regime split coherent-
  direct τ*~0.040–0.048 (G(0.02)>1) vs indirect τ*~0.0084. Denoiser
  proxy does not move τ*. Many-light indirect dilution collapse:
  G(0.02) 0.046@128 lights / 0.0087@512; moment-matched light clustering
  partial lever, small-VPL τ*0.0117 G′0.665; strongest-baseline form
  τ* median 0.01742, G′(0.02)=0.805, caveated (baseline-shape artefact
  at tight τ). Indirect τ* range across forms: 0.0084–0.01742. Adaptive-K fails vs frozen rule.
- Dynamic/motion axis closed in-family: phase-alias artefact identified,
  paired same-seed τ* identical 0.0084 at zero/moderate/phase-free
  motion; quote seed-set range 0.0084–0.0113.
- Chain 94 sweep-cost: tile-shared candidates make sweep 2.73–7.20×
  faster, bitwise-identical; G′(0.02) 0.541→1.411, τ* 0.0085→0.024
  in-family: baseline lacked analogous spatial sharing.
- Chain 96 countermeasure verdict: coarse explicit-V dies vs full
  spatial-sharing baseline, anchor G′(0.02)=0.613 τ*0.0128, W1024 0.485,
  coverage-scaled M1536 0.080. Chain-94 crossover substantially
  implementation asymmetry. Many-light rescue only small-VPL
  (G′1.261 NVPL512 vs countermeasured; large-VPL ~0.28).
- Temporal-exact XVT mechanism win chain 98: static G′1.634 (per-seed
  range reported in source notes; headline is median) vs full+EMA
  baseline, animated 2.841, bounded-age exact refresh is the
  mechanism, reprojection ~0. Survives reservoir-proxy chain 99
  (1.774/2.939, clawback 0–4%), camera-robust, topology local-repair
  widened chain 100 (refit-free 1.52 medium / 1.18 high churn).
- Scale/coverage map chain 100: wins only M~384 low-coverage/oracle vs
  full-rebuild baseline; refit-free baseline kills wins (0.90/0.48);
  M768 moderate-coverage loses 0.43–0.62.
- Chain 101 decisive scale kill: second family, refit-capable baseline,
  M768 G′0.382, M1536 0.325 (upper bounds); full-rebuild charging still
  0.38–0.47. Indirect transfer win 1.212 M192 killed chain 102 second
  family 0.359 M384. XVT scoped component only.

## Composition
- Early composition re-imports/multiplies same factorisation; production
  composition G=1.02 realistic below best pair 1.40; bounded stack best
  coarse G=1.30 (best single cell 2.58 in one configuration, not
  sustained as stack headline), parity eps≤0.02, composition never multiplies there.
- Binary-necessity composition counterexample chain 42 (12.12×) killed
  binary thresholds; composition descriptor pricing confirmed with exact
  inputs, blind estimation killed repeatedly (safety/utility failures;
  K0 ≈2.6% of cells is a **missed-win rate**: wins occurring without a
  predicted crossing: not a false-crossing rate; pricing-only closure).
- Gate composition kills: GPU stack G=1.326 best / 0.977 realistic
  subadditive (96c); explicit-V+stochastic G=0.60 eps1e-3 (97c).
  Composition ≥10×/superadditive closed permanently as gate path.
- Orthogonal-axis exception chain 103: ghost×motion G_pair=3.812 ratio
  1.000 ghost-heavy, falsifying subadditivity clause as formalised;
  primary vacuous (dilution 2.15→1.139), production-baseline diagnostic
  G1≈1.01. Bounded, baseline-conditional.

## Contract-change and bounded candidate lines
- Observer/task: detection/foveation/transmission/measurement/relight
  wins labelled contract-change; dense-image-also-required collapses win.
- Latent consumer row 93: 32.9× right-sized, exact-union R 140/68/32×
  M32–128 RMSE~0.002, silent shift collapse all axes, candidate line closed.
- Codec row 94 bounded GOP30≤3.4× shift collapse. Event consumer row 91
  9.96× exact mostly dirty-sparsity, pan/lighting collapse 0.98×, GI form
  decays 10.26×→1.00×. Stochastic-correlation row 17 expansion 86–245×
  authored-structure scoped, estimation/shift fragile.
- Neural cache killed three times: analytic RMSE 0.28 vs 0.02; low-dim
  MC hash-MLP 0.034/0.070 vs 0.02, SH-grid dominates; 10D 0.090/0.211,
  candidate line closed.

## Hardware/GPU measured candidate lines
Bounded constants, regime-gated, no exponent change: coherence traversal
1.33× sort-charged, shading divergence 5.18×; layout regime-split
(SoA 2.36× sequential, AoS 5.6–14.5× random, Morton 5.15× clustered,
single-use reorder not repaid); mixed precision 2.0–2.4× streaming,
FP32 accumulation structural; wide BVH ≤2.30×, sorted BVH4 3.24× at
131k primitives; wavefront separation loses light shading, wins heavy
divergent 1.48×/extreme 3.18× crossover ~912 iter/hit; locality reorder
1.76× charged only in corner, coherence-conditional; fixed-function
texture 2.31/3.11/4.14× matched, random 1.28×, precision wall eps~6e-3,
end-to-end ~2.4× texture-bound only, ~1.0–1.15× traversal/many-light.
Fixed-function ray-tracing silicon not directly measured: named gap;
derivation/spec model bounded.

## Final gates

- At the first programme gate, no live path remained under the frozen
  definition. A final two-arm phase followed: formalisation and
  preregistered held-out testing of the law, in parallel with a search
  for an in-contract counterexample.
- Predictions P1 to P10 are scored in
  [prediction-registry.md](prediction-registry.md). Counterexample
  candidate lines achieved no gain of 10 or greater (0 of 7). The weaker
  qualitative regularity remained consistent with reported data, the
  frozen clauses were partly falsified, and no quantitative form
  survived as frozen (0 of 4).
- At the final gate, an audit round without new measurements, neither
  arm had moved decisively and no live path remained. The programme
  concluded under pre-registered stopping rules. Conditions for
  reopening the question are specified in
  [AGENTS.md](../AGENTS.md), Section 6.

---
[README](../README.md) · [Paper](../docs/paper.md) · [AGENTS.md](../AGENTS.md) · [Supplementary methods](../docs/method.md) · [Coverage audit](coverage-audit.md) · [Prediction registry](prediction-registry.md)
