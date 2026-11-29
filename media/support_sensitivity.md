# Wing supports: lap-time and balance sensitivity (CP_bl1 vs CPF vs CPFF vs CPG)

Written by `matlab/lapsim/support_sensitivity.m` on 2026-11-29, at the current mass and CG of `params/car_params.txt`. Written as a sensitivity study; since 2026-11-28 the CAD has the F and J supports and **FINAL (= CPFF's geometry, run FINAL_bl1) is the default car**, so the CPFF column is the car. CPF = CP with the F rear-wing supports; CPFF = CPF plus the front-wing supports of the front-wing round; CPG = CP with the ridged G rear-wing supports (run G_bl1ta, also mesh fix A). CPFF's F and J supports are in the CAD since 2026-11-28; CPF (F alone) and CPG are CFD only. All cars come from runs meshed with 1 prism layer (CP_bl1, F_bl1, CPFF_bl1, G_bl1ta); everything else (mass, tyres, roll centres, lap-sim settings) is the same. CP's own run-to-run aero spread is about 2.2 % in ClA; only the ranking of CFD variants is trustworthy. **Band** = the largest change in that result when CP_bl1's ClA or CdA is raised, or its front share lowered, by 2.2 % (one at a time); a difference inside the band is not claimed.

| car | ClA | CdA | front share | ClA vs CP_bl1 | CdA vs CP_bl1 | front share vs CP_bl1 |
|---|---|---|---|---|---|---|
| CP_bl1 | 3.977 | 1.667 | 0.431 | +0.0 % | +0.0 % | +0.000 |
| CPF | 4.154 | 1.688 | 0.393 | +4.5 % | +1.3 % | -0.038 |
| CPFF | 4.133 | 1.684 | 0.397 | +3.9 % | +1.0 % | -0.034 |
| CPG | 4.131 | 1.695 | 0.399 | +3.9 % | +1.7 % | -0.032 |

| track | model | CP_bl1 (s) | CPF (s) | CPFF (s) | CPG (s) | CPF - CP_bl1 (s) | CPFF - CP_bl1 (s) | CPG - CP_bl1 (s) | 2.2 % band (s) |
|---|---|---|---|---|---|---|---|---|---|
| skidpad | point-mass | 4.889 | 4.878 | 4.880 | 4.880 | -0.011 (beyond) | -0.009 (beyond) | -0.009 (beyond) | 0.005 |
| skidpad | four-wheel | 5.013 | 4.986 | 4.989 | 4.990 | -0.027 (beyond) | -0.024 (beyond) | -0.023 (beyond) | 0.005 |
| autocross | point-mass | 61.031 | 60.713 | 60.749 | 60.762 | -0.318 (beyond) | -0.282 (beyond) | -0.269 (beyond) | 0.132 |
| autocross | four-wheel | 62.037 | 61.424 | 61.485 | 61.511 | -0.612 (beyond) | -0.552 (beyond) | -0.526 (beyond) | 0.130 |
| fast circuit | point-mass | 82.985 | 83.188 | 83.139 | 83.299 | +0.203 (inside) | +0.154 (inside) | +0.314 (inside) | 0.513 |
| fast circuit | four-wheel | 83.072 | 83.208 | 83.156 | 83.314 | +0.136 (inside) | +0.084 (inside) | +0.242 (inside) | 0.506 |

CPFF - CPF (what the front supports add to the rear ones), s: skidpad point-mass +0.001 (inside); skidpad four-wheel +0.003 (inside); autocross point-mass +0.036 (inside); autocross four-wheel +0.060 (inside); fast circuit point-mass -0.049 (inside); fast circuit four-wheel -0.052 (inside); band as above.

| car | R (m) | front aero | v grip (km/h) | v max (km/h) | limits | balance (%) | neutral front aero | balance 2.2 % band (points) |
|---|---|---|---|---|---|---|---|---|
| CP_bl1 | 45 | 0.431 | 113.9 | 113.9 | rear | -5.5 | 0.399 | 1.6 |
| CP_bl1 | 100 | 0.431 | 318.7 | 147.9 | rear | -3.1 | 0.411 | 1.2 |
| CPF | 45 | 0.393 | 117.3 | 117.3 | front | +1.2 | 0.400 | 1.6 |
| CPF | 100 | 0.393 | 340.2 | 147.2 | front | +1.7 | 0.411 | 1.2 |
| CPFF | 45 | 0.397 | 117.5 | 117.5 | front | +0.5 | 0.399 | 1.6 |
| CPFF | 100 | 0.397 | 343.4 | 147.3 | front | +1.2 | 0.411 | 1.2 |
| CPG | 45 | 0.399 | 117.7 | 117.7 | front | +0.1 | 0.399 | 1.6 |
| CPG | 100 | 0.399 | 346.4 | 147.0 | front | +0.9 | 0.411 | 1.2 |

Balance = front-axle use minus rear-axle use at the limit (positive = understeer). Weight distribution, CG, roll centres and tyres as filed for all cars.
