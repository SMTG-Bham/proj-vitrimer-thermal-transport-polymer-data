# Vitrimer thermal transport

Simulation data for *A Cradle-to-Cradle Bio-Based Liquid Crystalline Epoxy Vitrimer Integrating High Thermal Conductivity and Closed-Loop Recyclability* (Section 2.4 and Supporting Information Section 3.26). Figure and table numbers follow the revised manuscript of 23 December 2026.

**A1–A3** are LFD0.75 (25 mol% LCE among epoxies). **B1–B4** are LFD0.5 (50 mol% LCE). B3 and B4 were added later to reduce the uncertainty in the mean conductivity. Their aromatic packing was analyzed later, and their ring-normal order is in [si/networks.csv](si/networks.csv); the ring-pair, radial-distribution and trajectory files cover A1–A3 and B1–B2 only. Each network has equal weight in its formulation mean: 0.233 ± 0.002 W/(m K) for LFD0.75 (n = 3) and 0.248 ± 0.017 W/(m K) for LFD0.5 (n = 4; mean ± SD across networks).

| Paper | Data |
| --- | --- |
| Figs. S11, S25d–f | [Ring pairs within 6 Å](ring_pairs.csv) of A1–A3 and B1–B2 in ten bins of μ, the absolute cosine between ring normals. Fig. S11 uses the first and last bins. |
| Fig. S25a–c | [Radial distributions](si/radial_distribution.csv) of ring centroids for A1–A3 and B1–B2. |
| Fig. S12, Table S4 | [Cure outcomes](si/networks.csv) of all seven networks, [first-frame ring coordinates](si/ring_coordinates.csv) for A1 and B1, and [ring order](si/ring_order.csv) of A1–A3 and B1–B2 every 2.5 ps. |
| Fig. S27, Table S8, Section 3.26(6) | [Conductivity along z](conductivity.csv) in W/(m K) with 95% bootstrap intervals: seven primary runs, two lower-flux runs, one longer cell and the four stretched runs of the mesogen-alignment test (Section 3.26(6) only). |
| Fig. S26, Section 3.26(5)–(6) | [Temperature profiles](si/temperature_profiles.csv) of the ten unstretched runs (Fig. S26 does not show B3 and B4) and [0.25 ns blocks](si/transport_blocks.csv) of all 14 runs. The bootstrap resamples flux and both gradients together (2,000 draws per run, seed 20261118). |
| Figs. S26–S27, Table S8 | [Raw RNEMD output](raw/rnemd/) of the ten unstretched runs: temperature profiles, exchanged energy, logs and input decks for each production segment, with each run's reduction recipe. |
| Figs. S11, S12, S25, Table S4 | [Isothermal trajectories](trajectories/) of A1–A3 and B1–B2 (200 frames over 500 ps at 300 K), attached to a release with their checksums. |
| Section 3.26(1) | Cured and equilibrated structures with atom identities, acceptance records and the PCFF force-field files: [A1–A3, B1–B2 and the double-length A_long cell](structures/vitrimer-key-structures-2026-12-14.tar.xz), and [B3–B4](structures/vitrimer-key-structures-B3-B4-2026-12-23.tar.xz). The low-flux runs reuse A1 and B1. |
| Not in the paper | Exploratory [vibrational spectra](exploratory/vdos.csv) (THz⁻¹), [structural properties](exploratory/structure.csv) and [stacking energies](exploratory/stacking_energies.csv) (kcal/mol) of A1–A3 and B1–B2. The spectra were normalized at 0.05 THz spacing. |

Length units use `A` for ångströms. Blank cells indicate quantities that do not apply or were not calculated.

## Licence and citation

The data are available under the [Creative Commons Attribution 4.0 International licence](LICENSE) (CC BY 4.0). Please credit Bowen Zhang, Guorui Qiang, Xifan Guo, Zhenzhen Sun, Mingjie Song, Xiuxiu Han, Louie Slocombe, David O. Scanlon and Zhuohua Sun, as listed in [`CITATION.cff`](CITATION.cff), and cite the paper. The PCFF parameters in the structures archives come from the `pcff.frc` file distributed with LUNAR.
