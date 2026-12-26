# Supplementary Methods

## 1. Experimental design

Experiments were organised in rounds of parallel preregistered tests
with verdicts integrated sequentially. Each test specified, before
implementation, the assumption under examination, its origin and role
in rendering systems, a falsifiable hypothesis, a predicted measurable
effect, and kill criteria. Measurement was by derivation or by minimal
low-level experiment, principally in C++ with graphics-processor
kernels reserved for hardware-native questions. Incomplete tests were
resumed from checkpoints rather than discarded without record.

Assumptions were excavated from physics, perception, mathematics, and
computation. Prior art was treated as evidence of which assumptions
existing systems obey, not as a verdict on necessity.

## 2. Evidence standards

Claims were labelled established, measured, hypothesis, or speculation.
A breakthrough claim required a precise statement, derivation,
reproducible low-level measurement, the strongest matched baseline,
full metrics with construction, memory, and per-view costs separated,
and recorded failure cases.

**Baseline strength.** Gains were measured against the strongest
available countermeasure baseline at matched quality. Comparisons
against baselines lacking an available countermeasure were recorded as
strawman comparisons and excluded from verdicts.

**Countermeasure symmetry.** Mechanisms employed by a candidate,
including spatial sharing, temporal reuse, refitting, and exact
pricing, were granted to the baseline in corresponding form.

**Hardening.** Scoped gains were required to survive a second scene
family and larger scale before classification as live paths. Gains
failing hardening were recorded as closed candidate lines.

**Held-out discipline.** Calibration and evaluation instances, seeds,
and regimes were disjoint. Predictions concerning the law were
registered before measurement on candidate classes not used in its
derivation. Revisions were registered as new predictions.

**Possible-outcome criterion.** A test was run only where some outcome
could change a programme decision or open a core or exponent path.
Tests whose outcomes were confined to bounded constants, scope axes,
or narrower licences were not run. Candidate lines were limited to two
rounds without a material change in status.

**Programme gates.** Live paths were audited against a frozen
definition at two gates. Bounded constant-factor gains alone did not
qualify. In the absence of a live path, the programme concluded under
pre-registered stopping rules.

## 3. Operating points and cost model

Audit-phase experiments used literal RMSE targets, principally in the
range 10^-3 to 10^-2, under arbitrary scene, edit, and view. Law-testing
experiments used the operating point tau, defined as RMSE at most 0.02
and maximum per-pixel error at most 0.10, satisfied individually by at
least 90 percent of held-out frames or instances. Maximum error is
essential to the test: tails in the reported experiments were
predominantly maximum-error-led while RMSE remained within bounds.

Gain G is baseline cost divided by candidate cost at matched error.
The symbol G-prime denotes the same ratio under explicit-visibility
frontier or step accounting, as defined in the relevant experiment.
Operation counts are primary and wall-clock measurements secondary.
Hardware and regime are labelled, measurements from different hardware
are not mixed without statement, and no gain was claimed from a
hardware change alone. All candidate costs, including construction,
flagging, fallback, refresh, and calibration amortisation, are charged
in the denominator, and baseline countermeasure costs in the numerator,
unless a per-experiment definition states otherwise. Censored gains, in
which either arm cannot reach tau within budget, are bounds, and the
direction of the bound is stated.

## 4. Limitations

**Scene models.** Synthetic and analytic scene models predominate.
Constant factors are expected to differ on production content. Tail
structure and exponent verdicts are the more robust component.

**Proxy baselines.** Reservoir, temporal-accumulation, and denoising
baselines were modelled proxies rather than complete production path
tracing with global illumination. Direction of verdicts survived
baseline strengthening repeatedly; exact crossover values require
re-measurement.

**Cost measurement.** Scalar and weighted operation counts were used in
many experiments, with wall-clock cross-checks where feasible.
Wall-clock constants from early phases carry shared-hardware uncertainty
of approximately a factor of two.

**Threshold conventions.** The operating point tau, the clause
threshold of 3, the counterexample threshold of 10, and the residual
bound of 1.5 are frozen conventions. The qualitative regularity does
not depend on their exact values. The falsified quantitative forms did.

**Coverage.** Completeness of the 94-row audit is excavation-dependent.
The count of zero untested rows refers to rows written down and is not
a completeness claim.

**Candidates.** Held-out and counterexample candidates were
programme-built descriptor methods, not published state-of-the-art
implementations. Class selection was internal, several tests were
weak-loaded, and no clean loaded quantitative prediction held.

**Artefacts.** The repository contains reported results in summary
form. Experiment code, scene definitions, and raw data are not
included, and direct replication of the original numbers from the
repository alone is not possible.

## 5. Independent testing

The falsification protocol is specified in [AGENTS.md](../AGENTS.md),
Section 5. In summary, an independent test requires preregistration,
held-out instances, reporting of maximum error in addition to RMSE,
complete cost charging, a countermeasure-strengthened baseline, and
survival under a second scene family at increased scale.

---

[README](../README.md) · [Paper](paper.md) ·
[AGENTS.md](../AGENTS.md) ·
[Coverage audit](../evidence/coverage-audit.md) ·
[Prediction registry](../evidence/prediction-registry.md) ·
[Supplementary verdicts](../evidence/chain-verdicts.md)
