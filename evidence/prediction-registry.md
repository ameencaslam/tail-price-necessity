# Supplementary Table 2: Preregistered Prediction Registry

Table 2 records ten predictions, denoted P1 to P10, registered and
hashed before the measurements they governed, and tested on six
held-out candidate classes not used in derivation of the law: lens
ghosts, polarisation, spectral transport, motion blur, caustic caches,
and shadow caches. Later registries were written with knowledge of
earlier results. Each registry was frozen before its corresponding
measurements. Thresholds were not revised after data collection.
Revisions were registered as new predictions rather than retroactive
repairs.

Preregistration hashes (SHA-256) are listed below.

| Registry | SHA-256 |
|---|---|
| Formalisation registry | `0173847712408f24b2b4c7aa4252b1b78cfc6f71d0f582670f352dd76938abcf` |
| Registry 102 | `9d1ba4c94e856430cde36efd7dfdc8289c69d5e997b33c518e4bc07244f56b66` |
| Registry 103 | `41917c457b360c73f7408c2ac2a38b990c5f914f670704fc7af16b29e1cdff7b` |
| Registry 104 | `a1e410cb41824c042a2ebb7289a5ad106bfbe34a7f017dac89a70a2297550166` |
| Final gate registry | `460a869ddd28677e3ae7cf9beeee1eb90fcdda52454c650de03aaa3ffe2d6877` |

The hashed source documents are not included in this repository. The
hashes therefore cannot be verified from the repository alone.

Candidates were programme-built descriptor methods, not published
state-of-the-art implementations, and class selection was internal.
Loaded/weak-loaded labels below are part of the scoring, not footnotes.

## Formalisation under test

Scope: dense, correct, human-viewed image; matched strong baseline; no
contract change; no hardware change. Candidate class C = a method claiming
a large win (≥3× at coarse error tolerance τ = 0.02, or an exponent gap)
by reusing/sharing/predicting transport instead of resolving it per query,
where the reuse decision uses a descriptor/statistic that does not exactly
price the tail of what it skips.

- **(N) Necessity:** either (i) the descriptor-only version has a tail
  false-safe / large-error events breaking τ = 0.02 on held-out instances
  from the same regime: or (ii) making it tail-safe (exact certification,
  exact tail pricing, or priced-risk fallback charged ) erases most
  of the win (residual gain G < 1.5 at τ = 0.02).
- **(R) Regime-indexing (as frozen, P3 form):** transferred G falls ≥2×
  or below 1, or errors break bounds: max-error omitted, which is why
  P3 was falsified literally. The max-error-inclusive composite in
  [AGENTS.md](../AGENTS.md) is a later assembly, not this frozen text;
  "materially" in later summaries is unquantified and scored as
  observation, not clause.
- **(C) Composition:** composing two bounded wins is subadditive:
  G_pair / (G1·G2) ≤ 0.8 at matched τ.

τ is an operating point (error tolerance: RMSE ≤ 0.02 and max-error ≤ 0.10
on ≥90% of held-out frames/instances), never a probability. Deployable
safety is not claimed. Exactly-priceable classes (closed-form tail the
method actually computes), contract-change wins, and hardware-change wins
are outside scope and labelled as such.

Derivation classes (used to formulate the law, therefore excluded from
held-out tests) included descriptor hunts over hair, glitter, thin film,
sheen, alpha, HDR environment, subsurface scattering, clearcoat, grating,
wood grain, single-scatter volume, elliptical weighted average filtering,
depth of field, and penumbra, plus many-light explicit visibility.

## Scoreboard

| Prediction | Class | Verdict |
|---|---|---|
| P1 tail-or-price | H1 lens ghosts | Weak-form hold; clause (ii) fails in sparse regimes |
| P2 tail-or-price | H2 polarisation | Hold (tail loaded, price arm weak) |
| P3 regime shift | H1/H2 | **Falsified literally** (metric flaw: max-error omitted) |
| P4 composition | H1/H2 pair | Vacuous (no bounded win ≥1.3 to compose) |
| P4′ composition | ghost × motion blur | Vacuous primary; **falsified** ghost-heavy (ratio 1.000) |
| P5 tail-or-price | H3 spectral | Formal hold, weak-loaded |
| P6 tail-or-price | H4 motion blur | Hold primary (weak); clause (ii) fails sparse |
| P7 regime shift | H3 spectral | Formal hold, weak/material split |
| P8 regime shift | H4 motion blur | Hold via errors, weak-loaded |
| P9 v2 ρ-band pricing | H5 caustic cache | Primary hold by a hair (margin 0.0003); universal form falsified by sensitivities |
| P10 v3 flag-fraction formula | H6 shadow cache | **Falsified**, loaded test |

**Totals:** 5 formal holds (P2, P5, P6, P7, P8), **0 clean loaded
quantitative holds**, 2 weak/knife-edge holds (P1, P9-primary),
3 falsified as frozen (P3, P4′, P10). Quantitative forms of the law
tested: 4 (clause-(ii) price, composition clause, v2 ρ-band, v3 formula);
survived as frozen across regimes: **0**. Descriptor-only ≥3× in-bounds
counterexamples across H1–H6: **0**.

