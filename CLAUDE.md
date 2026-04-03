# CLAUDE.md — EQ Models: NHL Moneyline Model
**Version:** 1.0  
**Last Updated:** 2026-04-03  
**Status:** Phase 0 (Research) complete. Phase 1 (Data Pipeline) is next.

---

## HOW TO START EVERY SESSION

Before doing anything else, read this file in full. Then state:
1. The current phase and its status
2. What was completed in the last session (from /logs/)
3. What the next action is
4. Any open blockers requiring Shawn's input

Do not write any code or open any files until this orientation is complete.

---

## PROJECT IDENTITY

**Project name:** EQ Models — NHL Moneyline Model  
**Owner:** Shawn (EQ Models)  
**Primary goal:** Build a production-grade NHL regular season moneyline model that outputs calibrated win probabilities — specifically `p_home_win` as a float between 0.0 and 1.0.  
**Secondary outputs:** `predicted_winner` (home/away), session logs, structured prediction JSON.  
**This is a betting-focused model.** Calibration quality is more important than raw accuracy. A model that says 58% when the true probability is 58% is more valuable than one that picks winners at 60% with poorly calibrated probabilities.

---

## PROJECT ROOT

```
~/Documents/EQModels/nhl-moneyline-model/
├── CLAUDE.md                  ← this file (single source of truth)
├── research/
│   ├── data_source_evaluation.md
│   ├── feature_research.md
│   └── project_constraints.md
├── data/
│   ├── raw/                   ← downloaded source files, NEVER modified
│   └── processed/             ← all transformations and feature tables
├── src/
│   ├── pipeline/              ← data ingestion scripts
│   ├── features/              ← feature engineering scripts
│   ├── training/              ← model training and learning curve
│   ├── calibration/           ← probability calibration
│   └── evaluation/            ← metrics, backtesting, reporting
├── models/                    ← serialized model artifacts (.pkl, .json)
├── outputs/                   ← prediction outputs (structured JSON)
└── logs/                      ← one session log file per working session
```

**Raw data rule:** Files in `/data/raw/` are immutable. Never overwrite, edit, or delete them. All transformations write to `/data/processed/`. If a source file needs to be re-downloaded, add a version suffix (e.g., `moneypuck_teams_2024_v2.csv`).

---

## PLANNING RULE

Before writing any code for a new phase or new component, confirm with Shawn that a plan exists. If no plan has been discussed, issue this warning:

> "We haven't planned this component yet. I recommend defining the inputs, outputs, and logic before writing code. Want to plan it first, or should I proceed and flag it?"

Proceed if Shawn confirms. Do not block silently — always make the tradeoff explicit.

---

## SCOPE

### What this model predicts
- **Target:** Binary home team win (1 = home wins, 0 = away wins)
- **Includes:** Regulation, overtime, and shootout outcomes (full-game winner)
- **Output:** `p_home_win` float + `predicted_winner` string per game

### What is in scope
- NHL regular season games only (NHL API game type `02`)
- All 32 current franchises
- Prediction made 90 minutes before puck drop (requires real-time goalie confirmation polling)

### What is explicitly out of scope
- Preseason games (game type `01`)
- Playoff games (game type `03`)
- All-Star and outdoor special events
- Regulation-only secondary model (deferred to future iteration)
- NHL Edge tracking metrics (available 2021–22 only — insufficient training history)
- Player-level features except starting goalie (handled as individual)
- Head-to-head historical records
- Salary cap data

**If a request falls outside this scope, stop and ask Shawn before proceeding.**

---

## DATA SOURCES

| Source | Role | Access |
|---|---|---|
| MoneyPuck (moneypuck.com/data.htm) | Primary advanced stats | Free CSV download |
| NHL API (api-web.nhle.com) | Game schedule, results, rosters | Free REST API |
| SBRO Historical Odds Archive | Pre-2020 opening/closing moneylines | Static HTML/Excel — verify accessibility first |
| The Odds API | 2020–present moneylines | REST API (free tier or paid) |

**First action for the DataPipelineAgent:** Verify SBRO archive is still accessible and download a complete local copy immediately. This is a discontinued resource and may disappear.

**NHL API rate limiting:** Wait 2–3 seconds between requests. Do not scrape aggressively.

