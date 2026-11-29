# Formula Single-Seater

By Mohammad (Moore) Hawwari.

A Formula-Student-sized electric single-seater, designed from one parameter file to a lap time. The CAD (SolidWorks 2026, built by scripts), the frame and suspension analysis (MATLAB), the aerodynamics (Ansys Fluent, Student licence) and a lap-time simulation (MATLAB, with a Simulink cross-check) all read the same `params/car_params.txt`.

**The car is FINAL:** variant C's wings on the SolidWorks nose, sidepods and floor plate (run CP), held by lens-shaped wing supports, F at the rear and J at the front.
- Mass: 302.6 kg with the driver (232.6 kg without), 42.2 % on the front axle.
- Aero (half-car CFD, 1 prism layer): ClA 4.13 m², CdA 1.68 m², 40 % on the front axle.
- Lap times (lap sim): autocross 60.75 s point-mass and 61.48 s four-wheel; fast circuit 83.14 / 83.16 s; skidpad 4.88 s; 0–100 km/h 3.46 s.
- Frame: 1476 Nm/deg against a 1500 target, lowest factor of safety 2.67.

Every number is from a model. Nothing here was built or tested.

The proportions follow Formula Student, but the aero package was sized for maximum downforce first and was not checked against the FS rules: the wings are larger than an FS car's, and the rear wing reaches about 1.55 m above the ground (`cfd/geometry_notes.md`, variant C). No rule check was made.

![SolidWorks build-up of the final car: frame, suspension, packaging envelopes, bodywork, wing supports and wings](media/showcase/car_buildup.gif)

The final car assembled stage by stage in SolidWorks (CAD model, fixed camera). The rockers, dampers, steering, brakes, motor and drive, batteries, electronics, seat and driver are packaging envelopes: simple bodies carrying their budget masses, not designed parts.

## The final car's aerodynamics

![Smoke tunnel: C (run CP, flat-plate wing supports) above the final car FINAL (lens supports)](media/cfd/vis/smoke_C_FINAL.gif)

Simulated smoke past C (run CP, idealised flat-plate supports) and the final car FINAL (lens supports), same seeds and camera. Half-car CFD, steady RANS: the smoke shows time-averaged streamlines, not real turbulence.

**How FINAL compares.** FINAL ran with 1 prism layer, because 2 layers came to 1,082,944 cells, over the Student limit of 1,048,576. Its fair reference is therefore **CP_bl1**: CP meshed with the same 1 layer. The 2-layer CP row is shown only where it is named. Two noise estimates bound what one run can show:
- CP against CP_bl1: 2.2 % in ClA;
- a repeat of CP_bl1 with a 1 mm change in a refinement box: 0.9 %.

| Half-car CFD, 20 m/s | CP_bl1 (1 layer, reference) | **FINAL** (run FINAL_bl1, 1 layer) | FINAL against CP_bl1 | CP (2 layers, for information) |
|---|---|---|---|---|
| ClA (m²) | 3.977 | **4.133** | +3.9 %, beyond the 2.2 % spread | 3.892 |
| CdA (m²) | 1.667 | **1.684** | +1.0 %, inside the spread: **not claimed** | 1.661 |
| L/D | 2.39 | **2.45** | +2.9 % | 2.34 |
| Front axle share of the aero load | 0.431 | **0.397** | −0.034, beyond the noise (CP, CP_bl1 and the repeat agree within 0.002) | 0.433 |
| Rear support drag, per support, half car (N) | 4.34 | **0.43** | −90 % | 4.57 |
| Front support drag, per support, half car (N) | 0.45 | **0.15** | −67 % | not exported |
| Follower's q-ratio at 1 / 2 / 3 car lengths | 0.649 / 0.912 / 0.972 | **0.661 / 0.915 / 0.971** | +0.012 / +0.003 / −0.001: inside the noise (CP and CP_bl1 differ by 0.011 at 1 L), not claimed | 0.637 / 0.921 / 0.978 |

Source: `media/cfd/cfd_results.md` (section "Final car"), `cfd/results/final_table.csv`. FINAL_bl1 reproduces the support study's CPFF_bl1 run exactly (same geometry and mesh, deterministic solver), so it is the same result, not a second sample.

### Wing supports

