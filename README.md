# 08 · Preloaded bolted bracket: how much do preload, friction and hole clearance change the vibration?

A joint stiffness study I did in Ansys Mechanical 2026 R1 (Student) to learn contact and vibration analysis. An aluminium bracket (140 x 40 x 6 mm) is clamped to a base block with two preloaded M6 bolts and carries a 0.5 kg mass at the tip. I wanted to know how much the natural frequencies depend on the bolted joint, and how wrong the easy option, a bonded contact, would be.

I started with ten prestressed modal runs, then added a harmonic response, and later rebuilt the joint in Abaqus Learning Edition as a second check. Everything is simulation only, there is no physical test.

![Frequencies for hole size, shank contact and mesh type](figures/fig_mesh_and_clearance.png)

## What I found

1. **Preload hardly matters for the frequencies.** From 1 to 8 kN per bolt, f1 rises by 0.24% and f2 by 1.3%.
2. **Friction matters for the sideways (lateral) mode.** From mu 0.1 to 0.3, f2 rises by 21%, while f1 changes by only 0.6%.
3. **A bonded joint is too stiff sideways.** Bonded gives f2 = 471 Hz, the frictional joint 287 to 346 Hz, so bonded is 36 to 64% too stiff.
4. **Hole size does not drive f2, but my mesh does.** A bigger hole (6.0 to 6.6 mm) changes f2 by 0.5%, removing the shank contact by 1.3%. Switching the plates from hex to tet elements changes it by 25%. So my absolute lateral frequency is uncertain by about ±15% until I do a finer hex mesh study.
5. **f1 is robust.** All runs at 3 kN and mu 0.2 give f1 within 1%.
6. **Harmonic response.** With 1 g base acceleration and an assumed 2% damping, the tip moves 1.03 mm at f1 (vertical) and 0.061 mm at f2 (lateral). Both peaks match my hand check within 3%.
7. **Abaqus check.** f1 agrees with Ansys within 1.3%. In a lateral shock the joint starts to slip at about 10 to 20 g with 3 kN per bolt and at 2 to 4 g with 0.5 kN per bolt. So preload decides when the joint slips, and friction decides how far.
8. **Contact pressure.** The mean pressure under the bolt head at 8 kN is 167 MPa, 60% of the 280 MPa compressive yield of the aluminium. The peak value (211 MPa) depends on the mesh.

## Model

| Item | Value |
|---|---|
| Parts | bracket and base block (aluminium, E 71 GPa, yield 280 MPa), two M6 x 16 socket head bolts (default structural steel), 0.5 kg tip mass |
| Contacts | frictional between bracket and block and under the bolt heads, bonded bolt thread to block |
| Analysis | Static Structural with bolt pretension, then a linked prestressed Modal (contact status frozen) |
| Checks | hand calculation 86.8 Hz, bonded FE 83.71 Hz, bonded mesh convergence within 0.13% |

## Results of the modal runs

3 kN and mu 0.2 unless stated. Raw data in `data/results.csv`, solver output in `solver_output/`.

| Case | Preload (kN) | mu | Hole (mm) | Plates | Shank contact | f1 (Hz) | f2 (Hz) | Peak pressure (MPa) |
|---|---|---|---|---|---|---|---|---|
| R1 | 1 | 0.2 | 6.0 | hex | active | 78.39 | 323.9 | 27 |
| R2 | 3 | 0.2 | 6.0 | hex | active | 78.44 | 325.6 | 82 |
| R3 | 6 | 0.2 | 6.0 | hex | active | 78.57 | 327.4 | 163 |
| R4 | 8 | 0.2 | 6.0 | hex | active | 78.58 | 328.1 | 211 |
| R5 | 3 | 0.1 | 6.0 | hex | active | 78.17 | 286.8 | 82 |
| R6 | 3 | 0.3 | 6.0 | hex | active | 78.64 | 346.2 | 82 |
| R9 | 3 | 0.2 | 6.0 | hex | suppressed | 78.31 | 321.3 | 82 |
| R10 | 3 | 0.2 | 6.0 | tet | suppressed | 77.93 | 241.6 | 72 |
| R7 | 3 | 0.2 | 6.2 | tet | suppressed | 78.02 | 256.2 | 78 |
| R8 | 3 | 0.2 | 6.6 | tet | suppressed | 77.78 | 240.4 | 84 |

Bonded reference: f1 = 83.71 Hz, f2 = 471.27 Hz.

<table>
<tr>
<td><img src="figures/fig_f2_vs_preload.png" width="400"></td>
<td><img src="figures/fig_friction_effect.png" width="500"></td>
</tr>
<tr>
<td><img src="screenshots/sweep/R2_mode2_lateral_325_56Hz.png" width="400"><br><sub>R2, lateral mode, 325.56 Hz</sub></td>
<td><img src="figures/fig_pressure_vs_preload.png" width="400"></td>
</tr>
</table>

## Harmonic response

Mode superposition on the prestressed modal of R9 (hex plates, 6.0 mm hole, shank contact suppressed, 3 kN, mu 0.2). Base acceleration 1 g in the vertical (Y) and lateral (Z) direction, 2% damping, 0.5 to 500 Hz.

| Direction | Resonance (Hz) | Peak tip displacement (mm) | Hand check (mm) | Peak transmissibility |
|---|---|---|---|---|
| Vertical (Y), f1 | 78.3 | 1.03 | 1.01 | 25.2 |
| Lateral (Z), f2 | 321.2 | 0.061 | 0.060 | 25.5 |

