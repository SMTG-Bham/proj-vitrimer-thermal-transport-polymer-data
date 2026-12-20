# Vitrimer thermal transport

Simulation data for *A Cradle-to-Cradle Bio-Based Liquid Crystalline Epoxy Vitrimer Integrating High Thermal Conductivity and Closed-Loop Recyclability* (§2.4.1 and Supporting Information §3.26).

**A1–A3** are LFD0.75 (25 mol% LCE among epoxies). **B1–B2** are LFD0.5 (50 mol% LCE). Each primary network has equal weight in its formulation mean.

| Paper | Data |
| --- | --- |
| Fig. 5l, Fig. S12 | [Ring pairs within 6 Å](ring_pairs.csv) and [radial distributions](si/radial_distribution.csv). Fig. 5l uses the first and last bins of μ, the absolute cosine between ring normals. |
| Fig. 5m, Fig. S14, Table S8 | [Conductivity along z](conductivity.csv) in W/(m K) with 95% bootstrap intervals. Fig. 5m uses the five primary runs. Fig. S14 and Table S8 add two lower-flux runs and one longer cell. The four stretched runs belong to §3.26.6. |
| Fig. 5l, Figs. S11–S12, Table S7 | [Isothermal trajectories](trajectories/) of A1–A3 and B1–B2 (200 frames over 500 ps at 300 K), attached to a release with their checksums. |
| Fig. S11, Table S7 | [Cure outcomes](si/networks.csv), [first-frame ring coordinates](si/ring_coordinates.csv) for A1 and B1, and [ring order](si/ring_order.csv) every 2.5 ps. |
| Fig. S13, §§3.26.5–6 | [Temperature profiles](si/temperature_profiles.csv) and [0.25 ns blocks](si/transport_blocks.csv). The bootstrap resamples flux and both gradients together (2,000 draws per run, seed 20261118). |
| Fig. 5m, Figs. S13–S14, Table S8 | [Raw RNEMD output](raw/rnemd/) for the eight runs simulated on Phoenix: temperature profiles, exchanged energy, logs and input decks for each production segment, with each run's reduction recipe. |
| All networks | [Cured and equilibrated structures](structures/vitrimer-key-structures-2026-12-14.tar.xz) of the six networks (A1–A3, B1–B2 and the double-length A_long cell) with atom identities, acceptance records and the PCFF force-field files. The low-flux runs reuse A1 and B1. |
| Fig. S27, §3.26.8 | Exploratory [vibrational spectra](exploratory/vdos.csv) (THz⁻¹), [structural properties](exploratory/structure.csv) and [stacking energies](exploratory/stacking_energies.csv) (kcal/mol). |

Length units use `A` for ångströms. Blank cells indicate quantities that do not apply or were not calculated. The spectra were normalized at 0.05 THz spacing and plotted at 0.1 THz spacing.
