# Master's thesis: gravitational particle production

Mathematica calculations developed during my Master's thesis on particle production induced by gravitational inhomogeneities.

This repository focuses on the production of massive vector particles by tensor metric perturbations generated during a first-order phase transition. It connects the analytical production kernels to a model of the gravitational source and estimates the resulting present-day dark-matter abundance.

## Phase-transition calculation

The notebook [Vector DM PhaseTransition.nb](Vector%20DM%20PhaseTransition.nb) contains:

- The massive-vector production kernels and their analytical consistency checks.
- A source-correlation template for bubble collisions during a first-order phase transition.
- Numerical integration over the allowed frequency and momentum region.
- The conversion of the particle yield into a present-day relic abundance.
- Abundance plots, parameter contours, and gravitational-wave spectra.

The source model follows [arXiv:0901.1661](https://arxiv.org/abs/0901.1661). The application is closely related to the connection between gravitational particle production and gravitational-wave sources discussed by Redi and Tesi in [arXiv:2606.28297](https://arxiv.org/abs/2606.28297), here studied for massive vector particles.

## Related repositories

The thesis work has developed into two dedicated repositories:

- [S-matrix-particle-production](https://github.com/stefanobartolomei/S-matrix-particle-production): calculations of Bogoliubov coefficients, selection rules, and production kernels for massive and massless fields of various spins. These notebooks reproduce the corresponding analytical results and plots originally included in this repository.
- [Preheating-particle-production](https://github.com/stefanobartolomei/Preheating-particle-production): ongoing numerical work on spectator-field dynamics, resonant particle production, and gravitational-wave generation during preheating.

The original thesis notebook [PREHEATING AND GW.nb](PREHEATING%20AND%20GW.nb) remains available here while the preheating code is prepared for the dedicated repository.

## Requirements and use

The phase-transition notebook uses Wolfram Mathematica and [FeynCalc](https://feyncalc.github.io/).

Load FeynCalc, then evaluate the notebook's definitions and analytical kernel calculations before running the numerical abundance sections. Physical parameters and numerical settings are specified within the notebook.

## References

- R. Garani, M. Redi, and A. Tesi, *Particle production from inhomogeneities: general metric perturbations*. [arXiv:2502.12249](https://arxiv.org/abs/2502.12249).
- M. Redi and A. Tesi, *Particle Production from Inhomogeneities: the off-shell side of gravitational waves*. [arXiv:2606.28297](https://arxiv.org/abs/2606.28297).
- C. Caprini, R. Durrer, T. Konstandin, and G. Servant, *General Properties of the Gravitational Wave Spectrum from Phase Transitions*. [arXiv:0901.1661](https://arxiv.org/abs/0901.1661).

### Software

- Wolfram Research, Inc., *Mathematica*, Version 15.0,
  Champaign, IL (2026).
  [Website](https://www.wolfram.com/mathematica/).

- V. Shtabovenko, R. Mertig, and F. Orellana,
  *FeynCalc 10: Do multiloop integrals dream of computer codes?*,
  Comput. Phys. Commun. **306** (2025) 109357.
  [arXiv:2312.14089](https://arxiv.org/abs/2312.14089)