![Rear-wing supports in CFD: CP's flat plate against the lens sections E, F and H](media/cfd/supports/supports_compare.gif)

Simulated particle streaks past the rear-wing support: CP's flat 16 mm plate against three lens sections (E, F, H), from the side and in section from above (half-car CFD, steady RANS).

v1.0.0 held both wings on idealised flat plates, 16 mm thick with square edges. Their square front edges separate the flow. The rear plate's wake runs up into the main element and spoils its suction side. Seven support shapes were tried in the same envelope, all with 1 prism layer against CP_bl1:

| Support | Section | Own drag, per support, half car | Result |
|---|---|---|---|
| CP's plate | flat, square edges | rear 4.34 N, front 0.45 N | reference |
| E (rear) | lens, 3 mm square edges | 0.81 N | ClA +4.2 % |
| **F (rear, built)** | lens, 5 mm round front edge | **0.41 N** | ClA +4.4 %; rear wing carries 7–9 % more downforce |
| G (rear) | lens with ridges | 0.91 N | no gain over F (meshed only with a local mesh fix) |
| H (rear) | lens, flared 24 mm blunt tail | 2.80 N | 3.5 times E's support drag, no gain |
| **J (front, built)** | F's lens, round front edge | **0.15 N** (from 0.45) | no measurable car effect: the front pylon is 0.2 % of the car's drag |
| K (front) | pointed lens | 0.144 N | inside the mesh effect, not claimed over J |

**What FINAL gains, and what it does not.** FINAL is F at the rear plus J at the front. The extra downforce (+3.9 % ClA) all comes from the rear supports, and it lands on the rear wing, so the aero balance moves rearward (0.431 to 0.397 front). Drag and the wake do not change measurably.

**In the CAD** (since 2026-11-28) the supports are the CFD sections:
- rear F: 228 mm chord, at Y ±150 mm, from the frame tube RT2_cross up to the main element;
- front J: 84 mm chord, at Y ±68 mm, from the main element to the nose.

They are modelled as a 1.5 mm CFRP skin over a PMI foam core: 0.822 kg per rear support, 0.043 kg per front one, 1.73 kg for the four. That mass was taken off the wings' guessed lines, so the car's total is unchanged. The supports are **geometry and mass only**: they are not structurally designed (see the limits).

One-page summary: `media/cfd/supports/supports_summary.png`. Charts and details: `media/cfd/supports/wing_supports_results.md`, `media/support_sensitivity.md`, `docs/wing_supports_plan.md`.

## Results

All numbers come from the scripts named, re-run on 2026-11-29 for FINAL at the CG after the packaging fixes. None of them is a measurement on a real car.

| Quantity | FINAL (the car) | Source |
|---|---|---|
| Mass, car without / with driver | 232.6 / 302.6 kg, 42.2 % front. CG 896 mm behind the front axle and 324 mm high (with driver; 2026-11-29, after the packaging fixes moved the driver torso, seat, steering, front dampers and LV box envelopes; it was 895 / 320 mm). The budget CG agrees with the CAD CG within 0.4 mm. 24 % of the mass is a guess. | `matlab/mass_budget.m`, `media/mass_table.md`, `cad/generate/cad_cg_report.txt` |
| Aero, half-car CFD (run FINAL_bl1) | ClA 4.13 m², CdA 1.68 m², L/D 2.45, 40 % on the front axle | `media/cfd/cfd_results.md`, `params/aero_variants.csv` |
| Lap time, FS-style autocross | 60.75 s point-mass, 61.48 s with four-wheel load transfer | `media/lap_time_table.md`, `media/results_table.md` |
| Lap time, fast circuit | 83.14 s point-mass, 83.16 s four-wheel | same |
| Skidpad / 75 m / 0–100 km/h | 4.88 s (4.99 s four-wheel) / 4.35 s / 3.46 s | `matlab/accel_test.m`, lap sim |
| Simulink 75 m model against MATLAB | 4.3456 s against 4.3456 s | `matlab/simulink/run_accel_simulink.m` |
| Wings worth (A no wings → C, like for like), autocross / fast circuit | 5.61 s / 1.63 s | `media/results_table.md` |
| Cornering balance at a 45 m radius (four-wheel) | 117.5 km/h. **The front axle reaches its limit first**: balance +0.5 % (front use minus rear use), nearly neutral. Neutral would need 39.9 % of the aero load on the front axle; FINAL has 39.7 %. | `matlab/lapsim/cornering_balance_study.m`, `media/final_car_comparison.md` |
| Following one car length behind | 66 % of the free-stream dynamic pressure in the follower's window (FINAL's own wake, q-ratio 0.661); +2.14 s autocross, +1.15 s fast circuit | CFD wake plane, `matlab/lapsim/lap_experiments.m` |
| Ride | springs sized for 3.2 / 3.5 Hz: wheel rates 21.32 / 36.92 N/mm; roll stiffness split 38.6 % front (no anti-roll bar) | `media/final_car_comparison.md` |
| Frame torsional stiffness | 1476 Nm/deg, 1.6 % under the 1500 target; a fused solid model gives 1470 | `matlab/stress/frame_fe.m`, `tools/sw_harness/FrameAnalysis.cs` |
| Frame, lowest factor of safety on yield | 2.67, bump case (163 MPa in RRK-RT1_L), against 4130's yield | `sim/stress/frame_fe_report.txt`, `docs/stress_frame.md` |
| Camber gain, front / rear | −0.039 / −0.043 deg/mm | `matlab/suspension_geometry.m` |
| Bump steer over ±30 mm, front / rear | 0.010 / 0.021 deg | same |
| Static roll centre, front / rear | 60 / 79 mm | same |
| Motion ratio, front / rear | 0.71 / 0.77 | same |
| Outer ball joint housing to rim barrel, smallest | 4.0 mm (rear upper joint), valid only for the assumed 12.5 mm housing radius | `matlab/suspension_optimise.m` |

