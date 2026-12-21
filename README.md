# Link-reflection positivity on a finite lattice

**[Read the paper](./Link_Positivity.pdf)** · [Download PDF](https://raw.githubusercontent.com/lukkiiii/research/main/Link_Positivity.pdf) · [Citation](./citation.bib) · [Discuss the derivation](https://github.com/lukkiiii/research/issues)

*A proposed four-dimensional counterexample to link-reflection positivity for overlap Dirac determinants*  
20 December 2026 · Lattice gauge theory · Technical note for independent review

Can two gauge-field histories have a larger overlap with each other than their individual norms allow? Reflection positivity rules this out by the Cauchy–Schwarz inequality. This note proposes a pair of histories that violate the bound on a $2^3 \times 6$ lattice after the fermions are integrated out.

## The test

Split the lattice across two time boundaries. Vary one set of spatial links on each half by angles $x$ and $w$, then integrate over the temporal links that cross the boundaries. The resulting kernel $L$ compares one half-history with the reflection of another.

For a smooth positive semidefinite kernel with $L(0,0)>0$, a necessary condition is

$$
\left.\frac{\partial^2}{\partial x\,\partial w}\log |L(x,w)|\right|_{(0,0)} \ge 0.
$$

The proposed counterexample turns on the **sign of this derivative**. The note derives a negative bound in a limiting kernel and argues that the resulting strict inequality persists at sufficiently large finite $\beta$.

## Reading guide

| Pages | Argument |
| --- | --- |
| 1 | Specifies the gauge group, boundary conditions, mass range and overlap operator. |
| 2–3 | Derives the kernel test and analyzes the integration over crossing links. |
| 3–4 | Reduces the sign calculation to spatial modes and bounds the coefficients over continuous twist angles. |
| 5 | Compares the Fourier and position-space calculations, examines Wilson controls and identifies open questions. |

**Scope.** The lattice size and masses stay fixed as the gauge coupling decreases. The argument gives no explicit coupling threshold. Whether the effect survives a continuum limit remains open.

## Independent verification

The note reports agreement within $1.31 \times 10^{-9}$ across 24 numerical comparisons. All 12 Wilson controls gave positive mixed finite differences. These checks concern the determinant calculation. They do not independently verify the integration over gauge fields.

The most useful next check is to integrate or bound the crossing links directly at a specified finite coupling while retaining the gauge projection. For a [technical comment](https://github.com/lukkiiii/research/issues/new), please include the page, the equation or assumption being tested, and a derivation or reproducible example.

This release contains the five-page AI-assisted manuscript and its citation. The computational scripts referenced in the manuscript are not included. The proposed result awaits independent review.
