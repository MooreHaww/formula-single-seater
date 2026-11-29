# README statements made stale by FINAL as the default car (2026-11-28)

## 2026-11-29 (later): films re-rendered without "the CAD has no supports"

The five uploaded films below carried the false footer "CFD only: the CAD has no supports" (or "FINAL ... CFD only"); they were re-rendered with the corrected wording, so their old upload links were replaced by markers. No README prose carried the statement.

| Line | Old | New |
|---|---|---|
| 354 | user-attachments link `dcbb599d-...` (smoke_FINAL) | `**>>> UPLOAD VIDEO HERE: smoke_FINAL.mp4 <<<**` |
| 369 | link `9b10d0ed-...` (smoke_C_FINAL) | `**>>> UPLOAD VIDEO HERE: smoke_C_FINAL.mp4 <<<**` |
| 377 | link `c5b9cab8-...` (supports_rear) | `**>>> UPLOAD VIDEO HERE: supports_rear.mp4 <<<**` |
| 385 | link `0fd92e84-...` (supports_front) | `**>>> UPLOAD VIDEO HERE: supports_front.mp4 <<<**` |
| 393 | link `f51b1433-...` (wake) | `**>>> UPLOAD VIDEO HERE: wake_CP_bl1_CPFF.mp4 <<<**` |

## 2026-11-29: README lines changed after the packaging fix (CG re-run)

**Status: done (2026-11-29, CG re-run session).** The packaging fix moved the CG with driver from 894.9 / 319.9 mm (42.26 % front) to 895.9 / 323.7 mm (42.20 %); the mass is unchanged (302.56 kg). Everything that depends on the CG was re-run with FINAL's aero, and the README lines below were changed in place. Line numbers are those of the edited `README.md` (old and new numbering agree up to line 245; a 6-line bullet was inserted at 246). Sources: `media/final_car_comparison.md` (now with the CG effect in two steps, 11-28 and 11-29), `media/results_table.md`, `media/lap_time_table.md`, `sim/stress/frame_fe_report.txt`, `media/showcase/lap_video_report.txt`. The CAD session's own README edits (mass row 77, packaging study, clash bullet 245) are not listed here.

