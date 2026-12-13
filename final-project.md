---
layout: project
title: "The Overlooked Numbers in Statcast"
permalink: /final-project/
---

# The Overlooked Numbers in Statcast

### What MLB tracking data says about the direction of a hitter's swing, and the speed and movement of a pitcher's pitches

*Carson and Solomon · CS-215 Data Science final project · December 2026*

[Notebooks and data on GitHub](https://github.com/davisc-creator/class-portfolio) ·
[Attack direction notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Hitter_Attack_Direction.ipynb) ·
[Velocity gap notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Velocity_Disparity_Analysis.ipynb) ·
[Pitch movement notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Movement_Diff.ipynb)

---

## Background

Every MLB pitch is tracked by cameras, and since 2024 so is the bat: how fast it moves and which way it points at contact. All of it is public on [Baseball Savant](https://baseballsavant.mlb.com/), which gets its data directly from MLB.

Most talk about this data is about exit velocity, spin rate and bat speed. We looked at three ideas that get far less attention, but that we think can have a large impact. Our questions:

1. At the same bat speed, do hitters who aim their swing toward the opposite field hit the ball better?
2. Do *teams* that swing that way score more runs and win more games?
3. Does a bigger speed gap between a pitcher's fastball and his off-speed pitch get more swings and misses and more frozen hitters?
4. Does a big speed gap help pitchers who don't throw very hard the most?
5. How closely does a pitch's movement follow the pitcher's arm angle?
6. Does a bigger gap between arm angle and movement direction make a pitch more effective?
7. For four-seam fastballs, how does more "rise" (induced vertical break) change whiffs and the damage hitters do?

## The data

- **2,861,903 pitches** from the 2023–2026 regular seasons, downloaded from Baseball Savant's [Statcast search](https://baseballsavant.mlb.com/statcast_search) and summarized into one row per pitcher, per season, per pitch type. No games were missing, and all 30 teams appear every season.
- **Bat-tracking and hitting leaderboards** from Savant, 2024–2026: 1,381 hitter-seasons (100+ plate appearances).
- **Wins and runs** for every team from the [MLB Stats API](https://statsapi.mlb.com/).
- **Pitch movement and arm angle** data from Savant for 2026: one row per pitcher and pitch type (200+ pitches).

A few terms used below:

| Term | Plain meaning |
|---|---|
| **Attack direction** | The left-right angle of the bat at contact, in degrees. Negative = aimed toward the pull side, positive = toward the opposite field. |
| **xwOBA** | "Expected" hitting value: how good a hitter's contact was, judged only by how hard and at what angle he hit the ball. Higher is better; league average is about .315. |
| **Whiff rate** | Share of swings that miss the ball completely. |
| **Heart called-strike rate** | Share of pitches down the middle of the strike zone that the hitter *takes* for a strike. It measures how often a pitcher freezes a hitter on a hittable pitch. |
| **Arm angle** | The angle of the pitcher's arm at release: near 90° is straight over the top, near 0° is sidearm. |
| **Induced vertical break** | How much a pitch "rises" compared with a pitch thrown with no spin. |
| **Run value per 100 pitches** | Runs a pitch saves (or costs) the pitcher over 100 pitches compared with an average pitch. |
| **Velocity gap** | Speed of a pitcher's fastball minus the speed of his off-speed pitch (changeup, slider, curveball…). |

## How we did it

Four seasons of pitch data is close to three million rows, too much to download every time we opened a notebook. So we pulled it from Baseball Savant once and saved smaller tables (one row per pitcher-season and per pitch type) in the [`data/`](https://github.com/davisc-creator/class-portfolio/tree/main/data) folder, so anyone can rerun our work. We checked that no games, teams or players were missing or counted twice, then paired each hitter's swing with how well he hit that season, and each team's average swing with its wins.

For each question we started with a simple chart, then used regression to compare like with like, such as two hitters with the same bat speed. Then we tried to break each result: season by season, with only everyday players, and comparing each player only with himself.

---

## Finding 1: Aiming toward the opposite field helps a little, but only at the same bat speed

First, a sanity check: does attack direction measure what it should? Yes. Hitters who aim toward the pull side really do pull more of their balls in play (correlation −0.65).

![Attack direction vs pull percentage](img/ad_pull_validity.png)

On its own, though, attack direction barely separates good hitters from bad ones. Hover over the points below: there are great and poor hitters at every angle.

<iframe src="{{ '/final-project/ad_scatter.html' | relative_url }}" width="100%" height="520" style="border:none;"></iframe>

When hitters are grouped into 2° bins, a pattern appears. Average xwOBA climbs from about .291 for the most extreme pull-side swings to about .314 near 0°, then levels off.

![Average xwOBA by attack direction bin](img/ad_binned_xwoba.png)

The catch is that pull-side hitters also swing a little harder, and bat speed is the biggest single driver of good contact. So we compared hitters **at the same bat speed and swing angle**. There, a swing aimed 4.3° more toward the opposite field (one standard deviation) goes with **+.006 xwOBA**, slightly more hard-hit balls, and about 0.8 points more strikeouts.

That is small, and it shows up mostly in *expected* stats. Opposite-field swings bring more ground balls and fewer fly balls, so actual slugging doesn't rise.

It held up every way we tried to break it: each season, regulars only (500+ plate appearances), with an extra swing measure, and comparing each hitter only with himself.

![Robustness checks for the attack direction effect](img/ad_robustness.png)

*Each dot is the effect estimated a different way. All of them stay right of the red zero line.*

**But changing your attack direction doesn't seem to help.** Attack direction is one of the most stable things about a hitter (year-to-year correlation 0.82). Hitters who did change it pulled the ball more or less, but their xwOBA didn't follow (correlation 0.04).

![Attack direction stability and change](img/ad_stability.png)

## Finding 2: For teams, attack direction doesn't matter

Averaged across a lineup, attack direction has no link to winning (r = 0.03), expected wins (r = 0.04) or runs per game. We thought, since the 2026 Brewers, who were the most opposite-field team in three seasons, won 103 games, that 2026 looked like a trend. Without them, that year's correlation drops from 0.24 to 0.04. Team **bat speed**, not direction, predicts runs.

![Team attack direction vs xwOBA, win %, and Pythagorean wins](img/ad_teams.png)

## Finding 3: Bigger speed gaps freeze hitters on the slow pitch

We initially began with just 2026, which had 343 pitchers. The gap depends mostly on how fast the off-speed pitch is, since harder throwers also throw harder secondaries. That season, a bigger gap went with more strikeouts (correlation 0.13) and fewer chases outside the zone (−0.20), but nothing else, so we expanded to four seasons.

![Velocity gap by season, by type of secondary pitch, and by the secondary's movement](img/velo_distribution.png)

*Curveballs, sweepers and slurves create the biggest gaps, and splitters and changeups the smallest. The gap looks the same every season.*

Across 2,601 pitcher-seasons, the typical gap between a pitcher's main fastball and main off-speed pitch is about 9.6 mph. A bigger gap barely changes swing-and-miss rate (correlation 0.03) or runs allowed, but it raises the rate of hitters taking strikes down the middle (0.16) and strikeouts (0.12). Those correlations are small, but with this many pitchers they are very unlikely to be chance.

![Outcomes by velocity gap, all pitchers](img/velo_binned_all.png)

*Lines are the average in each 2 mph bin. Grey bars show how many pitchers fall in each bin.*

<iframe src="{{ '/final-project/velo_scatter.html' | relative_url }}" width="100%" height="520" style="border:none;"></iframe>

Is the gap just a stand-in for throwing hard? Partly. Comparing pitchers with the same fastball speed and type of off-speed pitch, the strikeout link fades, but the frozen-hitter link survives: about **+0.5 points of strikes down the middle for every 4 mph of extra gap**.

Which pitch do hitters freeze on? Not the fastball, whose called-strike rate stays flat. It's the **slow pitch** (correlation 0.41): a hitter sitting on the fastball takes the off-speed pitch down the middle, which makes sense: hitters are geared up for the much faster pitch, so when one comes in a lot slower, they freeze and can't pull the trigger.

![Heart called-strike rate on the fastball vs the secondary pitch](img/velo_which_pitch.png)

Sliders show the clearest gains (more whiffs, frozen hitters and strikeouts as the gap grows), changeups add whiffs and strikeouts, and sweepers show the weakest effect.

![Correlation of the gap with outcomes within each secondary pitch type](img/velo_by_pitch_type.png)

### Going further: comparing the same pitch pairs

A four-seam/curveball pitcher normally has a 14 mph gap and a cutter/changeup pitcher about 3 mph, so in Part 3 of the [velocity gap notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Velocity_Disparity_Analysis.ipynb) we compared pitchers **only with others who throw the same pair**. Inside each pair the effect is clearer: every 4 mph of extra gap adds about **+3 points of whiffs** and **+1.7 points of frozen-hitter strikes** on the slow pitch. For four-seam/slider pitchers, slider whiff rate rises from about 26% to 39% across the range of gaps.

![Secondary whiff rate by gap for the four most common pitch pairs](img/velo_pairs_binned.png)

**We were surprised to see that it actually helps hard throwers more.** We expected a big gap to matter most for pitchers *without* elite velocity. Instead, the called-strike effect grows from about +0.8 points for soft throwers (not significant) to +2.5 for hard throwers. Against a 98 mph fastball a hitter has to commit early, so a much slower pitch fools him most.

![Gap effect by fastball velocity group](img/velo_hard_throwers.png)

Two caveats. When the *same* pitcher's gap grows from one season to the next, his called strikes rise but his whiffs don't, so part of the whiff effect comes from the kind of pitcher who throws a big gap. And none of this shows up in runs allowed per pitch, because the fastball gets slightly worse as the gap grows.

## Finding 4: Movement follows the arm slot, but that alone doesn't make a pitch better

We turned each pitch's movement into a direction (an angle) and compared it with the pitcher's arm angle. Most sinkers move within about 10° of where their arm slot points, while sliders and cutters break 50–66° away, so we compared each pitch type only with itself. Sinkers that move further off their arm slot save more runs (correlation 0.20 across 222 sinkers). Four-seamers, sliders and changeups showed no link.

![Sinker run value by the gap between arm angle and movement direction](img/move_angle_diff.png)

For sinkers, the higher the arm slot, the more the pitch "rises" (correlation 0.80). But neither arm angle nor movement on its own lines up with run value (correlations of 0.08 and −0.02), so there is more to a pitch's success than movement alone.

![Correlations for sinkers: arm angle, induced vertical break, run value, velocity](img/move_heatmap_sinker.png)

For four-seam fastballs, "rise" (induced vertical break) has little overall link to swings and misses (blue line) or contact quality (xwOBA, red line). Only the few with the most rise, above about 1.6 feet, do a bit better on both.

![Four-seam whiff rate (blue) and xwOBA (red) by induced vertical break](img/move_ff_tradeoff.png)

Sinkers face a real trade-off: more sideways (arm-side) run means fewer misses (red line) but more damage on contact (xwOBA, blue line). Grey bars show how many pitchers fall at each amount of run.

![Sinker whiff rate (red) and xwOBA (blue) by arm-side run](img/move_si_tradeoff.png)

---

## What it adds up to

- **Attack direction is real and stable, but small.** At the same bat speed, opposite-field swings make slightly better contact, mostly in expected stats. It doesn't move team results, and changing it didn't help hitters.
- **Velocity gaps work on the slow pitch.** Bigger gaps mostly get hitters to take hittable off-speed pitches for strikes. Within the same pitch pair, misses rise too, and the effect is largest for hard throwers.
- **Movement tracks the arm slot.** Neither one predicts runs saved on its own, but sinkers that move further off their arm slot do better.
- All of this is **observational**: players choose how they swing and what they throw, so these are associations, not proof of cause.

## New techniques

**Regression that accounts for players appearing more than once.** The same player can show up in up to four seasons, and ordinary regression treats those seasons as independent, which makes it overconfident. We learned to:

- **Cluster standard errors by player**, so one player's repeated seasons don't count as separate evidence, and
- **Add fixed effects** (a separate baseline for each hitter, or each pitch pair like four-seam/slider), so each one is only compared with itself.

*How we learned it:* neither was covered in class. We learned clustered standard errors from the statsmodels documentation (the `cov_type='cluster'` option when fitting a regression) and online examples of why repeated players break the usual regression assumptions. Fixed effects came from the same reading: adding the player or pitch pair to the formula gives each one its own baseline.

**Turning movement into an angle (polar coordinates).** Savant gives a pitch's movement as two numbers: how far it breaks sideways and how far it "rises." We turned those into one direction with `math.atan2`, the standard way to turn x-y coordinates into an angle, then measured the gap between that direction and the arm angle.

*How we learned it:* we learned polar coordinates in calculus, then searched online for how to do the conversion in Python, which led us to `math.atan2`.

## Reflection

**What surprised us:** the velocity gap result flipped our hypothesis: it helps hard throwers most. We were also surprised that one team (the 2026 Brewers) could create a fake trend, and that expected and actual stats disagreed so much for opposite-field hitters.

**What was challenging:** with almost 3 million pitches, we had to download once and work from saved tables. Also, defining the velocity gap fairly was hard, since a curveball pitcher and a changeup pitcher throw very different pitches, so figuring out the best way to group pitchers, and more specifically pitches, was a learning curve.

**What we would do differently:** test each pitch type on its own from the start. Pooling sliders, changeups and sinkers together hid results that only showed up pitch by pitch.

**If we had more time and were to do this again:** it would be interesting to see how pitch sequencing changes the effects we found in the movement and velocity analyses. Does the slow pitch work better right after a fastball, or before? Testing attack direction within hitters who changed their approach from season to season would also be an interesting application.

## Who did what

We worked together on the velocity gap analysis. Carson led the attack direction analysis of hitters and teams, and Solomon led the analysis of pitch movement and arm angle.

## Sources and credits

- [Baseball Savant / Statcast](https://baseballsavant.mlb.com/) (pitch data, bat-tracking and hitting leaderboards) and the [MLB Stats API](https://statsapi.mlb.com/) (standings). Data © MLB Advanced Media.
- [MLB Statcast glossary](https://www.mlb.com/glossary/statcast) (definitions of attack direction, xwOBA and the other measures).
- [statsmodels documentation](https://www.statsmodels.org/stable/index.html) (clustered standard errors and fixed effects).
- [Driveline Baseball on spin axis](https://drivelinebaseball.com/blogs/blog/mastering-the-axis-of-rotation-a-thorough-review-of-spin-axis-in-three-dimensions) (the idea behind our movement question).
- Python libraries: pandas, NumPy, seaborn, matplotlib, Plotly, SciPy, statsmodels.

---

*Created by Solomon and Carson, December 2026 · CS-215 Final Project, Whitman College*
