# Particle production from gravitational inhomogeneities

## Abstract

This repository collects the Mathematica notebooks developed during my Master's thesis on particle production induced by gravitational inhomogeneities and its applications to early-Universe cosmology. The analytical calculations combine the S-matrix formalism of quantum field theory around Minkowski spacetime with linearized gravity, treating metric perturbations as external sources. They relate Bogoliubov coefficients to vacuum-to-two-particle amplitudes and derive particle-production kernels for massive and massless fields of various spins. An independent calculation using the effective field method provides consistency checks of these results.

The phenomenological applications explore particle production from tensor metric perturbations generated during first-order phase transitions and preheating. In particular, the phase-transition study estimates the present-day relic abundance of massive vector particles and investigates whether they can account for dark matter.

## Relationship to S-matrix-particle-production

The focused repository [S-matrix-particle-production](https://github.com/stefanobartolomei/S-matrix-particle-production) grew out of the analytical part of this thesis project. It presents the S-matrix calculations, symmetry-based selection rules, production kernels, and their consistency checks. Readers interested primarily in the formalism can start with its [README](https://github.com/stefanobartolomei/S-matrix-particle-production#readme).

This repository retains the broader thesis context, including the cosmological applications. Several folders and notebooks share names because of their common origin; their contents can differ between repositories. In particular, the thesis version of **`spin-1 massive TT.nb` includes the numerical phase-transition abundance calculation**, beyond the kernel calculations and plots retained in the S-matrix repository.

## Repository contents

| Folder or notebook | Contents |
| --- | --- |
| [spin-J field massless](https://github.com/stefanobartolomei/Master-s-Thesis/tree/main/spin-J%20field%20massless) | Bogoliubov coefficients and production kernels for massless fields of various spins, calculated using the S-matrix formalism. |
| [spin-J field massive](https://github.com/stefanobartolomei/Master-s-Thesis/tree/main/spin-J%20field%20massive) | Corresponding calculations for massive fields, with gravitational sources parametrized in Newtonian gauge. |
| [spin-J field TT](https://github.com/stefanobartolomei/Master-s-Thesis/tree/main/spin-J%20field%20TT) | Independent derivations of the production kernels using the effective field method and stress-energy tensor correlators. The massive-vector notebook also contains the phase-transition application described below. |
| [Definitions and properties](https://github.com/stefanobartolomei/Master-s-Thesis/tree/main/Definitions%20and%20properties) | Definitions and conventions for spinors, polarization vectors, and polarization tensors, together with checks of the identities used in the calculations. |
| [PREHEATING AND GW.nb](https://github.com/stefanobartolomei/Master-s-Thesis/blob/main/PREHEATING%20AND%20GW.nb) | Spectator-field dynamics, particle production, tensor perturbations, and their application to gravitational particle production during preheating. |

## Massive vector dark matter from a first-order phase transition

The notebook [spin-1 massive TT.nb](https://github.com/stefanobartolomei/Master-s-Thesis/blob/main/spin-J%20field%20TT/spin-1%20massive%20TT.nb) connects the analytical production kernels to a phenomenological model of tensor perturbations sourced by bubble collisions. It implements a source-correlation template based on the bubble size, following Caprini, Durrer, Konstandin, and Servant ([arXiv:0901.1661](https://arxiv.org/abs/0901.1661)).

The notebook integrates the massive-vector production kernel against the source spectrum over the allowed frequency and momentum region, converts the result into a present-day relic abundance, and explores its dependence on the particle mass and phase-transition parameters. It also includes abundance plots, parameter contours, and gravitational-wave spectra.

This application is closely related to the connection between particle production, source correlators, and gravitational-wave emission discussed by Redi and Tesi in [Particle Production from Inhomogeneities: the off-shell side of gravitational waves](https://arxiv.org/abs/2606.28297). The phase-transition calculation here applies this physical framework to massive vector particles.

## Preheating and gravitational waves

The notebook [PREHEATING AND GW.nb](https://github.com/stefanobartolomei/Master-s-Thesis/blob/main/PREHEATING%20AND%20GW.nb) studies a quadratic inflaton potential,

$$V(\phi)=\frac{1}{2}m_\phi^2\phi^2,$$

with a scalar spectator field $\chi$ coupled through an interaction proportional to $g^2\phi^2\chi^2$. It studies the spectator mode functions and occupation numbers, evaluates tensor perturbations in time-like and on-shell configurations, and uses these results to estimate the relic abundance of conformal particles produced by the metric perturbations.

## Using the notebooks

Open the `.nb` files in Wolfram Mathematica. The symbolic field-theory calculations use [FeynCalc](https://feyncalc.github.io/); load it before evaluating the relevant cells. Review each notebook's definitions, parameter choices, and evaluation order before running its calculations.

## References

### Particle production from gravitational inhomogeneities

- R. Garani, M. Redi, and A. Tesi, *Particle production from inhomogeneities: general metric perturbations*, JHEP **08** (2025) 037. [arXiv:2502.12249](https://arxiv.org/abs/2502.12249).
- M. Redi and A. Tesi, *Particle Production from Inhomogeneities: the off-shell side of gravitational waves* (2026). [arXiv:2606.28297](https://arxiv.org/abs/2606.28297).

### Phase-transition source model

- C. Caprini, R. Durrer, T. Konstandin, and G. Servant, *General Properties of the Gravitational Wave Spectrum from Phase Transitions*, Phys. Rev. D **79** (2009) 083519. [arXiv:0901.1661](https://arxiv.org/abs/0901.1661).

### Software

- V. Shtabovenko, R. Mertig, and F. Orellana, *FeynCalc 10: Do multiloop integrals dream of computer codes?*, Comput. Phys. Commun. **306** (2025) 109357. [arXiv:2312.14089](https://arxiv.org/abs/2312.14089).
