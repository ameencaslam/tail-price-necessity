# Supplementary Table 1: Assumption Audit

Table 1 records 94 self-defined foundational-assumption rows, each
tested by derivation or measurement within the contract defined in the
main paper, with construction, amortisation, and regime-shift costs
charged. The rows are heterogeneous. Symmetry and conservation
properties, for which breaking the assumption adds a parameter, are not
equivalent trials to technique candidates, and the counts should not be
read as 94 equivalent independent tests. Completeness of the row list
is not established.

## Verdict categories and counts

- **[K] killed as core change**: breaking the assumption does not change
  the cost exponent or core inside the contract; no usable regime beyond
  known technique, or the assumption is a "gift" (a symmetry/conservation
  property whose breaking only adds a parameter). "Killed" means the
  candidate break died: already broken, no real win, or cost sneaks
  back. It does **not** mean core rendering ideas are wrong.
- **[B] bounded component**: killed as a core change, but a measured
  regime with a real constant-factor win or regime map survives. Every
  [B] is simultaneously a core kill; rows are counted once, by primary
  verdict.
- **[S] surviving diagnostic**: alive in a form not reducible to a
  bounded constant. One instance (#61), explicitly a diagnostic, not a
  core-change candidate.
- **[U] untested**: final count zero, meaning 0 of the rows written
  down; not a completeness claim.

**Final counts: 94 rows, comprising 45 [K], 48 [B], 1 [S], and 0 [U].
No surviving core change was identified.**

The contract inside which kills were obtained: dense, correct human
image; literal RMSE error targets (mostly 1e-3–1e-2 in the audit phase);
arbitrary scene/edit/view; matched-quality strong baseline; construction,
amortisation and shift charged. **Every kill is conditional on that
contract.** Specialised regimes (coherent/laser optics, transient imaging,
wavelength-scale microstructure, gain media) and contract-change
consumers are outside the main kill scope and labelled where they appear.

Count evolution (excavation rounds added rows; completeness is
excavation-dependent, not a formal proof: later rounds saturated:
rounds 9–10 produced no new row, and most candidates reduced to kin of
existing rows). Chronology note: the 0-[U] state was first reached at
the chain-23 audit snapshot in the programme's internal audit; the table
below shows audit snapshots, so chain 26 is the first snapshot row
displaying 0 [U], not the first moment it was reached:

| Stage | Rows | [K] | [B] | [S] | [U] |
|---|---:|---:|---:|---:|---:|
| Initial audit | 81 | 40 | 29 | 1 | 11 |
| Chain-20 audit snapshot | 84 | 45 | 37 | 1 | 1 |
| Chain-26 audit snapshot | 89 | 45 | 43 | 1 | 0 |
| Chain-29 audit snapshot | 90 | 45 | 44 | 1 | 0 |
| Chain-91 | 91 | 45 | 45 | 1 | 0 |
| Chain-92 | 92 | 45 | 46 | 1 | 0 |
| Chain-96 | 93 | 45 | 47 | 1 | 0 |
| Chain-98 | **94** | **45** | **48** | **1** | **0** |
| Chains 99–105 | 94 | 45 | 48 | 1 | 0 |

## The 94 rows

Reasons give the primary deciding measurement; later status-changing
results are incorporated. "Contract-change" = the bounded win requires
changing the dense-correct-human-image contract.

| # | Assumption row | Verdict | Deciding measurement |
|---:|---|---|---|
| 1 | Light = rays, geometric optics | [K] | Fresnel edge width 0.82·√(λz); sun max pixel error 0.00149, indoor area 0.00003; coherent/laser, λ-scale microstructure, caustic peaks are specialised regimes. |
| 2 | Incoherent energy, phase discarded | [K] | Spectrally averaged, pixel-integrated wave correction below eps except point source w=0.5mm, error 0.329. |
| 3 | Linear superposition / linear transport | [K] gift | Kerr δn~1e-17 at sunlight, phase error ~1e-10 rad; two-photon effects 3–7 orders below threshold. |
| 4 | Local surface interaction (BRDF at a point) | [B] | Local error reaches 100% when kernel σ ≥ feature scale, but homogeneous non-locality costs downsample+blur RMSE ≤0.008 at 5–12 MAC/px; heterogeneity costs factor K, not σ². |
| 5 | Opaque 2D surface manifold, single nearest surface | [B] | Delta-tracking candidates/sample f-independent, contrast multiplier 1.4–2.1×/path sample; marching N~f^0.90; majorant grid G³, thin-filament bias E[T]=0.128. |
| 6 | Steady state, infinite light speed | [K] | Light transit 33ns/10m vs frame ratio 5e5; delayed emission is transient-imaging specialised regime. |
| 7 | RGB trichromacy in transport | [B] | Median XYZ error 2.6%/9.3%/28% at 2/4/8 bounces; exact metamers separate 12.6% at 4 bounces; sub-0.5% fix needs ~16–31 bands, 5–10× channels. |
| 8 | Polarisation ignored (scalar radiance) | [B] | Metal chains at 4 bounces have 3.3–24% error; fix costs ~9–11 mul/bounce. |
| 9 | Helmholtz reciprocity | [K] gift | Nonreciprocal formulation never beats reciprocal at matched eps; gift ≤~2×/channel, flat in N/eps/albedo; preconditioned-Krylov exception closed at gift ≤1.23×. |
| 10 | Étendue conservation / radiance invariance | [K] gift | Flux = L·G exact to 2e-6; centre irradiance never exceeds πL; lens Jacobian determinant 1 to 3.9e-10: x-compression paid 1:1 in u-spread. |
| 11 | Material memorylessness (instantaneous BRDF) | [K] gift | Memoryless model feasible at eps1e-3 in only 1/84 stateful configurations; exact state is 1 float/patch vs history H~8.5τ frames. |
| 12 | Passivity / energy-conservation certificate | [K] | Certified bounce count diverges as 1/(1−a); a=0.99, eps1e-3 gives k=1145. |
| 13 | Photon shot-noise / counting floor | [K] | Floor-awareness saves identically 1.0× vs optimal baseline; apparent ~99× is only vs an over-rendering strawman. |
| 14 | Scale invariance of vacuum rendering | [K] gift | Vacuum image RMSE ≤3.9e-16 over scale 1e-3..1e5; Landauer cost 1.4e-13 J/1080p frame, non-binding by ≥6–12 orders. |
| 15 | Spatial homogeneity / translation reuse | [K] gift | Homogeneity reuse exact; fp32 tax follows D/feature only; local frames exact at O(1)/instance. |
| 16 | Integer-dimension geometry, normals exist, detail terminates | [K] | Measured fractal D=1.16–1.79; field-cost exponent eps^-4.77..-12.37 vs derived −4/(2−D); O(1) generator description bought nothing. |
| 17 | Scene = one deterministic configuration | [B] | Analytic E[V] ~2400× cheaper than instance MC at eps1e-3 (1100× table charged); correlation bias 0.015–0.046; consumer must want E[I]. Correlated-authored form retained ≥10× at eps1e-3, ρ≤0.9, M≤256. |
| 18 | Environment at infinity (directional, no parallax/occlusion) | [B] | Error governed by u=l·a/D, slope 0.96; glossy p1e3 RMSE 1.04; directional-PDF variance inflates 117× spp near feature angle. |
| 19 | Binary occlusion / implicit discontinuity (explicit-V) | [B] | See case study in [chain-verdicts.md](chain-verdicts.md). Tight-error wins large at small M; coarse explicit-V killed vs full spatial-sharing countermeasure G′(0.02)=0.613; temporal-exact form scoped wins, scale/indirect forms killed second family G′0.31–0.38 / 0.359. |
| 20 | Transport operator is low-rank / tileable as a product | [K] | Occluded rank grows (box 108→206→338); adaptive tiling error floor 0.017–0.023, apply cost above dense; construction 0.44–0.63 of N². |
| 21 | Point-sampled visibility entries (vs cell-averaged) | [K] | Footprint entries cut rank99.9 206→141/123 at N=2048, but growth 512→2048 remains ~1.9×: constant, not exponent. |
| 22 | Visibility resolved per query (vs prefiltered W(q) + convolution) | [B] | Fixed 16 taps RMSE ~4e-4 flat in M vs dense growing 2.0→6.0e-3; matched-cost ratios at eps1e-3 up to 31.6 at M1024; exact only for common occluder plane, checker shrinks to 1.43–2.33×. Later accounting called this the weakest row; production kin lost end-to-end. |
| 23 | Layered/depth-sliced W(q) recovers win in 3D | [K] | Layers scale as spread/eps (~16–19 at eps1e-3); combined ops eps-exponent 2.07–2.63 vs dense 1.27. |
| 24 | Exact binary verdicts (partial-amplitude/penumbra field) | [B] | At eps1e-3 field saving 1.0× for penumbra width ≤64px; at eps1e-2 saving only width ≥16px, 4–16×; stale-grid shift 4px RMSE 0.10–0.18. |
| 25 | Geometry = piecewise-linear opaque triangle mesh | [B] | Silhouette error δ=h²/(8R), exponent 1.93; analytic/implicit forms ~3e4× storage saving but 22–55× ray cost at matched error. |
| 26 | Watertight manifold / closed-surface scene | [K] | Nearest-hit soup never needed closure; hierarchical winding error 0/4000 at holes/duplicates ≤25%. |
| 27 | Convex primitive / total order along ray | [K] | Uniform-eps method Ω(K), radix24 already Θ(K); matched-eps OIT speedup median 0.94×/0.91×, max 1.41×. |
| 28 | Object identity / segmentation into named objects | [K] | Dense-field storage 2699× at M=256 eps0.02; after 200 edits field-no-id RMSE 0.033→0.355; occluded recall 0.656. |
| 29 | Pinhole camera + planar sensor + rectangular image | [B] | Analytic tax sec³; matched-centre ratios 1.21× at 60° FOV to 52.7× at 170°; resampling to planar display loses for checker/text at all FOV, ≤1.40×. |
| 30 | Axis alignment / Cartesian privilege | [K] | AABB inflation bounded, perimeter factor ≤1.414; no exponent. |
| 31 | Rotation equivariance broken by representations | [K] gift | Grid DOF ratios ~0.87–1.40 flat/saturating; SH advantage repaid as O(DOF) evaluation vs O(1) lookup. |
| 32 | Intrinsic vs extrinsic geometry (flattening tax) | [K] | Intrinsic atlas tax ≤1.83×. |
| 33 | Parity/chirality + time-translation reuse | [K] | Parity ≤2.000 flat; temporal reuse =1/f_eps and decaying. |
| 34 | Local independent elements (global correlation/symmetry unexploited) | [K] | Instancing evaluation 0.76–0.84× expanded; shading reuse 5.6–9.5× at exact symmetry breaks at 0.5° jitter or 10% differential occlusion. |
| 35 | Negative information not kept (no certificates of empty/occluded/smooth) | [K] | 96% of BVH primitive tests miss, but margin-proving costs 5–14× the verdict; certificate builds 63/194/642 visits/query vs occluded 10/19/33. |
| 36 | Exactness contract on universal queries (bounded-error visibility) | [K] | Binary errors full-amplitude, requiring p≤1.56e-6 at eps1e-3; fragmentation k≥4 gives silent RMSE 0.11–0.13. |
| 37 | Worst-case guarantee for arbitrary input | [K] | Predict-then-certify learned method 1.42× vs SAH BVH, oracle-certificate ceiling 1.77×, flat in N; shift δ=0.1 stale ratio 0.87. |
| 38 | Exact scene description / exact detail identity | [B] | Synthetic description 136B vs 991700B spectral (7292×); but identity collapses: template NCC 0.18–0.64, glyph decode at chance. |
| 39 | Point sampling of pixel integral (vs analytic footprint) | [B] | Footprint form 2.035 shade/px RMSE 0.003431 vs dense64 RMSE 0.005396; analytic coverage RMSE 2.3e-6 density-independent. |
| 40 | Exact-value dense output (every pixel to eps) | [K] | DOF within 1 JND 0.53–83.6% by content; perceptual exponent equals max-abs exponent, worse than RMSE; saving ~3×/steradian. |
| 41 | Uniform pixel grid allocation (vs solid-angle/acuity) | [B] | At 140° solid-angle allocation 0.356 evals/px at lower RMSE than uniform; promised acuity gain 55–163× killed, leaving ~12–18%. |
| 42 | Single cyclopean observer, independent views | [B] | Stereo holes 7.3%@256², 3.7%@512² (M=256, b=8px); specular p≥10 error above eps on 9–25% excluding holes. |
| 43 | Standard observer / fixed fixation | [K] | Duty-cycle gain ≤1.3×; inter-observer floor leaves bounded constants. |
| 44 | Absolute radiance reproduction / no adaptation | [K] | JND bits logarithmic in range, 10.8 bits at 1e8; adaptation saves ≤2 bits. |
| 45 | Deterministic exact output values | [K] | Noise shaping buys 1–2 bits only at ≥102ppd, worse than rounding at ≤51ppd. |
| 46 | Display pixels emit independently, no optical mixing | [B] | For σ≤0.8, eps0.005, saving ≤1.8× most scenes; text clip-bound at r=0.5. |
| 47 | Single time instant per frame / global shutter | [B] | Oracle RMSE 0.21–0.47× only fast heterogeneous motion; estimated score worse at speed; best allocation form 0.46× at v=32. |
| 48 | Instant-frame scene, motion reconstructed post-hoc | [B] | Instant-frame RMSE ~√D, 0.041 at D=32px W=1024; temporal stratification needs 16–64spp at D≥8. |
| 49 | Metric separability (per-pixel independent MSE loss) | [B] | Error coupling identically 0 under RMSE; smooth-field saving up to 241× coarse eps but worse exponent; edge saving falls 10.5×→1.02× as RMSE falls, <1.1× at eps≤0.01. |
| 50 | Observer/task contract: dense image for human eye | [B] contract-change | Detection up to 3732× fewer probes at matched task error when prior valid; foveation 3–6× samples; measurement 1.7–76×; all collapse under prior violation or when dense answer also required. |
| 51 | Image topology: rectangular simply-connected image | [B] contract-change | Chart constant 0.76–1.57×; win requires non-rectangular chart output, labelled contract-change. |
| 52 | Grassmann linearity / metamerism quotient | [B] | Channels −2–3×, operations +2–4× from dense d². |
| 53 | Bandlimited sampling / uniform grid Nyquist paradigm | [K] | Scoped to tested signal classes: best irregular/uniform RMSE ratios ~0.93–1.04 vs predicted ≤0.5; max matched-RMSE saving 1.34×; TV reconstruction 150× bicubic cost. Not a claim about bandlimited sampling in general. |
| 54 | Radiance/plenoptic function as fundamental quantity | [K] | Saturation requires R~L/eps² (~1e5) unreachable; description gap 45–212× at M=16 eps0.01. |
| 55 | Separability: space×angle×spectrum×time product bases | [K] | Tucker storage 10–109× latent-coordinate storage at eps1e-3; materialised-cache core evaluation 3364 MAC glossy p1000. |
| 56 | Bounce-by-bounce Neumann expansion (vs operator solve) | [B] | Neumann iterations 105/1094/10984 at albedo 0.9/0.99/0.999 vs GMRES 13/15/17 convex, flat in albedo and N; matvec/visibility remains binding. |
| 57 | Markov path / vertex-sequence transport | [B] | Angular DOF slope 0.41 in gloss exponent p; GMRES iterations 5→123 as p=1→1e4 at albedo 0.999; 3.8–26GB angular DOF at 1e5 points. |
| 58 | Hybrid low-mode field + path residual | [K] | Gain vs best pure form ≤2.61× 1D, ≤1.21× albedo ≥0.99; apparent 2D gain 17–25× was undercharged residual grid, corrected max 5.23×. |
| 59 | Unbiasedness of estimator | [B] | Gaussian bias gain 353× MSE at n=0.0625 falling to 0.7× at n=1024; MSE exponent −0.414 vs unbiased −1; crossover RMSE ~0.016. |
| 60 | MIS partition-of-unity / path-space measure | [K] | Balance heuristic pointwise second-moment optimal among all weights summing to 1 including negative; oracle gain vs strongest partition baseline ≤1.42× → 1.00×. |
| 61 | Answer-entropy meta-law (cost ≥ f(answer entropy)) | [S] diagnostic | Storage form is Shannon rate-distortion/counting, tautological until R(eps) derived from scene statistics; matched marginal entropy ~1.0 while exact bits span 8..262144; query time spans 238× at fixed bits. Survives only as Pareto diagnostic; no non-circular 2× predictor. |
| 62 | Gauge freedom of radiance/flux field | [K] | Gauge quotient measured exactly 1× vs strong baseline. |
| 63 | Shift-invariant reconstruction kernels | [B] | Adaptive kernels up to 13.6× mid-eps, 0.5–5× vs oracle-PSD Wiener, below 1 at eps1e-3. |
| 64 | No certified error (discretisation fixed first) | [K] | A-priori Lipschitz coverage 1.000, tightness 68–193×, never certifies eps≤0.01; heuristic max error 0.17–2.70. |
| 65 | Primal formulation / scene-measure budget allocation (adjoint) | [B] | MIS captures the gain; adjoint ≤1.22× vs MIS. |
| 66 | Query-following memory access | [B] | Screen-tile streaming wins soup/scalar test, loses production-mesh packet BVH (0.76× at 512², 0.42× at 1024²); terrain primary 7.6–125× worse. |
| 67 | Searched data structure per query (vs arithmetic indexing) | [B] | Two-level grid 0.44× BVH ns/q correlated cluster test, extreme case worse; uniform grid parity 0.99–1.04 vs BVH4 primary; clustered secondary 0.17×. |
| 68 | One algorithm for all queries (vs hybrid dispatch) | [B] | Oracle/BVH4 geomean 1.30× median 1.02× over 56 groups; later dispatch oracle gain vs Embree-best 1.00×; SIMT regrouping constant 1.37–2.5× bounded. |
| 69 | Frame as unit of time/production | [B] | Static incremental exact speedup 8.31× but temporal accumulation quality better; camera v=1 speedup 1.15×, v≥4 0.88–0.91×; light-jump ghost RMSE 0.0345 persistent. |
| 70 | Per-view recompute (vs surface-space persistent cache) | [B] | Splat touches 27–137/px dominated by gather; vs temporal accumulation ~2× cumulative at Q*~8–11 views; Q=1 cache costs 1.8–7.4× cumulative. |
| 71 | Uniform representation budget (vs signal-adaptive allocation) | [B] | Depth-adaptive density cuts texels 2.25–2.88×; bake+mip 787→289 ops/px; vs temporal accumulation cumulative 0.73–0.86. |
| 72 | Exact real-number values (precision) | [K] | fp16 storage rel. RMSE 3.6e-6..1e-4, but fp16 accumulation bias −8.3% at K=4096, running mean freezes +19% N≥1e4; cancellation rel. RMSE 29.5%. |
| 73 | Arithmetic model / exact geometric predicates | [K] | fp64 orient2d sign errors only below relative degeneracy ~1e-13; exact __int128 costs 1.15–1.22× fp64. |
| 74 | Digital/discrete computation (vs analog relaxation) | [K] | Analog settling ln(1/eps)/(1−a): 69/694/6910 vs GMRES 7/9/11; N² programmable couplings construction wall. |
| 75 | Program/data separation (scene as data) | [K] | Scene-compiled code speedup falls 0.62× at N=64 to 0.071× at N=16384; ~97B code/prim vs 36B data; edit recompilation 49s vs 36µs refit. |
| 76 | Single machine / no latency | [K] | Distribution buys at most K wall-clock, no total-work exponent; hops/query ~K^0.53-0.55 in 2D. |
| 77 | One image, one consumer (multi-consumer amortisation) | [K] | Break-even Q* 9.6 views; Q-exponent 1 both sides; later multi-consumer killed as core. |
| 78 | Dense grid internal sampling (sparse-first) | [K] | Adaptive baseline 2.245 evals/px RMSE 0.005684 vs sparse-first 3.904 evals/px RMSE 0.006502; dense-grid assumption already broken by adaptive sampling. |
| 79 | Blend-bind hybrid | [B] | Early-Z+LUT exact gain 1.47–1.70×; gather loses; Q*=∞ vs analytic raycast. |
| 80 | Hardware memory hierarchy as axiom (cache-oblivious, SIMT/GPU, fixed-function) | [B] | Layout tax ceiling 1.35×; measured GPU: coherence traversal 1.33× sort-charged, shading divergence 5.18×, wide BVH ≤2.30×, sorted BVH4 3.24× at 131k prims; no exponent change. Fixed-function RT bounded by derivation + spec model. |
| 81 | Learned prior / dataset distribution as scene representation | [B] | Break-even ∞ vs bilateral at eps=0.01; shift floors above eps, silent failure AUC 0.22. Neural-cache sub-candidate line killed: 10D hash-MLP RMSE 0.090/0.211 vs eps0.02. |
| 82 | Wavelength-diagonal transport (fluorescence) | [B] | Diagonal bias floor 13.3% XYZ at 4 bounces; on 431 real measured excitation-emission matrices, diagonal bias 13.7–15.5% median mixtures; rank fix 11–43× vs dense. |
| 83 | Straight-line propagation | [K] | Killed in-contract; graded-index form eps-bounded, stratified [K]@1e-2/[B]@1e-3. |
| 84 | Euclidean simply-connected ambient space | [B] contract-change | Bounded contract-change row; no numerical win recorded. |
| 85 | Dispersion / spectral-geometric coupling | [B] | Needed gain 9–17 at eps1e-3 refractive-gated; effective gain step×aperture factor, HDR corner G=113. |
| 86 | Birefringence / polarisation-geometric coupling | [B] | Strong-Δn mm–cm gated; two-mode exact fix ≤2×; bias 8–29× eps where present. |
| 87 | Open-loop consumer | [B] contract-change | Closed-loop ordering inversion; 2.6–3.4× rate-first vs Kalman-dense collapsing under saturation; later measured 4.5–10.1×, bias floor resolution-independent. |
| 88 | Classical computation model | [B] contract-change | Quantum 1/eps query ratio, but oracle cost re-imported and Grover loses to BVH. |
| 89 | Pupil swim (near-eye) | [B] contract-change | Near-eye contract-change row; numerical win 7.8px pupil-swim displacement scale recorded in source audit. |
| 90 | Finite-variance estimator / CLT error accounting | [B] | Pareto tail α=1/β; RMSE undefined α≤2; robust estimators constant only; defensive importance sampling restores −1/2 slope iff β̂>2β−1. |
| 91 | Event/machine consumer | [B] contract-change | Exact event stream 9.96× fewer ops at event fraction 0.89%, mostly dirty-sparsity; collapses under pan/lighting change (0.98×); GI form 10.26× low-N falling to 1.00 strong baseline. |
| 92 | Fixed-function texture sampling | [B] | Hardware bilinear 2.31×, trilinear 3.11×, aniso-16 4.14× matched quality; random access 1.28×; precision wall eps~6e-3 (8-bit filter weights). |
| 93 | Latent consumer | [B] contract-change | Analytic transport features 32.9× right-sized; exact-union form RMSE ~0.002 at M32–128, R 140/68/32×; collapses zero-shot under distribution shift. |
| 94 | Codec consumer | [B] contract-change | Bounded, GOP30 ≤3.4×, shift collapse; candidate line closed. |

## Caveats

- **Completeness is excavation-dependent, not proof.** The initial 81-row
  list was later declared incomplete; rounds added rows 82–94 while most
  candidates reduced to kin of existing rows. Saturation of excavation
  supports, but does not prove, that no unexcavated assumption exists.
- **Per-row kills do not compose by logic.** Composition of bounded wins
  was tested separately and mostly killed (see
  [chain-verdicts.md](chain-verdicts.md)); one orthogonal-axis pair
  multiplied, under a baseline-conditional regime (P4′).
- **Regime boundaries are less secure than exponent verdicts.** Early
  evidence synthetic/analytic, CPU-only, RMSE-based, no human observers.
  Production-baseline checks preserved several regime maps but flipped
  constants. Boundaries are error-target- and variance-share-dependent.
- **Strong-baseline dependence.** Several wins shrink or invert against
  Embree-class traversal, next-event estimation, reservoir/ReSTIR-class
  reuse, denoising, or temporal baselines (strongest proxy baselines
  used during the programme, not full production systems). That
  dependence is itself consistent with the law's countermeasure pattern.
- **Some verdicts are derivations/models, not direct measurement**
  (linearity, passivity, shot noise, axis alignment, observer/adaptation;
  fixed-function ray tracing initially derivation + published-spec model,
  GPU behaviour measured later).
- **Wall-clock constants carry shared-hardware uncertainty (~±2× in early
  phases).** Operation counts and scaling slopes are primary; exponent
  verdicts are more robust than constant-factor boundaries.

---
[README](../README.md) · [Paper](../docs/paper.md) · [AGENTS.md](../AGENTS.md) · [Supplementary methods](../docs/method.md) · [Prediction registry](prediction-registry.md) · [Supplementary verdicts](chain-verdicts.md)
