# FE Modelling of a Piezoresistive Pressure Sensor Membrane

Course project for **ME613: Finite Element and Boundary Element Methods** at IIT Bombay (Supervisor: Prof. P. Seshu, November 2026). We built and validated an ANSYS Mechanical model of the silicon membrane of a piezoresistive pressure sensor, checked mesh convergence, and used the model to study how thickness and pressure drive stress and deflection.

The membrane is the conventional "C-type" design from Li et al. (*Sensors and Actuators A*, 2026): a 6 mm × 6 mm single-crystal silicon plate, 115 µm thick, clamped on all four edges and loaded by uniform pressure. The full write-up is in [`ME613_Project_Report.pdf`](ME613_Project_Report.pdf).

## Why it matters

The pressure signal comes from bending stress at the piezoresistors, but the same bending puts a stress peak at the clamped edges, and silicon is brittle. Transient overpressure can reach 5–8 times full scale, so the peak stress has to be predicted accurately. A mesh that is too coarse underestimates it and so overstates how much overload the sensor can survive.

## Model

| Item | Value |
| :-- | :-- |
| Software | ANSYS Mechanical 2024 R2, linear static |
| Element | SHELL181 (4-node Mindlin–Reissner shell, assumed-strain shear), one layer, 115 µm section |
| Geometry | 6000 µm square mid-surface, a/h = 52 |
| Material | Isotropic silicon, E = 170 GPa, ν = 0.22 |
| Boundary condition | Fixed support on all four edges (all six DOFs zero) |
| Load | 10 kPa uniform pressure (full scale of the sensor is 100 kPa) |
| Mesh | Quad-dominant, structured rows along the clamped edges, free mesh in the centre |

![SHELL181 element](docs/shell181-element.png)

## Results

At 10 kPa the final model matches the classical clamped-plate solution (Timoshenko and Woinowsky-Krieger) within 1.7%:

| Quantity | Theory | ANSYS | Difference |
| :-- | :-: | :-: | :-: |
| Peak max. principal stress (edge midpoints) | 8.379 MPa | 8.235 MPa | −1.7% |
| Peak von Mises stress | 7.626 MPa | 7.495 MPa | −1.7% |
| Ratio von Mises / principal | 0.910 | 0.910 | 0.0% |
| Centre deflection | 0.721 µm | 0.729 µm | +1.1% |

The stress peaks at the four edge midpoints and is zero at the corners, as theory predicts. The ratio σy/σx = ν at the clamped edge is reproduced too, not just the peak value.

| Principal stress | Deflection |
| :-: | :-: |
| ![Stress contour](docs/stress-contour-final-mesh.png) | ![Deflection](docs/deflection.png) |

### Mesh convergence

Five levels of h-refinement (64 to 10,688 elements) give monotonic convergence from below. The error falls at a rate of about 1 (log–log slope 0.79, 0.92, 1.09, 1.09), which is the expected first-order rate for stresses from bilinear elements. Richardson extrapolation gives 8.414 MPa, within 0.4% of theory. The coarsest 8 × 8 mesh underpredicts the peak stress by 40%.

![Convergence](docs/convergence.png)

### Why a shell and not solid tetrahedra

A first model with solid tetrahedra never converged: the stress at the clamped edge kept rising with refinement. Tetrahedra have no rotational DOFs, so the zero slope of a clamped plate can only be imposed by fixing whole side faces, which creates a stress singularity. Shell elements carry rotations, so the clamp is applied exactly (w = θx = θy = 0), and one element through the thickness is enough.

### Parametric study

The validated model is linear, so thickness and pressure trends use the plate scaling laws anchored to the FE result. Peak stress scales as qa²/h² and deflection as qa⁴/(Eh³).

| Thickness h | 90 µm | 100 µm | 115 µm (base) | 130 µm | 150 µm |
| :-- | :-: | :-: | :-: | :-: | :-: |
| Peak stress (MPa) | 13.68 | 11.08 | 8.38 | 6.56 | 4.92 |
| Centre deflection (µm) | 1.505 | 1.097 | 0.721 | 0.499 | 0.325 |

Linear analysis holds up to full scale (deflection/thickness ≈ 0.06). At 3–6 times full scale the ratio reaches 0.2–0.4, so mid-plane stretching matters and a large-deflection analysis is needed for burst pressure.

### Overload coefficient

At the edge midpoints the useful stress difference is (1 − ν)σx = 6.42 MPa at 10 kPa, or 64.2 MPa at full scale, which agrees with the 65 ± 1 MPa sensing stress in Li et al. The overload coefficient is ρ = (1 − ν)/√(1 − ν + ν²) = **0.857**. Every stress in a clamped plate scales with the same factor, so ρ does not depend on thickness, side length or pressure: **resizing a C-type membrane cannot improve its overload capacity**. 0.857 is an upper bound for an ideal clamp.

## Reproducing the analysis in ANSYS

1. Create a 6 mm × 6 mm surface body and assign a shell section of 115 µm thickness.
2. Assign isotropic silicon (E = 170 GPa, ν = 0.22).
3. Apply Fixed Support to all four edges and a 10 kPa pressure normal to the surface.
4. Mesh with the default quad-dominant mesher, then refine using the convergence tool on maximum principal stress (top/bottom).
5. Solve and read maximum principal stress, equivalent (von Mises) stress and directional deformation along z.

## Future work

- Topology optimisation of the membrane (beam-island layout) to raise ρ, following Li et al., then validation with shell regions of different thickness and fillets at the beam roots.
- Geometrically non-linear (NLGEOM) analysis for the overload range and burst pressure.
- Anisotropic (100) silicon and a model of the frame and glass bond, to capture real corner stresses.

## Team

| Roll no. | Name |
| :-- | :-- |
| 23B2142 | Tanushree Singh |
| 23B0015 | Ayush Bhaskar |
| 23B2294 | Vijaylaxmi Maitri |

All three members worked on modelling and the theoretical calculations.

## References

1. M. Li, X. Yang, X. Meng, D. Li, H. Qiu, L. Du, "A novel bidirectional high overload piezoresistive differential pressure sensor based on topology optimization," *Sensors and Actuators A: Physical*, vol. 400, 117540, 2026.
2. S. Timoshenko and S. Woinowsky-Krieger, *Theory of Plates and Shells*, 2nd ed., McGraw-Hill, 1959.
3. ANSYS Inc., *Mechanical APDL Element Reference: SHELL181*, Release 2024 R2.
4. P. Seshu, *Textbook of Finite Element Analysis*, PHI Learning, 2003.
5. M. Bao, *Analysis and Design Principles of MEMS Devices*, Elsevier, 2005.
6. K.-J. Bathe and E. N. Dvorkin, "A four-node plate bending element based on Mindlin/Reissner plate theory and a mixed interpolation," *Int. J. Numer. Methods Eng.*, vol. 21, pp. 367–383, 1985.
