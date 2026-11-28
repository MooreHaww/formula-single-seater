# old_models: the aero concepts A, B and D

**Nothing in this folder is part of the current car.** The car is FINAL: variant C's wings on the as-built bodywork (run CP), with the F rear and J front lens-shaped wing supports. This folder holds the pictures, films, CFD geometry and Fluent cases of the concepts C was chosen from, plus the films and stills of run CP that FINAL replaced.

| Concept | What it was | CFD runs |
|---|---|---|
| A | no wings | A, A_probe |
| B | moderate wings | B and BX (older simplified bodywork), B_AB (as-built bodywork) |
| D | wake-tuned, steep diffuser | D (older bodywork, 14° diffuser), D_AB (as-built bodywork, 12° diffuser), D_bl1 |
| C (run CP) | maximum wings: the chosen concept | films and stills labelled "C" are of run CP; replaced by FINAL's |

**The evidence for the choice is not here:** the result tables and CSV rows stay where the code reads them. See `params/aero_variants.csv`, `params/aero_variants_simplified_BD.csv`, `cfd/results/`, `media/cfd/cfd_results.md`, `media/results_table.md` and `media/lap_as_built_BD.csv`. The README section "How C was chosen" summarises them.

## Layout

Every file keeps its original repo path under `old_models/`. For example, `media/cfd/vis/A_orbit.mp4` is now `old_models/media/cfd/vis/A_orbit.mp4`. The full list, with the reason for each file, is in `docs/old_models_plan.md`.

- `media/cfd/vis/`: stills (`A_*.png`, `B_*.png`, `C_*.png`, `D_*.png`), the A-B-C-D comparison (`compare_ABCD.png`, `.gif`, `.mp4`), films (orbit, sweep, build-up, smoke).
- `media/cfd/`: CFD geometry views and wake-plane pictures of the A, B and D runs.
- `media/accel_test_CP.png`: CP's acceleration plot (FINAL's is `media/accel_test_FINAL.png`).
- `cad/step/cfd/`: CFD geometry exports of A, B, B_AB, D and D_AB (`halfcar_*.step`, `fluid_*.step`, `faces_*.csv`, check reports).
- `cfd/cases/`: Fluent meshes, cases and data of the A, B and D runs, and their picture caches (`vis/`). These total about 4.5 GB and are **local only** (git-ignored).

## What is in git

- **Tracked:** stills, geometry exports, face tables and check reports, and `compare_ABCD.gif` (the README embeds it).
- **Ignored** (`.gitignore`, section "old_models"): every other MP4 and GIF, and `cfd/cases/`. Rebuild them with the commands below.

## Films already uploaded to GitHub

These were uploaded through the README editor for v1.0.0. They are hosted by GitHub and are not files in the repository:
- A-B-C-D comparison: https://github.com/user-attachments/assets/ba47a421-25e1-4267-8622-a06a7c22719d
- smoke tunnel A-B-D side by side: https://github.com/user-attachments/assets/eac0df49-c4b6-4f87-930a-9f305555b851

## Rebuilding

The generator code is in its usual place and still rebuilds A, B and D:
- **Geometry:** `.venv/Scripts/python cad/generate/cfd_variants.py --only A,B,D` writes to `cad/step/cfd/`.
- **Mesh and solve:** `.venv/Scripts/python cfd/fluent_halfcar.py all <run>` looks for the geometry in `cad/step/cfd/` first, then here. It writes new cases to `cfd/cases/`.
- **Pictures:** `.venv/Scripts/python cfd/visualise.py all` reads the A, B and D cases and caches from here when they are not in `cfd/cases/`. It writes every A, B, C (run CP) and D picture to `old_models/media/cfd/vis/`, and FINAL's to `media/cfd/vis/`.
- **Wake pictures:** `cfd/postprocess.py` writes the A, B and D wake pictures to `old_models/media/cfd/`.
- **Geometry views:** `.venv/Scripts/python cad/generate/render_cfd_views.py --dir old_models/cad/step/cfd --out old_models/media/cfd`.

Everything here is a simulation: half-car steady RANS on a Student mesh. Only the ranking of the variants is trustworthy.