| Line | Statement | Old | New |
|---|---|---|---|
| 10 | Headline lap times | autocross 61.46 s four-wheel | 61.48 s |
| 73 | Results "re-run on" | 2026-11-28, at the reconciled CG | 2026-11-29, at the CG after the packaging fixes |
| 79 | Autocross row | 61.46 s four-wheel | 61.48 s |
| 82 | Simulink 75 m against MATLAB | 4.3476 s against 4.3476 s | 4.3456 s against 4.3456 s |
| 84 | Cornering balance at 45 m | 117.4 km/h, +0.6 %, neutral at 40.0 % | 117.5 km/h, +0.5 %, neutral at 39.9 % (still front axle first; FINAL 39.7 %) |
| 86 | Ride | wheel rates 21.36 / 36.87 N/mm, roll split 38.7 % | 21.32 / 36.92 N/mm, 38.6 % |
| 98 | CG effect definition | 2026-11-28 step only | adds the 2026-11-29 step (319.9 → 323.7 mm, 42.26 → 42.20 %): at most +0.02 s per lap, −0.16 points of 45 m balance |
| 109 | Skidpad four-wheel row | 5.013 / 5.016 / 5.010 / 4.986; CG +0.003 | 5.013 / 5.019 / 5.013 / 4.989; CG +0.006; aero −0.024 (same) |
| 110 | Autocross point-mass row | 61.165 / 61.037 / 60.754; CG +0.037; aero −0.283 | 61.159 / 61.031 / 60.749; CG +0.031; aero −0.282 |
| 111 | Autocross four-wheel row | 62.155 / 62.012 / 61.462; CG +0.047; aero −0.550 | 62.179 / 62.037 / 61.485; CG +0.072; aero −0.552 |
| 112 | Fast circuit point-mass row | 82.975; CG +0.003 | 82.974; CG +0.002 (aero +0.154, same) |
| 113 | Fast circuit four-wheel row | 83.068 / 83.065; CG −0.008; layer −0.003; aero +0.091 | 83.076 / 83.072; CG 0; layer −0.004; aero +0.084 |
| 114 | 0–100 row | 3.492 / 3.486 / 3.460; CG +0.020 | 3.489 / 3.483 / 3.457; CG +0.017 (aero −0.026, same) |
| 115 | Grip speed at 45 m row | 113.1 / 114.0 / 117.4; CG +0.1; aero +3.4 | 112.9 / 113.9 / 117.5; CG 0; aero +3.6 |
| 116 | Balance at 45 m row | −5.67 / −5.38 / +0.63; CG +0.75; aero +6.01 | −5.83 / −5.54 / +0.46; CG +0.59; aero +6.00 |
| 118 | Frame FoS bump row | 2.652 / 2.672 / 2.672 / 2.672; CG +0.020 | 2.638 / 2.667 / 2.667 / 2.667; CG +0.028 (old column moved: frame_fe bug fix, see the log) |
| 119 | Frame FoS cornering row | 4.151 / 4.110 / 4.080 / 3.954; CG −0.041; layer −0.031; aero −0.126 | 4.122 / 4.084 / 4.054 / 3.929; CG −0.038; layer −0.030; aero −0.125 |
| 120 | Frame FoS braking row | 4.949 / 5.034 / 4.936 / 4.560; CG +0.085; aero −0.376; band 0.082 | 4.932 / 5.043 / 4.945 / 4.568; CG +0.111; aero −0.377; band 0.083 |
| 121 | Following penalty autocross row | 2.149 / 2.126 / 2.141; CG +0.006 | 2.148 / 2.125 / 2.140; CG +0.005 |
| 122 | Following penalty fast circuit row | FINAL 1.149 | 1.148 |
| 129 | Fast circuit, FINAL slower than CP_bl1 | 0.09 to 0.15 s | 0.08 to 0.15 s |
| 131 | CG effect size | at most +0.05 s per lap | at most +0.07 s per lap |
| 133 | Old column against v1.0.0 | 0.03 in the lowest FoS (2.62 against 2.65) | 0.02 (2.62 against 2.64) |
| 145 | How C was chosen, autocross | A 66.64 s | A 66.63 s |
| 156 | Dirty air, B | +1.70 s | +1.69 s |
| 179 | Torsion and mass | "identical at the old and the new CG" | "changes by less than 0.001 Nm/deg between the old and the new CG" (1476.2697 / 1476.2690 / 1476.2695) |
| 180 | Diagonals' mass on the autocross | 60.53 to 60.75 s | 60.52 to 60.75 s (+0.23 s, same) |
| 181 | Stress loads | at the reconciled CG | at the CG after the packaging fixes |
| 185 | Frame table, cornering | 110 MPa, FoS 3.95 | 111 MPa, FoS 3.93 |
| 186 | Frame table, braking | FoS 4.56 | FoS 4.57 (95 MPa, same) |
| 209–211 | Packaging study, clashes needing a frame change | chain; halfshafts vs diagonals and pushrods; rack "overlaps" a diagonal | chain **and diff sprocket**; halfshafts vs pushrods and diagonals; rack **8.4 mm** from the diagonal (10 mm wanted) |
| 241 | Balance limit | +0.6 / +1.3 %; 0.3 points; neutral 0.400 | +0.5 / +1.2 %; 0.25 points; neutral 0.3995 |
| 246–251 | Assumptions and limits | (none) | **new bullet**: not checked after the packaging fix (T4.2 cockpit templates, 915 mm pedal distance, HV/LV separation of the LV box, U-joint steering angles, damper anchors and motion ratio) |
| 263 | Suspension limit, roll split | 38.7 % front | 38.6 % front |
| 272 | Future work, clashes | "Fix the 20 remaining packaging clashes. They need frame or hardpoint changes" (wrong for the 8 artefacts) | "Fix the 12 remaining static packaging clashes" (frame or hardpoint changes, rack 8.4 mm, chain and diff sprocket) + the 8 artefacts and their fix |
| 340 | Car build-up video | user-attachments link `8d40dde5-...` (old film) | `**>>> UPLOAD VIDEO HERE: car_buildup.mp4 <<<**` |
| 398 | Autocross film caption | 61.46 s | 61.48 s |
| 401 | Autocross video | user-attachments link `804433ae-...` | `**>>> UPLOAD VIDEO HERE: lap_autocross.mp4 <<<**` |
| 409 | Fast circuit video | user-attachments link `05591a35-...` | `**>>> UPLOAD VIDEO HERE: lap_fast_circuit.mp4 <<<**` |

Not changed (checked): headline mass, aero, skidpad, 0–100 and frame lines (8–11); the aero tables; fast circuit times (83.14 / 83.16 s); 75 m 4.35 s; following penalties +2.14 / +1.15 s; lowest FoS 2.67; torsion 1476 Nm/deg; the limiting axle (still front at 45 and 100 m); grip ±10 % (3.83 / 3.17 s).

