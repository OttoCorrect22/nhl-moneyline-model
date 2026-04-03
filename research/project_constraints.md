# EQ Models NHL Moneyline — Project Constraints
**Document Version:** 1.0  
**Prepared by:** NHL-ResearchAgent  
**Status:** Complete — Single Source of Truth for All Downstream Agents  

---

## PURPOSE

This document defines the immovable scope boundaries, structural decisions, and known risks for the EQ Models NHL regular season moneyline prediction model. Every downstream agent — NHL-DataPipelineAgent, NHL-FeatureEngineeringAgent, NHL-ModelAgent, and NHL-ValidationAgent — must treat this document as authoritative. No agent should deviate from these constraints without explicit human approval and a version update to this document.

---

## SECTION 1: SCOPE

### 1.1 What This Model Predicts

**Target variable:** Binary outcome — does the home team win the game? (1 = home team wins, 0 = away team wins)

**Output format:**
- Primary output: `p_home_win` — a float between 0.0 and 1.0 representing the estimated probability that the home team wins
- Derived output: `predicted_winner` — "home" if `p_home_win > 0.5`, "away" otherwise
- Both outputs are produced for every game in the scoring dataset

### 1.2 Game Type Scope

**Included:** NHL regular season games only.  
**Excluded:**
- Preseason games (game type `01` in NHL API — smaller sample, teams experimenting with rosters, meaningless results)
- Playoff games (game type `03` in NHL API — different competitive dynamics, travel patterns, team strategies, goalie usage, and sample size are structurally distinct from regular season)
- All-Star games and outdoor games (rare, anomalous formats)

**Filter logic:** NHL API game type `02` = regular season. All pipeline operations should filter to this game type exclusively.

### 1.3 Overtime and Shootout Handling

**Policy:** The model predicts the **full-game winner** (including OT and SO). A team that wins in a shootout is the winner; there is no third outcome.

**Rationale:** The moneyline in NHL betting resolves on the full-game winner (regulation + OT + SO). The model must match this resolution. This is consistent with standard NHL moneyline bet settlement.

**Implication for feature engineering:** The `lastPeriodType` field in the NHL API (`REG`, `OT`, `SO`) should be recorded in the dataset for diagnostic purposes, but the target variable is simply 1 (home wins) or 0 (away wins) regardless of how the game ended.

**FLAG FOR HUMAN REVIEW — Open Question #1:** Should regulation-only outcomes be used as a secondary target variable for a separate model? Regulation-only prediction eliminates the randomness of 3-on-3 OT and shootouts, which some researchers argue inflates noise in the primary model. Decision required before model architecture is finalized.

### 1.4 Team Scope

**All 32 current NHL franchises** are in scope. Historical data includes predecessor franchise configurations (e.g., Atlanta Thrashers → Winnipeg Jets 2011–12, Phoenix/Arizona Coyotes). The pipeline agent must handle franchise continuity decisions — specifically whether to treat relocated franchises as continuous entities or break them at the relocation point. **FLAG FOR HUMAN REVIEW — Open Question #2.**

**Expansion team handling (Seattle Kraken, Utah Hockey Club):** Newly expanded teams have no prior-season data in their first year. Their rolling features in Season 1 must be handled with explicit imputation logic. The DataPipelineAgent must document how this is handled.

---

## SECTION 2: DATA SPLIT STRATEGY

### 2.1 Fundamental Requirement: No Random Splits

**Walk-forward (temporal) validation is required for this project.** Random train/test splits are forbidden for sports prediction models. Using random splits would allow future games to inform predictions of past games, producing inflated performance metrics that do not reflect real-world model behavior.

**Why this matters:** If the model is trained on games from February 2022 and validated on games from October 2021, the model has effectively "seen the future" during training. Every split must respect the chronological order of games — training data comes before validation data, which comes before holdout data.

### 2.2 Recommended Season Ranges

Based on data availability from the primary stack (MoneyPuck + NHL API + SBRO historical odds), the following split is recommended:

| Set | Seasons | Approximate Games | Purpose |
|---|---|---|---|
| **Training** | 2013–14 through 2020–21 | ~8,000 games | Model training |
| **Validation** | 2021–22 and 2022–23 | ~2,600 games | Hyperparameter tuning, feature selection |
| **Holdout** | 2023–24 and 2024–25 | ~2,600 games | Final model evaluation (touch only once) |

