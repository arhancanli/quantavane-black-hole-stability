# Scalar-type mode stability of static vacuum black holes with a cosmological constant in every dimension

**Arhan Canli** (Quantavane). Preprint, version 1.3, 24 December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed.

Kodama and Ishibashi reduced the linear perturbations of static black holes in D dimensions to master equations. For perturbations of scalar type with a cosmological constant Λ, Table I of their review ([arXiv:1103.6148](https://arxiv.org/abs/1103.6148)) has question marks for D ≥ 5 (anti-de Sitter) and D ≥ 7 (de Sitter). The paper gives explicit deformations of the potential that are positive for every mass and every D ≥ 4. For Λ < 0 such potentials were known before in D = 4, and in D ≥ 5 for certain ranges of small masses (Chruściel, Delay and Klinger, 2017).

## Results
D = n + 2, metric function f = K − λr² − 2M/r^(n−1), K = 1, 0, −1; k² is the eigenvalue of the mode on the horizon space.

**Theorem 1.** Let λ < 0 and k² > max(nK, 0), or λ = 0, K = 1 and k² > n, or λ > 0, K = 1 and k² ≥ 2(n+1). Then no scalar-type mode that is regular at the future horizons grows exponentially, and every static one is a change of coordinates. At infinity the metric of the conformal boundary is kept fixed for λ < 0; for λ = 0 growing modes are asked to be bounded and static ones to decay. The operator of the master equation is positive with this boundary condition.

**Theorem 2.** The boundary condition that fixes the metric at infinity for λ < 0, in terms of the master variable. For D = 4 it is a Robin condition (known before), for D ≥ 5 the Friedrichs extension.

**Theorem 4.** For λ > 0 and non-round Einstein horizons, scalar modes with k² slightly above n grow. The statement is empty for n = 3. An example is S³ × S² with r_c/r_h = 3/2.

**Theorem 5.** Charged holes with λ = 0: one closed deformation for all D, all real l > 1 and all charges up to extremality.

With the older results for tensor and vector modes: a neutral static black hole with round, flat or hyperbolic horizon has no growing gravitational mode in any D ≥ 4, with the conditions at infinity of Theorem 1. For Λ > 0 this is for round horizons only (Theorem 4).

## Limits
- Single modes of the linearised equations. No decay rate, no bound for sums of infinitely many modes, no non-linear statement.
- Not covered: rotating holes; charge together with a cosmological constant (for Λ > 0 and D ≥ 7 some charged holes are unstable by numerical work); boundary conditions that move the metric at infinity.
- For non-round Einstein horizons with Λ > 0 the range n < k² < 2(n+1) is partly unstable and partly open. Tensor modes on non-round horizons are a separate question.

## Credits
- Kodama and Ishibashi: the master equations, the method of S-deformation, tensor and vector modes, Λ = 0, D = 4, de Sitter D ≤ 6, charged D = 4 and 5.
- E. Vitchev ([doi:10.5281/zenodo.24478146](https://doi.org/10.5281/zenodo.24478146), November 2026): charged holes with Λ = 0 in D = 6 to 11 and the closed zero-energy solution at extremality in every D ≥ 4.
- H. Kodama ([arXiv:hep-th/0403239](https://arxiv.org/abs/hep-th/0403239), 2004): for horizons of constant curvature, every D ≥ 4 and every Λ, the only regular stationary perturbations that fall off at infinity (for Λ ≤ 0) are changes of the parameters and rotation. This contains the static part of Theorem 1 for these horizons.
- T. Newton ([doi:10.5281/zenodo.22726915](https://doi.org/10.5281/zenodo.22726915), September 2026): the same static equation as Kodama, for spherical holes with Λ < 0, used for the response to sources.
- P. T. Chruściel, E. Delay and P. Klinger ([arXiv:1710.07597](https://arxiv.org/abs/1710.07597), 2017): for Λ < 0, positive deformed potentials for the scalar equation: in D = 4 for all masses with the deformation of Kodama and Ishibashi, and in D ≥ 5, new there, for ranges of small masses (flat horizons; spherical ones in D = 6 and 7; hyperbolic ones if the first eigenvalue of the horizon is large enough). Their question is whether the Riemannian form of the black hole metric is non-degenerate; as they note, this excludes only modes with certain frequencies and does not imply linear stability.
- M. T. Anderson, P. T. Chruściel and E. Delay ([arXiv:gr-qc/0401081](https://arxiv.org/abs/gr-qc/0401081), 2004): the same non-degeneracy for compact hyperbolic horizons, for a range of masses that contains all negative ones. P. Klinger ([arXiv:1806.05023](https://arxiv.org/abs/1806.05023), 2018): the solutions that are not described by the master equations.
- E. Delay ([arXiv:2611.30754](https://arxiv.org/abs/2611.30754), 23 November 2026): no static scalar mode for large holes in D = 9 with Λ < 0 and any compact Einstein horizon with K = 1, and for the flat horizon in D = 9.
- Birmingham and Mokhtari: the massless hyperbolic hole. Graf and Holzegel: linear stability for D = 4, Λ < 0, spherical horizon. Michalogiorgakis and Pufu: the boundary condition for D = 4.
- Konoplya and Zhidenko; Morgan, Cardoso, Miranda, Molina and Zanchin; Kimura: numerical results.

What we have not found in earlier work: a proof of Theorem 1 for all masses with Λ < 0 and D ≥ 5 (for static modes and horizons of constant curvature it is Kodama's theorem of 2004), a proof of it for Λ > 0 and D ≥ 7, and one of Theorem 5 for D ≥ 12. Section 1.5 of the paper lists where we looked and where we did not.

## Versions
- **1.3** (24 December 2026): wording only; no statement, proof, number or program is changed.
- **1.2** (24 December 2026): Kodama's theorem of 2004 on static modes is credited. Versions 1.0 and 1.1 did not mention it. The theorems, the proofs and the programs are unchanged.
- **1.1** (24 December 2026): the earlier work in Riemannian geometry (Anderson, Chruściel and Delay; Chruściel, Delay and Klinger; Klinger; Delay) is credited, and the sentences on earlier proofs are corrected. The theorems, the proofs and the programs are unchanged.
- **1.0** (24 December 2026): first version.

## Programs
Details are in `programs/README.txt`. Exact rational arithmetic, Python without other packages, a few seconds or less each. The proofs do not depend on them.

| Program | What it does |
|---|---|
| `check_einstein.py` | the metric built from the master variable solves the linearised Einstein equations, computed from the full metric, n = 2 to 10 |
| `check_identities.py` | the algebraic identities and polynomial inequalities, symbolic in all parameters |
| `check_direct.py` | the sign of the deformed potential from the printed formula of Kodama and Ishibashi, separate code |
| `check_boundary.py` | the formulas between metric and master variable, and the inversion formula |
| `check_charged_flat.py` | charged holes without cosmological constant |
| `check_instability.py` | examples of growing modes |
| `check_static.py` | static modes and Kodama's static equation |

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs have not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proofs, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
