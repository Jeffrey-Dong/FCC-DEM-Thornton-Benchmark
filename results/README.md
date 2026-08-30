# FCC 864-sphere benchmark — results

Peak-stress-ratio results for the ON-DEM benchmark *"Failure of Face-Centred
Cubic (FCC) assemblies of equal spheres"* at **864 spheres**, from two
independent DEM codes.

## Contents

| | |
|---|---|
| `rocky/` | Ansys Rocky 24.2, five friction values |
| `liggghts/` | LIGGGHTS-PUBLIC 3.8.0, five friction values |
| `comparison_864.csv` | peak stress ratio per friction, both codes, vs analytical |

## File format

```
,t,stress_xx,stress_yy,stress_zz,strain_zz,coordNumber
```

* unnamed first column — row index
* `t` — seconds
* stresses — **Pa, compression negative**
* `strain_zz` — positive in compression
* `coordNumber` — **interior convention** (see below)

Row counts differ by code: Rocky 500 rows (one per full snapshot, 1e-4 s apart),
LIGGGHTS 5352 rows (scalar output every 100 timesteps, 1.308e-5 s apart). Both
resolve the peak comfortably.

## Coordination number: interior convention

The benchmark specifies `Z = 2·Nc/Np` but does not say whether `Nc` includes
boundary contacts or `Np` counts the wall bodies. These files all carry the
**interior** reading — the mean over an interior measurement volume inset one
sphere layer from every wall — because it is the only convention in which the
analytical **12 → 8** drop is visible.

Whole-assembly readings are diluted by surface spheres that never had twelve
neighbours: a 6×6×6 FCC block is `{corners 3:4, edges 5:60, faces 8:300,
interior 12:500}`. For reference, at 864 spheres the same runs give
10.0833 → 6.7222 counting particle–particle contacts over all spheres, and
11.0069 → 7.6736 counting the six wall bodies as particles.

**Both codes use the same interior definition here, so the two sets are directly
comparable.**

## Results

Peak stress ratio, defined as `sigma_zz / (0.5*(sigma_xx+sigma_yy))`, against
Thornton (1979) `2(1+f)/(1−f)`:

| f | analytical | Rocky | err | LIGGGHTS | err |
|---|---|---|---|---|---|
| 0.10 | 2.444444 | 2.443479 | −0.0395 % | 2.443124 | −0.0540 % |
| 0.20 | 3.000000 | 2.998767 | −0.0411 % | 2.998367 | −0.0544 % |
| 0.30 | 3.714286 | 3.712590 | −0.0457 % | 3.712190 | −0.0564 % |
| 0.40 | 4.666667 | 4.664167 | −0.0536 % | 4.663755 | −0.0624 % |
| 0.50 | 6.000000 | 5.996000 | −0.0667 % | 5.995570 | −0.0738 % |

Mean |deviation|: **Rocky 0.049 %**, **LIGGGHTS 0.060 %**. Every value above is
computed directly from the CSV files in this archive.

Interior coordination number drops 12 → 8 and particle–particle contacts
4356 → 2904 in all ten runs.

## One caveat when reading absolute stresses

The assembly consolidates to ~23.2 kPa interior stress against 20 kPa applied at
the boundary. Both codes agree on this. It is a finite-size effect — corner and
edge particles have 3 and 5 contacts instead of 12 and cannot carry their share,
so load concentrates inward — and it scales as 1/n, so it shrinks with system
size (25 % at 256 spheres, 16 % at 864).

It does not affect the benchmark result: Thornton's solution is stress-level
independent, so a uniform scaling cancels out of the ratio.

## Model, in brief

864 equal spheres on an FCC lattice (6×6×6 conventional cells), R = 1 mm,
ρ = 1000 kg/m³, Hertz–Mindlin contacts at E = 70 GPa, restitution 0.1,
**rotations disabled**, six frictionless rigid walls, 20 kPa nominal confinement,
strain rate 5e-3 /s (inertial number 2.24e-6). Consolidation is frictionless;
friction is applied only in the triaxial stage.

Models: <https://github.com/Jeffrey-Dong/FCC-DEM-Thornton-Benchmark>
