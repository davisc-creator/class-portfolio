# Data

Both tables were built from **2,861,903 Baseball Savant pitches** (2023–2026 regular seasons), downloaded with Savant's [Statcast search](https://baseballsavant.mlb.com/statcast_search) CSV export and summarized in Python. The raw pitch files are far larger than GitHub allows, so only these summaries are stored here.

| File | One row per | Used by |
|---|---|---|
| `pitch_types.csv` | pitcher × team × season × pitch type (50+ pitches) | `notebooks/Pitch_Velocity_Disparity_Analysis.ipynb`, `notebooks/Pitch_Velocity_Disparity_Extended.ipynb` |
| `pitcher_seasons.csv` | pitcher × team × season (200+ pitches) | `notebooks/Pitch_Velocity_Disparity_Analysis.ipynb`, `notebooks/Pitch_Velocity_Disparity_Extended.ipynb` |

Key columns: `velo` (average release speed, mph), `whiff_rate` (misses / swings), `heart_cs_rate` (called strikes / pitches taken in the heart of the zone), `rv_per100` (pitcher run value per 100 pitches), plus movement and arm-angle columns.

**Attack direction data** is not stored here: `notebooks/Hitter_Attack_Direction.ipynb` downloads the Savant bat-tracking, custom and expected-stats leaderboards (2024–2026) and MLB Stats API standings itself the first time it runs. The exact URLs are in its "Download data" cell.

Source: Baseball Savant / Statcast and the MLB Stats API. Data © MLB Advanced Media.