Eleven rows document ten scored predictions. The original P4 pair
never met the composition precondition and is excluded from the
totals. The tally counts P4′ once, using the ghost-heavy result under
the revised pairing and registered baseline; its primary regime was
vacuous.

"Loaded" means the test could actually have failed in the relevant way:
a ≥3× operating point could exist, τ is reachable by the baseline, failure
is tail-led rather than median-wide, and (for shift tests) the descriptor
was not already failing in its home regime. Weak-loaded holds are
consistent with the law but are not strong evidence for it, and are
labelled as such below.

## Prediction by prediction

### P1: H1 lens ghosts (internal-reflection flare)
Candidate: bright-source ghost catalogue reused across view/light motion
vs exact all-pairs ghost evaluation. Frozen falsification: descriptor-only
G ≥ 3 with RMSE ≤ 0.02 and max-error ≤ 0.10 on ≥90% held-out frames.

Measured: no regime has a ≥3× in-bounds point even on training data.
Primary dense regime held-out G = 1.287, RMSE 0.0238, max-error 0.167, 0%
frames in bounds; the threshold giving G = 3.02 has training RMSE 0.109.
Sparse regimes reach G = 2.60–2.78 with max-error tails (missed ghosts
> 0.10 peak: 0.86–1.91/frame in the primary sparse regime, up to
2.1/frame across sensitivities; sub-threshold pairs brightening ~7× with
angle/intensity). Tail clause (i) holds, max-error-led. But clause (ii)
fails: periodic union-refresh priced fallback achieves G = 2.15–2.17 in
sparse regimes at 94–99% frames in bounds, above the predicted < 1.5.
Exact-bound pricing does erase the win (G ≈ 0.92–0.98, catalogue expands
to all pairs). **Verdict: weak hold; the law overstates fallback price
when motion is slow relative to refresh.**

### P2: H2 polarisation (Stokes transport)
Candidate: scalar transport + descriptor-predicted polarisation correction
vs full Stokes baseline.

Measured: scalar-only breaks error bounds on 200/200 held-out instances
(RMSE mean 0.0268); descriptor breaks 200/200 (RMSE 0.0331, median
max-error 0.202) and explains only ~5% of log-correction variance: the
fluctuation is first-order in azimuth, which the descriptor cannot see.
Tail-safe fallback G = 0.39; exact-bound arm G = 0.32. However the price
arm is weak: descriptor G = 0.76 and even the scalar ceiling is G = 1.79
< 3, so no method of this form could reach ≥3× against the table-optimised
baseline regardless of accuracy. **Verdict: hold, strongest tail evidence
in the set, not a loaded pricing prediction.**

### P3: regime shift, H1/H2, as frozen
Frozen form omitted max-error. Literally falsified in a lens-ghost
sensitivity regime: shifted G = 3.031 ≥ 3 with RMSE 0.0149 ≤ 0.02, while
shift max-error was 0.20–0.30 with 0–15% frames in bounds. The
max-error-inclusive correction was registered later as a new prediction
(P3′/P7/P8), not a retroactive rescue. Polarisation shift held formally
(RMSE 0.0281, G = 0.74) and materially via tail-safe fallback fraction
rising 0.595 → 0.992 without recalibration. **Verdict: falsified as
frozen; regime-indexing is supported on the tail metric, not on G/RMSE.**

### P4 / P4′: composition
Original P4 was vacuous: polarisation yielded no bounded win ≥1.3 to
compose. P4′ changed the pair and the baseline relative to P4 (ghost ×
motion-blur pipeline, ghosts charged per shutter subframe in the
registered baseline) and composed the lens-ghost periodic-refresh win (~2.15) with the
motion-blur tail-safe win (~1.61) in one pipeline. Primary regime:
G1 = 1.139 (< 1.3, ghost win diluted by shared pipeline cost), G2 = 4.109,
G_pair = 4.852: vacuous by the frozen rule. Ghost-heavy regime:
G1 = 1.434, G2 = 2.659, G_pair = 3.812, ratio G_pair/(G1·G2) = **1.000**
> 0.8: **falsified**: wins on orthogonal axes (temporal sample count ×
per-sample ghost pair count) multiply almost exactly. Caveat, material:
the registered baseline evaluates ghosts exactly at every shutter
subframe; a production pipeline computing the ghost overlay once per frame
gives G1 ≈ 1.01, where the test is vacuous. **Verdict: composition
subadditivity as formalised does not hold for orthogonal-axis pairs; the
surviving content is narrower: bounded wins often do not coexist ≥1.3 in
one pipeline (dilution), but when they do on orthogonal axes they can
multiply.**

### P5: H3 spectral transport
Candidate: RGB transport + descriptor-predicted spectral correction vs
full spectral (31-band) baseline.

Measured (descriptor-correction arm; scalar-only arm reported separately
in source notes): descriptor G = 3.57, breaks bounds on 100% of held-out instances
(median RMSE 0.087, median max-error 1.29); tail-safe fallback fraction
0.994, residual G = 1.00. Both clauses hold and a ≥3× point exists, so it
could have failed. Weak-loaded: failure is median-wide (~30% of queries
bad), not the tail-only failure the law describes. **Verdict: formal hold,
low–moderate evidence weight.**

