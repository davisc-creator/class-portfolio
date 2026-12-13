# The Overlooked Numbers in Statcast

CS-215 Data Science final project by Carson and Solomon (December 2026). Using MLB Baseball Savant data, we looked at three numbers that get little attention: the speed gap between a pitcher's fastball and his secondary pitch, how a pitch's movement lines up with his arm angle, and the direction of a hitter's swing (attack direction).

## Links

- **Project page:** https://davisc-creator.github.io/class-portfolio/final-project/
- **Presentation slides:** https://docs.google.com/presentation/d/1Q3HKl5GZ4Q_iq4bE5dRUscpmSj1yuBCiQ9whxxPCpNw/edit
- **Notebooks** (open in Colab and choose Runtime > Run all):
  - [Pitch velocity gap](notebooks/Pitch_Velocity_Disparity_Analysis.ipynb) · [Open in Colab](https://colab.research.google.com/github/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Velocity_Disparity_Analysis.ipynb) (gets its data from `data/` when it runs)
  - [Pitch movement vs arm angle](notebooks/Pitch_Movement_Diff.ipynb) · [Open in Colab](https://colab.research.google.com/github/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Movement_Diff.ipynb) (gets its data from `data/` when it runs)
  - [Hitter attack direction](notebooks/Hitter_Attack_Direction.ipynb) · [Open in Colab](https://colab.research.google.com/github/davisc-creator/class-portfolio/blob/main/notebooks/Hitter_Attack_Direction.ipynb) (downloads its Savant data when it runs)
- **Data:** [`data/`](data/) holds the pitcher tables (built from 2,861,903 Savant pitches) and the attack direction leaderboards; see [`data/README.md`](data/README.md).

## Repository contents

| Path | What it is |
|---|---|
| `final-project.md`, `final-project/`, `_layouts/project.html` | The project web page, its plots, and its layout |
| `notebooks/` | The analysis notebooks, with outputs |
| `data/` | Cached data tables and a data README |
