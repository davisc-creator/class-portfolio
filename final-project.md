---
layout: default
title: "The Overlooked Numbers in Statcast"
permalink: /final-project/
---

# The Overlooked Numbers in Statcast

### What MLB tracking data says about the direction of a hitter's swing, and the speed and movement of a pitcher's pitches

*Carson Davis and Solomon Selkin · CS-215 Data Science final project · December 2026*

[Notebooks and data on GitHub](https://github.com/davisc-creator/class-portfolio) ·
[Attack direction notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Hitter_Attack_Direction.ipynb) ·
[Velocity gap notebook](https://github.com/davisc-creator/class-portfolio/blob/main/notebooks/Pitch_Velocity_Disparity.ipynb)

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

Looking at all pitchers together, a bigger speed gap barely changes swing-and-miss rate, but it clearly raises the rate of hitters taking strikes down the middle.

![Outcomes by velocity gap, all pitchers](img/velo_binned_all.png)

Which pitch are hitters freezing on? Not the fastball: its called-strike rate is flat. The extra called strikes come on the **slow pitch**. A hitter sitting on the fastball takes the off-speed pitch right down the middle.

![Heart called-strike rate on the fastball vs the secondary pitch](img/velo_which_pitch.png)

Lumping everyone together hides a lot, though, because a four-seam/curveball pitcher normally has a 14 mph gap and a cutter/changeup pitcher about 3 mph. So we compared pitchers **only with others who throw the same pair of pitches**. Inside each pair, the effect is clear and nearly a straight line: every 4 mph of extra gap adds about **+3 points of whiffs** and **+1.7 points of frozen-hitter strikes** on the slow pitch. For four-seam/slider pitchers, whiff rate on the slider rises from about 26% to 39% across the range of gaps.

![Secondary whiff rate by gap for the four most common pitch pairs](img/velo_pairs_binned.png)

### The surprise: it helps hard throwers more, not less

Our proposal guessed that a big gap would matter most for pitchers *without* elite velocity. The data says the opposite. The gap adds whiffs for everyone, but its called-strike effect grows with fastball velocity: about +0.8 points for soft throwers (not significant) up to +2.5 for hard throwers. When the fastball is 98 mph, a hitter has to commit early, and a much slower pitch catches him most completely.

![Gap effect by fastball velocity group](img/velo_hard_throwers.png)

Two caveats. When the *same* pitcher's gap grows from one season to the next, his called strikes rise but his whiffs don't, so part of the whiff effect reflects the kind of pitcher who throws a big gap. And none of this shows up in runs allowed per pitch, because the fastball gets slightly worse as the gap grows.

## Finding 4: Movement follows the arm slot, but that alone doesn't make a pitch better

We turned each pitch's movement into a direction (an angle) and compared it with the pitcher's arm angle. Most sinkers move within about 10° of the direction their arm slot suggests; only a few pitchers get much more separation than that.

![Sinker run value by the gap between arm angle and movement direction](img/move_angle_diff.png)

Arm angle and movement are closely tied: the higher the arm slot, the more a pitch "rises" (correlation 0.80 for sinkers and 0.67 for four-seam fastballs). But neither arm angle nor movement on its own lines up with run value (correlations between −0.02 and 0.16). In other words, there is more to a pitch's success than movement and deception alone.

![Correlations for sinkers: arm angle, induced vertical break, run value, velocity](img/move_heatmap_sinker.png)

![Correlations for four-seam fastballs](img/move_heatmap_fourseam.png)

For four-seam fastballs, we found a trade-off between whiff rate (red line) and damage on contact (xwOBA, blue line) as induced vertical break changes. The grey bars show how many pitchers fall at each amount of break.

![Four-seam whiff rate and xwOBA by induced vertical break](img/move_ff_tradeoff.png)

---

## What it adds up to

- **Attack direction is real and stable, but small.** At the same bat speed, opposite-field swings make slightly better contact, mostly in expected stats. It doesn't move team results, and changing it didn't change hitters' results.
- **Velocity gaps work, on the slow pitch.** Compared fairly (same pitch pair), bigger gaps mean more misses and more frozen hitters, and the effect is largest for pitchers who already throw hard.
- **Movement tracks the arm slot,** but movement and arm angle on their own don't predict how many runs a pitch saves.
- All of this is **observational**: players choose how they swing and what they throw, so these are associations, not proof of cause.

## New techniques

**Regression that accounts for players appearing more than once.** The same hitter or pitcher shows up in up to four seasons, so his seasons aren't independent. Ordinary regression treats them as independent and is overconfident. We learned to:

- **Cluster standard errors by player**, so repeated seasons from the same player count less, and
- **Add fixed effects** (a separate baseline for each hitter, or for each pitch pair like four-seam/slider), so each player or pitch pair is only compared with itself.

We also used the **Benjamini–Hochberg correction**, which adjusts p-values when you run many tests at once (about 60 pitch-pair tests here), so a few "significant" results don't appear just by luck.

**How we learned it:** we read the [statsmodels documentation](https://www.statsmodels.org/stable/generated/statsmodels.regression.linear_model.OLS.fit.html) for `cov_type='cluster'`, the [statsmodels formula guide](https://www.statsmodels.org/stable/example_formulas.html) for `C()` fixed effects, and the [`multipletests` docs](https://www.statsmodels.org/stable/generated/statsmodels.stats.multitest.multipletests.html) for Benjamini–Hochberg. We checked our understanding by comparing clustered and ordinary results in the notebook: the estimates stay the same but the error bars widen.

**Why:** without it, many of our results would have looked more certain than they really are.

**Turning movement into an angle (polar coordinates).** Savant gives a pitch's movement as two numbers: how far it breaks sideways and how far it "rises." To compare movement with arm angle, we converted those two numbers into a single direction using `math.atan2`, the standard way to turn x-y coordinates into an angle, and then measured the gap between that direction and the arm angle. We also wrote a small helper that groups pitchers into bins and averages each bin, which smooths out noisy plots.

## Reflection

**What surprised us:** the velocity gap result flipped our hypothesis: it helps hard throwers most. We were also surprised by how much one team (the 2026 Brewers) could create a fake trend in team data, and that expected stats and actual stats could disagree so much for opposite-field hitters.

**What was challenging:** the data size (almost 3 million pitches) meant downloading once and working from saved summaries. Deciding how to define the "velocity gap" fairly was hard, since comparing a curveball pitcher with a changeup pitcher mixes very different pitches; grouping by pitch pair fixed that. And Baseball Savant sometimes blocks automated downloads, so the notebooks cache everything they download.

**If we had more time:** we would look at pitch *sequences* (does the slow pitch work better right after a fastball?), add ballpark dimensions to the attack direction model, and test whether hitters who deliberately changed their swing improved over a longer period.

## Who did what

<!-- CARSON: confirm this split with Solomon. -->

- **Carson Davis:** attack direction analysis (hitters and teams), velocity gap analysis (pitch-pair comparison and robustness checks), the data download and caching, this page, and the GitHub repository.
- **Solomon Selkin:** pitch movement vs arm angle analysis, the original velocity gap analysis, and the class presentation slides. See [Solomon's repository](https://github.com/SELK-WC/Pitch_Movement_Velocity_Analysis).

## Sources and credits

- [Baseball Savant / Statcast](https://baseballsavant.mlb.com/) (pitch data, bat-tracking and hitting leaderboards) and the [MLB Stats API](https://statsapi.mlb.com/) (standings). Data © MLB Advanced Media.
- [MLB Statcast glossary](https://www.mlb.com/glossary/statcast) (definitions of attack direction, xwOBA and the other measures).
- Python libraries: pandas, NumPy, seaborn, matplotlib, Plotly, SciPy, statsmodels.
- Prof. Pitigala and CS-215 course materials; Solomon Selkin, project partner.

---

*Created by Carson Davis and Solomon Selkin, December 2026 · CS-215 Final Project, Whitman College*
