# Results by project

[FORGE](README.md) · [Download the interactive overview](https://github.com/zh3nggg/FORGE/raw/refs/heads/main/index.html) · [Research map](https://zh3nggg.github.io/troika-three-body/#research/tracking)

## Four research families

| Family | Field | Project guides |
|---|---|---|
| [**TROIKA**](https://github.com/zh3nggg/troika-three-body) | Three-body dynamics | [Oscillation at every eccentricity](https://github.com/zh3nggg/troika-three-body/blob/main/projects/sitnikov/guide.md) · [Geometry and physical time](https://github.com/zh3nggg/troika-three-body/blob/main/projects/sitnikov-geometry/guide.md) · [Final motions and scattering](https://github.com/zh3nggg/troika-three-body/blob/main/projects/general-primaries/guide.md) |
| [**PRISM**](https://github.com/zh3nggg/prism-geometry-and-spectra) | Geometry and spectra | [Area spectra and inverse problems](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/area-spectrum/guide.md) · [Spectral comparison on flat domains](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/flat-domains/guide.md) · [Periodic orbits and common contacts](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/periodic-orbits/guide.md) · [Convex interpolation](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/convex-interpolation/guide.md) · [Counting modes](https://github.com/zh3nggg/prism-geometry-and-spectra/blob/main/projects/mode-counts/guide.md) |
| [**ODDS**](https://github.com/zh3nggg/odds-information) | Probability and information | [Extremal posterior distributions](https://github.com/zh3nggg/odds-information/blob/main/projects/information/guide.md) |
| [**MATCH**](https://github.com/zh3nggg/match-combinatorics) | Discrete mathematics | [Prescribed data on cycles](https://github.com/zh3nggg/match-combinatorics/blob/main/projects/cyclic-assignments/guide.md) · [Rank and the cost of exchange](https://github.com/zh3nggg/match-combinatorics/blob/main/projects/rank-and-cost/guide.md) |

A guide describes a research question. Only results with a published source appear below. The summaries within each project follow their research assessment, highest first. Verification is listed separately. Access to a private guide requires repository access.

## Published results

The 20 summaries link to fixed revisions. Each project guide tracks subsequent work, including corrections. Different statements from one article can have separate entries.

**L** denotes a Lean-checked theorem, **P** a written proof read by an AI referee and **C** a conclusion conditional on listed external hypotheses. **C\*** means a required adaptation of those hypotheses remains to be proved in full. Claude and GPT identify recorded AI assistance under human direction. These results have had no external peer review.

### [TROIKA](https://github.com/zh3nggg/troika-three-body)

[Research map](https://zh3nggg.github.io/troika-three-body/#research/dimension) · [Lean imports](https://zh3nggg.github.io/troika-three-body/#lean/ThreeBody.SitnikovSize.Local) · [Claims register](https://github.com/zh3nggg/troika-three-body/blob/main/STATUS.md) · [History](https://github.com/zh3nggg/troika-three-body/blob/main/HISTORY.md) · [Corrections](https://github.com/zh3nggg/troika-three-body/blob/main/CORRECTIONS.md)

#### [Oscillation at every eccentricity](https://github.com/zh3nggg/troika-three-body/blob/main/projects/sitnikov/guide.md)

Which motions can occur for every elliptic orbit of the primaries?

**[Oscillation in both time directions](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/sitnikov/README.md)** · L · Claude

For each eccentricity 0 < e < 1, two equal primaries and a massless third body admit a spatial solution oscillating in both time directions. A bi-infinite list of crossing years can be prescribed if all gaps are sufficiently large.

**[The oscillatory set](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/constraint/README.md)** · L · Claude

Forward oscillatory states are nonempty and nowhere dense. Every one of them is a limit of states that escape. This leaves their Lebesgue measure open.

**[A modified map with zero area](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/null-set/README.md?plain=1#L27-L62)** · L · Claude

Adding a delay far out on a return map can leave oscillatory speeds at every date while making the set of oscillatory launches have area zero. This statement concerns the modified map.

**[A modified map with positive area](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/null-set/README.md?plain=1#L77-L99)** · P · Claude

A different area-preserving modification near infinity produces an oscillatory set of positive area. The control is on displacement in specified coordinates, with no derivative bound.

#### [Geometry and physical time](https://github.com/zh3nggg/troika-three-body/blob/main/projects/sitnikov-geometry/guide.md)

How much freedom is left after prescribing location or time spent on excursions?

**[Tracking cumulative occupation](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/sitnikov-geometry/tracking.md?plain=1#L24-L70)** · L · GPT

Every nondecreasing 1-Lipschitz target starting at zero can be followed with error O(√T). For equal sharing this order is unavoidable. At the three dimension lower bounds, 3/5, 8/5 and 6/5, the corresponding tracking sets have non-σ-finite Hausdorff measure.

**[Dimension at a fixed date](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/sitnikov-geometry/dimension.md)** · L · GPT

At each date the forward oscillatory set has Hausdorff dimension greater than 8/5 in every open patch meeting its closure. The global two-sided bound exceeds 6/5. Launch speeds just below the critical speed have a local bound above 3/5.

**[Prescribed time fractions](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/sitnikov-geometry/profiles.md)** · L · GPT

The fractions of time spent on distant slow excursions can be specified independently in the past and future. For each eccentricity one exponent s > 3/5 works for all target fractions, giving bounds s, 1 + s and 2s in the three settings.

**[Local families and whole windows](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/sitnikov-geometry/local-families.md?plain=1#L35-L52)** · L · GPT

Every nonempty relative patch of one compact family supports independent past and future fractions. A common residual set also realises prescribed profiles along whole observation windows. The subsequence may depend on the target and the calendar.

**[A common frontier for six kinds of motion](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/sitnikov-geometry/boundary.md)** · L · GPT

The four directed escape classes, bounded motion and oscillation share one frontier in each state plane. Every nonempty proper union of the six classes has that same frontier.

**[Bounded motions on two frontiers](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/sitnikov-geometry/dimension.md)** · L · GPT

Near critical speed at each fixed launch date, the bounded speeds on both frontiers have dimension greater than 3/5. The first excursion can be arbitrarily high, with a uniform height cap after the first return.

#### [Final motions and scattering](https://github.com/zh3nggg/troika-three-body/blob/main/projects/general-primaries/guide.md)

Which pairs of past and future motions persist across models?

**[Sixteen combinations for axial systems](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/general-primaries/README.md)** · L · Claude

Under the specified positivity, regularity, size, symmetry and half-period tilt conditions on the periodic law of the primaries, all sixteen pairs of final motions occur. The applications include the Sitnikov problem and the stated range of regular polygons.

**[A shape that forces escape](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/parabolic-encounters/README.md?plain=1#L15-L20)** · C · Claude

For sufficiently large angular momentum at fixed negative energy, an inner shape near the prograde circle allows every parabolic arrival to escape with positive limiting speed, regardless of phase. This conclusion requires the splitting estimates in hypothesis (G).

**[Three positive masses in the plane](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/equal-masses/README.md?plain=1#L142-L199)** · C · Claude

For arbitrary positive masses, a fixed negative energy and sufficiently large total angular momentum, the argument gives sixteen pairs of final motions subject to five external hypotheses. Those inputs and the planar conclusion remain conditional.

**[A local test for transparent scattering](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/rigidity/README.md?plain=1#L83-L99)** · P · Claude

At fixed mean and under a C³ bound, a transparent periodic primary law sufficiently close to a constant must be constant. The conclusion is local.

**[Capture at every phase near a retrograde circle](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/parabolic-encounters/retrograde.md?plain=1#L11-L17)** · C\* · Claude

For large angular momentum, one inner shape near the retrograde circle would capture every incoming parabolic visitor. This is conditional on estimates (G′) for retrograde motion. The adaptation has yet to be proved in full.

**[A mean exchange formula](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/parabolic-encounters/mean.md?plain=1#L26-L49)** · P · Claude

For nearby circle-fibred hypersurfaces satisfying the equal-action hypotheses, the second-order mean separation in a fixed chart is a weighted sum of Poisson brackets of harmonics. The abstract index count has further hypotheses.

**[Shadowing near infinity](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/lean/ThreeBody/SoftShadowing.lean#L200-L209)** · L · Claude

Crossing and nesting hypotheses permit oscillatory trajectories even with tangencies. In an abstract parabolic model, additional assumptions give a section dimension of codimension at most one.

**[The topology of encounter phases](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/projects/parabolic-encounters/topology.md?plain=1#L17-L29)** · P · Claude

For arbitrary positive masses and sufficiently large angular momentum at fixed negative energy, some inner shape has a phase circle that cannot split into just one escape arc, one capture arc and two parabolic phases.

**[A zero forced by symmetry](https://github.com/zh3nggg/troika-three-body/blob/e6777c97c94d5baaf3de8608e3487625ae07533e/lean/ThreeBody/HopfObstruction.lean#L138-L158)** · L · Claude

Equivariance over the Hopf fibration forces each nonconstant Fourier coefficient to vanish somewhere. The point of vanishing can depend on the harmonic.

The statements on modified return maps do not settle the measure problem for the original differential equation. The five external assumptions of the planar three-body argument remain essential.

### [MATCH](https://github.com/zh3nggg/match-combinatorics)

[Research map](https://zh3nggg.github.io/match-combinatorics/#research/lists) · [Claims register](https://github.com/zh3nggg/match-combinatorics/blob/main/STATUS.md) · [History](https://github.com/zh3nggg/match-combinatorics/blob/main/HISTORY.md) · [Corrections](https://github.com/zh3nggg/match-combinatorics/blob/main/CORRECTIONS.md)

#### [Prescribed data on cycles](https://github.com/zh3nggg/match-combinatorics/blob/main/projects/cyclic-assignments/guide.md)

Which lists of distances, sums or colours can occur together?

**[Signed counts and two-distance lists](https://github.com/zh3nggg/match-combinatorics/blob/88158d275ac978611c6fd7861fa903926b7f3ef4/projects/cyclic-assignments/signed-counts.md?plain=1#L53-L63)** · P · GPT

With three or five positions left vacant in an odd cyclic group, a divisor test decides whether every choice of starting lists of size at least 2k − 1 admits a matching of k labelled pairs at up to two distances. A separate theorem gives a sharp congruence for a signed count at odd prime powers.

[Back to FORGE](README.md)
