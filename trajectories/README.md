# Isothermal trajectories

The trajectories of the five primary networks used for the ring analyses (Fig. 5l, Figs. S11–S12, Table S7). They are
too large for Git, so they are attached to the release [`isothermal-trajectories-2026-12-20`](https://github.com/SMTG-Bham/proj-vitrimer-thermal-transport-polymer-data/releases/tag/isothermal-trajectories-2026-12-20) as xz-compressed LAMMPS dumps
(about 148 MB each, 351 MB uncompressed). [`SHA256SUMS`](SHA256SUMS) covers the release files, and
[`files.csv`](files.csv) also gives the sha256 of each uncompressed dump, which the simulation repository's
`runs/<run_id>/order/provenance.json` records as `trajectory_sha256`.

| Network | Run ID |
| --- | --- |
| A1 | LFD0.75-primary-1 |
| A2 | LFD0.75-primary-2 |
| A3 | LFD0.75-primary-3 |
| B1 | LFD0.5-primary-1 |
| B2 | LFD0.5-primary-2 |

Each run starts from the network's equilibrated structure, settles for 50 ps under NVT at 300 K (Nosé–Hoover, 50 fs
damping, 0.5 fs timestep), then writes 200 frames 2.5 ps apart over 500 ps. Every frame lists all 28,800 atoms sorted by
ID as `id x y z` (Å, wrapped into the periodic box). Atom IDs match `atom_identity.csv` of the same network in the
[structures archive](../structures/). The stage deck is [`decks/isothermal.in`](decks/isothermal.in), and
`decks/<network>.segment.in` holds each run's settings.

```bash
gh release download isothermal-trajectories-2026-12-20 -R SMTG-Bham/proj-vitrimer-thermal-transport-polymer-data
sha256sum -c SHA256SUMS
xz -d A1.isothermal.dump.xz
```
