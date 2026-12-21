# Link-reflection positivity for overlap Dirac determinants

**A finite-lattice counterexample and its continuum test**  
Lattice gauge theory · 20 December 2026 · Two AI-assisted technical notes for independent review

Can a lattice model fail a basic consistency test on a coarse grid and still pass the same test as the grid gets finer? In the example studied here, **the sign changes when the distance between the probes stays fixed in physical units.** The first paper asks whether a violation exists on a particular lattice. The second asks whether that violation persists under refinement.

| Paper | Main question | Finding |
| --- | --- | --- |
| **I** · [A proposed four-dimensional counterexample to link-reflection positivity for overlap Dirac determinants](./Link_Positivity.pdf) · [Download PDF](https://raw.githubusercontent.com/lukkiiii/research/main/Link_Positivity.pdf) | Can two reflected field histories violate the positivity bound on a $2^3\times6$ lattice? | The determinant calculation gives a negative response. The paper argues that the violation persists at sufficiently weak bare gauge coupling on this fixed lattice. |
| **II** · [Does the link-positivity violation survive the continuum limit?](./Continuum_Test.pdf) · [Download PDF](https://raw.githubusercontent.com/lukkiiii/research/main/Continuum_Test.pdf) | What happens to the same comparison as the spacing decreases? | The fixed-distance response approaches a positive value in the ordered limit studied. Tests that move toward the reflection boundary can still fail. |

[**Cite the papers**](./citation.bib) · [**Discuss the derivation**](https://github.com/lukkiiii/research/issues)

## How the two results fit together

Reflection positivity is a condition used to reconstruct a quantum theory with nonnegative state norms from Euclidean correlations. Imagine comparing a field history with the reflection of another. The cross comparison cannot exceed the geometric mean of the two self comparisons if the kernel is positive semidefinite.

Write $L(x,w)$ for the kernel obtained by varying a spatial link angle on each half and integrating over links crossing the two time boundaries. For a smooth kernel with $L(0,0)>0$, a necessary condition is

$$
H=\left.\frac{\partial^2}{\partial x\,\partial w}\log |L(x,w)|\right|_{(0,0)}\geq 0.
$$

A negative value rules out positivity for that kernel. A positive value passes this particular test. Other choices of field histories can still fail.

### The comparison at fixed physical distance

Paper II keeps the spatial side length at one, the time period at three and the separation at 1.5. It uses spacing $1/N$ and lattice mass $1/N$. These selected rows from page 1 show the response for an SU(2) doublet per unit of total squared charge.

| Spatial sites per side | Spacetime sites | Response $H$ | Sign test |
| ---: | ---: | ---: | :--- |
| 2 | 48 | −0.000851164 | Fails |
| 6 | 3,888 | +0.000059432 | Passes |
| 18 | 314,928 | +0.000021676 | Passes |
| 98 | 276,710,448 | +0.000018751 | Passes |
| Continuum | — | +0.000018654 | Passes |

The finest direct sum differs from the separately calculated continuum value by about **0.52%**. Translation symmetry reduces the computation to momentum sums. The site counts give the size of the represented lattice. The calculation does not sample that many independently fluctuating gauge fields.

**Why distance matters.** A pulse kept a few lattice steps from the reflection boundary gets physically closer to it every time the spacing shrinks. In Paper II, a signed combination of three such pulses still gives a negative result on the finest grid. A persistent violation at a fixed physical distance would have a different implication.

## Scope and verification

- **Paper I** reports agreement within $1.31\times10^{-9}$ between two determinant calculations in 24 comparisons. All 12 Wilson controls gave the opposite sign. The argument extending the violation to sufficiently large finite $\beta$ relies on integration over the crossing links. The paper gives no explicit threshold.
- **Paper II** takes the weak-coupling limit at fixed resolution with boundary fields pinned, removes the pinning, then refines the grid. It also tests stronger pulses, alternative temporal boundary conditions and expanding physical boxes. The Lean checks cover selected mathematical steps. The complete field-theory derivation remains open to review.
- **The open question** is whether a fixed, gauge-invariant observable retains a strictly negative response when the gauge fields fluctuate and the physical scales are matched across resolutions. Neither paper establishes a failure of continuum quantum theory or a new physical law.

## Independent review

The repository contains both five-page papers and their bibliographic entries. The code and data referenced in the papers belong to a separate computational archive.

Particularly useful checks include direct integration of the crossing links at a specified finite coupling, an independent derivation of the mixed response, and a test of the order of limits in Paper II. To [report a correction or replication](https://github.com/lukkiiii/research/issues/new), identify the paper, page and equation, then include the assumptions and a derivation or reproducible example.