**Rationale for starting at 2013–14:**
- MoneyPuck and Natural Stat Trick data quality is consistent from 2007–08 onward, but the 2012–13 season was a 48-game lockout-shortened season with an entirely intra-conference schedule — it is structurally anomalous and should be excluded
- SBRO historical odds archive provides opening/closing moneylines from approximately 2008–2023, but the earlier seasons (2008–2011) are included as a secondary consideration
- Starting at 2013–14 provides 8 full regular seasons of training data before the validation set, which is the community standard for enough sample size while avoiding the lockout and early NHL data quality issues
- A secondary consideration: advanced stats methodology and model availability improved substantially from 2013 onward, making features more interpretable and consistent

**Handling the 2020–21 COVID season within training:**
The 2020–21 season (56 games, intra-division only, limited/no fans) is included in the training set but **must be flagged.** Options for the model agent:
- Include with a `covid_season` binary indicator feature that the model can use to discount the anomaly
- Exclude from training and validation (reduces training set by ~480 games)
- **FLAG FOR HUMAN REVIEW — Open Question #3:** Confirm how the COVID season should be handled.

### 2.3 Walk-Forward Validation Protocol

For hyperparameter tuning within the training set, a rolling walk-forward cross-validation approach is required:

**Structure:** Train on Seasons N through N+K, validate on Season N+K+1, shift forward one season, repeat.

**Example implementation:**
- Fold 1: Train 2013–16, validate 2016–17
- Fold 2: Train 2013–17, validate 2017–18
- Fold 3: Train 2013–18, validate 2018–19
- Fold 4: Train 2013–19, validate 2019–20
- Average performance across folds for hyperparameter selection

**Important:** The holdout set (2023–24 and 2024–25) must not be examined for any purpose until final model evaluation. It should be set aside as soon as the data pipeline is built and not touched until the validation phase is complete.

### 2.4 Minimum Games for Rolling Features

Games at the beginning of each season will have insufficient rolling window data. The recommended policy:

- **Games 1–4 in a season:** Carry forward the previous season's final statistics for rolling features. If a team is new (expansion), use league average for all rolling features.
- **Games 5–19:** Use available current-season data only, regardless of window size (e.g., a 20-game rolling window uses the 7 available games if only 7 have been played). This introduces noise but avoids the alternative of excluding the first month of every season.
- **Games 20+:** Full rolling window applies.

**This is a recommendation, not a firm constraint.** The DataPipelineAgent and ModelAgent may experiment with different early-season imputation strategies. Document all choices.

---

## SECTION 3: CLASS IMBALANCE NOTES

### 3.1 NHL Home Win Rate — Historical Analysis

Research confirms that NHL home teams win approximately **54–55% of regular season games** in the modern era (post-2005 collective bargaining agreement). Specifically:
- Two pre-pandemic seasons (2018–19, 2019–20): home teams won 1,260 of 2,354 games = **53.5% home win rate** (theScore.com analysis)
- Sound of Hockey analysis (2021–22 through 2023–24): 28 of 32 teams had better home records than road records
- Academic research (Swartz and Arce) confirms home advantage is statistically significant in the NHL with declining magnitude from the 1980s through the modern era

### 3.2 Class Imbalance Assessment

A 54/46 split between home wins and away wins is **mild class imbalance** by machine learning standards. This does not require aggressive resampling techniques (SMOTE, oversampling, undersampling).

**However, two considerations apply:**

1. **Calibration over accuracy:** The model outputs a probability, not just a classification. For probability calibration purposes, the slight imbalance must be accounted for in how the model is evaluated. Use log loss (cross-entropy) or Brier score as primary metrics rather than accuracy, as accuracy is misleading for imbalanced binary outcomes.

2. **Season-to-season variation:** Home win rates have varied across seasons:
   - 2020–21 COVID season: approximately 44–46% home win rate (10% drop due to absent fans)
   - Pre-pandemic modern era: 53–55%
   - Including the COVID season in training without adjustment could bias the model's prior toward lower home win rates.

**Recommendation:** No resampling is required. Use sample weights or a `covid_season` indicator to handle the 2020–21 anomaly. Set `class_weight='balanced'` only if testing reveals calibration issues. Validate model calibration with a reliability diagram before deployment.

