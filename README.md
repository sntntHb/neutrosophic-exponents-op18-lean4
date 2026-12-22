# FORM-20223 — Complete Constructive Lean 4 Resolution of Open Problem 18

[![unsolved-science PR #5029](https://img.shields.io/badge/unsolved--science-PR%20%235029-blue)](https://github.com/Okidoki9903/unsolved-science/pull/5029) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542880.svg)](https://doi.org/10.5281/zenodo.25542880)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20223-informational.svg)](https://github.com/Okidoki9903/unsolved-science)

This directory contains a complete, standalone, pure Lean 4 (`v4.36.0`, `Init`-only) resolution and independent Python verification of **Open Problem 18** from:

> A. Alrida Basheer, Katy D. Ahmad, and Rozina Ali, *"On Some Open Problems About n-Cyclic Refined Neutrosophic Rings And Number Theory"*, *Journal of Neutrosophic and Fuzzy Systems* (JNFS), Vol. 3, No. 2, pp. 37–42 (2022), DOI `10.54216/jnfs.030204`.

**Open Problem 18 (p. 39):**
> "Find an algorithm to compute exponents in an $`n`$-cyclic refined neutrosophic field (especially the complex field case)."

## Contents

- `lean-toolchain`: pins `leanprover/lean4:v4.36.0`.
- `OpenProblem18.lean`: self-contained `Init`-only Lean 4 formalization of the complete resolution (universal splitting and binary exponentiation, spectral DFT diagonalization and orthogonal idempotents, closed-form natural/integer/complex/neutrosophic exponentiation, exact $`k`$-th roots characterization, sharp characteristic obstruction when $`\operatorname{char}(F) \mid n`$, and concrete complex subfield instance $`\mathbb{Q}(i) \subset \mathbb{C}`$).
- `verify_all.py`: portable Python 3 stdlib-only verification suite (source audit, live Lean 4 compilation and axiom audit, and independent algebraic/numerical tests).
- `REPORT.md`: full technical summary of theorems, algorithms, complexity, axiom audit, and verification results.

## Quick Verification

```bash
python verify_all.py
```

Expected output ends with `ALL CHECKS PASSED` (0 errors, 0 warnings, standard Lean 4 axioms only).

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542880](https://doi.org/10.5281/zenodo.25542880)
- **Concept DOI (all versions):** [10.5281/zenodo.25542879](https://doi.org/10.5281/zenodo.25542879)
- **Zenodo Record:** https://zenodo.org/record/25542880
