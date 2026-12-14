# Wing Spar Load and Stress Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mahendranvaishakh41-hue/wing-spar-stress-analysis/blob/main/Wing_Spar_Load_and_Stress_Analysis.ipynb)

A Python tool that estimates the loads on a light aircraft's wing and checks whether the main spar is strong enough at the design load factor (n = 3.8, FAR 23 normal category).

## Method

Schrenk lift distribution → shear force → bending moment → spar root bending stress (σ = My/I) → margins of safety, followed by verification against hand calculations. Built in Python with NumPy and Matplotlib.

## Key results (one wing, n = 3.8)

| Quantity | Result |
|---|---|
| Total lift on one wing | 20,492 N |
| Root shear force | 20,492 N |
| Root bending moment | 45,198 N·m |
| Root bending stress | 240.3 MPa |
| Margin of safety (yield) | 0.44 |
| Margin of safety (ultimate, factor 1.5) | 0.34 |

## Verification

| Check | Python | Hand calculation | Difference |
|---|---|---|---|
| Total lift | 20,492 N | 20,503 N | 0.05% |
| Root bending moment | 45,198 N·m | 45,311 N·m | 0.25% |

## FEA validation (SimScale)

The hand calculation was checked against a 3D finite element model, built in **Onshape** and solved in **SimScale** (linear static).

| Item | Value |
|---|---|
| Geometry | Constant-section I-beam spar, 5.0 m half-span (Onshape) |
| Section | Flanges 80 × 12 mm, web 4 × 176 mm, height 200 mm, I = 18.805 × 10⁶ mm⁴ |
| Material | Al 2024-T3: E = 73.1 GPa, ν = 0.33 (linear elastic) |
| Support | Root face fully fixed |
| Load | Equivalent tip load 9,040 N, giving the same root bending moment as the Schrenk case (45,198 N·m) |
| Mesh | Second-order tetrahedra, fineness 10 (23.1k cells) and fineness 8 (8.5k cells) |

| Location (distance from tip) | Beam theory | FEA (von Mises) | Difference |
|---|---|---|---|
| 4.396 m (fineness 10) | 211.3 MPa | 211.3 MPa | < 0.1% |
| 4.305 m (fineness 8) | 206.9 MPa | 207.0 MPa | ≈ 0.05% |

![Von Mises stress along the top flange, root to tip (fineness 10)](images/Wing_Spar_Stress_Analysis_FEA-Static-fineness_10_NODE_DATA__Von%20Mises%20Stress__Plot-over-path%201.png)

![Von Mises stress contour of the spar (fineness 10)](images/fea_stress_contour.png)

Raw plot data: [CSV](images/Wing_Spar_Stress_Analysis_FEA-Static-fineness_10_NODE_DATA__Von%20Mises%20Stress__Plot-over-path%201.csv)

- Stress along the top flange falls linearly from root to tip, as expected for a cantilever.
- Both meshes agree with beam theory, so the result is mesh-converged.
- Tip deflection ≈ 0.27 m, in line with FL³/(3EI) ≈ 0.274 m.
- The peak at the fixed root face (273 MPa at fineness 8, 283 MPa at fineness 10) rises with mesh refinement: a local singularity from the fully fixed support, not a real stress. It is still below the 345 MPa yield.

**Conclusion:** away from the root constraint, the FEA matches the Python beam-theory stress to within 0.1%, validating the hand-calculation method. Limitations: simplified constant-section spar, and the distributed lift is replaced by an equivalent tip load (root bending stress matched; shear and bending moment along the span differ).

## Inputs

| Parameter | Value |
|---|---|
| Aircraft mass | 1,100 kg |
| Wing span / area | 10 m / 16 m² |
| Root / tip chord | 2.0 m / 1.2 m |
| Spar height / flange width | 0.20 m / 0.08 m |
| Flange / web thickness | 12 mm / 4 mm |
| Material | Aluminium 2024-T3 (typical strengths) |

## Assumptions and limitations

Single symmetric pull-up at n = 3.8, with no negative-g or gust cases yet. Lift from Schrenk's approximation. Wing and fuel weight ignored (conservative). The spar carries all the bending. Only root bending stress is checked. Typical, not MMPDS, material strengths. The full list is in the notebook.

## Next steps

Planned additions: flange buckling and web shear checks, negative-g and gust load cases, comparison with XFLR5, and a fatigue life estimate (S-N curve and Miner's rule).

## Why I built this

After my MSc I spent some time away from engineering, and I wanted to get back into it with a project I could build myself. I am interested in aircraft wing structures, especially fatigue and damage tolerance, so I chose a wing spar. I also used this project to relearn Python from the basics. The hardest parts for me were loops and turning the lift into shear force and bending moment step by step. Next I want to add buckling checks and a fatigue life estimate.

## Author

Vaishakh Mahendran, MSc Aerospace Engineering (Teesside University)