### What changed since v1.0.0, and why

FINAL against the previous default car (CP), split into three effects. Each effect is the difference between two neighbouring columns, so the three add up to the total.
- **CG effect** = CP at the new CG minus CP at the old CG. On 2026-11-28 the budget positions were reconciled with the CAD (mass unchanged, CG 308.9 → 319.9 mm high, 41.84 → 42.26 % front). On 2026-11-29 the packaging fixes moved it again (319.9 → 323.7 mm high, 42.26 → 42.20 % front); that step alone changes a lap by at most +0.02 s (autocross four-wheel) and the 45 m balance by −0.16 points.
- **Layer term** = CP_bl1 minus CP. It is CP's own 1- against 2-layer difference: noise, not a design change.
- **Aero effect** = FINAL minus CP_bl1, the like-for-like comparison of the supports.

**Band** = the largest change of that result when CP_bl1's ClA or CdA is raised, or its front share lowered, by 2.2 %. An aero effect inside the band is not claimed.

| Result | CP, old CG | CP, new CG | CP_bl1, new CG | **FINAL** | CG effect | layer term | **aero effect** | band | aero claimed? |
|---|---|---|---|---|---|---|---|---|---|
| ClA (m²) | 3.892 | 3.892 | 3.977 | **4.133** | 0 | +0.085 | **+0.156** | 0.087 | yes |
| CdA (m²) | 1.661 | 1.661 | 1.667 | **1.684** | 0 | +0.006 | **+0.017** | 0.037 | no |
| Front aero share | 0.433 | 0.433 | 0.431 | **0.397** | 0 | −0.002 | **−0.034** | 0.009 | yes |
| Skidpad, four-wheel (s) | 5.013 | 5.019 | 5.013 | **4.989** | +0.006 | −0.006 | **−0.024** | 0.005 | yes |
| Autocross, point-mass (s) | 61.128 | 61.159 | 61.031 | **60.749** | +0.031 | −0.128 | **−0.282** | 0.132 | yes |
| Autocross, four-wheel (s) | 62.108 | 62.179 | 62.037 | **61.485** | +0.072 | −0.143 | **−0.552** | 0.130 | yes |
| Fast circuit, point-mass (s) | 82.972 | 82.974 | 82.985 | **83.139** | +0.002 | +0.011 | **+0.154** | 0.513 | no |
| Fast circuit, four-wheel (s) | 83.076 | 83.076 | 83.072 | **83.156** | 0 | −0.004 | **+0.084** | 0.506 | no |
| 0–100 km/h (s) | 3.473 | 3.489 | 3.483 | **3.457** | +0.017 | −0.006 | **−0.026** | 0.009 | yes |
| Grip speed at 45 m (km/h) | 112.9 | 112.9 | 113.9 | **117.5** | 0 | +0.9 | **+3.6** | 0.8 | yes |
| Balance at 45 m (points) | −6.42 | −5.83 | −5.54 | **+0.46** | +0.59 | +0.29 | **+6.00** | 1.56 | yes |
| Limiting axle at 45 m | rear | rear | rear | **front** | | | | | |
| Frame FoS, bump (lowest) | 2.638 | 2.667 | 2.667 | **2.667** | +0.028 | 0 | **0** | 0 | (no aero in the bump case) |
| Frame FoS, cornering | 4.122 | 4.084 | 4.054 | **3.929** | −0.038 | −0.030 | **−0.125** | 0.026 | yes |
| Frame FoS, braking | 4.932 | 5.043 | 4.945 | **4.568** | +0.111 | −0.098 | **−0.377** | 0.083 | yes |
| Following penalty, autocross (s) | 2.143 | 2.148 | 2.125 | **2.140** | +0.005 | −0.023 | **+0.015** | 0.044 | no |
| Following penalty, fast circuit (s) | 1.215 | 1.215 | 1.206 | **1.148** | 0 | −0.009 | **−0.057** | 0.013 | no |
| Frame torsional stiffness (Nm/deg) | 1476.3 | 1476.3 | 1476.3 | **1476.3** | 0 | 0 | 0 | 0 | (a property of the tubes) |

