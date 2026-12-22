# 3D Crystallization Proved for Steep Lennard-Jones Potentials; Pressure Flips Hexagonal Crystals to Cubic

Lean 4 formalization of the main theorems of the paper with this title by Dave Goel ([doi:10.5281/zenodo.25432981](https://doi.org/10.5281/zenodo.25432981)).

Identical particles in three dimensions interact by the pair potential $`r^{-bs} - b\,r^{-s}`$ with $`b > 1`$ fixed and $`s`$ large. The theorems determine all periodic configurations of minimal enthalpy per particle at every pressure $`p \ge 0`$. Below one positive pressure this is a relaxed hexagonal close packing, above it the face-centered cubic lattice, and at it both. All competitors are allowed: every period, every number of particles per cell, no symmetry.

The proofs use ten published theorems of other authors as hypotheses. They are named below. No argument of the paper itself is assumed.

## What is compared

`lean/RegistryChallenge.lean` has the definitions and six theorems. It imports Mathlib only. The library in `lean/Crystal/` proves the theorems, and `lean/RegistrySolution.lean` collects them.

1. **Pressure phase diagram** (Theorem 1.1): `theorem_1_1`. For each $`b > 1`$ and all large $`s`$ there is a pressure $`p_* > 0`$ such that the minimizers are exactly the relaxed HCP crystal for $`0 \le p < p_*`$, both crystals at $`p_*`$, and the FCC lattice for $`p > p_*`$. FCC has the smaller volume at $`p_*`$. The axial ratio of HCP increases with the pressure and is ideal at one pressure $`p_{\mathrm{ax}} \in (0, p_*)`$. The leading asymptotics of $`p_*`$, of the volume jump and of $`p_{\mathrm{ax}}/p_*`$ as $`s \to \infty`$ are included, and so is a positive cost for each contact between the two structures at $`p_*`$.
2. **Unrestricted clusters** (Theorem 1.2): `theorem_1_2`. For the same crystals, the minimal energy of $`n`$ particles in space is, for all large $`n`$, $`n\,h(0)`$ plus a surface term between two positive multiples of $`n^{2/3}`$. In cubes with volume $`w`$ per particle the minimal energy per particle tends to $`\sup_{p \ge 0} (h(p) - p w)`$. In every asymptotically minimizing sequence most particles see a winning crystal, and at coexistence the two fractions obey the lever rule.
3. **Repulsion** (Theorem 1.3): `theorem_1_3_gaussian`, `theorem_1_3_power`, `theorem_1_3_riesz`. FCC is the unique periodic energy minimizer at fixed density for $`e^{-\alpha r^2}`$ at low density and for $`r^{-k}`$ with large $`k`$ at every density, and its energy per particle is the limit of the minimal energies per particle in cubes. For large $`k`$ the third theorem gives the constant in the asymptotics of the minimal Riesz energy on compact three-dimensional rectifiable sets with positive finite three-dimensional measure.
4. **The quantitative inequality** (Theorem 6.1): `theorem_6_1`. For all large $`s`$, after the removal of some points, every periodic set splits into regular and exceptional points. The excess enthalpy pays for the removed and the exceptional points, for the strain and for the contacts between different structures, and the volume of the same splitting satisfies the bound of Proposition 5.1.

## The hypotheses

- `ScoreFacts`: seven facts about the packing score from T. C. Hales, *A proof of the Kepler conjecture*, Ann. of Math. 162 (2005): Theorems 1.7 and 1.9, Lemmas 3.28, 5.9, 5.17 and 6.12, and the first sentence of Theorem 6.4.
- `ContactFacts`: Hales's theorem on packings in which every ball touches twelve others (arXiv:1209.6043, Theorem 1), and the kissing number in dimension three (Schütte and van der Waerden, 1953).
- `RieszTransfer`, for `theorem_1_3_riesz` only: Borodachov, Hardin and Saff, Trans. Amer. Math. Soc. 360 (2008), Theorem 1, equation (11).

The score is defined as in the source, for actual packings. The guide lists three places where we correct a misprint of the source.

The threshold for $`s`$ depends on $`b`$, in Theorem 6.1 also on the constant $`K_0`$ of the volume bound, and is not computed. In particular the theorems do not cover the usual 12-6 potential.

The guide in the [`lean` folder](lean/README.md) explains the definitions, the structure of the proofs and where they differ from the paper.

## Check it

```bash
cd lean
./scripts/check.sh
```

Copyright (C) Dave Goel 2026–now. Licensed under the Apache License 2.0; see `LICENSE`.
