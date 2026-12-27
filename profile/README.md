# Scuba Research Collective (`ScubaRC`)

**Principal Investigator:** Timothy E. Herbin · [ORCID `0009-0003-3707-1216`](https://orcid.org/0009-0003-3707-1216)

Open, reproducible research combining **adversarial statistical forensics**, **precision hardware/PDE physics simulation**, and **machine-checked Lean 4 formal verification (`0 sorryAx`)**.

---

## 1. Two-Boundary & Four-Gate Gravitational Elimination Program (`10⁻⁶ m` to `10²¹ m`)

Across five linked repositories (**38 kernel-checked Lean 4.34.1 theorems, `0 sorryAx`**) archived with permanent CERN Zenodo DOIs, this program maps where constant-$G_0$ gravity holds and isolates the only two physical boundaries where it can break: **ghost-free ultraviolet curvature softening** below `38.6 μm` ($\ell_c = \sqrt{\ell_P R_H / (2\pi)} = 18.05\text{--}18.79\,\mu\mathrm{m}$) and **infrared horizon-scale strain stiffness** below $a_0 = cH_0/(2\pi) = (1.042\text{--}1.129)\times 10^{-10}\,\mathrm{m/s^2}$.

![ScubaRC 4-Gate & Two-Boundary Master Sheet](two_boundary_4gate_master_sheet.png)

| Program Stage | Repository | Physical Scale | Key Result | Lean 4 | CERN Zenodo DOI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Capstone Synthesis** | [`two-boundary-gravity-synthesis`](https://github.com/ScubaRC/two-boundary-gravity-synthesis) | `10⁻⁶ m` → `10²¹ m` | Ghost-Free $e^{-\ell_c^2\Box}$ slab kernel: Eöt-Wash blind at `18.4 μm` (`0.025σ`), `ICBT v2` detects at `8.6σ` (`4.2 K`) to `133σ` (`45 mK`); `<10⁻²²` UV–IR decoupling | 8 thms | [`10.5281/zenodo.25700331`](https://doi.org/10.5281/zenodo.25700331) |
| **Gate 1: Tabletop Big-$G$** | [`codata-bigg-commutator-audit`](https://github.com/ScubaRC/codata-bigg-commutator-audit) | `6–15 cm`, $g_\oplus$ | Exotic $G(d,a,t)$ rejected out-of-sample on CODATA 2022 ($p = 0.145\text{--}0.505$); lattice-held $^{88}\mathrm{Sr}$ `MAGIA-4f` rotor (`2.12–6.63 ppm`) | 13 decls | [`10.5281/zenodo.25665842`](https://doi.org/10.5281/zenodo.25665842) |
| **Gate 2: Sub-50 μm Chip** | [`iso-casimir-sub50um-twin`](https://github.com/ScubaRC/iso-casimir-sub50um-twin) | `4.55–38.6 μm`, $g_\oplus$ | Cryogenic Iso-Casimir Bilayer (`ICBT v2`, `s_min = 8.0 μm`, 4-nuisance etch-calibrated): $\|\alpha\|=1$ to `11.36 μm` (`4.2 K`) and `4.55 μm` (`45 mK`) | 12 thms | [`10.5281/zenodo.25672652`](https://doi.org/10.5281/zenodo.25672652) |
| **Gate 3: Planetary $G(t)$** | [`planetary-am-carrier-gravimetry`](https://github.com/ScubaRC/planetary-am-carrier-gravimetry) | `0.2–10 mHz`, $R_\oplus$ | `1,575` station-days across 8 underground EarthScope vaults: $\|\delta G(t)/G_0\| \le 2.75\times 10^{-17}$, $\|h_0\| \le 2.23\times 10^{-18}$ (`20.2×` tighter than *PRL* **116**, 031102) | 6 thms | [`10.5281/zenodo.25672654`](https://doi.org/10.5281/zenodo.25672654) |
| **Gate 4: Saddle & SPARC** | [`cislunar-saddle-sparc-forensics`](https://github.com/ScubaRC/cislunar-saddle-sparc-forensics) | `0.25 m` Saddle → `149` Galaxies | Zero-parameter $a_0 = cH_0/2\pi$ across `2,700` SPARC radii (`0.1327 dex`, `0.1513 dex` on `286` M/L-free HI gas points); `258,809 km` 3D AQUAL/QUMOND saddle flyby (`SNR = 11,540–14,540`) | 8 thms | [`10.5281/zenodo.25677665`](https://doi.org/10.5281/zenodo.25677665) |

---

## 2. Formal Arithmetic Geometry & Lean 4 Verification

- **[`shtarki-lean`](https://github.com/ScubaRC/shtarki-lean)** ([`10.5281/zenodo.25555458`](https://doi.org/10.5281/zenodo.25555458)): Clean-room Lean 4.34.1 formalization (`0 sorryAx`, `0` custom axioms, `0` Ultrafilter) covering arbitrary-cycle rational quartic holonomy, constant-ghost Witt depth, three-prime Big-Witt cube reconstruction, formal obstruction walls, and an effective $\mathbb{Q}^{179}$ Mordell ladder-floor suite.