What it means:
- The supports make the car faster where downforce counts: autocross −0.55 s four-wheel, skidpad, 0–100.
- They move the balance from rear-limited to nearly neutral.
- They load the frame more in cornering and braking, because there is more downforce and more of it is at the rear. The lowest factor of safety, in the bump case, does not see aero.
- On the power-limited fast circuit, FINAL is 0.08 to 0.15 s slower than CP_bl1. That is inside the 0.51 s band, so it is not claimed.
- The wake and the following penalties do not change within the noise. FINAL's q-ratio at 1 L is 0.012 above CP_bl1's, about the same as CP's own 1- against 2-layer difference (0.011). So neither penalty change is claimed: autocross +0.015 s, fast circuit −0.057 s. Their band column is 0 only because the aero band does not move the wake.
- The CG effect is small: at most +0.07 s per lap.

The "old" column is CP at the CG of 2026-11-28 before the reconciliation (308.9 mm). v1.0.0's README used CP at 311.3 mm; the two differ by 0.01 s at most and by 0.02 in the lowest factor of safety (2.62 against 2.64). Full table, with every row and the 0.9 % band: `media/final_car_comparison.md`.

## How C was chosen

![CFD comparison of the aero concepts A, B, C and D](old_models/media/cfd/vis/compare_ABCD.gif)

Four aero concepts were solved in half-car CFD and run through the lap sim: A (no wings), B (moderate wings), C (maximum wings) and D (wake-tuned, steep diffuser). B and D were re-solved on the as-built bodywork (runs B_AB and D_AB, so like for like with CP). D's diffuser there is 12°, not 14°: 14° would not mesh.

| Point-mass lap sim, at the new CG | A no wings | B moderate | C maximum | D wake-tuned (12°) | CP (C as built) | **FINAL** |
|---|---|---|---|---|---|---|
| ClA / CdA (m²) | −0.03 / 0.42 | 3.36 / 1.32 | 3.98 / 1.63 | 4.03 / 1.76 | 3.89 / 1.66 | **4.13 / 1.68** |
| skidpad | 5.12 s | 4.92 s | 4.89 s | 4.89 s | 4.89 s | **4.88 s** |
| autocross | 66.63 s | 61.76 s | 61.03 s | 60.94 s | 61.16 s | **60.75 s** |
| fast circuit | 84.15 s | 79.90 s | 82.52 s | 84.26 s | 82.97 s | **83.14 s** |

