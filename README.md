# Lean 4 Formalization: Global Controllability of the Navier--Stokes Equations with No-Slip Walls

This repository contains the self-contained Lean 4 formalization accompanying the paper:

> **Feizheng Huang, Zhaobo Liu, and Yuesheng Zhuo**,
> *Global controllability of the Navier--Stokes equations with no-slip walls* (14 December 2026, 32 pages; manuscript PDF SHA-256: `8a3508476bd7022c8d78fd404b458ea1a1f12b9f5a2fc6d711a63bdc3d970809`).

> **Download**: The complete self-contained source tree (**3,974** Lean 4 files and checksums) is published as a release archive (`noslip-ns-lean-v1.0.0.zip` and `SHA256SUMS.txt`) under [Releases](https://github.com/liuzhaobo-site/noslip-ns-lean/releases/tag/v1.0.0).

Every numbered theorem, proposition, lemma, and corollary in the paper (**24 results: Theorem 1 through Proposition 24**, covering interior trajectory joining, three-dimensional single-direction force controllability, boundary patch controllability, the planar rectangle, and Appendices A and B) is proved without `sorry`, `admit`, custom axioms, `unsafe`, or `native_decide`. All exported declarations depend exclusively on the three standard Lean axioms (`propext`, `Classical.choice`, `Quot.sound`) and the pinned Mathlib release (`v4.35.0`).

## Correspondence with Paper Results

| Paper Reference | Formalized Result | Primary Lean Declaration | Source File |
|---|---|---|---|
| **Theorem 1** | Interior joining of free Leray--Hopf trajectories and strong tracking | `NoSlip.DuoA.F01.join` | `NoSlip/DuoA/JoiningStatements.lean` |
| **Theorem 2** | 3D single-direction force: global approximate and null controllability | `NoSlip.DuoMerge.Final24.theorem_two` | `NoSlip/DuoMerge/FinalConnections.lean` |
| **Theorem 3** | Global controllability to smooth trajectories via an open boundary patch | `NoSlip.DuoMerge.F03.teacher` | `NoSlip/DuoMerge/F03Teacher.lean` |
| **Theorem 4** | Interior null controllability with a smooth solenoidal background flow | `NoSlip.DuoA.F04.control` | `NoSlip/DuoA/F05.lean` |
| **Lemma 5** | Smooth local exact controllability and uniform small-data free bridge | `NoSlip.DuoA.F05.lemma_five` | `NoSlip/DuoA/LemmaFive.lean` |
| **Corollary 6** | Density of reachable terminal states in $\mathcal{V}(D)$ and $\mathcal{H}(D)$ | `NoSlip.DuoA.F06.density` | `NoSlip/DuoA/F06.lean` |
| **Lemma 7** | Short-time transport with wall heat-layer correction | `NoSlip.DuoA.F07.result` | `NoSlip/DuoA/DriftTransport.lean` |
| **Proposition 8** | Spatial drift approximation with small wall traces | `NoSlip.Final.approximation_of_drift` | `NoSlip/Final/Drift.lean` |
| **Proposition 9** | Unique continuation for closed skew-symmetric distributions | `NoSlip.Final.proposition_10` | `NoSlip/Continuation/Proposition10.lean` |
| **Lemma 10** | Support bound from real exponential estimates | `NoSlip.Analysis.B.support_real_order` | `NoSlip/B/SupportTheorem.lean` |
| **Proposition 11** | Quantitative comparison near a prescribed strong evolution | `NoSlip.DuoA.Compare.wall_pulse` | `NoSlip/DuoA/ComparePair.lean` |
| **Lemma 12** | Averaged uniform energy estimate | `NoSlip.DuoA.F12.closed` | `NoSlip/DuoA/CompareClosed.lean` |
| **Proposition 13** | Strong continuation through rapid oscillations | `NoSlip.DuoA.Compare.pulse_sup` | `NoSlip/DuoA/CompareWallBounds.lean` |
| **Proposition 14** | Uniform interior control estimates for strong data | `NoSlip.DuoA.F14.uniform` | `NoSlip/DuoA/F14.lean` |
| **Proposition 15** | Quantitative trajectory joining with uniform $C^m$ and $L^2$ bounds | `NoSlip.DuoA.F15.windows` | `NoSlip/DuoA/JoiningWindows.lean` |
| **Proposition 16** | $L^4$ terminal approximation by a single-direction force | `NoSlip.DuoB.F16.result` | `NoSlip/DuoB/F16.lean` |
| **Corollary 17** | Global null controllability from $\mathcal{H}(D)$ by a single-direction force | `NoSlip.DuoMerge.Final24.corollary_seventeen` | `NoSlip/DuoMerge/FinalConnections.lean` |
| **Lemma 18** | Oscillatory single-direction controls and $L^4$ terminal bound | `NoSlip.DuoB.F18.Series.lemma18_of_neumann` | `NoSlip/DuoB/F18Lemma.lean` |
| **Lemma 19** | Concentration of wall traces on a prescribed boundary patch | `NoSlip.DuoB.F19.result` | `NoSlip/DuoB/F19Result.lean` |
| **Lemma 20** | Cone of quadratic stresses and axial torque balance | `NoSlip.DuoB.F20.result` | `NoSlip/DuoB/F20.lean` |
| **Proposition 21** | Kinematic trace space $\mathcal{I}_\Gamma$ for Lipschitz and irregular patches | `NoSlip.DuoB.F21.result` | `NoSlip/DuoB/F21.lean` |
| **Corollary 22** | Boundary control cost estimates | `NoSlip.DuoMerge.F22.teacher` | `NoSlip/DuoMerge/F22Teacher.lean` |
| **Corollary 23** | Global null controllability in a planar rectangle from its two ends | `NoSlip.DuoMerge.F23.result` | `NoSlip/DuoMerge/GeometryAudit.lean` |
| **Proposition 24** | Energy transfer without strong continuation (Appendix B) | `NoSlip.DuoA.F24.transfer` | `NoSlip/DuoA/F24.lean` |

## Repository Layout

The root target `NoSlip.lean` imports `NoSlip.DuoMerge.FullPaperAudit`, whose dependency closure spans all **3,974** Lean 4 files (**313,231** lines of Lean code, **16,364** proved theorems and lemmas, **4,491** definitions and structures):

- `NoSlip.lean`, `NoSlip/DuoMerge/` (26 modules): joint verification root (`FullPaperAudit`) and top-level assemblies for Theorems 2–3, Corollaries 17, 22, 23, and Appendices A–B.
- `NoSlip/DuoA/` (1,100 modules): interior control, trajectory joining, local Carleman/smoothing controls, wall comparison, and Appendix B energy transfer.
- `NoSlip/DuoB/` (414 modules), `NoSlip/Scalar/` (55 modules), `NoSlip/Torque/` (90 modules): 3D single-direction force, oscillating controls, wall-trace concentration, quadratic stresses, axial torque, and irregular boundary patch counterexamples.
- `NoSlip/A/` (422), `NoSlip/B/` (447), `NoSlip/C/` (186), `NoSlip/D/` (291), `NoSlip/Leray/` (544), `NoSlip/Final/` (261), `NoSlip/Wall/` (34), `NoSlip/Joining/` (28), `NoSlip/NS/` (27), `NoSlip/SmallFourth/` (18), `NoSlip/Continuation/` (12), `NoSlip/Observation/` (12), `NoSlip/Adjoint/` (3), `NoSlip/Core/` (2), `NoSlip/Results/` (1): shared analytical infrastructure.

## Building and Verification

### Prerequisites

- [elan](https://lean-lang.org/install/) (automatically installs the pinned toolchain `leanprover/lean4:v4.35.0` from `lean-toolchain`).

### Build Commands

Download `noslip-ns-lean-v1.0.0.zip` and `SHA256SUMS.txt` from [Releases](https://github.com/liuzhaobo-site/noslip-ns-lean/releases/tag/v1.0.0), verify checksums, unpack, fetch the pinned Mathlib cache, and build the complete verification root:

```bash
shasum -a 256 -c <(head -n 1 SHA256SUMS.txt)
unzip noslip-ns-lean-v1.0.0.zip
cd noslip-ns-lean
lake exe cache get
lake build NoSlip
```

## License

This repository is licensed under the Apache License 2.0. See [LICENSE](LICENSE).
