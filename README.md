# Lean 4 Formalization: Global Controllability of the Navier--Stokes Equations with No-Slip Walls

This repository contains the ongoing Lean 4 formalization accompanying the paper:

> **Feizheng Huang, Zhaobo Liu, and Yuesheng Zhuo**,
> *Global controllability of the Navier--Stokes equations with no-slip walls*.

> **Download**: The complete self-contained source tree (1,483 verified Lean 4 files and checksums) is published as a release archive (`noslip-ns-lean-v0.1.0.zip` and `SHA256SUMS.txt`) under [Releases](https://github.com/liuzhaobo-site/noslip-ns-lean/releases/tag/v0.1.0).

## Current Status

This release publishes the currently verified portion of the formalization (**1,483 Lean 4 files**: root module `NoSlip.lean` plus **1,482** compiled modules under `NoSlip/`, totaling **120,589** lines of Lean code and **7,046** proved theorems and lemmas). Every module included in this repository compiles without `sorry`, `admit`, custom axioms, `unsafe`, or `native_decide`, depending only on Mathlib (`v4.35.0`) and Lean 4 (`v4.35.0`).

At the current stage:

- **Closed manuscript results**:
  - **Proposition 8** (Approximation of the drift, Section 4.1): `NoSlip.Final.approximation_of_drift` in `NoSlip/Final/Drift.lean` (569-module dependency closure, kernel-replayed).
  - **Lemma 10** (Support from real exponentials, Section 4.2): `NoSlip.Analysis.B.support_from_real_exponentials` and `NoSlip.Analysis.B.support_real_order` in `NoSlip/B/SupportTheorem.lean` (28-module dependency closure).
- **Verified analytical infrastructure**: modular libraries covering linear/nonlinear Stokes estimates, Carleman/duality and local continuation machinery, Fourier/Laplace distribution support estimates, boundary-layer and wall-trace bounds, domain extension and kinematic trace spaces, and Galerkin/Leray--Hopf energy infrastructure.
- **In progress**: assembly of the remaining numbered theorems (interior trajectory joining, boundary patch controllability, finite-energy weak data, and the three-dimensional single-direction force in Section 8) is ongoing and will be added in subsequent updates.

## Repository Layout

| Path | Modules | Role |
|---|---:|---|
| `NoSlip.lean` | 1 | Default Lake target importing the core verified library (481-module closure) |
| `NoSlip/Core/` | 6 | Shared base definitions and notation |
| `NoSlip/A/` | 316 | Linear Stokes semigroup, duality, regularity, and continuation |
| `NoSlip/B/` | 219 | Fourier/Laplace jets, distribution support (`SupportTheorem`), and wall-trace synthesis |
| `NoSlip/C/` | 70 | Spectral projections, quadratic absorption, and rapid-oscillation barriers |
| `NoSlip/D/` | 183 | Domain geometry, boundary charts, kinematic trace lifting, and rectangle geometry |
| `NoSlip/NS/` | 30 | Navier--Stokes operator interfaces, reduction, and boundary-time glue |
| `NoSlip/Leray/` | 573 | Weak/Leray--Hopf energy and compactness infrastructure |
| `NoSlip/Final/` | 85 | High-level integration targets (`Drift`, `Neumann`, `TimeProjection`, `LocalAnalysis`, `OrbitIntegration`, `ProjectionIntegration`, `Irregular`, and `Energy/*`) |

## Building and Verification

### Prerequisites

- [elan](https://lean-lang.org/install/) (automatically installs the pinned toolchain `leanprover/lean4:v4.35.0` from `lean-toolchain`).

### Build Commands

Unpack `noslip-ns-lean-v0.1.0.zip` from [Releases](https://github.com/liuzhaobo-site/noslip-ns-lean/releases/tag/v0.1.0), enter the `noslip-ns-lean/` directory, fetch the pinned Mathlib cache, and build the default target or specific closed results:

```bash
unzip noslip-ns-lean-v0.1.0.zip
cd noslip-ns-lean
lake exe cache get
lake build NoSlip
```

To build the closed manuscript results and key verified integration modules directly:

```bash
lake build NoSlip.B.SupportTheorem
lake build NoSlip.Final.Drift
lake build NoSlip.Final.TimeProjection
lake build NoSlip.Final.Neumann
lake build NoSlip.Final.OrbitIntegration
lake build NoSlip.Final.ProjectionIntegration
lake build NoSlip.Final.LocalAnalysis
lake build NoSlip.Final.Irregular
```

## License

This repository is licensed under the Apache License 2.0. See [LICENSE](LICENSE).
