# Data

Both tables were built from **2,861,903 Baseball Savant pitches** (2023–2026 regular seasons), downloaded with Savant's [Statcast search](https://baseballsavant.mlb.com/statcast_search) CSV export and summarized in Python. The raw pitch files are far larger than GitHub allows, so only these summaries are stored here.

| File | One row per | Used by |
|---|---|---|
| `pitch_types.csv` | pitcher × team × season × pitch type (50+ pitches) | `notebooks/Pitch_Velocity_Disparity_Analysis.ipynb`, `notebooks/Pitch_Velocity_Disparity_Extended.ipynb` |
| `pitcher_seasons.csv` | pitcher × team × season (200+ pitches) | `notebooks/Pitch_Velocity_Disparity_Analysis.ipynb`, `notebooks/Pitch_Velocity_Disparity_Extended.ipynb` |

**2026 leaderboard files** (Baseball Savant Statcast search exports, used by Part 1 of `notebooks/Pitch_Velocity_Disparity_Analysis.ipynb` and by `notebooks/Pitch_Movement_Diff.ipynb`). Both notebooks download them from this folder when they run:

| File | What it holds |
|---|---|
| `movement_data.csv` | 2026 pitchers with 200+ pitches and 50+ batters faced, one row per pitch type (velocity, movement, arm angle, whiffs, run value) |
| `RHP.csv`, `LHP.csv` | Right- and left-handed pitchers, used to add throwing hand |
| `per_pitcher_effectiveness.csv` | Savant custom pitcher leaderboard for 2026 (K%, whiff%, xwOBA and more) |

Key columns: `velo` (average release speed, mph), `whiff_rate` (misses / swings), `heart_cs_rate` (called strikes / pitches taken in the heart of the zone), `rv_per100` (pitcher run value per 100 pitches), plus movement and arm-angle columns.

**Attack direction data** is not stored here: `notebooks/Hitter_Attack_Direction.ipynb` downloads the Savant bat-tracking, custom and expected-stats leaderboards (2024–2026) and MLB Stats API standings itself the first time it runs. The exact URLs are in its "Download data" cell.

Source: Baseball Savant / Statcast and the MLB Stats API. Data © MLB Advanced Media.
