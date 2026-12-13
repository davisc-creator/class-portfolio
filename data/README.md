# Data

Both tables were built from **2,861,903 Baseball Savant pitches** (2023–2026 regular seasons) using Savant's [Statcast search](https://baseballsavant.mlb.com/statcast_search) export. The raw pitch files are too large for GitHub, so only these summaries are stored here.

| File | One row per | Used by |
|---|---|---|
| `pitch_types.csv` | pitcher × team × season × pitch type (50+ pitches) | `notebooks/Pitch_Velocity_Disparity_Analysis.ipynb` |
| `pitcher_seasons.csv` | pitcher × team × season (200+ pitches) | `notebooks/Pitch_Velocity_Disparity_Analysis.ipynb` |

**2026 leaderboard files**, used by Part 1 of the velocity notebook and by the movement notebook. Both download them from this folder when they run:

| File | What it holds |
|---|---|
| `movement_data.csv` | 2026 pitchers with 200+ pitches and 50+ batters faced, one row per pitch type (velocity, movement, arm angle, whiffs, run value) |
| `RHP.csv`, `LHP.csv` | Right- and left-handed pitchers, used to add throwing hand |
| `per_pitcher_effectiveness.csv` | Savant custom pitcher leaderboard for 2026 (K%, whiff%, xwOBA and more) |

Key columns: `velo` (average release speed, mph), `whiff_rate` (misses / swings), `heart_cs_rate` (called strikes / pitches taken in the heart of the zone), `rv_per100` (pitcher run value per 100 pitches), plus movement and arm-angle columns.

**Attack direction data** isn't stored here. That notebook downloads the Savant leaderboards (2024–2026) and MLB Stats API standings when it runs, and its download cell lists the exact URLs.

Source: Baseball Savant / Statcast and the MLB Stats API. Data © MLB Advanced Media.