**MoneyPuck licensing:** Free for non-commercial use. Credit MoneyPuck in any published output.

---

## DATA SPLIT STRATEGY

**Absolute rule: No random splits. Ever. Walk-forward temporal splits only.**

### Learning curve protocol (run before final model training)
To determine the optimal training window, run the learning curve analysis using the following protocol:

1. Fix validation set: 2022–23 and 2023–24 seasons
2. Fix holdout set: 2024–25 season (DO NOT TOUCH until final evaluation)
3. Train the same XGBoost model iteratively, adding one season at a time — newest first:

| Run | Training seasons |
|---|---|
| 1 | 2021–22 only |
| 2 | 2020–21 + 2021–22 |
| 3 | 2019–20 through 2021–22 |
| 4 | 2018–19 through 2021–22 |
| 5 | 2017–18 through 2021–22 |
| 6 | 2016–17 through 2021–22 |

4. Plot validation log loss at each step
5. The run with the lowest validation log loss defines N (optimal number of seasons)
6. Retrain the final model on the most recent N seasons available (ending with the most recent completed season before the current one)

**Hard floor:** 2016–17 is the earliest season that may enter any training set. This is the first full season under 3-on-3 overtime rules. No data from 2015–16 or earlier is permitted.

**Holdout rule:** The 2024–25 season is locked until final model evaluation. It must not be examined, queried, or used for any purpose until the model is fully trained and calibrated. Violating this rule invalidates the evaluation.

---

## RESOLVED OPEN QUESTIONS

These decisions are final. Do not relitigate them without a CLAUDE.md version bump and Shawn's explicit approval.

| # | Question | Decision |
|---|---|---|
| 1 | Regulation-only secondary model? | No. Single full-game moneyline model only. |
| 2 | Relocated franchise continuity? | Break at relocation date. Carry forward prior season rolling stats as the new team's first-season prior. |
| 3 | COVID season (2020–21) treatment? | Include in training data with `covid_season = 1` binary flag. |
| 4 | Late-season tanking detection? | Use `is_bottom_8_standings` binary proxy flag at game time. Do not compute elimination dates. |
| 5 | Prediction window? | 90 minutes before puck drop. Requires real-time goalie confirmation polling. |
| 6 | Shootout wins in rolling win rate features? | Regulation wins only for feature computation. All wins (reg + OT + SO) count for the target variable. |

---

## FEATURE SET

The full feature research is in `/research/feature_research.md`. The 20-feature baseline set is the build target for Phase 2. Do not add features beyond this set before the baseline model is evaluated.

### Baseline features (20 total)

| Rank | Feature | Window | Source |
|---|---|---|---|
| 1 | `xgf_pct_20g_home` | Rolling 20 | MoneyPuck |
| 2 | `xgf_pct_20g_away` | Rolling 20 | MoneyPuck |
| 3 | `goalie_sv_pct_season_home` | Season | MoneyPuck/NHL API |
| 4 | `goalie_sv_pct_season_away` | Season | MoneyPuck/NHL API |
| 5 | `goalie_sv_pct_10g_home` | Rolling 10 | MoneyPuck |
| 6 | `goalie_sv_pct_10g_away` | Rolling 10 | MoneyPuck |
| 7 | `home_is_back_to_back` | Binary | NHL API |
| 8 | `away_is_back_to_back` | Binary | NHL API |
| 9 | `cf_pct_20g_home` | Rolling 20 | MoneyPuck |
| 10 | `cf_pct_20g_away` | Rolling 20 | MoneyPuck |
| 11 | `pp_pct_20g_home` | Rolling 20 | MoneyPuck |
| 12 | `pp_pct_20g_away` | Rolling 20 | MoneyPuck |
| 13 | `pk_pct_20g_home` | Rolling 20 | MoneyPuck |
| 14 | `pk_pct_20g_away` | Rolling 20 | MoneyPuck |
| 15 | `pdo_10g_home` | Rolling 10 | MoneyPuck |
| 16 | `pdo_10g_away` | Rolling 10 | MoneyPuck |
| 17 | `home_days_rest` | Point-in-time | NHL API |
| 18 | `away_days_rest` | Point-in-time | NHL API |
| 19 | `season_game_number` | Point-in-time | NHL API |
| 20 | `opening_ml_home` | Pre-game | SBRO / The Odds API |

