# Results by project

[FORGE](README.md) · [Download the interactive overview](https://github.com/zh3nggg/FORGE/raw/refs/heads/main/index.html) · [Research maps](https://zh3nggg.github.io/FORGE/)

## Four research families

| Family | Field | Project guides |
|---|---|---|
| [**TROIKA**](https://github.com/zh3nggg/troika-three-body) | Three-body dynamics | [Oscillation at every eccentricity](https://github.com/zh3nggg/troika-three-body/blob/main/projects/sitnikov/guide.md) · [Geometry and physical time](https://github.com/zh3nggg/troika-three-body/blob/main/projects/sitnikov-geometry/guide.md) · [Final motions and scattering](https://github.com/zh3nggg/troika-three-body/blob/main/projects/general-primaries/guide.md) |
| [**PRISM**](https://github.com/zh3nggg/prism-geometry-and-spectra) | Geometry and spectra | [Yang inequalities](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/yang-inequalities/guide.md) · [Area spectra and inverse problems](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/area-spectrum/guide.md) · [Spectral comparison on flat domains](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/flat-domains/guide.md) · [Periodic orbits and common contacts](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/periodic-orbits/guide.md) · [Convex interpolation](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/convex-interpolation/guide.md) · [Counting modes](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/mode-counts/guide.md) |
| [**ODDS**](https://github.com/zh3nggg/odds-information) | Probability and information | [Extremal posterior distributions](https://github.com/zh3nggg/odds-information/blob/main/projects/information/guide.md) |
| [**MATCH**](https://github.com/zh3nggg/match-combinatorics) | Discrete mathematics | [Prescribed data on cycles](https://github.com/zh3nggg/match-combinatorics/blob/main/projects/cyclic-assignments/guide.md) · [Rank and the cost of exchange](https://github.com/zh3nggg/match-combinatorics/blob/main/projects/rank-and-cost/guide.md) |
| [**GRAIL**](https://github.com/zh3nggg/grail-spacetime) | Gravitation | [Plane waves](https://github.com/zh3nggg/grail-spacetime/blob/main/README.md#plane-waves) · [Optical focusing](https://github.com/zh3nggg/grail-spacetime/blob/main/README.md#optical-focusing) · [Averaged energy](https://github.com/zh3nggg/grail-spacetime/blob/main/README.md#averaged-energy) |

A guide describes a research question. Only results with a published source appear below. The summaries within each project follow their research assessment, highest first. Verification is listed separately.

## Published results

The 49 summaries link to fixed revisions. Each project guide tracks subsequent work, including corrections. Different statements from one article can have separate entries.

**L** denotes a Lean-checked theorem, **P** a written proof read by an AI referee and **C** a conclusion conditional on listed external hypotheses. **C\*** marks reliance on a reformulation or extension of earlier estimates. The relevant extension still requires a proof. Claude and GPT identify recorded AI assistance under human direction. These results have had no external peer review.

### [TROIKA](https://github.com/zh3nggg/troika-three-body)

[Research map](https://zh3nggg.github.io/troika-three-body/#research/dimension) · [Lean imports](https://zh3nggg.github.io/troika-three-body/#lean/ThreeBody.SitnikovSize.Local) · [Claims register](https://github.com/zh3nggg/troika-three-body/blob/main/STATUS.md) · [History](https://github.com/zh3nggg/troika-three-body/blob/main/HISTORY.md) · [Corrections](https://github.com/zh3nggg/troika-three-body/blob/main/CORRECTIONS.md)

#### [Oscillation at every eccentricity](https://github.com/zh3nggg/troika-three-body/blob/main/projects/sitnikov/guide.md)

Which motions can occur for every elliptic orbit of the primaries?

**[Oscillation in both time directions](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov/README.md)** · L · Claude

For each eccentricity 0 < e < 1, two equal primaries and a massless third body admit a spatial solution oscillating in both time directions. A bi-infinite list of crossing years can be prescribed if all gaps are sufficiently large.

**[Oscillation inside a trapped open set](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/constraint/model-with-portal.md?plain=1#L13-L16)** · P · Claude

A four-dimensional symplectic model has parabolic infinity and a capture portal, yet an invariant open set contains an oscillatory state and no escaping state. This counterexample concerns the model. The corresponding planar three-body question remains open.

**[The oscillatory set](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/constraint/README.md)** · L · Claude

Forward oscillatory states are nonempty and nowhere dense. Every one of them is a limit of states that escape. This leaves their Lebesgue measure open.

**[A modified map with zero area](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/null-set/README.md?plain=1#L27-L62)** · L · Claude

Adding a delay far out on a return map can leave oscillatory speeds at every date while making the set of oscillatory launches have area zero. This statement concerns the modified map.

**[A modified map with positive area](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/null-set/README.md?plain=1#L77-L99)** · P · Claude

A different area-preserving modification near infinity produces an oscillatory set of positive area. The control is on displacement in specified coordinates, with no derivative bound.

#### [Geometry and physical time](https://github.com/zh3nggg/troika-three-body/blob/main/projects/sitnikov-geometry/guide.md)

How much freedom is left after prescribing location or time spent on excursions?

**[Sparse crossings and a preferred end](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/rare-flight.md?plain=1#L40-L108)** · L · GPT

Among forward oscillatory states, vanishing lower crossing frequency on the log log T scale gives local dimension one with non-σ-finite length. At small positive frequency bounds λ, the excess over one has order exp(−1/λ), or exp(−2/λ) with a preferred end.

**[Optimal accuracy for crossing counts](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/count-tracking.md?plain=1#L74-L101)** · L · GPT

For an increasing bi-Lipschitz target F(log log T), the minimum limsup count error on forward oscillatory motions is 1/2. Requiring positive lower occupation of a given far, slow sector raises it to 1. Errors below one force alternating visits.

**[Weighted observations of a trajectory](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/weighted-observations.md?plain=1#L53-L70)** · L · GPT

A one-cell shift test characterises tracking a common signal. Under this condition, arbitrary complementary occupation fractions can be prescribed independently exactly when disjoint cell sets carry asymptotically all the mass of each probability row.

**[Tracking cumulative occupation](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/tracking.md?plain=1#L24-L70)** · L · GPT

Every nondecreasing 1-Lipschitz target starting at zero can be followed with error O(√T). For equal sharing this order is unavoidable. At the three dimension lower bounds, 3/5, 8/5 and 6/5, the corresponding tracking sets have non-σ-finite Hausdorff measure.

**[Optimal errors for specified observations](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/history-criteria.md?plain=1#L27-L64)** · L · GPT

An increment constraint gives the exact asymptotic error for arbitrary past and future requests. For successive windows [aₙ, bₙ] tending to infinity with bₙ < aₙ₊₁, the minimax error is limsup bₙ/(bₙ + aₙ₊₁). Every nonempty continuum in the unit square occurs as a joint limit set.

**[Occupation on moving intervals](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/moving-windows.md?plain=1#L51-L67)** · L · GPT

For intervals whose lengths diverge as their endpoints escape, one can prescribe increments of any nondecreasing 1-Lipschitz target. The optimal error for competing requests is given by finite directed cycles. No fixed number of requests suffices for testing.

**[Dimension at a fixed date](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/dimension.md)** · L · GPT

At each date the forward oscillatory set has Hausdorff dimension greater than 8/5 in every open patch meeting its closure. The global two-sided bound exceeds 6/5. Launch speeds just below the critical speed have a local bound above 3/5.

**[Prescribed time fractions](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/profiles.md)** · L · GPT

The fractions of time spent on distant slow excursions can be specified independently in the past and future. For each eccentricity one exponent s > 3/5 works for all target fractions, giving bounds s, 1 + s and 2s in the three settings.

**[Local families and whole windows](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/local-families.md?plain=1#L35-L52)** · L · GPT

Every nonempty relative patch of one compact family supports independent past and future fractions. A common residual set also realises prescribed profiles along whole observation windows. The subsequence may depend on the target and the calendar.

**[Two rates of occupation discrepancy](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/tracking-scales.md?plain=1#L41-L80)** · L · GPT

A launch-line dimension bound strictly above 3/5 permits errors of order √(T log T) for any target and log T for a single preferred end. A product inequality explains the cost under a power bound on parameter cylinders.

**[A common frontier for six kinds of motion](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/boundary.md)** · L · GPT

The four directed escape classes, bounded motion and oscillation share one frontier in each state plane. Every nonempty proper union of the six classes has that same frontier.

**[Bounded motions on two frontiers](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/sitnikov-geometry/dimension.md)** · L · GPT

Near critical speed at each fixed launch date, the bounded speeds on both frontiers have dimension greater than 3/5. The first excursion can be arbitrarily high, with a uniform height cap after the first return.

#### [Final motions and scattering](https://github.com/zh3nggg/troika-three-body/blob/main/projects/general-primaries/guide.md)

Which pairs of past and future motions persist across models?

**[Stability beyond a local neighbourhood](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/hearing/README.md?plain=1#L38-L44)** · P · Claude

Among periodic laws with a common sufficiently short period, and among slowly varying laws in a fixed positive interval, the sup norm of the difference is bounded by the C² norm of the difference between the critical speeds times a uniform constant.

**[How the future fixes the past](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/hearing/README.md?plain=1#L50-L56)** · P · Claude

Two continuous laws in a compact positive interval with the same critical speed at every date and the same future agree everywhere. A periodic law is Cᵏ exactly when its speed is Cᵏ⁺². Real analyticity is equivalent. A fixed nonconstant shape admits at most finitely many periods giving constant speed.

**[Recovering the periodic law](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/hearing/README.md?plain=1#L25-L33)** · P · Claude

The entire critical launch speed curve determines the periodic law near each constant and locally at each point of an open dense set. Global uniqueness remains open.

**[Sixteen combinations for axial systems](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/general-primaries/README.md)** · L · Claude

Under the specified positivity, regularity, size, symmetry and half-period tilt conditions on the periodic law of the primaries, all sixteen pairs of final motions occur. The applications include the Sitnikov problem and the stated range of regular polygons.

**[A shape that forces escape](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/parabolic-encounters/README.md?plain=1#L15-L20)** · C\* · Claude

Under hypothesis (G), for sufficiently large angular momentum at fixed negative energy, one inner shape near the prograde circle allows every parabolic arrival to escape, regardless of phase. Grade C* records the reformulation of estimates from earlier proofs and one required extension.

**[Three positive masses in the plane](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/equal-masses/README.md?plain=1#L142-L199)** · C · Claude

For arbitrary positive masses, a fixed negative energy and sufficiently large total angular momentum, the argument gives sixteen pairs of final motions subject to five external hypotheses. Those inputs and the planar conclusion remain conditional.

**[A local test for transparent scattering](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/rigidity/README.md?plain=1#L83-L99)** · P · Claude

At fixed mean and under a C³ bound, a transparent periodic primary law sufficiently close to a constant must be constant. The conclusion is local.

**[Capture at every phase near a retrograde circle](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/parabolic-encounters/retrograde.md?plain=1#L11-L17)** · C\* · Claude

For large angular momentum, one inner shape near the retrograde circle would capture every incoming parabolic visitor. This is conditional on estimates (G′) for retrograde motion. The adaptation has yet to be proved in full.

**[A mean exchange formula](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/parabolic-encounters/mean.md?plain=1#L26-L49)** · P · Claude

For nearby circle-fibred hypersurfaces satisfying the equal-action hypotheses, the second-order mean separation in a fixed chart is a weighted sum of Poisson brackets of harmonics. The abstract index count has further hypotheses.

**[Shadowing near infinity](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/lean/ThreeBody/SoftShadowing.lean#L200-L209)** · L · Claude

Crossing and nesting hypotheses permit oscillatory trajectories even with tangencies. In an abstract parabolic model, additional assumptions give a section dimension of codimension at most one.

**[The topology of encounter phases](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/parabolic-encounters/topology.md?plain=1#L17-L29)** · P · Claude

For arbitrary positive masses and sufficiently large angular momentum at fixed negative energy, some inner shape has a phase circle that cannot split into just one escape arc, one capture arc and two parabolic phases.

**[A mean-square law](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/projects/hearing/README.md?plain=1#L15-L17)** · L · Claude

For every elliptic Sitnikov eccentricity 0 < e < 1, the mean square of the critical speed from the plane is 4 in normalised units. The general integral identity in Lean assumes a symmetric system.

**[A zero forced by symmetry](https://github.com/zh3nggg/troika-three-body/blob/81393e682f2d8329644c355eaa4232946ad0c56a/lean/ThreeBody/HopfObstruction.lean#L138-L158)** · L · Claude

Equivariance over the Hopf fibration forces each nonconstant Fourier coefficient to vanish somewhere. The point of vanishing can depend on the harmonic.

The statements on modified return maps do not settle the measure problem for the original differential equation. The five external assumptions of the planar three-body argument remain essential.

### [PRISM](https://github.com/zh3nggg/prism-geometry-and-spectra)

[Research map](https://zh3nggg.github.io/prism-geometry-and-spectra/#research/yang-ladder) · [Lean imports](https://zh3nggg.github.io/prism-geometry-and-spectra/#lean/Gpt.YangDimensionDigits) · [Claims register](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/STATUS.md) · [History](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/HISTORY.md) · [Corrections](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/CORRECTIONS.md)

#### [Yang inequalities](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/yang-inequalities/guide.md)

How much spectral growth can a sequence of quadratic inequalities permit?

**[A critical dimension for optimal growth under Yang’s inequalities](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/09890d3212f37f538875ec404257bfb992bbe388/projects/yang-inequalities/extremal.md?plain=1#L34-L55)** · L · GPT

For every real dimension d > 0 the best limiting coefficient of a normalized feasible sequence has a unique maximizer. Always taking the larger root is optimal precisely when d ≤ 4. In higher dimensions one strict step can do better. Maximizing each rank separately raises the limit by an exact factor. In dimension five an integer certificate gives 1.48716097 < K < 1.48716668 for the best single sequence.

#### [Spectral comparison on flat domains](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/flat-domains/guide.md)

When do flat surfaces and the plane have the same low spectral data for optimisation?

**[A different unitary phase at every rank](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/09890d3212f37f538875ec404257bfb992bbe388/projects/flat-domains/phases.md?plain=1#L15-L56)** · L · GPT

For an open set of area V on a flat cylinder of circumference P, take a fresh minimum over phases at each spectral index. Assuming four explicit planar estimates and P² ≥ 10πV, this profile satisfies a discrete Weyl comparison for every Riesz order ≥ 0.97. Long runs of individual inequalities work simultaneously for all choices of ambient unitary twists. The theorem leaves gaps between these runs.

**[Full spectra of weak minimizers on flat cylinders](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/09890d3212f37f538875ec404257bfb992bbe388/projects/flat-domains/cylinders.md?plain=1#L54-L83)** · L · GPT

For area V and circumference P with P² ≥ 21Vn, a single planar replacement improves or preserves the first dn Dirichlet levels for every rank d and every ambient unitary holonomy. If no competitor strictly lowers every tested level in a nonempty subfamily, a slit opens the domain without changing even the untested higher levels. The same full profiles occur in a fixed square.

**[Simultaneous spectral comparison on flat manifolds](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/09890d3212f37f538875ec404257bfb992bbe388/projects/flat-domains/flat-containers.md?plain=1#L31-L42)** · P · GPT

In dimension D ≥ 2, one replacement of a given volume fits inside a cube and has no larger Dirichlet eigenvalue at any of the first k indices. For a flat unitary bundle of rank d, the required side grows at most as ⌈k/d⌉^((D−1)/D) at fixed volume. The comparison extends to complete flat manifolds with sufficiently large injectivity radius. The Lean supplement checks selected implications.

### [ODDS](https://github.com/zh3nggg/odds-information)

[Research map](https://zh3nggg.github.io/odds-information/#research/equality) · [Lean imports](https://zh3nggg.github.io/odds-information/#lean/Odds.OddAdd.Compact) · [Claims register](https://github.com/zh3nggg/odds-information/blob/main/STATUS.md) · [History](https://github.com/zh3nggg/odds-information/blob/main/HISTORY.md) · [Corrections](https://github.com/zh3nggg/odds-information/blob/main/CORRECTIONS.md)

#### [Extremal posterior distributions](https://github.com/zh3nggg/odds-information/blob/main/projects/information/guide.md)

How much disagreement can a common prior support?

**[Equality for odd populations](https://github.com/zh3nggg/odds-information/blob/33eebba353557b892ad916cd6bf94e74c0456af3/projects/information/odd.tex#L76-L94)** · L · GPT

For n = 2m + 1 ≥ 5, put q = min(p, 1 − p). The largest expected population variance of calibrated reports equals p(1 − p)/4 precisely at q = 0, at k/[n((m−1)k+1)] for positive integers k, and on [1/(n(m−1)), 1/2]. Every equality case has a finite model.

**[Three reports at every prior](https://github.com/zh3nggg/odds-information/blob/33eebba353557b892ad916cd6bf94e74c0456af3/projects/information/odd.tex#L105-L116)** · L · GPT

Writing q = min(p, 1 − p), the maximum is (2q/9)(1 − (2q/(1 + q))²) for q ≤ 1/3 and p(1 − p)/4 above 1/3. The choice of information is unrestricted.

**[The exact gap near either endpoint](https://github.com/zh3nggg/odds-information/blob/33eebba353557b892ad916cd6bf94e74c0456af3/projects/information/odd.tex#L97-L103)** · L · GPT

For n = 2m + 1 ≥ 5 and q = min(p, 1 − p) ≤ 1/(mn), subtract p(1 − p)(1 − mnq)² / [4n²(1 + mq)²] from the general bound p(1 − p)/4 to get the exact maximum.

### [MATCH](https://github.com/zh3nggg/match-combinatorics)

[Research map](https://zh3nggg.github.io/match-combinatorics/#research/lists) · [Claims register](https://github.com/zh3nggg/match-combinatorics/blob/main/STATUS.md) · [History](https://github.com/zh3nggg/match-combinatorics/blob/main/HISTORY.md) · [Corrections](https://github.com/zh3nggg/match-combinatorics/blob/main/CORRECTIONS.md)

#### [Prescribed data on cycles](https://github.com/zh3nggg/match-combinatorics/blob/main/projects/cyclic-assignments/guide.md)

Which lists of distances, sums or colours can occur together?

**[Signed counts and two-distance lists](https://github.com/zh3nggg/match-combinatorics/blob/88158d275ac978611c6fd7861fa903926b7f3ef4/projects/cyclic-assignments/signed-counts.md?plain=1#L53-L63)** · P · GPT

With three or five positions left vacant in an odd cyclic group, a divisor test decides whether every choice of starting lists of size at least 2k − 1 admits a matching of k labelled pairs at up to two distances. A separate theorem gives a sharp congruence for a signed count at odd prime powers.

### [GRAIL](https://github.com/zh3nggg/grail-spacetime)

[Research map](https://zh3nggg.github.io/grail-spacetime/#research/order) · [Lean imports](https://zh3nggg.github.io/grail-spacetime/#lean/Grail.Order.Rigidity) · [Claims register](https://github.com/zh3nggg/grail-spacetime/blob/main/STATUS.md) · [History](https://github.com/zh3nggg/grail-spacetime/blob/main/HISTORY.md) · [Corrections](https://github.com/zh3nggg/grail-spacetime/blob/main/CORRECTIONS.md)

#### [Plane waves](https://github.com/zh3nggg/grail-spacetime/blob/main/README.md#plane-waves)

Does causal order on complete sheets determine the metric?

**[Can three sheets determine a plane wave?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/plane-waves/order.md?plain=1#L1)** · L · GPT

In n transverse dimensions, a causal-order isomorphism on a calibrated array of n + 1 complete sheets extends uniquely to a spacetime isometry. Three sheets suffice in four dimensions. The comparisons are exact.

**[How many emitters determine a plane wave?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/plane-waves/arrays.md?plain=1#L1)** · L · GPT

Five suitably placed lines distinguish plane waves with critical error powers seven and five. Dense emission phases and protocol-dependent matching. Critical errors allow ambiguity.

#### [Optical focusing](https://github.com/zh3nggg/grail-spacetime/blob/main/README.md#optical-focusing)

When do sampled data force focusing or determine shear?

**[Which endpoint samples force focusing?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/optics/sampling.md?plain=1#L1)** · L · GPT

A two-sided covering test characterises when sampled trace integrals force focusing. Continuous nonzero symmetric tidal fields. A local bound on the negative trace changes the covering criterion.

**[Which sampled eigenvalues force conjugate points?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/optics/ranks.md?plain=1#L1)** · L · GPT

A classification by spectral rank and six types of control determines when sampled data force conjugate points. Rank counts multiplicity in decreasing order. The weak threshold retains the common-kernel condition.

**[How much shear can a short window hide?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/optics/windows.md?plain=1#L1)** · L · GPT

For a common-vertex vacuum beam with all long windows tested, the least witness size is the largest odd integer at most ⌈A⌉ + 2 when 0 < η < 1. It is two when η is zero or one. Here A ≥ 3 is the span in minimum window lengths. Interior marks and the stated intensity bound are required.

**[Which changes of affine origin can hide a negative spectrum?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/optics/origins.md?plain=1#L1)** · L · GPT

Without conjugate points, the sets of affine origins giving a strictly positive lower limit at a fixed spectral rank are exactly the Fσ null sets. A single schedule suffices for all constructions. The smooth plane waves violate the null energy condition on an open slab.

**[Which affine origins give positive or zero readings?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/optics/pairs.md?plain=1#L1)** · L · GPT

Without conjugate points and with common kernel dimension below rank k, the positive and nonnegative loci are exactly the pairs A ⊆ B where A is Fσ and B is Fσδ and covered by countably many closed null sets. A uniform negative margin is possible exactly when B is Fσ.

#### [Averaged energy](https://github.com/zh3nggg/grail-spacetime/blob/main/README.md#averaged-energy)

What do timelike observers constrain along light rays?

**[What can timelike observers recover from a conserved shell?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/energy/shells.md?plain=1#L1)** · L · GPT

Sharp shell growth costs and recovery from six velocities, or five in the trace-free class. Fixed-thickness shells in the stated class. Recovery uses unbounded orders with prescribed shifts and all parallel lines for each velocity.

**[How fast may a tube around a light ray narrow?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/energy/tubes.md?plain=1#L1)** · L · GPT

In a fixed Brinkmann chart the aperture admits a sharp two-point test for forcing focusing on the generic axis. For positive, even, nonincreasing widths the criterion is unbounded R²W(R). The Einstein source obeys one of two stipulated timelike sampling bounds. Only the closed support of the sampler must fit inside the tube. No quantum state is inferred.

**[What can timelike sampling tell us about one light ray?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/energy/boosts.md?plain=1#L1)** · L · GPT

Two sharp square-root thresholds govern transfer from timelike samples to null averages. Variation along the other null coordinate. Classical conserved tensors subject to numerical sampling inequalities.

**[How many energy moments must vanish?](https://github.com/zh3nggg/grail-spacetime/blob/4a5ce465fac8ed1fd0dcb52952eaa4181cfd89c4/projects/energy/decay.md?plain=1#L1)** · L · GPT

Sharp decay thresholds determine the guaranteed vanishing range of energy moments. Conserved Minkowski tensors. Support, velocity stability and the distinction between timelike and null lines matter.

[Back to FORGE](README.md)