My hand check: a / (w² · 2ζ) with a = 1 g, w = 2πf and ζ = 0.02. The peak transmissibility should then be 1 / (2ζ) = 25, which is what the model gives.

![Harmonic response](figures/fig_harmonic_response.png)

The 2% damping is an assumption, not a measurement, and the contact is still frozen, so this response is linear.

## Abaqus cross check

I wanted a second solver to see which results hold up. Abaqus Learning Edition is free but allows only 1000 nodes, and my Ansys model has about 57,000, so I rebuilt the joint as a much simpler model: the bracket as solid elements on a coarse base block with friction contact, the clamp force as pressure under the bolt heads, the same 0.5 kg tip mass, and no bolts or holes. Scripts in `abaqus/`, data in `data/abaqus/`.

| Model | f1 (Hz) | f2 (Hz) |
|---|---|---|
| Abaqus rigid clamp | 86.1 | 515.8 |
| Abaqus bonded tie | 85.7 | 497.5 |
| Abaqus friction contact, prestressed modal | 79.4 | 411.5 |
| Ansys friction contact (R2) | 78.4 | 325.6 |

f1 agrees within 1.3%. But in Abaqus the frequencies did not change at all with preload or friction, so I could not reproduce the strong friction effect on f2 from Ansys. I do not know the reason yet. I also expected the frictional model to behave like the bonded tie, and it did not, so that idea of mine was wrong.

**Shock and slip.** A 5 ms half sine shock in the lateral direction, with friction evaluated in every step:

| Preload per bolt | Shock (g) | Permanent slip (mm) | Peak tip acceleration relative to the base (g) |
|---|---|---|---|
| 3 kN | 10 | 0.001 | 15 |
| 3 kN | 20 | 0.009 | 20 |
| 3 kN | 30 | 0.032 | 20 |
| 3 kN | 40 | 0.068 | 24 |
| 3 kN | 50 | 0.116 | 31 |
| 0.5 kN | 2 | 0.0005 | 2 |
| 0.5 kN | 4 | 0.002 | 3 |
| 0.5 kN | 8 | 0.019 | 7 |
| 0.5 kN | 50 | 0.757 | 48 |

![Abaqus shock results](figures/fig_abaqus_shock.png)

My first hand estimate of when the joint slips was wrong by a factor of ten (about 200 g). I had treated the joint as a friction pad that only takes the shear force. A sideways load at the tip is really a twisting moment, and the two bolts only 20 mm apart have to carry it as a friction couple. That gives about 17 g at 3 kN and about 3 g at 0.5 kN, which matches the model. It also explains why the lateral mode depends so much on the joint.

## Mistakes I made and how I caught them

The mass summary in the solver output turned out to be a very useful fingerprint of the model:

* My first 6.2 mm run showed a large clearance effect. The mass summary showed it used the short M6 x 10 bolts, because the CAD library template had reverted, and a different mesh. I repeated it with the right bolts (R7). The wrong run is kept in `data/results_superseded.csv`.
* A run that should have been 6.0 mm gave exactly the 6.6 mm result. The bracket mass showed that the geometry had not been updated.
* An early modal had several 0 Hz modes, because the Fixed Support was missing in the static system.
* The first harmonic run had only 4 substeps and gave a very coarse curve. A table of 1000 frequencies fixed that.
* The first lateral harmonic export showed no f2 peak. I had put the acceleration on the axial X direction instead of Z.
* The STEP model imported into Abaqus was in metres, so I rebuilt it in mm. That would have changed every number.

## What I learned

* For a bolted joint, friction and the mesh can matter much more than the preload.
* A bonded contact is fine for the vertical bending mode but clearly wrong for the lateral one.
* Hand calculations are worth doing, especially when they disagree with the model at first.
* Always check the model itself (masses, units, supports) before trusting any result.

## Limitations

* The contact status is frozen in the prestressed modal, so slipping or hitting the hole wall is not included. That would need a nonlinear transient study.
* f2 differs by 25% between hex and tet meshes. Only a finer hex mesh study can show if it converges.
* The bolts use the default steel (250 MPa yield), not grade 8.8. Peak pressure and bolt corner stress are mesh dependent local values.
* The Abaqus model is reduced to under 1000 nodes, without bolts or holes.
* The 2% damping is assumed. Real bolted joints add friction damping that this linear model does not include.
* Simulation only, checked against hand calculations and a mesh study, not against a physical test.

## Next steps

1. A finer hex mesh around the contacts to see if f2 converges.
2. Bolts and clearance holes in the nonlinear shock model, to see when the shank hits the hole wall (needs more than the 1000 node limit).
3. Compare the joint stiffness with an analytical joint model in the style of VDI 2230.

## Repository layout

| Path | Content |
|---|---|
| `cad/` | CAD files |
| `data/` | results table, harmonic response exports, Abaqus shock results, and the superseded first 6.2 mm run |
| `figures/` | plots made by `scripts/plot_results.py`, `scripts/plot_harmonic.py` and `scripts/plot_abaqus.py` |
| `screenshots/` | Ansys screenshots |
| `solver_output/` | MAPDL solver output for R3, R7, R8, R9, R10 |
| `abaqus/` | Abaqus scripts for the reduced model and the results of steps 1 to 4 |
| `scripts/` | hand calculation, plotting, drawings |
| `docs/` | bracket drawings and `detailed_notes.md` with all checks, screenshots and notes |
