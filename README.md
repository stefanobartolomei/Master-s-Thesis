# Master's thesis: Particle Production From Gravitational Inhomogeneities via the S-Matrix Formalism: Theory and Applications to Phase Transitions and Preheating

Research code developed during my Master's thesis on particle production
induced by gravitational inhomogeneities, together with links to its
subsequent development.

## Main repositories

The main analytical and numerical calculations are maintained in two
dedicated repositories:

- **[S-matrix-particle-production](https://github.com/stefanobartolomei/S-matrix-particle-production)**  
  Analytical calculations of gravitational particle production using
  the S-matrix formalism. Includes Bogoliubov coefficients, symmetry
  selection rules, and production kernels for massive and massless
  fields of various spins.

- **[Preheating-particle-production](https://github.com/stefanobartolomei/Preheating-particle-production)**  
  Numerical investigations of post-inflationary preheating, including
  spectator-field dynamics, resonant particle production, backreaction
  estimates, gravitational-wave generation, and gravitational-source
  spectra.

These repositories contain the updated implementations and further
developments of the corresponding thesis calculations. Start there
for the analytical formalism and preheating applications.

## Calculations retained here

This repository retains complementary thesis calculations and original
notebooks:

| Notebook | Contents |
|---|---|
| `Vector DM PhaseTransition.nb` | Application of massive-vector production kernels to tensor metric perturbations sourced by a first-order phase transition, including estimates of the resulting dark-matter abundance. |
| `PREHEATING AND GW.nb` | Original thesis notebook on preheating and gravitational waves. See the dedicated preheating repository for the updated calculations. |

### Vector dark matter from a phase transition

The phase-transition notebook combines the massive-vector production
kernels with a model of the gravitational source. It includes analytical
consistency checks, numerical integrations, relic-abundance estimates,
parameter contours, and gravitational-wave spectra.

The source model follows
[Caprini et al., arXiv:0901.1661](https://arxiv.org/abs/0901.1661).
The application is closely related to the gravitational particle-production
mechanism discussed by
[Redi and Tesi, arXiv:2606.28297](https://arxiv.org/abs/2606.28297),
here investigated for massive vector particles.

## Requirements and use

The notebooks require Wolfram Mathematica. The phase-transition
calculation also uses [FeynCalc](https://feyncalc.github.io/).

Evaluate the initialization cells and analytical definitions before
running the numerical sections. Review the physical parameters,
integration limits, and numerical settings within each notebook.

Execution instructions for the updated analytical and preheating
calculations are provided in their respective repositories.

## References

### Gravitational particle production

- R. Garani, M. Redi, and A. Tesi,
  *Particle production from inhomogeneities: general metric perturbations*.
  [arXiv:2502.12249](https://arxiv.org/abs/2502.12249).

- M. Redi and A. Tesi,
  *Particle Production from Inhomogeneities: the off-shell side of
  gravitational waves*.
  [arXiv:2606.28297](https://arxiv.org/abs/2606.28297).

### Gravitational waves from phase transitions

- C. Caprini, R. Durrer, T. Konstandin, and G. Servant,
  *General Properties of the Gravitational Wave Spectrum from
  Phase Transitions*.
  [arXiv:0901.1661](https://arxiv.org/abs/0901.1661).

References specific to the analytical formalism and preheating
calculations are also collected in the corresponding dedicated
repositories.

### Software

- Wolfram Research, Inc., *Mathematica*, Version 15.0,
  Champaign, IL (2026).
  [Website](https://www.wolfram.com/mathematica/).

- V. Shtabovenko, R. Mertig, and F. Orellana,
  *FeynCalc 10: Do multiloop integrals dream of computer codes?*
  [arXiv:2312.14089](https://arxiv.org/abs/2312.14089).
  [Website](https://feyncalc.github.io/).
