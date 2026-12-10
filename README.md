# Defensive Transition Analysis Framework (DTAF)

**After we lose the ball, how far do we let the opponent get?** DTAF uses SkillCorner tracking and event data to connect a team's first two seconds of defensive movement with the opponent's subsequent advance and whether the team wins the ball back.

**The midfield result.** Across 20 A-League matches, more pressure-oriented midfield reactions were associated with **4.24 m less subsequent opponent ball progression** in the weighted comparison (579 scenes, 95% interval for the difference −5.64 to −2.77 m). Later regains showed no clear difference in any third.

## From one ball loss to a video review

1. **Locate the loss.** Find the initial ball carrier and nearest defender, then follow player positions and paths at 0, 1 and 1.9 s.
2. **Read the reaction.** Compare Approach (closing speed), Retreat (share dropping toward goal) and Cover against scenes in the same pitch third.
3. **Check what followed.** Read the ball's furthest advance from its position at 2 s and use the opponent-control markers to see which parts of the path had documented control. Consider the advance and the later regain separately when reviewing the scene.

![Figure 1: Transition Report for one possession loss](figures/01_transition_report.png)

**Figure 1.** Brisbane FC (blue) lose possession to Adelaide United (orange) in midfield at 07:24. The rings identify the initial ball carrier and nearest defender. The ball movement curve starts at the position at the loss, while the **3.8 m** of later advance is measured from the ball position at 2 s. The reaction bars show percentiles within the middle third. Tracking and event data for this illustration come from [SkillCorner Open Data, match 1874553](https://github.com/SkillCorner/opendata/tree/master/data/matches/1874553).

[Watch the Brisbane–Adelaide dashboard replay at 07:24 (MP4)](demo/brisbane-adelaide-0724.mp4). The dashboard shows **0.0 m** of advance under documented opponent control. The Transition Report's **3.8 m** uses all detected ball positions from 2 s onward. The replay is a rendered screen capture.

Use the notebook's `describe_episodes` mode to generate reports for selected losses in authorized matches and compare reaction percentiles with the study reference.

## From 2,380 losses to a comparable sample

Of **2,380 open-play losses**, **2,069** were still open at 2 s, **1,383** had measurable early movement for the CloseDown Index and **1,337** passed the progression and comparability checks.

- **Reaction, 0–1.9 s.** The **CloseDown Index (CDI)** is `z(Approach) − z(Retreat)`, using sample standard deviations within each pitch third. Approach is the nearest eligible defender's speed toward the ball carrier. Retreat is the share of players moving toward their own goal faster than 1 m/s. Values at or above the third's median define the pressure-oriented group.
- **Outcomes, from 2 s.** Progression is the furthest detected ball advance from the exact 2 s position before the valid episode end, capped at 10 s. It can include movement of a loose or aerial ball. Later regains are registered after 2 s through 6 s.
- **Comparison within each third.** Match-held-out overlap weights balance eight starting-context variables (standardized mean difference ≤0.20). Intervals use 2,000 whole-match bootstrap draws.

## How far does the finding hold?

The primary intervals in the own third (+1.85 m) and attacking third (−1.63 m) include zero. In midfield, the two movement groups already differed **before the loss** (−2.90 m on the placebo check). Adjusting for that earlier movement gives −4.18 m. Adding pre-loss ball speed, carrier velocity and loss type gives −3.18 m and falls short of the stricter 0.10 balance criterion. In the 351 selected midfield scenes with documented opponent control at 2 s, the controlled-progression contrast is −5.10 m. In that subset the attacking-third interval also excludes zero (−3.35 m), an exploratory result.

![Figure 2: Pre-loss placebo and midfield progression under stress tests](figures/02_stress_tests.png)

**Figure 2.** Left: groups differ before the loss. Right: progression contrast by third under the primary adjustment, after adding pre-loss ball movement, and in the controlled-ball subset. Case sets differ.

The estimates describe associations in 20 previously explored matches. Opponent movement, team quality and tracking error can influence the comparison. The intervals hold the fitted weights fixed.

The study run also produces **descriptive team profiles** by third, with pressure-oriented reaction shares, mean opponent progression, and scene and match counts. Midfield shares range from 33 % to 65 % across teams in this sample, with 1–7 matches per team and no adjustment for opponent or starting context.

## Use and reproduce

Obtain authorized data via [SkillCorner](https://github.com/SkillCorner/opendata) and the [Cup](https://pysport.org/analytics-cup/editions/analytics-cup2). Place the four match files under `inputs/data/raw/{match_id}/`; file names, source hashes and headless execution are in the [run guide](RUN_GUIDE.md).

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install --only-binary=:all: -r requirements.txt
```

Run [00_reproduce_study.ipynb](00_reproduce_study.ipynb) top to bottom. The default `smoke` mode processes one match and writes example Transition Reports. `describe_episodes` accepts chosen matches. `reproduce_study` recomputes the full study, team profiles and figures, and checks scientific results against stored aggregate references. The notebook writes outputs to the ignored `work/` folder.

The full study passed fresh-environment reproduction on 16 November 2026 (CPython 3.11.7, macOS arm64): all processed files and scientific outputs matched; other platforms are untested ([status](validation/reproducibility_status.json)). [MIT licence](LICENSE.md) for code, not data. Tracking and event data © SkillCorner (open data); not distributed here.