---

## SECTION 4: KNOWN RISKS

### Risk 1: Goalie Confirmation Timing Creates Prediction Window Ambiguity

**Description:** NHL starting goalies are typically announced on game day — during morning skates (~10 AM–12 PM ET) or in some cases only during pre-game warmups (~30–60 minutes before puck drop). A significant portion of the moneyline's predictive content comes from goalie quality, yet confirmed goalie data is unavailable for predictions made the night before or early morning.

**Impact:** If the model is designed to predict outcomes well before goalie confirmation, it must use projected/historical starters as a proxy. This introduces irreducible uncertainty. If the model waits for confirmation (prediction window ~90 min before puck drop), it is more accurate but limits the operational window.

**Mitigation:** Build the pipeline to support both a "projected goalie" and a "confirmed goalie" mode. For training data, always use actual starters (available post-hoc from NHL API game data). Document which mode is active for any given prediction.

**Severity:** HIGH — this is the single largest practical risk to model quality.

---

### Risk 2: PDO Regression and Timing of Sample Stabilization

**Description:** PDO (shooting % + save %) is a regression-to-mean indicator, but the timing of regression is unpredictable. A team with an extreme PDO over 10 games may sustain it for another 20 games before regressing, or it may regress in the next game. Models that use PDO as a feature may make systematic errors in the early portion of PDO swings.

**Impact:** The model may systematically undervalue teams on hot streaks and overvalue teams on cold streaks (or vice versa, depending on feature engineering). This could produce persistent biases in certain types of matchups.

**Mitigation:** Include both PDO and the underlying xGF% together. The interaction between these metrics (high PDO + strong xGF% = sustainable, vs. high PDO + weak xGF% = regression candidate) is more informative than either alone. Document PDO's role explicitly in model interpretation.

**Severity:** MEDIUM

---

### Risk 3: Small Sample Sizes Early in the Season

**Description:** For the first 10–20 games of each season, all rolling features are based on very small samples. A team's 20-game xGF% after game 8 is computed from only 8 games — highly unstable. This instability is compounded by the fact that teams sometimes play very differently at the start of the season due to roster changes, new systems, and preseason effects.

**Impact:** Early-season predictions will be systematically less accurate than mid-season and late-season predictions. If the model is evaluated on full-season holdout data without accounting for this, early-season errors may skew overall performance metrics.

**Mitigation:** 
- Report model performance separately for early season (games 1–20), mid-season (21–60), and late season (61–82)
- Consider weighting training samples: give less weight to early-season games where feature quality is lower
- Carry forward prior-season statistics as early-season feature priors

**Severity:** MEDIUM

---

### Risk 4: Late-Season Tanking and Incentive Misalignment

**Description:** Teams that are mathematically eliminated from playoff contention in March and April may reduce effort, rest star players more frequently, start backup goalies more often, and implicitly accept losses in order to preserve assets (draft positioning, injury prevention, etc.).

**Impact:** The model's features (xGF%, goalie SV%, rest patterns) are still being computed from real games, but the team's effective roster quality and competitive intent differ from the rest of the season. This creates a systematic bias: late-season games involving non-playoff teams may have inflated features (from earlier in the season when they were competitive) but outcomes driven by diminished effort.

**Mitigation:**
- Include `games_remaining` and team standings position as features — the model can partially learn the tanking effect from data
- Consider excluding games where one team has been mathematically eliminated from playoff contention from training (requires computing playoff elimination dates — a non-trivial data engineering task)
- **FLAG FOR HUMAN REVIEW — Open Question #4:** Is playoff elimination date computation in scope for the DataPipelineAgent?

**Severity:** MEDIUM-HIGH (particularly relevant for teams in the bottom 5–8 of the standings)

---

### Risk 5: Data Quality Issues in Historical Sources

**Description:** Several specific data quality risks have been identified during source evaluation:

1. **SBRO archive discontinuation:** The Sports Book Reviews Online NHL odds archive has explicitly been discontinued and "will not be updated." If the archive pages are removed or become inaccessible, the primary source of pre-2020 historical odds is lost. **Verify accessibility and download a complete local copy as soon as the pipeline is built.**

