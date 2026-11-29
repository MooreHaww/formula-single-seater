# Cornering balance study (variant FINAL, four-wheel steady-state model)

Written by `matlab/lapsim/cornering_balance_study.m`. Grip-limited corner speed from `cornering_balance.m`: lateral load transfer per axle (roll stiffness, roll centres, unsprung mass), tyre load sensitivity, limit set by the axle that reaches 100 % of its capacity first. `v_max` is capped by the power/drag top speed (147 km/h); `balance` = front-axle use minus rear-axle use at that speed, positive = understeer at the limit. `point-mass` is the old lap-sim answer (mu at the average wheel load, no transfer).

| R (m) | front weight | front aero | v grip (km/h) | v max (km/h) | lat g | limits | balance (%) | FO / FI / RO / RI (N) | point-mass (km/h) |
|---|---|---|---|---|---|---|---|---|---|
| 45 | 35.0 % | 0.35 (rear-heavy) | 115.0 | 115.0 | 2.31 | rear | -7.0 | 1547 / 377 / 3107 / 467 | 120.6 |
| 45 | 35.0 % | 0.40 (as filed) | 112.1 | 112.1 | 2.20 | rear | -14.6 | 1553 / 441 / 2944 / 435 | 120.6 |
| 45 | 35.0 % | 0.40 (target) | 111.9 | 111.9 | 2.19 | rear | -15.0 | 1553 / 444 / 2935 / 433 | 120.6 |
| 45 | 35.0 % | 0.55 (front-heavy) | 103.9 | 103.9 | 1.89 | rear | -32.6 | 1566 / 610 / 2508 / 351 | 120.6 |
| 45 | 42.2 % | 0.35 (rear-heavy) | 112.8 | 112.8 | 2.23 | front | +8.4 | 1746 / 359 / 2785 / 514 | 120.6 |
| 45 | 42.2 % | 0.40 (as filed) | 117.5 | 117.5 | 2.41 | front | +0.5 | 1902 / 399 / 2884 / 423 | 120.6 |
| 45 | 42.2 % | 0.40 (target) | 117.7 | 117.7 | 2.42 | rear | -0.1 | 1911 / 402 / 2888 / 418 | 120.6 |
| 45 | 42.2 % | 0.55 (front-heavy) | 107.6 | 107.6 | 2.02 | rear | -22.0 | 1866 / 605 / 2388 / 324 | 120.6 |
| 45 | 47.0 % | 0.35 (rear-heavy) | 108.8 | 108.8 | 2.07 | front | +16.4 | 1820 / 367 / 2491 / 553 | 120.6 |
| 45 | 47.0 % | 0.40 (as filed) | 112.5 | 112.5 | 2.21 | front | +10.0 | 1955 / 401 / 2553 / 480 | 120.6 |
| 45 | 47.0 % | 0.40 (target) | 112.7 | 112.7 | 2.22 | front | +9.5 | 1964 / 403 / 2557 / 475 | 120.6 |
| 45 | 47.0 % | 0.55 (front-heavy) | 110.8 | 110.8 | 2.15 | rear | -14.4 | 2097 / 590 / 2321 / 309 | 120.6 |
| 100 | 35.0 % | 0.35 (rear-heavy) | 343.8 | 147.3 (power) | 1.71 | rear | -3.6 | 1678 / 814 / 3289 / 1339 | 147.3 |
| 100 | 35.0 % | 0.40 (as filed) | 300.4 | 147.3 (power) | 1.71 | rear | -9.5 | 1776 / 911 / 3191 / 1242 | 147.3 |
| 100 | 35.0 % | 0.40 (target) | 298.1 | 147.3 (power) | 1.71 | rear | -9.8 | 1782 / 918 / 3185 / 1235 | 147.3 |
| 100 | 35.0 % | 0.55 (front-heavy) | 215.7 | 147.3 (power) | 1.71 | rear | -27.4 | 2093 / 1229 / 2874 / 924 | 147.3 |
| 100 | 42.2 % | 0.35 (rear-heavy) | 280.3 | 147.3 (power) | 1.71 | front | +7.1 | 1885 / 821 / 3078 / 1337 | 147.3 |
| 100 | 42.2 % | 0.40 (as filed) | 343.4 | 147.3 (power) | 1.71 | front | +1.2 | 1982 / 919 / 2980 / 1239 | 147.3 |
| 100 | 42.2 % | 0.40 (target) | 348.5 | 147.3 (power) | 1.71 | front | +0.8 | 1989 / 925 / 2974 / 1233 | 147.3 |
| 100 | 42.2 % | 0.55 (front-heavy) | 243.7 | 147.3 (power) | 1.71 | rear | -17.1 | 2300 / 1236 / 2663 / 921 | 147.3 |
| 100 | 47.0 % | 0.35 (rear-heavy) | 242.8 | 147.3 (power) | 1.71 | front | +14.0 | 2024 / 824 / 2936 / 1336 | 147.3 |
| 100 | 47.0 % | 0.40 (as filed) | 281.6 | 147.3 (power) | 1.71 | front | +8.1 | 2121 / 922 / 2838 / 1238 | 147.3 |
| 100 | 47.0 % | 0.40 (target) | 284.6 | 147.3 (power) | 1.71 | front | +7.7 | 2128 / 928 / 2832 / 1232 | 147.3 |
| 100 | 47.0 % | 0.55 (front-heavy) | 273.9 | 147.3 (power) | 1.71 | rear | -10.4 | 2439 / 1240 / 2521 / 921 | 147.3 |

