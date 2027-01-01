# Scuba Research Collective (`ScubaRC`)

**Founder & Principal Investigator:** Timothy Herbin ([ORCID `0009-0003-3707-1216`](https://orcid.org/0009-0003-3707-1216))  
**Research Collective:** Phonta Williams Sr. ([ORCID `0009-0001-9902-0225`](https://orcid.org/0009-0001-9902-0225)) · David Gonzalez ([ORCID `0009-0007-9292-222X`](https://orcid.org/0009-0007-9292-222X))  
**Website:** [scubaresearchcollective.com](https://scubaresearchcollective.com) · **Audits & Services:** [scubaresearchcollective.com/services](https://scubaresearchcollective.com/services) · **LinkedIn:** [Scuba Research Collective](https://www.linkedin.com/company/scuba-research-collective/) · **Correspondence:** [`research@scubaresearchcollective.com`](mailto:research@scubaresearchcollective.com)

Independent computational research in **Lean 4 formal mathematics**, **historical-corpus structural benchmarking**, **geophysical and metrological data analysis**, and **experimental physics modeling**. Across formal proof kernels, physical metrology, and undeciphered historical manuscripts, every ScubaRC release applies one verification standard: SHA-256-pinned inputs, deterministic offline reproduction, explicit negative controls and scope boundaries, and automated continuous-integration checks.

---

### Primary Research & Formal Verification

- **[`shtarki-lean`](https://github.com/ScubaRC/shtarki-lean)** ([`10.5281/zenodo.25541566`](https://doi.org/10.5281/zenodo.25541566) · `v3.0.0` [`10.5281/zenodo.25555458`](https://doi.org/10.5281/zenodo.25555458)): Clean-room `Lean 4.34.1` formalization (`36` modules) of a rational quartic holonomy formula on closed nonsquare cycles of primes $p \equiv 1 \pmod 4$, `Zorn`-free Gaussian quadratic reciprocity, two- and three-prime truncated big-Witt rings, and an ultralimit-free `[0, 1]` metric rank completion.
- **[`formal-lean4-audit-calling-card`](https://github.com/ScubaRC/formal-lean4-audit-calling-card)** (`v1.0.0`): Reproducible `Lean 4.34.1` constant-tightening patches (`sorryAx = 0`), verbatim upstream theorem-implication bridges across `anthropics/formal-math` (`lattices/`, asymptotic $n \ge 2^{29}\text{--}2^{30}$; non-impacting on standardized FIPS 203/204 at $n = 256$) and `AndrewVSutherland/alpoge-anon-claude` (`project-11`), and offline `leanchecker --fresh` replay receipts.
- **[`lean4-spec-and-axiom-audit`](https://github.com/ScubaRC/lean4-spec-and-axiom-audit)** (`v1.0.0`): Fail-closed `Lean 4.34.1` CLI and composite GitHub Action enforcing toolchain pinning, transitive `.olean` axiom-cone budgets, statement-signature fidelity, and external `leanchecker --fresh` kernel replay.
- **[`planetary-am-carrier-gravimetry`](https://github.com/ScubaRC/planetary-am-carrier-gravimetry)** ([`10.5281/zenodo.25672654`](https://doi.org/10.5281/zenodo.25672654)): Barometrically decontaminated `0.20–10.0 mHz` vertical-acceleration search across 8 underground EarthScope FDSN observatories (`2021–2024`), placing `95% CL` upper limits on coherent oscillations of $G(t)$ and scalar dark-matter monopole strain across Earth's radial eigenmodes ${}_0S_0\text{--}{}_5S_0$.
- **[`codata-bigg-commutator-audit`](https://github.com/ScubaRC/codata-bigg-commutator-audit)** ([`10.5281/zenodo.25665344`](https://doi.org/10.5281/zenodo.25665344)): Generalized least-squares, Cholesky-whitened permutation, leave-one-experiment-out (`LOOCV`), and leave-one-institute-out (`LOIO`) cross-validation of the 16 CODATA 2022 determinations of $G$, paired with a `3D` multipole design study for a magic-lattice-held $^{88}\mathrm{Sr}$ quadrupole-rotor gradiometer.

### Corpus & Historical-Manuscript Structural Benchmarks

- **[`voynich-ms408-structural-audit`](https://github.com/ScubaRC/voynich-ms408-structural-audit)** (`v1.0.0`): Container-aware structural benchmark (`156` SHA-256-pinned summary statistics across `3` IVTFF transliterations and `56` Beinecke MS 408 facsimile scans, two-seed deterministic cold rerun, and `12` fail-closed negative controls) paired with an explicitly demarcated, non-decipherment working production conjecture (`3/11` informative out-of-sample quire-holdout hits, `1/11` wide-interval hit, `7/11` misses).

### Apparatus Design & Numerical Modeling Studies

- **[`iso-casimir-sub50um-twin`](https://github.com/ScubaRC/iso-casimir-sub50um-twin)** ([`10.5281/zenodo.25672652`](https://doi.org/10.5281/zenodo.25672652)): Cryogenic thermal, magnetic-Johnson, cleanroom-etch, and `3D` cylindrical Hankel–Bessel sensitivity modeling (Yukawa and nonlocal `erfc` slab kernels) for a depth-inverted `Au/Si` iso-Casimir bilayer torsion apparatus.
- **[`cislunar-saddle-sparc-forensics`](https://github.com/ScubaRC/cislunar-saddle-sparc-forensics)** ([`10.5281/zenodo.25677665`](https://doi.org/10.5281/zenodo.25677665)): Gas-dominated SPARC rotation-curve residual checks, Cassini $Q_2$ vs. spiral-knee interpolation constraints, and nested `3D` AQUAL/QUMOND elliptic PDE gradiometer waveforms for the `258,809 km` Earth–Sun gravitational null.
- *[Archived Exploratory Note]* **[`two-boundary-gravity-synthesis`](https://github.com/ScubaRC/two-boundary-gravity-synthesis)** ([`10.5281/zenodo.25700331`](https://doi.org/10.5281/zenodo.25700331)): Early cross-scale working note; the `3D` cylindrical `erfc` slab Green's function calculation is maintained in `iso-casimir-sub50um-twin`.