*Prism layers.* The FINAL column is a 1-prism-layer run (FINAL_bl1), and the CP column is CP's 2-layer row. FINAL's fair aero reference is therefore CP_bl1 (CP with 1 layer: ClA 3.977, CdA 1.667), not the CP column. A plain FINAL-against-CP difference includes about 2.2 % of ClA that is only the layer count. The other columns (from each run's `run_info.json`): A, B (run B_AB) and C (run C) are 2-layer runs, like CP; D (run D_AB) is a 1-layer run, like FINAL.

- B is fastest on the power-limited fast circuit. C and D are fastest on the skidpad and autocross.
- C's wings were already the as-built car in SolidWorks (CP). D's downforce lead over CP (ClA +1.3 %, D_AB against CP_bl1, both 1 layer) is smaller than the 2.2 % between CP's own two runs, so D and CP cannot be told apart on downforce. C stayed the car.
- FINAL is now faster than D on the autocross (60.75 against 60.94 s). D never got the lens supports, though, so this is not evidence that C was the better concept.
- A's downforce did not converge.

**Dirty air.** In this project a follower being disturbed is **good**: it is the goal. A lower q-ratio in the follower's window and a bigger following penalty mean dirtier air for the car behind.
- At one car length, CP and D disturbed a follower most (q-ratio 0.64 and 0.65, autocross penalty +2.15 s each). B disturbed it least (0.67, +1.69 s).
- **FINAL's wake is unchanged within the noise.**
  - Its q-ratio at 1 / 2 / 3 L is 0.661 / 0.915 / 0.971, against CP_bl1's 0.649 / 0.912 / 0.972 (+0.012 / +0.003 / −0.001).
  - The +0.012 at 1 L is the same size as CP's own 1- against 2-layer difference (0.011).
- The following penalties come from that same q-ratio, so they are unchanged within the noise too:
  - autocross +2.14 against +2.13 s;
  - fast circuit +1.15 against +1.21 s. That 0.06 s difference is not claimed as an effect.

The pictures, films, geometry and Fluent cases of A, B and D are in [`old_models/`](old_models/README.md), which is not part of the current car. The evidence stays where the code reads it:
- `params/aero_variants.csv` and `params/aero_variants_simplified_BD.csv`;
- `cfd/results/`;
- `media/cfd/cfd_results.md`, `media/results_table.md`, `media/lap_as_built_BD.csv`.

## Frame

![Frame stress per load case](media/frame_stress_cases.png)

- **Tubes:** 123 tubes of 25.4 mm OD, 46.26 kg as the trimmed SolidWorks weldment (48.7 kg on centre-line lengths), plus a 6.4 kg allowance for brackets and welds that is not drawn.
- **Torsional stiffness:** 1476 Nm/deg through the suspension links, **24 Nm/deg (1.6 %) under the 1500 Nm/deg target, by decision** (2026-11-25).
  - Nine diagonals take it from 834 Nm/deg.
  - A tenth diagonal (RT1-RRK) reached 1503 Nm/deg. It was removed because it met its cross tubes at 5.4°, a joint that could only be built as a gouge about 270 mm long.
  - The lightest way back to 1500 is RRK-RT2 (1501 Nm/deg, +0.59 kg), which was not added.
  - A fused solid model in SolidWorks Simulation gives 1470 Nm/deg in the same load case.
  - Mass does not enter torsion: the value changes by less than 0.001 Nm/deg between the old and the new CG.
  - The lap sim treats the chassis as rigid, so it sees only the diagonals' mass: +0.23 s on the autocross (FINAL, point-mass, 60.52 to 60.75 s), and no benefit of the stiffness.
- **Strength:** MATLAB beam model, nominal stress, FINAL's loads at the CG after the packaging fixes.

| Case | Peak von Mises | Where | Factor of safety (4130 yield, 435 MPa) |
|---|---|---|---|
| Cornering 1.6 g | 111 MPa | RRK-RT1_R | 3.93 |
| Braking 1.5 g | 95 MPa | RRK-RT1_L | 4.57 |
| Bump 3 g | 163 MPa | RRK-RT1_L | **2.67** (lowest) |
| Corner + brake | 100 MPa | FS2_L-FH_L_R | 4.35 |

- **Material.** The CAD weldment is built in **AISI 1020**, so the CAD frame mass uses 1020's density. The stress model and the solid check use **4130 normalised** (yield 435 MPa), and every factor of safety above is against 4130's yield, so it assumes 4130 tube. 1020's yield is lower, about 350 MPa; the densities are nearly equal. The CAD material was not changed.
- Details: `docs/stress_frame.md`, `sim/stress/frame_fe_report.txt`.

## Packaging study

![Assembly, iso view, with the wing supports and the packaging envelopes](media/views/formula_single_seater_Default_iso.png)

Every system the CAD does not design was given a packaging envelope (`cad/generate/envelopes.py`): 28 simple bodies (boxes, cylinders and one sphere), each carrying its budget mass. They cover the driver, seat, steering, rockers and dampers, brakes, motor, diff, chain, halfshafts, battery packs, inverter and LV electronics. They are space reservations, not designed parts.

The clearance check found **30 packaging clashes**. On 2026-11-29 the 10 that only needed an envelope moved were fixed. Only envelopes were moved; nothing in the frame, the suspension hardpoints, the wheels, the bodywork or the wings changed. **20 remain**: 12 static and 8 over wheel travel.
- **Fixed by moving envelopes (10):**
  - The steering column now runs through the gap in the front frame in three pieces with two U-joints, under the nose and up between the driver's legs.
  - The steering wheel is an FS-style 260 × 200 mm wheel, 27 mm above the legs box and 27 mm below the front-hoop top.
  - The driver's torso envelope now ends at the seat-back line: FS Rules T4.3.4 puts the template's 200 mm circles on the seat back, and the seat follows that line. The motor now sits 88 mm behind the seat and was not moved.
  - The seat pan is 10.3 mm above the floor tubes.
  - The front dampers lie along the top of the front box, inside the nose.
  - The LV electronics box sits behind the seat.
- **Need a frame or hardpoint change (12, not made):**
  - the four rockers sit in their mount nodes, and the front two reach through the nose (rocker brackets and the pushrod inner points);
  - the chain and the diff sprocket pass the RS1 cross tubes, 60 mm ahead of the axle (a diff sprocket for the 3.5 ratio cannot fit between them);
  - the halfshafts meet the rear pushrods and the rear diagonals;
  - the steering rack, which sits on the tie-rod inner points, is 8.4 mm from a front floor diagonal (10 mm wanted), even as a bare 20 mm bar.
- **8 are artefacts of fixed envelopes over wheel travel:** brakes against their own rims and rockers against their pushrods at ±30 mm. The envelopes do not move with the suspension.

Each clash is in `docs/buildup_audit.md` (section 4), with what moved or why it cannot be fixed with an envelope alone. Placing every budget mass at its CAD body gives a CG of 896.4 / 323.4 mm (with driver), against the budget's 895.9 / 323.7 mm.

## Assumptions and limits

These are the things the numbers above depend on that were not measured, or were simplified.

**Nothing in this repository has been built or tested physically. Every number is from a model.**

- **CFD.**
  - The CFD is a half car, steady RANS (k-ω SST), **one run per variant**, on a Student mesh of at most 1,048,576 cells. There is no wind-tunnel or track comparison and no full mesh-independence study.
  - Only the ranking of the variants is trustworthy; the absolute ClA and CdA may be off by tens of percent.
  - **FINAL is a 1-prism-layer run** (2 layers went over the cell limit). Every FINAL aero claim in this README is made against CP_bl1, CP's own 1-layer run, and anything inside CP's 2.2 % spread is not claimed.
  - y+ is about 28–54 on the car and about 87 on the supports, so the walls are on wall functions.
  - Variant A's downforce did not converge.
  - D on the as-built bodywork has a 12° diffuser, not 14°.
- **The CFD rear wing sits 19.4 mm behind the CAD one.** Its main-element leading edge is at X 1606.9 mm in the CFD and 1587.5 in the CAD; the CFD also cuts the trailing edges at 0.97 c. The CAD supports keep the CFD's absolute X, so the supports match but the wings around them differ by 19.4 mm.
- **The wing supports are not structurally designed.**
  - Loads, stiffness, strength, flutter and the mount hardware are not worked out; only geometry and sandwich mass are.
  - The rear supports stand on the frame tube RT2_cross. Each one sits on the tube's upper half and **overhangs it by 192 mm** towards the rear, with **no bracket** and no load-path check.
  - The front supports run from the wing to the nose skin, which is bodywork and was not checked as a structure.
- **Driver and frame clearances.** The frame was checked against the driver pose in `matlab/cad/frame_layout.m` (boxes for the legs and torso, a sphere for the helmet), **not against the Formula Student 2026 template (T4.3)**. The template is shorter from hip to shoulder (490 against 560 mm). The FS helmet-clearance lines were not checked.
- **Mass and CG.**
  - **24 % of the mass is a guess** (flag GUESS in `media/mass_table.md`): the inverter, wings, bodywork, cockpit, cooling, brackets and welds, and more.
  - The **envelope bodies are packaging bodies, not designed parts**, and several carry guessed masses.
  - The driver's mass is spread uniformly over the boxes. A segment model of the same pose would move the car's CG about +4 mm in x and +8 mm in z.
- **Tyres are assumed.** Friction is μ 1.40 at 750 N with a load-sensitivity exponent of 0.10, with no tyre data behind either value. Every lap time, the cornering balance and the frame load cases depend on them. On the autocross, 10 % less grip costs 3.83 s and 10 % more gains 3.17 s.
- **The balance result is assumed too.**
  - FINAL's cornering balance (front axle limits first at 45 and 100 m, +0.5 / +1.2 %) is nearly neutral. Its sign hangs on 0.25 points of aero balance: 0.397 against a neutral 0.3995. That is inside what one CFD run resolves.
  - The sign was not checked against a different tyre load sensitivity.
  - v1.0.0's car (CP) was rear-limited at −6.5 %.
- **Dirty air.** FINAL's wake was measured from one steady run at 1, 2 and 3 car lengths, with no yaw, no unsteady flow and no second car in the CFD. The following penalty is the same car with its downforce scaled by the q-ratio of its own wake.
- **20 packaging clashes remain** (12 static that need a frame or hardpoint change, 8 artefacts of fixed envelopes over wheel travel); 10 of the original 30 were fixed on 2026-11-29 by moving envelopes (`docs/buildup_audit.md`).
- **Not checked after the packaging fix** (2026-11-29):
  - the FS cockpit templates (rule T4.2) with the new steering column, wheel and LV box;
  - the FS template's 915 mm pedal distance: it would need the pedals near x −65 mm, while the legs envelope starts at x 200;
  - the HV/LV separation of the LV box next to the motor;
  - the steering angles through the two U-joints;
  - the damper anchors and motion ratio with the front dampers lying along X.
- **Frame.**
  - The beam model has rigid joints at the node centres, with no weld detail, stress concentration or fatigue.
  - Torsion is confirmed by the fused solid model (1470 against 1476 Nm/deg); the stresses are not confirmed by a second model.
  - Both models assume perfectly fused joints with no brackets, so the real frame will be softer by an amount neither can predict.
  - SolidWorks Simulation does not solve on the production weldment: the beam studies are set up and report "No load or prescribed displacement is defined".
  - The CAD is AISI 1020 while the stress model is 4130.
- **Lap simulation.**
  - Quasi-steady, perfect driver, rigid chassis: the frame's stiffness never enters a lap time, only its mass.
  - The point-mass model has no load transfer; the four-wheel model adds steady load transfer at the corner limit only.
  - Use the lap times to compare set-ups, not to predict a real lap.
- **Suspension.**
  - Rigid links with no compliance; static roll centres; no anti-roll bar (roll split 38.6 % front, from the ride frequencies alone).
  - The 12.5 mm ball-joint housing radius is an assumption.
  - The SolidWorks motion study reaches only +23 / +14 mm of bump; the ±30 mm clearance check is done by posing the corners instead.
  - The rear lower wishbone and pushrod tubes overlap by 7–13 mm³ near their shared outer joint.

## Future work

- **Design the wing mounts:** loads, stiffness, flutter and real brackets for the F and J supports, starting with a bracket under the rear supports' 192 mm overhang.
- Move the CFD rear wing to the CAD position (19.4 mm) and re-run FINAL, ideally with 2 prism layers if a mesh fits under the cell limit, and with yaw.
- **Fix the 12 remaining static packaging clashes.** They need frame or hardpoint changes: rocker brackets beside the mount nodes (the rockers sit in their nodes), the rear pushrod moved off the halfshaft line, a bolted or moved RS1 cross tube for the chain and the diff sprocket, and the front and rear floor diagonals near the rack (8.4 mm from a tube) and the halfshafts. The other 8 are artefacts of fixed envelopes over wheel travel: lock the brake envelopes to the hubs and give the rockers their own geometry.
- Check the cockpit and frame against the Formula Student 2026 driver template (T4.3) and the helmet-clearance lines.
- Replace the guessed masses (24 %) as parts get designed, then re-run the CG and the lap sim.
- Tyre data in place of the assumed grip, and a physical torsion test of the frame.
- Make the SolidWorks Simulation beam studies on the production weldment solve, so the frame stress has a second source.
- Decide the frame material in the CAD (AISI 1020 now) against the 4130 the stress model assumes.
- Reach the motion study's ±30 mm of bump (it stops at +23 / +14 mm).

## Rebuild in one command

Requirements:
- SolidWorks 2026 (Student is enough);
- Python 3;
- the .NET SDK: `tools/sw_run.py` compiles the C# harness with the SDK's Roslyn compiler (`C:\Program Files\dotnet\sdk`) and stops without it;
- build123d for the BuildBodies step (bodywork, wings, supports and envelopes): either the project venv (`py -3.12 -m venv .venv`, then `.venv/Scripts/python -m pip install -r cfd/requirements.txt`) or `uvx`.

```
python tools/sw_run.py rebuild
```

The CAD files (SolidWorks parts and assemblies, STEP files) are stored with Git LFS. If cloning them fails, the whole CAD can be regenerated with the command above. Two sets are not part of the rebuild: the fused analysis frame (`python tools/sw_run.py FrameAnalysis`) and the CFD STEP files in `cad/step/cfd/` (`.venv/Scripts/python cad/generate/cfd_variants.py`).

The command:
- builds the chassis weldment from `cad/frame/*.csv` (123 tubes), trims every tube end and checks the result;
- builds the master layout, bodywork, wings, wing supports and packaging envelopes, the assembly, and the suspension parts;
- checks suspension clearance over ±30 mm travel and full steering lock, and runs the motion study;
- sets up the SolidWorks Simulation beam studies (which do not solve, see the limits);
- saves the standard views to `media/views/`.

Each step writes a report beside its output and stops at the first failure (`tools/README.md`).

After changing the parameters, run these first (MATLAB R2026a, from `matlab/`):

```matlab
addpath('common'); setup_paths();
frame_layout(struct('plot', false, 'write', true));   % cad/frame/frame_nodes.csv, frame_tubes.csv
frame_trims();                                         % cad/frame/frame_trims.csv
load_cases();                                          % sim/stress/load_cases.csv
make_media();                                          % GIF, stress plots, mass and lap tables in media/
run_all('test')                                        % 30 self-tests
```

`run_all` without arguments also re-runs the aero post-processing, which writes into `cfd/results/`. The Python scripts in `cfd/`, `cad/generate/` and `tools/` each have a `--selftest`.

## Repository layout

```
params/      car_params.txt (single source of truth, with the mass and CG budget), suspension_hardpoints.txt, aero tables
cad/         SolidWorks parts and assemblies, frame/ (node, tube and trim CSVs), analysis/ (fused solid frame),
             generate/ (Python geometry: bodywork, wings, supports, envelopes, CFD variants), macros/
matlab/      run_all, make_media, mass_budget, suspension_geometry, suspension_optimise, load_cases; cad/, stress/, lapsim/, simulink/, aero/, cfd/
tools/       sw_run.py and the C# SolidWorks harness (sw_harness/), README with every step
sim/         stress/ and motion/ reports
cfd/         Fluent set-up (PyFluent), journals, results, picture scripts
docs/        log.md (newest summary at the top), stress_frame.md, buildup_audit.md, wing_supports_plan.md, old_models_plan.md
media/       figures, GIFs, tables, SolidWorks views; cfd/ (CFD results, FINAL's pictures, supports/)
old_models/  the aero concepts A, B and D and run CP's old films: not part of the current car (see its README)
```

## Showcase

Every film below is a simulation or a CAD model. Nothing in them was built or tested.

### Car build-up

The final car assembled stage by stage in SolidWorks, from the frame tubes through the packaging envelopes to the wing supports and wings (CAD model, fixed camera).


**>>> UPLOAD VIDEO HERE: car_buildup.mp4 <<<**


### Suspension

![Suspension bump and steer](media/suspension_bump_steer.gif)

The front and rear corners through ±30 mm of wheel travel, then the front corner from lock to lock (MATLAB kinematics).

### Aerodynamics: smoke tunnel of the final car

Simulated smoke past FINAL (half-car CFD, run FINAL_bl1, steady RANS).


**>>> UPLOAD VIDEO HERE: smoke_FINAL.mp4 <<<**


### Aerodynamics: smoke around the final car

The camera goes once round the final car while simulated smoke flows past it (half-car CFD, mirrored; run FINAL_bl1, steady RANS).

**>>> UPLOAD VIDEO HERE: smoke_FINAL_orbit.mp4 <<<**


### Aerodynamics: C against the final car

C (run CP, flat-plate supports) above FINAL (lens supports), same seeds and camera.


**>>> UPLOAD VIDEO HERE: smoke_C_FINAL.mp4 <<<**


### Aerodynamics: rear-wing supports

CP's flat plate against the lens sections E, F and H, from the side and in section (half-car CFD).


**>>> UPLOAD VIDEO HERE: supports_rear.mp4 <<<**


### Aerodynamics: front-wing supports

CP's flat plate against the lens J, from the side and in section (half-car CFD).


**>>> UPLOAD VIDEO HERE: supports_front.mp4 <<<**


### Aerodynamics: the wake, CP_bl1 against the final car's supports

Underbody pressure, then a wake slice moving back from the rear wing: CP_bl1 (flat plates) against CPFF, FINAL's geometry (half-car CFD).


**>>> UPLOAD VIDEO HERE: wake_CP_bl1_CPFF.mp4 <<<**


### Lap-time simulation: autocross

FINAL round the FS-style autocross in real time, with speed, lateral and longitudinal g and the lap clock (MATLAB lap sim, four-wheel model, 61.48 s).


**>>> UPLOAD VIDEO HERE: lap_autocross.mp4 <<<**


### Lap-time simulation: fast circuit

FINAL round the fast circuit (MATLAB lap sim, four-wheel model, 83.16 s).


**>>> UPLOAD VIDEO HERE: lap_fast_circuit.mp4 <<<**


## Licence

By Mohammad (Moore) Hawwari. MIT for the source code: Python, MATLAB, C#, VBA macros and Fluent journals (`LICENSE`). CC BY 4.0 (`LICENSE-CAD`) for the CAD files (`cad/`, including the CFD geometry in `cad/step/cfd/` and `old_models/cad/`), the renders and images (`media/`, `old_models/media/`), `params/`, `sim/`, `cfd/results/`, `docs/`, and the data files anywhere in the repository (CSV, JSON, Markdown, PDF).
