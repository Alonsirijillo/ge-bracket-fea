# GE Jet Engine Bracket: generative design + independent FEA check

Generative redesign of the GE jet engine bracket challenge part in Ti-6Al-4V, followed by an independent finite-element check in PrePoMax / CalculiX that found a stress concentration the generative solver missed, and the fix.

![LC3 von Mises, sharp corner vs 2 mm fillet](images/lc3_fillet_comparison.png)

## Result

| | Original (reconstructed) | Generative | Generative + 2 mm fillet |
|---|---|---|---|
| Mass | 1,746 g | 323 g | 325 g |
| Peak von Mises, LC3 | – | 956 MPa | 472 MPa |
| Safety factor on yield (903 MPa) | – | 0.94 | 1.9 |

- **−81% mass** versus the reconstructed original.
- The bracket body works at FS ≈ 2.6. The weak point was the sharp corner where each leg meets its bolt pad.
- A 2 mm fillet on the four leg-to-pad joints cuts the LC3 peak by 51% for +2 g. A 1.5 mm fillet passes only just (594 MPa).

### All load cases (peak von Mises, MPa)

| Load case | Load | No fillet | 1.5 mm fillet | 2 mm fillet | Max displacement (2 mm) |
|---|---|---|---|---|---|
| LC1 | Fz 35,586 N | 783 | 380 | 367 | 0.17 mm |
| LC2 | Fx 37,810 N | 828 | 451 | 384 | 0.12 mm |
| LC3 | 42,258 N at 42° | 956 | 594 | 472 | 0.16 mm |
| LC4 | Mx 564,924 N·mm | 395 | 293 | 257 | 0.14 mm |

Allowable: 602 MPa (FS 1.5 on 903 MPa yield).

## FEA model

- **Solver:** PrePoMax 3.0 / CalculiX, linear static.
- **Mesh:** C3D10 quadratic tetrahedra, 1.5 mm global size.
- **Material:** Ti-6Al-4V, E = 113,800 MPa, ν = 0.342, yield 903 MPa.
- **Boundary conditions:** the four Ø10.5 bolt holes at (±72, ±38) fixed.
- **Load application:** reference point at (0, 0, 48), distributing coupling to the Ø19.11 pin bore (Y axis).
- **Model setup:** scripted through the PrePoMax Python console, so the same loads and BCs are applied to every geometry variant.

## Repository layout

```
geometry/        STL of the generative part, with and without fillet
fea/scripts/     PrePoMax Python scripts (setup, stage 1, stage 2)
fea/results/     Peak stress and displacement per load case
images/          Result plots
```

## Status

Verified in CAD and FEA. Not physically tested. Pending: native editable fillet in Fusion, minimum wall check (1.27 mm) and DMLS printability review.

## Author

Alonso Cortés · Mechanical design & simulation · [corso4.me](https://corso4.me)