## Aero balance target

`aero_balance_target` = 0.40 in `params/car_params.txt` (ESTIMATE/target, not a result). The neutral share is the front aero fraction at which both axles reach their grip limit together at the file's weight distribution (42.2 % front); it moves with the assumed tyre load sensitivity, CG height and roll stiffness split.

| R (m) | neutral front aero | as filed | v grip (km/h) | balance (%) | target | v grip (km/h) | balance (%) |
|---|---|---|---|---|---|---|---|
| 45 | 0.399 | 0.40 | 117.5 | +0.5 | 0.40 | 117.7 | -0.1 |
| 100 | 0.411 | 0.40 | 343.4 | +1.2 | 0.40 | 348.5 | +0.8 |

Lap time with the four-wheel corner limit, front aero share as filed against the target:

| track | as filed (s) | target (s) | change (s) |
|---|---|---|---|
| autocross | 61.50 | 61.53 | +0.03 |
| fast_circuit | 83.16 | 83.15 | -0.00 |

## Driver 100 mm forward (mass_budget moves, CG height follows)

| case | R (m) | front weight | CG z (mm) | v grip (km/h) | v max (km/h) | limits | balance (%) |
|---|---|---|---|---|---|---|---|
| as filed | 45 | 42.2 % | 324 | 117.5 | 117.5 | front | +0.5 |
| as filed | 100 | 42.2 % | 324 | 343.4 | 147.3 (power) | front | +1.2 |
| driver forward | 45 | 43.7 % | 324 | 115.7 | 115.7 | front | +3.6 |
| driver forward | 100 | 43.7 % | 324 | 319.9 | 147.3 (power) | front | +3.3 |

## Lap times with the four-wheel corner limit (`lapsim` option `four_wheel`)

| case | track | point-mass (s) | four-wheel (s) | cost (s) |
|---|---|---|---|---|
| as filed | autocross | 60.75 | 61.50 | +0.76 |
| as filed | fast_circuit | 83.14 | 83.16 | +0.02 |
| driver forward | autocross | 60.88 | 61.57 | +0.69 |
| driver forward | fast_circuit | 83.14 | 83.22 | +0.07 |

## Assumptions these numbers depend on

- tyre: mu_peak 1.40 at 750 N, load sensitivity exponent 0.10 (file starting values, no tyre data)
- cg_height 324 mm from the mass budget (24 % of the mass is a GUESS)
- roll-centre heights 60 / 79 mm (suspension_geometry static), held fixed with roll
- roll stiffness split 39 % front from ride frequencies 3.2 / 3.5 Hz; no anti-roll bars, tyre stiffness ignored
- aero (CFD FINAL_bl1 (Fluent half car, 989695 cells, force-converged)): ClA 4.133, CdA 1.684, balance 0.397 front as filed, target 0.40 (ESTIMATE/target); downforce adds load without lateral transfer
- steady state only: no yaw moment, no slip angles, no camber, no transient, no driver
- unsprung mass 22.2 kg per axle at wheel-centre height (all GUESS lines)
