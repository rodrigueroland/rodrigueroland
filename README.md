# Rodrigue ROLAND

[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--1319--7083-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0007-1319-7083)

Computational combinatorics, Boolean tensor networks, SAT & Lean 4 formal verification.

## Publications & Verified Computational Results

| Work | Summary | Direct Links |
| :--- | :--- | :--- |
| **Paper 1** *(Dec 2026)* | *Oriented Point Symmetries, Block-Permutation Zippers, and the Reflection-Symmetry Gap in Van der Waerden Numbers $W(r, 3)$* — Complete classification of all 17 conjugacy classes ($S_2..S_5$), universal $S_5$ zipper impossibility at $N = 171$, 34 SAT witnesses & 37 `drat-trim` proofs | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25171798.svg)](https://doi.org/10.5281/zenodo.25171798)<br>[Repository](https://github.com/rodrigueroland/vdw-oriented-symmetries-and-zippers) · [PDF (v1.0.1)](https://github.com/rodrigueroland/vdw-oriented-symmetries-and-zippers/releases/tag/v1.0.1) |
| **Paper 2** *(Dec 2026)* | *New Exact Off-Diagonal Values and Formally Verified Lower Bounds for Van der Waerden Numbers* — 3 new exact values (OEIS `A217008`: `56, 58`; `w(6; 2^3, 3, 3, 4) = 67`), 2 diagonal $k=4$ records (`W(7,4) >= 10,890`, `W(9,4) >= 32,239`), and 7 consecutive Lean 4 `decide +kernel` records `w(2; 3, 31..37)` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25171800.svg)](https://doi.org/10.5281/zenodo.25171800)<br>[Repository](https://github.com/rodrigueroland/vdw-exact-values-and-lower-bounds) · [PDF (v1.0.1)](https://github.com/rodrigueroland/vdw-exact-values-and-lower-bounds/releases/tag/v1.0.1) |
| **Paper 3** *(Nov 2026)* | *Cauchy-Hermite Boolean tensor contraction: precision loss, dense factor bases and residual costs* — 45 core mathematical statements mechanically verified in pure Lean 4.36.0 (zero `sorry`, zero custom axioms) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24614957.svg)](https://doi.org/10.5281/zenodo.24614957)<br>[Repository](https://github.com/rodrigueroland/cauchy-hermite-contraction) |
| **Palomar Registry (Lean 4)** | Kernel-verified Lean 4 (`decide +kernel`, zero `sorry`) proofs for 7 consecutive new bounds `w(2; 3, t)` (`31 <= t <= 37`, `+29` cumulative gain, including `w(2; 3, 33) > 1088`) | [Repository](https://github.com/rodrigueroland/palomar-vdw-w3-31-to-37) |
| **Leaps in Bounds** | Verified lower-bound witnesses for `W(7, 4) >= 10,890` (`+24`) and `W(9, 4) >= 32,239` (`+106`) | [PR #510](https://github.com/daniel-munro/leaps-in-bounds/pull/510) |