**Status: done (2026-11-28, v1.1.0 README rewrite).** Every item below is fixed in the rewritten `README.md`; the line numbers refer to the old README. The `docs/stress_frame.md` items (last table) are fixed too. Some items were not corrected in place: their section is gone, and its content is now in the new "Results" and "How C was chosen" sections. These are the old frame-diagonal lap table, the CPF sensitivity bullets and the A-B-D film captions.

Since 2026-11-28 the default car is **FINAL** (`default_car()`: CP's bodywork and wings with the F rear and J front wing supports, aero row FINAL from CFD run FINAL_bl1), at the reconciled CG of `params/car_params.txt`: 302.56 kg (unchanged), CG with driver x 894.9 mm, z 319.9 mm, 42.26 % front (was 901.5 / 308.9 mm, 41.84 %). The lap sim, cornering balance, load cases, frame stress, accel, Simulink and lap films were re-run. The README text was **not** rewritten; this list is for that job.

Line numbers are those of `README.md` as committed in aa026147. "New" values are FINAL at the new CG unless the line says otherwise. Sources: `media/final_car_comparison.md` (old vs new, with the aero and CG effects separated and the noise bands), `media/lap_time_table.md`, `media/results_table.md`, `media/lap_as_built_BD.csv`, `media/cornering_balance.md`, `media/support_sensitivity.md`, `sim/stress/frame_fe_report.txt`, `media/showcase/lap_video_report.txt`.

**FINAL is a 1-prism-layer run (FINAL_bl1)**, so wherever the README sets FINAL beside CP, the fair aero reference is CP_bl1 (ClA 3.977, CdA 1.667, front 0.431), not the 2-layer CP row (3.892 / 1.661 / 0.433). The README's "old" values are CP's row at the v1.0.0 CG (311.3 mm); the comparison's "old" column is CP's row at the pre-reconciliation CG (308.9 mm). They differ by at most 0.01 s in lap time and 0.03 in the lowest factor of safety (2.62 vs 2.65).

## Results table and headline numbers

| Line | Statement | Old value | New value |
|---|---|---|---|
| 49 | `run_all('test')` comment | 27 self-tests | 29 self-tests (30 with the Simulink one; `default_car` and `final_car_comparison` added) |
| 56 | "as of" date of the results | 2026-11-25 | 2026-11-28 for the lap, balance, load, stress, accel and following rows |
| 60 | Mass row, last sentence | "The lap times and loads in this README were computed with the v1.0.0 CG and not re-run" | re-run on 2026-11-28 at the reconciled CG with FINAL (sentence to drop or reword) |
| 63 | Frame, lowest factor of safety | 2.62, bump case | 2.67, bump case (163 MPa, RRK-RT1_L). The bump case has no aero, so this is the CG effect only (+0.02 against 2.65 at the old CG) |
| 69 | Aero row: car and values | CP: ClA 3.89, CdA 1.66, L/D 2.34, 43 % front | FINAL (run FINAL_bl1, 1 layer): ClA 4.13, CdA 1.68, L/D 2.45, 40 % front (0.397). Against CP_bl1: ClA +3.9 % (beyond the 2.2 % spread), CdA +1.0 % (inside), front share -3.4 points (beyond) |
| 70 | Autocross, "as built (CP)" | 61.12 s point-mass, 62.12 s four-wheel | FINAL: 60.75 s point-mass, 61.46 s four-wheel |
| 71 | Fast circuit, "as built (CP)" | 82.97 s / 83.08 s | FINAL: 83.14 s / 83.16 s (slower than CP_bl1 by +0.15 / +0.09 s, inside the 0.51 s band: not claimed) |
| 72 | Wings worth A to C, autocross / fast circuit | 5.60 s / 1.63 s | 5.61 s / 1.63 s (A and C at the new CG) |
| 73 | Skidpad / 75 m / 0-100, "as built (CP)" | 4.89 s / 4.35 s; 3.47 s | FINAL: 4.88 s / 4.35 s; 0-100 km/h 3.46 s (`accel_test`: 75 m 4.348 s) |
| 74 | Simulink 75 m vs MATLAB (CP) | 4.3499 s vs 4.3499 s | FINAL: 4.3476 s vs 4.3476 s (difference -0.00 %) |
| 75 | Following one car length (CP) | 64 % (CP's wake); +2.14 s autocross, +1.21 s fast circuit | FINAL's own wake (run FINAL_bl1): 66 % (q-ratio 0.661); +2.14 s autocross, +1.15 s fast circuit |
| 76 | Cornering balance at 45 m (CP) | 112.9 km/h, rear axle at its limit first, balance -6.5 %; neutral at 39 % front aero against the 43 % CP has | FINAL: 117.4 km/h, **front axle at its limit first**, balance +0.6 % (nearly neutral); neutral at 40.0 % front aero against the 39.7 % FINAL has |

## Lap times, aero variants (lines 80-93)

The CG change moves every variant slightly (A to D included); FINAL is a new column.

| Line | Statement | Old value | New value |
|---|---|---|---|
| 82 | "CP is the car as built ... the reference everywhere else in the repo (load cases, stress cases, cornering balance, sensitivity)" | CP | FINAL is the car and the reference (`default_car()`); CP stays available by name as the comparison car |
| 86 | Table header | last column "**CP as built**" | add "**FINAL (the car)**"; CP becomes "CP (2-layer row)" |
| 88 | skidpad A / B / C / D / CP | 5.12 / 4.92 / 4.89 / 4.89 / 4.89 s | 5.12 / 4.92 / 4.89 / 4.89 / 4.89 s; FINAL 4.88 s |
| 89 | accel 75 m | 4.41 / 4.34 / 4.35 / 4.34 / 4.35 s | 4.43 / 4.35 / 4.36 / 4.36 / 4.36 s; FINAL 4.35 s |
| 90 | autocross | 66.59 / 61.72 / 60.99 / 60.90 / 61.12 s | 66.64 / 61.76 / 61.03 / 60.94 / 61.16 s; FINAL 60.75 s |
| 91 | fast circuit | 84.15 / 79.90 / 82.52 / 84.26 / 82.97 s | 84.15 / 79.90 / 82.52 / 84.26 / 82.97 s; FINAL 83.14 s |
| 93 | SOLIDWORKS bodywork cost against C | 0.13 s autocross, 0.45 s fast circuit | unchanged (0.13 / 0.45 s) |

## B, D and CP on the same bodywork (lines 95-119)

| Line | Statement | Old value | New value |
|---|---|---|---|
| 95 | Heading | B, D and CP | B, D, CP, CP_bl1 and FINAL (the table in `media/results_table.md` now has CP_bl1 and FINAL columns) |
| 104 | Skidpad / autocross / fast circuit: B, D, CP, B old, D old | 4.92 / 61.72 / 79.90; 4.89 / 60.90 / 84.26; 4.89 / 61.12 / 82.97; 4.92 / 61.64 / 79.79; 4.88 / 60.65 / 84.31 | 4.92 / 61.76 / 79.90; 4.89 / 60.94 / 84.26; 4.89 / 61.16 / 82.97; 4.92 / 61.68 / 79.79; 4.88 / 60.68 / 84.31. New: CP_bl1 4.89 / 61.04 / 82.99; FINAL 4.88 / 60.75 / 83.14 |
| 105 | Following penalty, autocross / fast circuit: B, D, CP, B old, D old | +1.69 / +1.14; +2.14 / +1.14; +2.14 / +1.21; +1.80 / +1.22; +2.21 / +1.09 | +1.70 / +1.14; +2.15 / +1.14; +2.15 / +1.21; +1.81 / +1.23; +2.21 / +1.09. New: CP_bl1 +2.13 / +1.21; FINAL +2.14 / +1.15 |
| 103 | Wake q-ratio at 1 / 2 / 3 L | CP 0.64 / 0.92 / 0.98 | unchanged for CP; FINAL (run FINAL_bl1) 0.66 at 1 L (2 and 3 L in `cfd/results/wake_cfd.csv`, not re-read here) |
| 110 | D's lead over CP (skidpad, autocross) | 0.01 s and 0.22 s | unchanged for CP (0.01 / 0.22 s); but FINAL (60.75 s) is now faster than D (60.94 s) on the autocross, so "D is fastest on the skidpad and autocross" no longer holds against the car |
| 114 | CP and D at 1 L: q-ratio, autocross penalty | 0.64 / 0.65, +2.14 s each | 0.64 / 0.65, +2.15 s each; FINAL 0.66, +2.14 s |
| 117 | "**CP is the chosen car.**" | CP | FINAL is the car (CP with the F and J supports) |

## Frame torsion diagonals (lines 121-131)

| Line | Statement | Old value | New value |
|---|---|---|---|
| 128 | Autocross, "as built (CP)", point-mass / four-wheel, before / after | 60.90 / 61.97 s, 61.12 / 62.12 s | FINAL: 60.53 / 61.30 s, 60.75 / 61.46 s |
| 129 | Fast circuit, before / after | 82.87 / 82.99 s, 82.97 / 83.08 s | FINAL: 83.07 / 83.08 s, 83.14 / 83.16 s |
| 131 | Cost of the added mass, autocross | +0.22 s | +0.23 s (FINAL) |
| 125 | Torsional stiffness 834 / 1476 Nm/deg | 834 / 1476 | unchanged: torsion does not depend on the mass positions (identical to the last bit at the old and new CG) |

## Media and film captions

| Line | Statement | Old value | New value |
|---|---|---|---|
| 157 | Build-up film caption | "The as-built car (CP) assembled stage by stage" | the film is of the CAD with the F and J supports (line 7 already says "the final car"): FINAL |
| 169 | Variants picture caption | "C (the chosen car's run, CP)" | the chosen car is FINAL; CP is C's wings on the as-built bodywork |
| 181 | Smoke film caption | "the chosen car, CP" | the chosen car is FINAL (the film still shows CP, labelled C) |
| 193 | Smoke C vs FINAL caption, last sentence | "The lap sim still uses CP until the CAD mass is updated." | the lap sim uses FINAL since 2026-11-28 (sentence to drop) |
| 205 | Lap films caption | "The as-built car (CP) round the autocross and the fast circuit" | FINAL; films remade 2026-11-28 (autocross 61.46 s, fast circuit 83.16 s four-wheel, 1.07 / 1.00 MB, git-ignored). The two embedded GitHub video links (lines 199, 202) still point at the CP films: re-upload needed |

## Assumptions and limits

| Line | Statement | Old value | New value |
|---|---|---|---|
| 213 | Tyres: grip -10 % / +10 % on the autocross | +3.8 s / -3.2 s | unchanged (+3.83 / -3.17 s, FINAL) |
| 213 | "The sign of the cornering balance (rear axle limits first)" | rear axle limits first | FINAL: front axle limits first at 45 and 100 m, nearly neutral (+0.6 / +1.3 %); the sign now hangs on 0.3 points of aero balance (0.397 against neutral 0.400) |
| 229 | Roll stiffness split | 38 % front | 39 % front (38.7 %; the springs are sized to 3.2 / 3.5 Hz at the new sprung masses: wheel rates 21.36 / 36.87 N/mm, was 21.10 / 37.18) |

## Wing supports sections

| Line | Statement | Old value | New value |
|---|---|---|---|
| 270 | "a sensitivity result for the next version, not the released car. CP stays the default aero car everywhere" | CP default | FINAL (= CPFF's geometry, run FINAL_bl1) is the default; the CPFF column of `media/support_sensitivity.md` is the car |
| 276 | CPF vs CP_bl1: skidpad, autocross; spread | -0.01 / -0.03 s, -0.32 / -0.61 s; 0.005 / 0.13 s | unchanged at two decimals (-0.011 / -0.027, -0.319 / -0.607 s; 0.005 / 0.13 s) |
| 277 | 45 m balance CP_bl1 to CPF; grip speed; band | -6.2 % to +0.4 %; 113.8 to 117.9 km/h; 1.5 points | -5.4 % to +1.4 %; 114.0 to 117.2 km/h; 1.6 points |
| 278 | CPF fast circuit, point-mass / four-wheel | +0.20 s / +0.13 s | +0.20 s / +0.14 s |
| 298 | CPFF vs CPF 45 m balance; band | -0.3 % vs +0.4 %, band 1.5 points | +0.6 % vs +1.4 %, band 1.6 points (CPFF now front-limited, as FINAL) |
| 299 | "Row `CPFF` ... is CFD only; CP stays the default" | CP default | FINAL is the default (row FINAL = CPFF's geometry) |

## Outside the README (not part of the README job, listed so they are not missed)

| File, line | Statement | Old value | New value |
|---|---|---|---|
| `docs/stress_frame.md` 140 | load set | "302.6 kg ... as-built aero, CP (ClA 3.89, 43 % front)" | 302.56 kg at the reconciled CG (319.9 mm), FINAL aero (ClA 4.13, 40 % front) |
| `docs/stress_frame.md` 144 | Cornering 1.6 g | 106 MPa, FoS 4.09, 1.15 mm at FS2_L_R | 110 MPa (RRK-RT1_R), FoS 3.95, 0.97 mm at FBT_R |
| `docs/stress_frame.md` 145 | Braking 1.5 g | 88 MPa, FoS 4.93, 0.47 mm | 95 MPa (RRK-RT1_L), FoS 4.56, 0.47 mm |
| `docs/stress_frame.md` 146 | Bump 3 g | 166 MPa, FoS 2.62, 0.35 mm | 163 MPa (RRK-RT1_L), FoS 2.67, 0.34 mm |
| `docs/stress_frame.md` 147 | Corner + brake | 106 MPa, FoS 4.10, 1.41 mm | 100 MPa (FS2_L-FH_L_R), FoS 4.35, 1.24 mm at FS2_L_R |