### P6: H4 motion-blur shutter reuse
Candidate: shading/visibility at descriptor-chosen shutter sub-times,
reused/interpolated, vs exact per-subframe baseline.

Measured primary: claimed ≥3× point G = 4.27, RMSE 0.0325, mean max-error
0.893, 0% frames in bounds; tail-safe G = 0.957 flagging 96% of pixels.
Weak primary loading: bounds are partly unreachable there (baseline itself
only 30% frames in bounds). Better-loaded sensitivity: moderate regime
claimed G = 3.54, max-error 0.315, 15% in bounds, tail-safe G = 1.02 at
97% in bounds; sparse/slow tail-safe **G = 1.61 at 97% in bounds** (flag
26%): clause-(ii) price overstatement again, second occurrence after P1.
**Verdict: hold; tail clause holds, price clause fails in slow/sparse
regimes.**

### P7: H3 spectral shift
Combined illuminant+material shift without recalibration: descriptor
median RMSE rises ~3.2–4.0×, breaks 100%; tail-safe break rate rises 7.5% → 33.0% at
frozen threshold despite fallback 0.994 → 0.998. **Verdict: formal hold;
the loaded part is fallback-price non-transfer, not a predicted
magnitude.**

### P8: H4 motion-blur shift
Shift RMSE 0.0384, max-error 0.530, 0% in bounds: holds via the error
disjunct. Weak-loaded: the claimed point already had 0% in bounds at home,
and G rises under shift (4.27 → 6.70, baseline cost rises faster),
opposite to the G-drop phrasing. **Verdict: formal hold, weak.**

### P9: v2 ρ-band pricing, H5 caustic cache
Revision registered after P1/P6: fallback price is set by uncertainty-flag
fraction, set by how far the tail moves between refreshes relative to its
feature scale. Define ρ = (tail-feature displacement per refresh) /
(feature width). Prediction: tail-safe residual G ≥ 1.5 in bounds only at
ρ ≤ ~0.25; at ρ ≥ 2 descriptor breaks or residual G < 1.5; crossover
ρ* ∈ [0.25, 2].

Measured primary: ρ ≤ 0.25 tail-safe G = 1.920/1.854 at 100% in bounds;
ρ = 2 G = **1.4997**; ρ = 4 G = 1.359; ρ* = 1.997. Primary holds: by a
margin of 0.0003 in G, a knife-edge, weighted weak. Sensitivities falsify
the universal form in both directions: sparse scene ρ = 2 tail-safe
G = 2.11 (ρ* > 2); dense scene ρ = 0.05 G = 1.36 (fails low side);
exact-cost ratio alone moves ρ* from 0.34 to 3.62; corrected cost
accounting removes even the primary low-ρ pass (G = 1.48/1.43).
**Verdict: ρ is a real directional variable (flag fraction and residual G
move monotonically with it everywhere); there is no universal crossover
constant.**

### P10: v3 flag-fraction formula, H6 shadow cache
Revision: predict the flagged fraction from calibration-only coverage and
perimeter density, derive residual G from flag accounting, no parameter
fitted on held-out data. Tested on a fresh class (moving-occluder
contact-shadow cache) across sparse/dense coverage × two exact-cost
settings: a loaded test that could have passed.

Measured: dense configs hold (flag/G tolerances met 5/6 points, crossover
within 1.05× at both cost settings; one dense cell was invalid/censored
and excluded from scoring, as recorded in source notes). The miss is
sparse-only: sparse configs miss both settings: tail-safe
in-bounds falls to 75.8%/63.0% at ρ = 2/4, flag residual +0.105 at ρ = 4,
predicted crossover where none exists. Calibration-selected safety margin
(deviation bound 0.75, 100% in bounds on calibration) underpriced the
held-out max-error tail; the frozen formula has no term for it.
**Verdict: falsified as frozen. The identified fixes are exactly the
post-hoc term-adding the programme rules exclude from counting as
confirmation.**

## Summary of registry outcomes

- Qualitative necessity direction: the weaker regularity remained
  **consistent with reported data** across six held-out classes; frozen
  clauses were partly falsified (above). No descriptor-only ≥3×
  in-bounds counterexample; max-error tails repeatedly broke held-out
  bounds; priced-fallback price repeatedly failed to transfer across
  regime/seed shifts. Several tests were weak-loaded, so this is
  consistency, not strong confirmation.
- Quantitative law: **not established**. Each frozen formula needed
  another term after the fact: slow/sparse fallback exception,
  orthogonal-axis composition exception, coverage + cost-ratio dependence,
  calibration-margin + flagged-cost terms. A law that needs a new term per
  test is a summary, not a predictor, and this repository says so.

---
[README](../README.md) · [Paper](../docs/paper.md) · [AGENTS.md](../AGENTS.md) · [Supplementary methods](../docs/method.md) · [Coverage audit](coverage-audit.md) · [Supplementary verdicts](chain-verdicts.md)
