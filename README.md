# Luis F. Martinez-Gomez

PhD computational materials scientist (Emory University, 2026). I model surfaces, interfaces and molecules from first principles and with machine-learned interatomic potentials — and I build and maintain the codes that do it.

**Contact** · lfmartg@outlook.com · [LinkedIn](https://www.linkedin.com/in/luis-martinez-gomez-759888371/) · Austin, TX

## What I work on

**Surfaces and adsorption from DFT.** Slab models in VASP with self-consistent noncollinear spin-orbit coupling, adsorption free energies benchmarked against hydrogen-evolution activity descriptors, and bonding decomposition with pCOHP.

**Machine-learned interatomic potentials.** Zero-shot MACE-MP-0 benchmarking on NbP-H with reference-invariant energy curves, force-resolved validation, calculation provenance, and reproducible CPU inference. The benchmark captures the overall energy trend (Pearson r = 0.9445) while exposing a 0.8057 eV/Å H vertical-force MAE that aggregate force metrics obscure. A small-data fine-tune cuts the H-force error by 25% on held-out relaxation frames and 11% on the external scan; I then use it as a fast force field for climbing-image NEB of lateral H motion, with no new DFT.

**Modifying MLIP architectures for charge and spin.** A potential that sees only atomic positions cannot tell a neutral singlet from its radical cation or its triplet. I modified MACE to condition every interaction layer on total charge and spin multiplicity through an equivariance-preserving FiLM scale-and-shift, and benchmarked it in a controlled ablation against unmodified MACE, a per-node state input and MACE's built-in charge/spin embedding — same data, splits, energy offset, training loop and budget, three seeds each. On 11,400 GFN2-xTB labels of 200 OLED-like fragments, each geometry labelled as singlet, cation and triplet, state conditioning reduces vertical-ionisation-energy errors from 12.5 eV to about 0.2 eV. My per-layer FiLM proved no better than the built-in embedding, a null result I report as such, and an 80-epoch convergence check left that conclusion unchanged; the simple per-node one-hot gives the lowest gap errors, at 1.6× the training cost. Short NVE runs show every model is stable, including the state-blind one, so stability is no proof of accuracy. A DFT spot check (ωB97X-D3(BJ)/def2-SVP in PySCF, 114 single points with open-shell stability analysis) shows that GFN2-xTB's own scatter, about 250 meV on the test families, sets the accuracy ceiling, and that the 3–5× error growth on an unseen scaffold is a transfer limit. On the same 38 molecules I also benchmarked two foundation potentials: UMA agrees with the DFT reference to about 0.06 eV, while MACE-OMOL-0 fails by up to 4.3 eV on a few dibenzofuran and dibenzothiophene derivatives. Small CPU-trained models; all ablation errors are relative to GFN2-xTB.

**From barriers to kinetics.** Harmonic transition-state theory rates from those NEB saddles feed a rejection-free kinetic Monte Carlo code I wrote from scratch and validated against an exact master-equation solution of the same lattice model (every check within |z| < 4). The result is an MLIP-based, not DFT-validated, estimate of the H surface diffusion coefficient on NbP: D ≈ 2 × 10⁻⁶ cm²/s at 300 K, with a ±0.05 eV barrier band worth about a factor of 7 either way. The barrier uncertainty, not the sampling, sets the error.

**From DFT to a model you can reason about.** Maximally localized Wannier functions with disentanglement, tight-binding Hamiltonians validated back against the DFT bands, surface projected spectral functions, and kernel-polynomial methods.

**Topological matter meeting chemistry.** Weyl semimetals, Fermi arcs, Su-Schrieffer-Heeger chains — and what their surface states do to a chemisorbed molecule.

**Theory against experiment.** Vibronic Fano-resonance models reconciled with transient-IR spectra of catalyst-functionalized quantum dots, with the Lian group at Emory and the Kubiak group at UC San Diego.

## Repositories

| Repository | What it is |
| --- | --- |
| [mace-cs](https://github.com/lfmart2/mace-cs) | Per-layer charge and spin conditioning for MACE: a FiLM modification and a four-model ablation on GFN2-xTB labels of OLED-like molecules in three electronic states, with NVE stability tests, a DFT check of the labels, a UMA / MACE-OMOL-0 comparison, over 90 unit tests (equivariance, finite-difference forces), a decisions log, a code guide, two technical reports, Docker and CI |
| [nbp-mace](https://github.com/lfmart2/nbp-mace) | Machine-learned potentials for H on NbP: zero-shot MACE-MP-0 benchmark and fine-tune against DFT, an MLIP-driven CI-NEB diffusion pathway, and a harmonic-TST + kinetic Monte Carlo estimate of D(T) — with provenance, tests and measured CPU timing |
| [Electronic_Structure](https://github.com/lfmart2/Electronic_Structure) | End-to-end VASP and Quantum ESPRESSO workflows: relaxation, SCF/NSCF, bands and DOS, Wannier90 — across SOC and non-SOC regimes |
| [Quantum_Dots](https://github.com/lfmart2/Quantum_Dots) | Julia. Electronic wavefunctions and adsorbate-quantum-dot electronic couplings; Fano lineshapes for infrared spectra |
| [Codes](https://github.com/lfmart2/Codes) | Tight-binding, kernel-polynomial and post-processing utilities in Python, Julia, MATLAB and Mathematica |
| [Tutorials](https://github.com/lfmart2/Tutorials) | Teaching material, from programming fundamentals through theory |

## Beyond the simulations

I built and maintained my group's **VASP, Quantum ESPRESSO and Wannier90 installations from source** — Intel and GNU toolchains, Open MPI, Intel MKL with ScaLAPACK and BLACS, FFTW, the VASP-Wannier90 interface, and a GPU build I validated myself. My recent repositories ship with **GitHub Actions CI** (ruff, pytest) and **multi-stage CPU Docker images**, 85% smaller than a naive single-stage build.

Before the PhD I was a nanotechnology undergraduate at UNAM, where I ran a **JEOL JIB-4500 SEM-FIB** (secondary-electron and backscattered imaging, gallium-ion milling and beam-induced deposition) and **TEM** with bright field, dark field, Z-contrast and selected-area electron diffraction.

## Publications

**J. Phys. Chem. Lett. 17, 1760 (2026)** — **Martinez-Gomez, L.**; Ribeiro, R. F. [Topological advantage for adsorbate chemisorption on conjugated chains](https://pubs.acs.org/jpclcd/article/17/6/1760/5088918/Topological-Advantage-for-Adsorbate-Chemisorption)

**arXiv:2606.16994 (2026), under review** — **Martinez-Gomez, L.**; Ribeiro, R. F. [Hydrogen chemisorption and current-induced spin polarization on NbP](https://arxiv.org/abs/2606.16994)

**arXiv:2410.11793 (2024), under review** — **Martinez-Gomez, L.**; Gebre, S. T.; Lian, T.; Ribeiro, R. F. [Theory of vibronic adsorbate-surface Fano resonances](https://arxiv.org/abs/2410.11793)

**J. Am. Chem. Soc. 147, 10966 (2025)** — Gebre, S. T.; Miller, C. R.; **Martinez-Gomez, L.**; Kubiak, C. P.; Ribeiro, R. F.; Lian, T. [Fano resonance in CO2 reduction catalyst functionalized quantum dots](https://pubs.acs.org/doi/10.1021/jacs.4c14499)

**J. Chem. Phys. 163, 084713 (2025)** — Gebre, S. T.; **Martinez-Gomez, L.**; He, S.; Yang, Z.; Cattaneo, M.; Ribeiro, R. F.; Lian, T. [Shell-thickness dependent Fano resonance in molecular catalyst functionalized CdSe/ZnS core/shell QDs](https://pubs.aip.org/aip/jcp/article-abstract/163/8/084713/3360440)
