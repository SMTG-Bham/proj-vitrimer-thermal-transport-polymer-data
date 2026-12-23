# Raw RNEMD output

Raw output of the ten unstretched transport runs, copied from the simulation repository's campaign records. Eight were
simulated on Phoenix (ASU; `records/a2/files/`, main `e59ac5e`). B3 and B4 were simulated on Baskerville NCR (University of
Birmingham; `records/a2-ncr/files/`, commit `5761a6e`). Each run directory holds the production segments that its
`recipe.json` accepts. The other four runs in `conductivity.csv` (the stretched cells) are not here.

| Run | Run ID | Network | Segments |
| --- | --- | --- | --- |
| A1 | LFD0.75-primary-1 | A1 | 2 |
| A2 | LFD0.75-primary-2 | A2 | 2 |
| A3 | LFD0.75-primary-3 | A3 | 2 |
| B1 | LFD0.5-primary-1 | B1 | 2 |
| B2 | LFD0.5-primary-2 | B2 | 4 |
| B3 | LFD0.5-primary-4 | B3 | 2 |
| B4 | LFD0.5-primary-5 | B4 | 2 |
| A1_low_flux | LFD0.75-flux_check-1 | A1 | 2 |
| B1_low_flux | LFD0.5-flux_check-1 | B1 | 2 |
| A_long | LFD0.75-length_check-1 | A_long (double length) | 4 |

Files in each segment directory:

- `profile.dat.gz`: temperatures (K) of the 20 slabs (40 for A_long) along z from `fix ave/chunk`. Each block averages 100 samples taken every 100 steps over
  10,000 steps (0.5 fs timestep). `Coord1` is the reduced slab centre.
- `counter.dat`: cumulative kinetic energy exchanged by the Müller-Plathe swaps (`f_swap`, kcal/mol), every 10,000 steps.
- `boundary.dat`: one line at the segment start: step, `f_swap`, lx, ly, lz and zlo (A).
- `log.lammps.gz`: the LAMMPS log.
- `segment.in`: the segment's input deck. It reads the previous segment's restart and includes `settings.in` (in the
  structures archive's `forcefield/`) and the RNEMD stage deck [`rnemd.in`](rnemd.in), which is the same for every segment.

`recipe.json` gives each run's reduction: fitted slabs, accepted steps, 0.25 ns blocks and bootstrap seed. Its segment
paths are those of the original Phoenix directories, except for B3 and B4, where they are relative to the run directory. [`files.csv`](files.csv) lists every file with the sha256 and size of
its uncompressed content and its source in the simulation repository.