2. **NHL API endpoint instability:** The official NHL API is undocumented and has had one major breaking change (the 2023 deprecation of statsapi.web.nhl.com). Future changes cannot be ruled out. The pipeline should pin to verified endpoints and include monitoring for response format changes.

3. **Arena-adjusted coordinates in MoneyPuck:** MoneyPuck applies arena adjustments to shot coordinates to correct for known biases in how different arenas record shot location data. This is an important data quality improvement, but it is MoneyPuck-model-specific. If ever switching to raw NHL API shot data, the pipeline agent must apply independent arena adjustments. Failure to do so will introduce systematic bias in xG calculations.

4. **COVID season anomalies:** The 2020–21 season's compact schedule, intra-division-only games, and fanless arenas make its statistics potentially non-representative for training a model intended to predict games under normal conditions. Rest day patterns, travel effects, and home ice advantage are all distorted.

**Severity:** MEDIUM (manageable with good pipeline engineering and data validation checks)

---

## SECTION 5: OPEN QUESTIONS

The following questions arose during the research phase and require human decisions before downstream agents can proceed with certainty. They are not blockers for the DataPipelineAgent to begin building, but they must be resolved before model training begins.

---

**Open Question 1: Regulation-Only as Secondary Target**

Should the model include a second target variable for regulation-only outcomes (excluding OT and SO games from the training set and predicting regulation wins only)? This reduces noise from the randomness of 3v3 OT and shootouts. Some researchers argue regulation outcomes are more predictive of team quality.

*Implication:* If yes, a secondary pipeline and model are required. If no, the single full-game moneyline model is sufficient.

---

**Open Question 2: Franchise Continuity for Relocated Teams**

How should the pipeline handle relocated franchises (e.g., Atlanta Thrashers → Winnipeg Jets, Phoenix Coyotes → Arizona Coyotes → Utah Hockey Club)? Options:
(a) Treat as a single continuous franchise (carries historical stats through relocation)
(b) Break the data at the relocation point (treat as a new team with no prior history)
(c) Break at relocation but carry forward prior-season rolling stats for the new team's first season

Recommendation from research: Option (b) or (c). The team identity changes substantially with a relocation — roster, arena, fan culture, and management all shift. A hard break is more conservative.

---

**Open Question 3: COVID Season Treatment**

Should the 2020–21 season be:
(a) Included in training with a `covid_season` binary flag
(b) Excluded from training entirely
(c) Included with sample weights reduced relative to other seasons

Each choice has tradeoffs for model calibration and sample size. Human decision required.

---

**Open Question 4: Playoff Elimination Computation**

Should the DataPipelineAgent compute playoff elimination dates for each team in each season to enable late-season tanking detection? This requires tracking standings trajectories, which is feasible from NHL API data but adds non-trivial engineering complexity.

Alternative: Use a simpler proxy (e.g., `is_bottom_8_in_standings` binary flag at the time of each game) to partially capture late-season incentive effects.

---

**Open Question 5: Prediction Window**

At what point before puck drop should the model make its prediction?
(a) Night before the game (~18+ hours): No lineup or goalie confirmation available. Most conservative, least accurate.
(b) Morning of game (~6–10 hours): Some beat reporter goalie projections available. Intermediate accuracy.
(c) Post-morning skate / afternoon (~4–6 hours): Most goalies confirmed. Best accuracy, tightest operational window.
(d) 90 minutes before puck drop: Full confirmed lineups available. Maximum accuracy.

This decision affects how goalie features are engineered and whether the pipeline requires a real-time data polling component.

---

**Open Question 6: Shootout Wins in Historical Feature Computation**

When computing a team's rolling "win rate" as a feature (if used), should shootout wins and overtime wins be counted the same as regulation wins? Or should only regulation wins count (which removes randomness from the win signal)?

Community practice: Some models use regulation wins only for team quality estimation; moneyline targets count all wins. Clarify which convention to use in feature computation.

---

*This document is complete. All downstream agents must reference this document before making scope or architectural decisions. Any deviation requires human approval and a revision to this document.*

---

**Document Approval Status:** Pending human review of flagged items.  
**Next Action:** NHL-DataPipelineAgent may begin building the data pipeline using the primary stack (MoneyPuck + NHL API + SBRO + The Odds API) as directed by data_source_evaluation.md. Open Questions do not block pipeline construction but must be resolved before model training begins.
