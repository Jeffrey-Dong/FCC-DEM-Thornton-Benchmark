# FCC 864-sphere benchmark — models and results

Ready-to-run models and the resulting stress–strain data for the ON-DEM
benchmark *"Failure of Face-Centred Cubic (FCC) assemblies of equal spheres"* at
**864 spheres**, in Ansys Rocky and LIGGGHTS.

| folder | contents |
|---|---|
| `rocky/` | six Rocky projects — one consolidation, five triaxial |
| `liggghts/` | six LIGGGHTS input decks plus data file and wall meshes |
| `results/` | stress, strain and coordination number per friction value, both codes |

Raw solver output (particle and contact dumps, ~350 MB per triaxial run) is not
included — running the models regenerates it. `results/` holds the extracted
time series, which is what the benchmark asks for.

## Rocky (24.2 / 2024 R2)

Open the `.rocky` file, or solve headless. Each project is already configured for
the **CPU solver with 8 processes**.

```bash
Rocky.exe --headless <project>.rocky --simulate --use-gpu 0 --ncpus 8
```

| project | stage |
|---|---|
| `p864cpu_f030_walls_frozen_consol` | isotropic consolidation, frictionless, 20 kPa |
| `p864cpuA_f010..f050_walls_frozen_triax` | triaxial compression, f = 0.10 … 0.50 |

The triaxial projects are restarts branched from the consolidation, so they
already contain the consolidated state and can be solved directly.

Keep each `.rocky` file together with its `.rocky.files/` folder — the wall
geometry and particle definitions live there, and the project will not open
without them.

Runtime ~5 min for the consolidation and ~12 min per triaxial run on 8 cores.

## LIGGGHTS (LIGGGHTS-PUBLIC 3.8.0)

Run from the `liggghts/` folder — the decks use paths relative to it.

```bash
lmp_serial -in in.consolidate                    # ~25 min
lmp_serial -in in.triaxial.f030                  # ~2 min, per friction value
```

The triaxial decks read `runs/p864/consolidated.lmp`, so consolidation only needs
running if you want to reproduce it; otherwise go straight to the triaxial decks.

Requires a build with the GRANULAR package and mesh modules (a stock
`make serial` build of 3.8.0 is sufficient — no source patches needed).

## Model

| | |
|---|---|
| Particles | 864 equal spheres, 6×6×6 conventional FCC cells |
| Radius / lattice constant | 1 mm / a = 2√2 R = 2.828427 mm |
| Density | 1000 kg/m³ |
| Contact model | Hertz–Mindlin with tangential history |
| E, restitution | 70 GPa, 0.1 |
| Poisson's ratio | LIGGGHTS 0.30, Rocky 0.25 |
| **Rotations** | **disabled** — the analytical solution assumes irrotational spheres |
| Boundaries | six frictionless rigid walls |
| Lateral control | constant-stress servo, 20 kPa nominal |
| Axial control | constant velocity 8.7782e-5 m/s (5e-3 /s strain rate) |
| Timestep | 20 % of the Rayleigh time |

Consolidation is frictionless; friction is applied only in the triaxial stage.

## Expected result

Peak σzz/σxx against Thornton (1979), `2(1+f)/(1−f)`:

| f | analytical | Rocky | LIGGGHTS |
|---|---|---|---|
| 0.10 | 2.444444 | 2.443479 | 2.443124 |
| 0.20 | 3.000000 | 2.998767 | 2.998367 |
| 0.30 | 3.714286 | 3.712590 | 3.712190 |
| 0.40 | 4.666667 | 4.664167 | 4.663755 |
| 0.50 | 6.000000 | 5.996000 | 5.995570 |

Mean deviation: Rocky 0.049 %, LIGGGHTS 0.060 %. Interior coordination number
drops 12 → 8 and particle–particle contacts 4356 → 2904 in every run.

Two notes if you compare numbers:

* **Coordination number is convention-dependent.** Interior 12 → 8;
  particle–particle over all 864 spheres 10.0833 → 6.7222; counting wall bodies
  11.0069 → 7.6736. Only the interior reading shows the analytical 12 → 8.
* **Interior stress reads ~23.2 kPa against 20 kPa applied.** Both codes agree on
  this. It is a finite-size effect — corner and edge particles have 3 and 5
  contacts instead of 12 and cannot carry their share — and it cancels out of the
  stress ratio, which is what the benchmark measures.