### Feature engineering rules
- All rolling features must use only data available strictly before the game being predicted. No same-game data. No future data.
- Early season handling (games 1–4): carry forward prior season final stats. New/expansion teams use league average.
- Early season handling (games 5–19): use available current-season data only regardless of window size.
- `opening_ml_home` must be converted to implied probability (remove vig using equal split method) before use.
- Normalize continuous features for any logistic regression experiments. XGBoost does not require normalization but document the choice.
- `covid_season` binary flag must be present in the training dataset as a column even if its coefficient is small.
- `is_bottom_8_standings` binary flag required for all training games.

---

## MODEL ARCHITECTURE

**Chosen model:** XGBoost classifier with Platt scaling calibration.

**Sequence:**
1. Run learning curve protocol → determine optimal training window N
2. Train XGBoost on most recent N seasons
3. Apply Platt scaling to calibrate output probabilities
4. Evaluate on validation set (2022–23 and 2023–24)
5. If validation metrics are acceptable, evaluate once on holdout (2024–25)
6. Deploy for live 2025–26 season predictions

**Hyperparameter tuning:** Walk-forward cross-validation only within the training set. No random CV folds.

---

## EVALUATION METRICS

Every model evaluation must report all three metrics. No exceptions.

| Metric | Priority | Notes |
|---|---|---|
| Log loss | Primary | Lower is better. Target: beat market-implied log loss (~0.645 for NHL) |
| Brier score | Secondary | Lower is better. Measures calibration quality directly |
| Accuracy | Tertiary | Directional correctness. Context: NHL home win rate ~54–55% |

Additionally report:
- Performance broken out by season segment: early (games 1–20), mid (21–60), late (61–82)
- Performance on regulation vs OT/SO games separately (diagnostic only)
- Calibration curve plot (predicted probability vs actual win rate in decile buckets)

---

## LEAKAGE PREVENTION

**Hard rule:** Claude Code must run a leakage check before any model training. This is not optional.

The leakage check must verify:
1. No feature uses same-game outcome data (goals scored, actual shots in the game being predicted)
2. All rolling window features are computed using games with dates strictly less than the game date
3. Goalie features reference only starts that occurred before the game being predicted
4. The train/validation/holdout split respects strict chronological ordering — no game in the validation or holdout set appears in any training fold
5. `opening_ml_home` references only the opening line published before puck drop, not the closing line

If any leakage is detected, stop training and report to Shawn before proceeding.

---

## SESSION PROTOCOL

### Opening every session
1. Read CLAUDE.md in full
2. Read the most recent file in `/logs/`
3. State: current phase, last session summary, next action, any blockers

### Closing every session
1. Update the **Status** field at the top of this file
2. Write a session log to `/logs/YYYY-MM-DD-session.md` containing:
   - What was completed
   - What files were created or modified
   - Any decisions made
   - What the next session should start with
   - Any open questions for Shawn

### Scope escalation
If a task would require work outside the defined scope, stop and state:
> "This would require expanding scope beyond what's defined in CLAUDE.md. Specifically: [describe what]. Do you want to proceed?"

Do not proceed without explicit confirmation.

### Deviation from constraints
Any deviation from the decisions in this file requires:
1. Shawn's explicit verbal approval in the session
2. A version bump to this file (e.g., Version 1.0 → 1.1)
3. The change documented in the relevant section with a reason and date

---

## CURRENT PHASE STATUS

| Phase | Name | Status |
|---|---|---|
| 0 | Research | ✅ Complete |
| 1 | Data Pipeline | 🔜 Next |
| 2 | Feature Engineering | ⬜ Not started |
| 3 | Model Training & Learning Curve | ⬜ Not started |
| 4 | Calibration | ⬜ Not started |
| 5 | Evaluation & Backtesting | ⬜ Not started |
| 6 | Live 2025–26 Deployment | ⬜ Not started |

**Next action:** Begin Phase 1. First task: verify SBRO archive accessibility and download a local copy. Then build the MoneyPuck ingestion script to pull team game-by-game CSVs from 2016–17 onward.

---

*This document is the single source of truth for the EQ Models NHL Moneyline project. All agents and sessions defer to it. When in doubt, read this file first.*
