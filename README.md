# Terras density

[![lean.yml](https://github.com/BenFrohman/collatz-terras-density/actions/workflows/lean.yml/badge.svg?branch=main)](https://github.com/BenFrohman/collatz-terras-density/actions/workflows/lean.yml)

<!-- ZENODO-PROVENANCE-HEADER -->
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23629484.svg)](https://doi.org/10.5281/zenodo.23629484)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--7068--3718-brightgreen.svg)](https://orcid.org/0009-0006-7068-3718)

## Current official CI kernel certificate

[certificates/kernel-certificate-run47107336173-65c515a3/](certificates/kernel-certificate-run47107336173-65c515a3/) holds the unmodified CI artifact from [run 47107336173](https://github.com/BenFrohman/collatz-terras-density/actions/runs/47107336173) on commit `65c515a3` (main), whose Lean sources match this branch. Quoted from its files:
- `lean-toolchain: leanprover/lean4:v4.34.0`
- `Build completed successfully (8 jobs).`
- `RESULT: 0 hits`
- `AUDIT PASS: 17 theorems in 5 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- `RESULT: 6 of 6 modules replayed through the kernel, 0 failures`

The earlier certificate files in `certificates/` (run 43937911835) are kept unchanged as history.

## Kernel certificate

[certificates/CERTIFICATE.md](certificates/CERTIFICATE.md): commit `7ebcb33`, `leanprover/lean4:v4.34.0`. `lake build` passes; the sorry/axiom scan finds 0 hits; **17 theorems depend only on `propext`, `Classical.choice`, `Quot.sound`**; 6 of 6 modules replayed through the kernel, 0 failures ([CI run](https://github.com/BenFrohman/collatz-terras-density/actions/runs/43937911835)).

> **Author:** Benjamin Stanley Frohman ([ORCID: 0009-0006-7068-3718](https://orcid.org/0009-0006-7068-3718))  
> **Origin Provenance:** `2026-10-04 15:45:31 CDT (Git Initial Commit)`  
> **Zenodo Archive & DOI:** [`10.5281/zenodo.23629484`](https://doi.org/10.5281/zenodo.23629484) ([Zenodo Record `23629484`](https://zenodo.org/records/23629484))  
> **Primary Manuscript PDF:** [`Frohman_Collatz_Terras_Density_Lean4_2026.pdf`](./Frohman_Collatz_Terras_Density_Lean4_2026.pdf)  
> **Copyright & License:** Copyright (c) 2026 Benjamin Stanley Frohman. Licensed under the Apache License, Version 2.0 ([`LICENSE`](./LICENSE), [`NOTICE`](./NOTICE)).
<!-- /ZENODO-PROVENANCE-HEADER -->


Copyright (c) 2026 Benjamin Stanley Frohman.

This repository contains one equation: finite stopping time has density one.

`FiniteStoppingTime n` is `exists k, iter k n < n`.

`binomial_tail` counts bad parity words. It does not say every positive integer reaches 1.

The covering claim is not proved here; it lives in `collatz-covering-claim`. It appears only as the named hypothesis `RemainingLemma` (open; equivalent to Collatz), taken as an explicit argument by `covering_from_assumption` and `density_from_assumption`.

`lake build` is clean: 0 `sorry`, no custom axioms, and all 27 theorems depend only on `propext`, `Classical.choice`, `Quot.sound`.

## License

Copyright (c) 2026 Benjamin Stanley Frohman. Licensed under the Apache License, Version 2.0 (see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)).

## Zenodo archive

- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23629483.svg)](https://doi.org/10.5281/zenodo.23629483) Finite-Prefix Terras Parity-Vector Stopping-Time Density Bounds in Lean 4 — all versions: [10.5281/zenodo.23629483](https://doi.org/10.5281/zenodo.23629483); latest version: [10.5281/zenodo.23629484](https://doi.org/10.5281/zenodo.23629484)
- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23867504.svg)](https://doi.org/10.5281/zenodo.23867504) Finite-Prefix Terras Parity-Vector Stopping-Time Density Bounds in Lean 4 — all versions: [10.5281/zenodo.23867504](https://doi.org/10.5281/zenodo.23867504); latest version: [10.5281/zenodo.23905277](https://doi.org/10.5281/zenodo.23905277)

## Citation

Cite this work with [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this repository" button). Zenodo DOI: [10.5281/zenodo.23629484](https://doi.org/10.5281/zenodo.23629484).
