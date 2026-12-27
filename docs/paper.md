# The Law of Tail-Price Necessity: A Scoped Empirical Regularity in Image Rendering

Research by [Ameen Aslam](https://github.com/ameencaslam), December 2026

Terminology: a chain denotes one round of parallel preregistered
experiments. The term is used in the supplementary evidence tables.

## Abstract

A scoped empirical regularity is stated for image rendering under a
fixed contract: a dense, correct image for a human viewer, evaluated at
a coarse error operating point against the strongest available
countermeasure baseline. The regularity, termed the Law of Tail-Price
Necessity, holds that a large speedup obtained by reusing, sharing,
caching, or predicting light transport, where the reuse decision does
not exactly price the tail of the work omitted, either violates the
error budget on held-out instances or retains a residual gain below 3
once the cost of tail safety is charged; residual gains between 1.5
and 3 were observed only in slow, sparse, or low-flag regimes. A
descriptor-only gain of at least 3 within error bounds on a held-out
class would falsify clause (N), and a hardened gain of at least 10
would constitute a confirmed counterexample. Three escapes are defined in
advance and do not constitute counterexamples: exact pricing of the
omitted tail in closed form, change of the consumer contract, and
change of hardware or cost model. Evidence comprises an audit of 94
self-defined foundational-assumption rows (45 killed as core changes,
48 bounded components, 1 surviving diagnostic), ten preregistered
predictions tested on six held-out candidate classes, and a parallel
search for an in-contract counterexample across seven candidate lines;
several tests were weak-loaded, candidates were programme-built
descriptor methods rather than published state-of-the-art
implementations, and class selection was internal.
No descriptor-only method reached a gain of 3 or greater within error
bounds on a held-out class, and no candidate line reached a gain of 10
against the strongest proxy baseline. The frozen quantitative clauses
were, however, partly falsified: of ten predictions, five held
formally, none held as a clean loaded quantitative prediction, two held
weakly, and three were falsified as frozen; all four quantitative
forms tested failed across regimes. The claim supported by the
reported results is therefore qualitative and scoped; the qualitative
form is a regularity summary consistent with the reported data, not a
predictive formula. It is an
empirical regularity, not a theorem, and it has not been peer
reviewed. Conditions under which the claim would be falsified, and a
protocol for independent testing, are specified.

**Keywords:** rendering; light transport; visibility; error tails;
countermeasure baselines; preregistration; empirical regularities

## 1. Introduction

Fast rendering methods characteristically reuse, share, cache, or
predict components of light transport rather than resolving transport
independently for every query. Temporal reuse, reservoir resampling,
denoising, irradiance caching, and variable-rate shading are instances
of a common structure: a descriptor, statistic, or learned predictor
decides where computation may be omitted, shared, or approximated, and
the decision is correct for most queries and incorrect for a minority.
The minority, termed the tail in the present account, consists of the
pixels, frames, or configurations at which descriptor error is large,
typically at visibility discontinuities, shadow boundaries, caustic
features, and other high-frequency structure in the transport
integrand.

The Law of Tail-Price Necessity is a claim about the cost of that tail.
It asserts that, within a stated contract and error regime, the tail
cannot be left unpriced at large gain: either the unpriced tail
violates the error budget on instances not used for calibration, or
the mechanisms required to price it, including exact evaluation of
flagged regions, conservative bounds, refresh, and fallback, consume
a substantial part of the nominal gain. Large gains are not asserted
to be impossible in rendering. They are asserted to require one of
three labelled escapes, defined in Section 2.4, each of which changes
the problem in a stated way.

The contribution of the present document is threefold. First, the
regularity is stated with explicit scope, thresholds, and
classification rules fixed before measurement, so that a
counterexample has a predetermined verdict (Section 2). Second, the
regularity is differentiated from neighbouring principles with which
it might be confused (Section 3). Third, the supporting and
contradicting evidence is reported with denominators, loading labels,
and falsified forms retained (Sections 4 and 5). A formal
specification and falsification protocol suitable for independent
implementation are given in the accompanying specification
([AGENTS.md](../AGENTS.md)). Supplementary evidence tables are
provided in the `evidence/` directory.

Two limitations of status apply throughout. The law is an empirical
regularity over a tested candidate space; no derivation from first
principles is claimed. The experiments summarised here were conducted
largely on synthetic and analytic scene models against proxy
baselines, and the repository contains reported results rather than
experiment code or raw data (Section 6). Independent replication on
production content is the principal outstanding test.

## 2. Statement of the Law

### 2.1 Contract and error regime

All claims are scoped to the following contract.

1. **Output.** A dense image intended for a human viewer. Consumers
   other than a human viewer, including detectors, event streams,
   latent representations, and codecs, are outside the contract.
2. **Error operating point.** The operating point, denoted tau, is
   root-mean-square error (RMSE) at most 0.02 and maximum per-pixel
   error at most 0.10, satisfied individually by at least 90 percent
   of held-out frames or instances. Error is measured per pixel
   against the exact or reference evaluation of the same model.
   The operating point is a frozen convention adopted for testing; it
   is not a perceptual validation, and no human-observer testing was
   performed. Colour space, transfer function, and exact normalisation
   were not uniformly specified in the original experiments; a
   replication is required to preregister its exact choice. Verdicts
   near threshold are convention-sensitive.
3. **Baseline.** Gain is measured against the strongest available
   countermeasure baseline at matched error (Section 2.5). Gain G is
   defined as baseline cost divided by candidate cost.
4. **Invariance.** The consumer, output, error definition, hardware
   class, and cost model are held fixed between candidate and
   baseline. Changes to any of these constitute labelled escapes
   (Section 2.4), not counterexamples.

The law is a coarse-error claim. At tight error targets, factorisation
of the transport integral is known to yield large gains, and such
gains are outside the candidate class as formalised. In the reported
experiments, explicit resolution of binary visibility (Section 4.3)
achieved gains of 137 at RMSE 10^-3 and approximately 10516 at RMSE
10^-4 against reservoir sampling. The law does not forbid gains of
this kind in the tight-error regime, and no claim is made that
production rendering generally operates in the coarse regime; that
question was not measured.

### 2.2 Candidate class

The candidate class C consists of methods claiming a large gain,
defined in Section 2.3, by reusing, sharing, caching, or predicting
transport instead of resolving it per query, where the reuse decision
depends on a descriptor or statistic that does not exactly price the
tail of the omitted work. A descriptor is any comparatively cheap
summary, statistic, bound estimate, or learned predictor used to
decide where work may be omitted, shared, or approximated. The tail
of a candidate is the subset of queries, pixels, frames, or instances
at which descriptor error is large. Empirically, tails in the reported
experiments were usually maximum-error-led: RMSE remained within
bounds while maximum error violated them. Reporting RMSE alone is
therefore insufficient to test the law.

### 2.3 Thresholds and clauses

Two thresholds are used consistently. A gain G of at least 3 is the
clause-level threshold. A gain G of at least 10, or a measured
exponent-gap advantage under the conditions of the accompanying
specification, is the counterexample threshold. The verdicts for
intermediate gains are predetermined. A descriptor-only method
achieving G of at least 3 within error bounds on a held-out class
falsifies clause (N) below, including gains in the range from 3 to
10. A hardened gain of 5, where hardening denotes survival under a
second scene family, increased scale, and a countermeasure-strengthened
baseline, falsifies clause (N) and counts toward counterexample
assessment; a hardened gain of at least 10 is a confirmed
counterexample to the broader law. A tail-safe residual gain between
1.5 and 3 in slow, sparse, or low-flag regimes constitutes scope
sharpening, a category already instantiated in the reported results
(Section 5); a tail-safe residual gain of at least 3 within the
contract would falsify clause (N)(ii).

The law was formalised in three clauses.

**Clause (N), necessity.** For every candidate in C, in a class not
used to derive the law, at least one of the following holds on
held-out instances from the same regime: (i) the descriptor-only form
violates tau at its claimed operating point of gain at least 3; or
(ii) the tail-safe form, in which exact certification, exact tail
pricing, or priced-risk fallback is applied with all costs charged,
has residual gain below 1.5 at tau. Clause (N)(ii) as a universal
bound is falsified. Residual gains of 2.15, 1.61, and 1.85 to 1.92
were measured in slow, sparse, or low-flag regimes. The content
retained is directional: residual gain is governed by the fraction of
queries flagged for exact evaluation, which in turn depends on tail
displacement between refreshes relative to feature scale, coverage,
the ratio of exact to overhead cost, and refresh amortisation. No
frozen formula for that dependence survived testing (Section 4.2).

**Clause (R), regime indexing.** Gains measured in one regime
repeatedly failed to transfer across a named regime shift, including
changes in geometry, material, motion, coverage, and illuminant,
without re-pricing. The frozen form of this clause omitted maximum
error and was falsified literally. The max-error-inclusive form is a
later composite, and the magnitude of fallback-price increase under
shift was not quantified in the frozen text. Clause (R) is therefore
reported as an observation supported by measured examples, including
fallback fraction increasing from 0.595 to 0.992 and tail-safe break
rate increasing from 7.5 percent to 33.0 percent, rather than as a
scored clause of the law.

**Clause (C), composition.** As formalised, composition of two bounded
gains was predicted to be subadditive, with the ratio of composed gain
to the product of individual gains at most 0.8. The clause was
falsified for a pair of gains acting on orthogonal axes, for which the
measured ratio was 1.000 (individual gains 1.434 and 2.659, composed
gain 3.812), under a baseline-conditional regime. The narrower content
retained is that bounded gains frequently fail to coexist at gain 1.3
or greater within a single pipeline, owing to dilution, and that
composition of gains with overlapping tails was subadditive in the
reported stacks (Section 4.4). The orthogonal-axis exception is a
post-hoc hypothesis, not a prediction success.

### 2.4 Escapes and classification

Three classes of method are excluded from C. Gains obtained by such
methods are labelled and do not falsify the law.

1. **Exact pricing.** The omitted tail has a closed form that the
   method computes for every query it omits, with the cost of that
   computation charged, and no learned or descriptor component decides
   the omission. A mixed method remains in C unless every material
   omitted term is exactly priced, or bounded sufficiently tightly to
   guarantee the error operating point.
2. **Contract change.** The consumer, output, or error definition
   differs from Section 2.1. Large gains under contract change were
   measured repeatedly, including up to 3732 times fewer probes for a
   detection consumer and an exact-union ratio of 140 at the smallest
   scale tested for a latent consumer, falling to 32 at larger scale
   with collapse under distribution shift. Such gains characteristically
   collapsed when the dense human-viewed image was additionally
   required, or under distribution shift.
3. **Hardware change.** The cost model or hardware class differs
   between candidate and baseline. Measured hardware effects, including
   fixed-function texture filtering at gains of 2.31 to 4.14 at matched
   quality and graphics-processor coherence, layout, precision, and
   wavefront effects, were bounded constants, typically in the range
   1.3 to 4 and regime-gated. No change of scaling exponent was
   measured.

Classification under the three escapes must be declared before
measurement. Reclassification of a successful method after measurement
does not defend the law. Classification retains an element of judgement,
in particular concerning which omitted terms are material; the
protocol requires that judgement to be recorded in the preregistration
so that it can be disputed.

### 2.5 Countermeasure baselines

Gain is defined relative to a countermeasure baseline: a baseline
granted every mechanism the candidate employs, including spatial
sharing, temporal reuse, refitting, exact pricing, authored filtering,
and cached visibility, in its strongest available form. Comparisons
against baselines lacking an available countermeasure, such as
supersampling where authored filtering exists, naive re-rendering where
cached visibility exists, or full rebuild where refitting exists, are
recorded as strawman comparisons and do not count for or against the
law. The requirement is substantive rather than procedural. The
largest single reversal in the reported experiments arose from granting
the baseline the spatial-sharing mechanism used by the candidate,
under which a coarse-error gain of 1.411 became a loss of 0.613
(Section 4.3).

## 3. Relation to Neighbouring Principles

The law is adjacent to several established principles, from which it
should be distinguished.

**No-free-lunch results** establish that no optimisation procedure
dominates across all problems in a stated class. They are broader than
the present claim and are silent on error tails, held-out transfer,
and countermeasure baselines. The present law is restricted to
descriptor-based reuse in rendering under a fixed contract, and its
content concerns where the cost of a shortcut reappears.

**Amdahl's law** bounds speedup by the fraction of work not
accelerated. It is an accounting identity. It does not state where the
unaccelerated fraction resides, nor that it is concentrated in a tail
that descriptor decisions systematically underestimate on held-out
instances. The present law may be read as an empirical claim about the
location and behaviour of that fraction for descriptor-based reuse.

**Sample-complexity and information-theoretic lower bounds** constrain
stated problem classes under stated access models. They do not, without
further argument, constrain descriptor reuse against countermeasure
baselines at a coarse error operating point, which is the setting of
the present claim.

**Visibility discontinuity.** That binary visibility is discontinuous
and expensive to sample is established in the rendering literature.
The present claim is not that visibility is costly. It is that
descriptor decisions which omit transport work incur a tail price
with the structure stated in Section 2, across candidate classes
including but not limited to visibility.

No equivalent named law was located during the programme. The
literature search was not systematic, and novelty is therefore claimed
only in the weak form that the specific statement, with its tail,
regime, and composition clauses and its classification rules, was not
found as an established result. The ingredients of the statement are
individually familiar; the empirical content lies in the conjunction
and in the reported failure of its quantitative forms.

## 4. Evidence

The evidence summarised in this section was obtained by derivation and
by low-level measurement, principally in C++ with graphics-processor
kernels for hardware-native questions, against matched-quality proxy
baselines, with preregistered hypotheses, predicted effects, and kill
criteria. Methodological detail and limitations are given in
[method.md](method.md) and Section 6. Supplementary tables are
provided in the `evidence/` directory. Reported gains are operation-count
ratios unless otherwise stated, with wall-clock measurements secondary
and hardware and regime labelled.

### 4.1 Assumption audit

Ninety-four self-defined rows, each corresponding to a foundational
assumption of rendering, were tested by derivation or measurement
within the contract of Section 2.1, with construction, amortisation,
and regime-shift costs charged. The rows are heterogeneous: symmetry
and conservation properties, for which breaking the assumption adds a
parameter, are not equivalent trials to technique candidates, and the
counts should not be read as 94 equivalent independent tests.
Completeness of the row list is not established. Final verdicts were
45 rows killed as core changes, 48 bounded components, 1 surviving
diagnostic, and 0 untested rows among those written down. A bounded
component denotes a measured constant-factor gain in a named regime;
every bounded row is simultaneously a kill at the level of core change,
defined as a change in scaling exponent or a sustained in-contract gain
of at least 10. The sole surviving diagnostic concerns answer entropy
and is not a renderer component. The full audit is tabulated in
[coverage-audit.md](../evidence/coverage-audit.md).

Two structural observations from the audit bear on the law. First,
gains appeared where the scene or output factorised, or where the
contract changed; elsewhere, construction cost, systematic error, loss
of identity, or reconstruction re-imported the omitted cost. Second,
an earlier and stronger formulation of the law was falsified
repeatedly, including by a confirmed win without a predicted structural
crossing in four-dimensional analytic integration (win ratio 9.247,
replicated across seed batches), by composition of two sub-threshold
gains to a composed gain of 12.12, and by falsification of successive
certificate instruments in anisotropic, caustic, and correlated
regimes. The scoped statement of Section 2 is the successor that
remained after those falsifications. Deployable safety certification
was not licensed in general; licences obtained were family-scoped and
narrowed under each subsequent axis of variation.

### 4.2 Preregistered held-out predictions

The law was formalised in falsifiable form and predictions denoted
P1 to P10 were registered and hashed before measurement and tested on
six held-out candidate classes not used in its derivation. The
registry lists eleven rows for ten scored predictions: the original
P4 was vacuous, because its composition precondition was never met,
and is excluded from the totals, while its replacement P4′ is counted
once. The classes were:
lens ghosts, polarisation, spectral transport, motion blur, caustic
caches, and shadow caches. Later registries were written with knowledge
of earlier results; each registry was frozen before the measurements it
governed. Candidates were programme-built descriptor methods, not
published state-of-the-art implementations, and class selection was
internal. Several tests were weak-loaded, in that a gain of 3 could not
exist because the candidate ceiling was below 3, failure was
median-wide rather than tail-led, or the descriptor already failed in
its home regime. Loading labels form part of the scoring. The registry,
with frozen forms and preregistration hashes, is given in
[prediction-registry.md](../evidence/prediction-registry.md).

Scoring was as follows. Five predictions held formally. None held as a
clean loaded quantitative prediction. Two held weakly, one with a
primary-regime margin of 0.0003. Three were falsified as frozen,
including the composition clause and a flag-fraction pricing formula
that predicted dense regimes within 5 percent and failed in sparse
regimes. Across the six classes, no descriptor-only method reached a
gain of 3 within error bounds. Maximum-error tails repeatedly violated
held-out bounds, and priced-fallback prices repeatedly failed to
transfer across regime and seed shifts. Four quantitative forms were
tested: the universal residual bound of clause (N)(ii), the composition
ratio bound, a refresh-speed crossover band, and a flag-fraction
formula. None survived across regimes without an additional post-hoc
term.

In parallel, seven fresh candidate lines were tested as potential
in-contract counterexamples. None reached a gain of 10 against the
strongest proxy baseline. Candidate lines included explicit visibility
at scale, temporal-exact indirect visibility, exact shading
deduplication, a procedural footprint integral, a many-light linearity
basis (bounded, asymptotic gain 3.89 to 6.29), guided sparse shading,
and a Lipschitz-certified cache. A recurrent pattern was observed:
exactly-priceable gains were already present in the strongest proxy
baseline employed, whereas unpriced-tail gains failed under the
strongest countermeasure, at larger scale, or in a second scene family.
Whether production baselines generally already collect exactly-priceable
gains is a hypothesis and was not measured.

### 4.3 Near-counterexample: explicit visibility

Explicit visibility denotes the factorisation of binary visibility out
of the transport integral: the occluded and unoccluded structure is
resolved exactly, and sampling is applied only to the smooth remainder.
It is the only exponent-class component identified in the reported
experiments and is the closest approach to a counterexample. At tight
error its gains are large (Section 2.1). At the coarse operating point
the gain inverts against strengthened temporal and denoising proxy
baselines, with crossover error tolerances of approximately 0.0084 to
0.0113 for indirect light across seed sets and 0.01742 in the
strongest-baseline form, and approximately 0.040 to 0.048 for coherent
direct light.

Three subsequent results delimit the component. A sweep-cost
optimisation raised the coarse-error gain to 1.411; granting the
baseline the same spatial sharing reduced it to 0.613. A temporal-exact
variant, rotating exact visibility subsets across frames, achieved
scoped gains of 1.634 in static scenes and 2.841 in animated scenes,
survived reservoir-style proxy baselines and camera motion, and
transferred to indirect light at a gain of 1.212 at the smallest scale
tested. At larger scale and in a second scene family with clustered
anisotropic occluders, gains fell to the range 0.31 to 0.38 against a
refit-capable baseline, and the indirect form fell to 0.359. Explicit
visibility is accordingly classified as a scoped component, effective
at small scale, low coverage, and tight error, and as a bounded
constant at the coarse operating point. The cost that collects the
price is exact-sweep cost under clustering and coverage.

### 4.4 Composition

Composition of bounded gains was tested repeatedly as a route to large
gain. Reported stacks achieved realistic headline gains of 0.977 for a
graphics-processor stack and 0.60 for explicit visibility composed with
stochastic correlation, and a production-oriented stack achieved 1.02,
below its best constituent pair at 1.40. Composition as a route to a
gain of 10 was rejected at two programme gates. The single measured
exception, orthogonal-axis multiplication at composed gain 3.812
(Section 2.3), was baseline-conditional and bounded. In several cases
bounded gains failed to coexist at gain 1.3 or greater within one
pipeline, owing to dilution by cost shares outside the accelerated
component.

## 5. Discussion

The evidence supports a qualitative regularity and rejects its
quantitative strengthenings. The qualitative content is that
descriptor-based omission of transport work, within the stated
contract and error regime, incurs a tail price that is either paid in
held-out error or paid in the cost of tail safety, and that gains
escaping the regularity do so by exact pricing, contract change, or
hardware change, each declared in advance. The quantitative content
attempted, including a universal residual bound, a composition ratio
bound, a refresh-speed crossover band, and a flag-fraction pricing
formula, did not survive across regimes. Each required an additional
term after measurement. A formulation requiring a new term for each
class tested is a summary of observations rather than a predictor, and
the quantitative law is reported as not established.

Interpretation should respect the denominators. Consistency across six
held-out classes, several of them weak-loaded, with programme-built
candidates and internal class selection, is weaker evidence than the
counts alone suggest. The absence of a counterexample among seven
candidate lines is likewise programme-internal. The results bound the
location of a large in-contract gain relative to the baselines and
content tested; they do not establish that no such gain exists.

The countermeasure requirement of Section 2.5 is, in retrospect, a
component of the phenomenon rather than merely a control on method.
Apparent large gains repeatedly depended on asymmetry between candidate
and baseline mechanisms. Under symmetric countermeasures, exactly-priceable
gains were already collected by the baseline, and unpriced-tail gains
were exposed at scale or under family change. Any future claim of large
in-contract gain should therefore be evaluated first for baseline
asymmetry, second for tail accounting on held-out instances, and third
for classification under the escapes of Section 2.4.

## 6. Limitations

1. **Scene models.** Synthetic and analytic scene models predominate.
   Constant factors are expected to move on production content; tail
   structure and exponent verdicts are the more robust component.
2. **Proxy baselines.** Reservoir, temporal-accumulation, and denoising
   baselines were modelled proxies, not complete production path
   tracing with global illumination. Exact crossovers require
   re-measurement against production systems.
3. **Cost model.** Operation counts are primary in many experiments.
   Wall-clock constants carry shared-hardware uncertainty of
   approximately a factor of two in early phases.
4. **Conventions.** Thresholds, including tau, the clause threshold of
   3, the counterexample threshold of 10, and the residual bound of
   1.5, are frozen conventions. The qualitative regularity does not
   depend on their exact values; the falsified quantitative forms did.
5. **Coverage.** Completeness of the 94-row audit is
   excavation-dependent. Saturation of successive excavation rounds
   supports coverage without proving that no assumption was omitted.
6. **Candidates.** Held-out and counterexample candidates were
   programme-built. Published state-of-the-art methods were not tested
   as candidates, and class selection was internal.
7. **Artefacts.** The repository contains reported results in summary
   form. It does not contain experiment code, scene definitions, or raw
   data, and direct replication of the original numbers from the
   repository alone is not possible. Preregistration hashes are listed
   in the supplementary registry; the hashed source documents are not
   included, so the hashes cannot be verified from the repository
   alone.

## 7. Falsification and Replication

The law is falsified, in its broader form, by a single confirmed
counterexample: a candidate in class C, with escape classification
declared before measurement, achieving gain at least 10 at tau, or a
measured exponent-gap advantage, against the strongest countermeasure
baseline, on held-out instances, surviving a second scene family and
scale hardening with acceptance in each family and at each scale
separately. Clause (N) is falsified by a descriptor-only in-bounds gain
of at least 3 on a held-out class, or by a tail-safe residual gain of
at least 3 within the contract. Residual gains between 1.5 and 3 in
slow, sparse, or low-flag regimes sharpen scope and do not falsify the
qualitative regularity. The complete protocol, including preregistration
requirements, baseline-strengthening procedure and stopping bound,
metrics and cost accounting, hardening steps, scoring for all gain
zones, and reporting format, is specified in [AGENTS.md](../AGENTS.md).

Independent replication is the highest-value outstanding test. The
required form is a fresh implementation, preferably on production
content and against production baselines, under the stated protocol.
Agreement would extend the regularity beyond synthetic content and
proxy baselines. Disagreement would localise its boundary. Either
outcome is informative, and the protocol is designed so that both are
reportable without reclassification after measurement.

## Nearest Neighbours

No systematic literature review was performed. The following entries
identify neighbouring principles for differentiation; they do not
constitute a bibliography of the field.

- Wolpert, D. H., and Macready, W. G. (1997). No Free Lunch Theorems
  for Optimization. Absence of a universally dominant optimiser across
  a problem class. Broader than the present claim; silent on tails,
  held-out transfer, and countermeasure baselines.
- Amdahl, G. M. (1967). Validity of the Single Processor Approach to
  Achieving Large Scale Computing Capabilities. Speedup bounded by the
  unaccelerated fraction of work. An accounting identity; the present
  claim concerns the location and held-out behaviour of that fraction
  under descriptor-based reuse.
- Anthony, M., and Bartlett, P. L. (1999). Neural Network Learning:
  Theoretical Foundations. A standard reference for sample-complexity
  bounds. Such bounds constrain stated problem classes and access
  models; application to descriptor reuse at a coarse operating point
  requires additional argument.
- Bitterli, B., Wyman, C., Pharr, M., Shirley, P., Lefohn, A., and
  Jarosz, W. (2020). Spatiotemporal Reservoir Resampling for Real-Time
  Ray Tracing with Dynamic Direct Lighting. Reservoir resampling is an
  established bounded-gain technique in named regimes, consistent with
  the classification of bounded components in Section 4.1.
- Visibility discontinuity and transport factorisation are established
  in rendering research and practice. The present claim concerns
  descriptor omission in general, not visibility cost in isolation.

## Supplementary Material

- [AGENTS.md](../AGENTS.md): formal specification and falsification
  protocol.
- [method.md](method.md): supplementary methods and limitations.
- [coverage-audit.md](../evidence/coverage-audit.md): assumption audit
  table.
- [prediction-registry.md](../evidence/prediction-registry.md):
  preregistered predictions and scoring.
- [chain-verdicts.md](../evidence/chain-verdicts.md): supplementary
  verdict tables.
