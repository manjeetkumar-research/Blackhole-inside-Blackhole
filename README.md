# Nested Mini Black Hole Initial-Data Candidates Inside a Schwarzschild Interior via Hybrid Pair-Plasma Collapse

**Author:** Manjeet Kumar (Independent Researcher)  
**Preprint (v1.1, December 10, 2026):** [https://doi.org/10.5281/zenodo.25041707](https://doi.org/10.5281/zenodo.25041707)  
**Previous version (v1.0):** [https://doi.org/10.5281/zenodo.25016559](https://doi.org/10.5281/zenodo.25016559)

## Overview

This repository accompanies the preprint studying whether the converging background extrinsic curvature inside a Schwarzschild black hole can assist colliding electromagnetic pulses in forming localized Future-MOTS initial-data candidates (via a hybrid electromagnetic-QED pair-plasma collapse channel), contrasted against a pure-light Kugelblitz baseline near the event horizon.

Full 3+1 nonlinear dynamical evolution, pre-overlap shockwave data, and the global trajectory/fate of the marginally outer trapped tube (MOTT) remain open numerical-relativity problems outside the scope of this initial-data study.

## Repository Contents

- `Nested_Mini_BH_Paper.pdf` — Full preprint manuscript (v1.1).
- `code_and_scripts.zip` — Archived source bundle from Zenodo, containing scripts for:
  - `schwarzschild_pol_transport.py` — 4D Painleve-Gullstrand null-geodesic and parallel-transport integration
  - `validate_1d3v_schwinger.py` — Custom 1D3V vacuum Schwinger-PIC validation
  - `smilei_twisted_2d.py` / `smilei_twisted_2d_hires.py` — 2D3V Smilei 5.1 input scripts (16 and 32 cells/lambda_0)
  - `hybrid_mots_2d_exact.py` — Axisymmetric PG-CTT Lichnerowicz PDE and Future-MOTS continuation solver
  - `verify_referee_fixes.py` — Hawking mass, momentum-constraint residual, and continuation checks
  - `generate_prd_figures.py` — Script used to generate the paper figures

## Software Dependencies

- Python 3 with NumPy and SciPy
- [Smilei 5.1](https://smileipic.github.io/Smilei/) (open-source PIC code, for the 2D3V QED-PIC simulations)

## Citation

> Kumar, M. (2026). *Nested Mini Black Hole Initial-Data Candidates Inside a Schwarzschild Interior via Hybrid Pair-Plasma Collapse* (Version 1.1). Zenodo. https://doi.org/10.5281/zenodo.25041707

## Feedback and Contact

If you spot an error, want to discuss the physics or numerical checks, or have suggestions for future revisions:

- **Email:** manjeetkumar.research [at] gmail [dot] com
- **GitHub Issues:** Open an issue in this repository for code questions or bug reports.

## License

Licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license, matching the Zenodo record.
