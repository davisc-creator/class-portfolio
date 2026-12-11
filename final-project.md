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
[Extended velocity notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Velocity_Disparity_Extended.ipynb) ·
[Pitch movement notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Movement_Diff.ipynb)

---

## Background

Every pitch thrown in a Major League game is now tracked by cameras. Since 2024, MLB has also tracked the **bat itself**: how fast it moves and which way it is pointed when it meets the ball. All of it is public on [Baseball Savant](https://baseballsavant.mlb.com/), MLB's stats site.

Most of the talk around this data is about exit velocity, spin rate and bat speed. Three newer ideas have gotten very little attention, and that is exactly what caught our interest:

1. **Attack direction.** Some hitters aim their swing toward the pull side (left field for a right-handed hitter); others aim it more toward the opposite field. Does that make a difference?
2. **Velocity gap.** A pitcher whose changeup is 10 mph slower than his fastball should be harder to time than one whose changeup is only 5 mph slower. Do bigger speed gaps really fool hitters?
3. **Movement vs arm angle.** A pitch that moves in a different direction than the pitcher's arm slot suggests should be harder to read. Does that make it more effective?

Our questions:

- **Q1.** At the same bat speed, do hitters who aim their swing toward the opposite field hit the ball better?
- **Q2.** Do *teams* that swing that way score more runs and win more games?
- **Q3.** Does a bigger speed gap between a pitcher's fastball and his off-speed pitch get more swings and misses and more frozen hitters, and does it help pitchers who don't throw very hard the most?
- **Q4.** How closely does a pitch's movement follow the pitcher's arm angle?
- **Q5.** Does a bigger gap between arm angle and movement direction make a pitch more effective?
- **Q6.** For four-seam fastballs, how does more "rise" (induced vertical break) change whiffs and the damage hitters do?

## The data

- **2,861,903 pitches** from the 2023–2026 regular seasons, downloaded from Baseball Savant's [Statcast search](https://baseballsavant.mlb.com/statcast_search) and summarized into one row per pitcher, per season, per pitch type. No games were missing, and all 30 teams appear every season.
- **Bat-tracking and hitting leaderboards** from Savant for 2024–2026: 1,381 hitter-seasons from 654 hitters with at least 100 plate appearances.
- **Wins and runs** for every team from the [MLB Stats API](https://statsapi.mlb.com/).
- **Pitch movement and arm angle** leaderboards from Savant: one row per pitcher and pitch type (200+ pitches), with movement, arm angle, whiffs, xwOBA and run value.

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

Four seasons of pitch-by-pitch data is close to three million rows, far too much to download every time we opened a notebook. So we pulled it from Baseball Savant once and boiled it down to a few smaller tables: one row for each pitcher's season, and one for each pitch type he throws. Those tables are in the [`data/`](https://github.com/davisc-creator/class-portfolio/tree/main/data) folder, so anyone can rerun our work.

Before looking at any results, we checked that nothing was missing: no games, no teams, no players counted twice. Then we matched things up. Each hitter's swing was paired with how well he hit that season, and each team's average swing with how many games it won.

For every question we started with a simple chart to see the raw pattern. Raw patterns can mislead, though. Hitters who pull the ball also tend to swing harder, for example. So we used regression to compare like with like, such as two hitters with the same bat speed.

Finally, we tried to break our own results. We reran each one season by season, with only everyday players, with extra factors added, and by comparing each player only with himself in other years.

---

## Finding 1: Aiming toward the opposite field helps a little, but only at the same bat speed

First, a sanity check: does attack direction measure what it should? Yes. Hitters who aim toward the pull side really do pull more of their balls in play (correlation −0.65).

![Attack direction vs pull percentage](img/ad_pull_validity.png)

On its own, though, attack direction barely separates good hitters from bad ones. Hover over the points below: there are great and poor hitters at every angle.

<iframe src="{{ '/final-project/ad_scatter.html' | relative_url }}" width="100%" height="520" style="border:none;"></iframe>

When hitters are grouped into 2° bins, a pattern appears. Average xwOBA climbs from about .291 for the most extreme pull-side swings to about .314 near 0°, then levels off.

![Average xwOBA by attack direction bin](img/ad_binned_xwoba.png)

The catch is that pull-side hitters also swing a little harder, and bat speed is the biggest single driver of good contact. So we compared hitters **at the same bat speed and swing angle**. There, a swing aimed 4.3° more toward the opposite field (one standard deviation) goes with **+.006 xwOBA**, slightly more hard-hit balls, and about 0.8 points more strikeouts.

That is small: roughly the difference between an average hitter and one a few spots higher on the leaderboard. It also mostly shows up in *expected* stats. Opposite-field swings produce more ground balls and fewer fly balls, so actual slugging doesn't rise at all.

The result held up every way we tried to break it: in each season, for regulars only (500+ plate appearances), with an extra swing measure, and even when each hitter was compared only with himself in other seasons.

![Robustness checks for the attack direction effect](img/ad_robustness.png)

*Every dot is the effect estimated a different way; every bar stays to the right of the red zero line.*

**But changing your attack direction doesn't seem to help.** Attack direction is one of the most stable things about a hitter (year-to-year correlation 0.82). Hitters who did change it pulled the ball more or less, but their xwOBA didn't follow (correlation 0.04).

![Attack direction stability and change](img/ad_stability.png)

## Finding 2: For teams, attack direction doesn't matter

Averaged across a lineup, attack direction has no link to winning (r = 0.03), expected wins (r = 0.04) or runs per game. The 2026 Brewers had the most opposite-field approach of any team in three seasons and won 103 games, which made it *look* like a trend in 2026. Remove them and the correlation drops from 0.24 to 0.04. Team **bat speed**, not direction, is what predicts runs.

![Team attack direction vs xwOBA, win %, and Pythagorean wins](img/ad_teams.png)

## Finding 3: Bigger speed gaps freeze hitters on the slow pitch

We started with a first look at 2026 alone (343 pitchers). The gap is driven mostly by how fast the off-speed pitch is, not the fastball: harder throwers also throw harder secondaries. In that one season, a bigger gap went with more strikeouts (correlation 0.13) and fewer chases outside the zone (−0.20), but nothing else, so we expanded to four seasons.

![Velocity gap by season, by type of secondary pitch, and by the secondary's movement](img/velo_distribution.png)

*Curveballs, sweepers and slurves create the biggest gaps; splitters and changeups the smallest. The gap looks the same in every season.*

Across 2,601 pitcher-seasons, the typical gap between a pitcher's main fastball and his main off-speed pitch is about 9.6 mph. A bigger gap barely changes swing-and-miss rate (correlation 0.03) or runs allowed, but it clearly raises the rate of hitters taking strikes down the middle (0.16) and the strikeout rate (0.12). Those correlations look small, but with this many pitchers they are far too consistent to be chance.

![Outcomes by velocity gap, all pitchers](img/velo_binned_all.png)

*Lines are the average in each 2 mph bin of gap; grey bars show how many pitchers fall in each bin.*

Hover over the points below to see each pitcher. The trend is gentle, and pitchers with every type of off-speed pitch are spread across the whole range.

<iframe src="{{ '/final-project/velo_scatter.html' | relative_url }}" width="100%" height="520" style="border:none;"></iframe>

Is the gap just a stand-in for throwing hard? Partly. The frozen-hitter link holds within soft, medium and hard throwers alike. Once we compare pitchers with the same fastball speed and the same type of off-speed pitch, the strikeout link fades away, but the frozen-hitter link survives: about **+0.5 points of strikes down the middle for every 4 mph of extra gap**.

Which pitch are hitters freezing on? Not the fastball: its called-strike rate is flat. The extra called strikes come on the **slow pitch** (correlation 0.41). A hitter sitting on the fastball takes the off-speed pitch right down the middle.

![Heart called-strike rate on the fastball vs the secondary pitch](img/velo_which_pitch.png)

The effect also depends on the pitch. Sliders show the clearest gains (more whiffs, more frozen hitters and more strikeouts as the gap grows), changeups add whiffs and strikeouts, and sweepers show the weakest effect.

![Correlation of the gap with outcomes within each secondary pitch type](img/velo_by_pitch_type.png)

### Going further: comparing the same pitch pairs

A four-seam/curveball pitcher normally has a 14 mph gap and a cutter/changeup pitcher about 3 mph, so in the [extended velocity notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Velocity_Disparity_Extended.ipynb) we also compared pitchers **only with others who throw the same pair of pitches**. Inside each pair, the effect is clearer: every 4 mph of extra gap adds about **+3 points of whiffs** and **+1.7 points of frozen-hitter strikes** on the slow pitch. For four-seam/slider pitchers, whiff rate on the slider rises from about 26% to 39% across the range of gaps.

![Secondary whiff rate by gap for the four most common pitch pairs](img/velo_pairs_binned.png)

**The surprise: it helps hard throwers more, not less.** Our proposal guessed that a big gap would matter most for pitchers *without* elite velocity. The data says the opposite: the called-strike effect grows from about +0.8 points for soft throwers (not significant) to +2.5 for hard throwers. When the fastball is 98 mph, a hitter has to commit early, and a much slower pitch catches him most completely.

![Gap effect by fastball velocity group](img/velo_hard_throwers.png)

Two caveats. When the *same* pitcher's gap grows from one season to the next, his called strikes rise but his whiffs don't, so part of the whiff effect reflects the kind of pitcher who throws a big gap. And none of this shows up in runs allowed per pitch, because the fastball gets slightly worse as the gap grows.

## Finding 4: Movement follows the arm slot, but that alone doesn't make a pitch better

We turned each pitch's movement into a direction (an angle) and compared it with the pitcher's arm angle. Most sinkers move within about 10° of the direction their arm slot suggests, while sliders and cutters break 50–66° away from it, so we compared each pitch type only with itself. For sinkers, a bigger gap does help: sinkers that move further off their arm slot save more runs (correlation 0.20 across 222 sinkers, unlikely to be chance). For four-seamers, sliders and changeups we found no link.

![Sinker run value by the gap between arm angle and movement direction](img/move_angle_diff.png)

Arm angle and movement are closely tied: for sinkers, the higher the arm slot, the more the pitch "rises" (correlation 0.80). But neither arm angle nor movement on its own lines up with run value (correlations of 0.08 and −0.02). In other words, there is more to a pitch's success than movement and deception alone.

![Correlations for sinkers: arm angle, induced vertical break, run value, velocity](img/move_heatmap_sinker.png)

Movement does come with trade-offs. Four-seam fastballs with the most "rise" (induced vertical break above about 1.5 feet) get more swings and misses (blue line) and allow weaker contact (xwOBA, red line). 

![Four-seam whiff rate (blue) and xwOBA (red) by induced vertical break](img/move_ff_tradeoff.png)

For sinkers, the trade-off runs the other way: more sideways (arm-side) run means fewer misses (red line) but more damage on contact (xwOBA, blue line). The grey bars show how many pitchers fall at each amount of run.

![Sinker whiff rate (red) and xwOBA (blue) by arm-side run](img/move_si_tradeoff.png)

---

## What it adds up to

- **Attack direction is real and stable, but small.** At the same bat speed, opposite-field swings make slightly better contact, mostly in expected stats. It doesn't move team results, and changing it didn't change hitters' results.
- **Velocity gaps work, on the slow pitch.** Bigger gaps don't add misses overall, but hitters take more hittable off-speed pitches for strikes. Compared within the same pitch pair, misses rise too, and the effect is largest for pitchers who already throw hard.
- **Movement tracks the arm slot.** Movement and arm angle on their own don't predict how many runs a pitch saves, but sinkers that move further off their arm slot do better.
- All of this is **observational**: players choose how they swing and what they throw, so these are associations, not proof of cause.

## New techniques

**Regression that accounts for players appearing more than once.** The same hitter or pitcher shows up in up to four seasons, so his seasons aren't independent. Ordinary regression treats them as independent and is overconfident. We learned to:

- **Cluster standard errors by player**, so repeated seasons from the same player count less, and
- **Add fixed effects** (a separate baseline for each hitter, or for each pitch pair like four-seam/slider), so each player or pitch pair is only compared with itself.

We also used the **Benjamini–Hochberg correction**, which adjusts p-values when you run many tests at once (about 60 pitch-pair tests here), so a few "significant" results don't appear just by luck.

**Turning movement into an angle (polar coordinates).** Savant gives a pitch's movement as two numbers: how far it breaks sideways and how far it "rises." To compare movement with arm angle, we converted those two numbers into a single direction using `math.atan2`, the standard way to turn x-y coordinates into an angle, and then measured the gap between that direction and the arm angle. We also wrote a small helper that groups pitchers into bins and averages each bin, which smooths out noisy plots.

## Reflection

**What surprised us:** the velocity gap result flipped our hypothesis: it helps hard throwers most. We were also surprised by how much one team (the 2026 Brewers) could create a fake trend in team data, and that expected stats and actual stats could disagree so much for opposite-field hitters.

**What was challenging:** the data size (almost 3 million pitches) meant downloading once and working from saved summaries. Deciding how to define the "velocity gap" fairly was hard, since comparing a curveball pitcher with a changeup pitcher mixes very different pitches; grouping by pitch pair fixed that. And Baseball Savant sometimes blocks automated downloads, so the notebooks cache everything they download.

**What we would do differently:** test each pitch type on its own from the start. Pooling sliders, changeups and sinkers together hid results that only showed up pitch by pitch.

**If we had more time:** we would look at pitch *sequences* (does the slow pitch work better right after a fastball?), add ballpark dimensions to the attack direction model, and test whether hitters who deliberately changed their swing improved over a longer period.

## Who did what

This was a two-person project. Carson and Solomon worked together on the velocity gap analysis. Carson led the attack direction analysis of hitters and teams, and Solomon led the analysis of pitch movement and arm angle.

## Sources and credits

- [Baseball Savant / Statcast](https://baseballsavant.mlb.com/) (pitch data, bat-tracking and hitting leaderboards) and the [MLB Stats API](https://statsapi.mlb.com/) (standings). Data © MLB Advanced Media.
- [MLB Statcast glossary](https://www.mlb.com/glossary/statcast) (definitions of attack direction, xwOBA and the other measures).
- Python libraries: pandas, NumPy, seaborn, matplotlib, Plotly, SciPy, statsmodels.

---

*Created by Carson and Solomon, December 2026 · CS-215 Final Project, Whitman College*
