# Defensive Transition Analysis Framework (DTAF)

**After we lose the ball, how far do we let the opponent get?** DTAF uses SkillCorner tracking and event data to show how a team moves in the first two seconds after losing possession and how far the opponent then advances. The Transition Report brings these measurements together for one scene. A study of 20 A-League matches compares later ball progression and recovery across early movement patterns.

## Why it matters

When a team cannot win the ball back quickly, it can still limit the opponent's advance. Measuring containment and recovery separately lets analysts review both outcomes when a team closes down the ball or drops toward its own goal.

## What an analyst gets

The **Transition Report** shows player positions and paths at 0, 1 and 1.9 s, detected ball movement up to 10 s with documented opponent control marked, and reaction percentiles for Approach, Retreat and Cover within the same pitch third. Use `describe_episodes` to review selected losses in new matches against the study reference. This mode leaves the study group unassigned.

![Figure 1: Transition Report for one possession loss](figures/01_transition_report.png)

**Figure 1.** Brisbane FC (blue) lose possession to Adelaide United (orange) in midfield at 07:24. The rings identify the initial ball carrier and nearest defender. The ball movement curve starts at the position at the loss, while the **3.8 m** of later advance is measured from the ball position at 2 s. The reaction bars show percentiles within the middle third. Tracking and event data for this illustration come from [SkillCorner Open Data, match 1874553](https://github.com/SkillCorner/opendata/tree/master/data/matches/1874553).

## What 20 A-League matches show

**CloseDown Index (CDI) = z(Approach) − z(Retreat)**, using the sample SD within each pitch third over 0–1.9 s. Higher values indicate relatively more closing and/or less dropping. CDI is dimensionless and describes movement, not validated pressing effectiveness. The pressure-oriented group includes values at the third's median; the retreat-oriented group is below it. The name adopted on 1 December 2026 changes no calculation; exported data retain the field `pressure_vs_retreat_index`.

Of 2,380 open-play losses, 2,069 were still open after two seconds; 1,337 had measurable early movement and a qualifying outcome. Approach measures the nearest defender's speed toward the ball carrier; Retreat the share of the team running toward its own goal faster than 1 m/s. Within each third, a standardized CloseDown Index (CDI) split at its median defines pressure- and retreat-oriented reactions. Eight context variables at the loss are balanced with match-held-out overlap weights (standardized mean difference ≤0.20); intervals use 2,000 whole-match bootstrap draws.

**In midfield, pressure-oriented reactions were followed by 4.24 m less opponent ball progression** (579 scenes, 95 % interval −5.64 to −2.77 m). Own third (+1.85 m) and attacking third (−1.63 m) remained uncertain, and **no third showed a clear difference in later regains**.

We tried to break this result (Figure 2). A placebo check found that the groups already differed in ball movement before the loss (midfield −2.90 m): pressure-oriented scenes often follow a forward-moving possession. Adjusting for that movement leaves the midfield association unchanged (−4.18 m); adding pre-loss ball speed, carrier velocity and loss type weakens it to about −3.2 m. Restricted to 351 scenes with documented opponent ball control at two seconds, controlled progression differs by −5.10 m. In that subset the attacking-third interval also excludes zero (−3.35 m), an exploratory result we do not treat as a finding.

![Figure 2: Pre-loss placebo and midfield progression under stress tests](figures/02_stress_tests.png)

**Figure 2.** Left: groups differ before the loss. Right: progression contrast by third under the primary adjustment, after adding pre-loss ball movement, and in the controlled-ball subset. Case sets differ.

These are associations in 20 previously explored matches, not a causal pressing effect: simultaneous opponent movement, team quality and tracking error are not controlled, and intervals omit full model-fitting uncertainty.

The study run also produces **descriptive team profiles** by third, with pressure-oriented reaction shares, mean opponent progression, and scene and match counts. Midfield shares range from 33 % to 65 % across teams in this sample, with 1–7 matches per team and no adjustment for opponent or starting context.

## Use and reproduce

Obtain authorized data via [SkillCorner](https://github.com/SkillCorner/opendata) and the [Cup](https://pysport.org/analytics-cup/editions/analytics-cup2). Place the four match files under `inputs/data/raw/{match_id}/`; file names, source hashes and headless execution are in the [run guide](RUN_GUIDE.md).

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install --only-binary=:all: -r requirements.txt
```

Run [00_reproduce_study.ipynb](00_reproduce_study.ipynb) top to bottom. The default `smoke` mode processes one match and writes example Transition Reports. `describe_episodes` accepts chosen matches. `reproduce_study` recomputes the full study, team profiles and figures, and checks scientific results against stored aggregate references. The notebook writes outputs to the ignored `work/` folder.

The full study passed fresh-environment reproduction on 16 November 2026 (CPython 3.11.7, macOS arm64): all processed files and scientific outputs matched; other platforms are untested ([status](validation/reproducibility_status.json)). [MIT licence](LICENSE.md) for code, not data. Tracking and event data © SkillCorner (open data); not distributed here.
