# EQ Models NHL Moneyline — Feature Research
**Document Version:** 1.0  
**Prepared by:** NHL-ResearchAgent  
**Status:** Complete — Ready for NHL-DataPipelineAgent  

---

## PURPOSE

This document identifies and evaluates features that are known to be predictive of NHL regular season moneyline outcomes. This is not an exhaustive inventory of every available statistic — it is a prioritized, evidence-based catalog of what the hockey analytics community has determined actually matters for predicting game outcomes.

Every claim about feature importance is grounded in one of the following:
- Published research from the hockey analytics community (Hockey Graphs, Evolving Hockey, Hockey-Statistics.com, etc.)
- Documented public model architectures (MoneyPuck, Corsica predictions model)
- Community consensus established across multiple analytical sources

Where evidence is conflicting or uncertain, both sides are documented and a reasoned position is stated.

---

## SECTION 1: TEAM STRENGTH METRICS

### 1.1 Corsi For % (CF%) at 5v5

**What it is:** Percentage of all shot attempts (goals + shots on goal + missed shots + blocked shots) taken by a team when both teams are at even strength. CF% = (shot attempts for) / (shot attempts for + shot attempts against).

**Predictive evidence:**  
CF% is one of the most studied metrics in hockey analytics. Research published on Hockey Graphs (notably by mbmccurdy, 2014, and subsequent work) established that Corsi percentage is a stronger predictor of future winning than actual goals in smaller sample sizes. The core argument: shot attempt share correlates with puck possession, and sustained possession correlates with winning. A team with a CF% above 52% over a meaningful sample is consistently controlling the run of play.

Importantly, however, **the predictive relationship between CF% and future outcomes is sample-size dependent.** Research by Draglikepull (hosted on greatapes.ca, referenced in Hockey-Statistics.com) found that Corsi is a slightly better predictor than xGF% for future goals in certain half-season split tests. A follow-up analysis on Hockey-Statistics.com found that for predicting a single future game (rather than large multi-game blocks), goals-based and xG-based metrics slightly outperform Corsi.

**Practical note for this project:** Use CF% as a feature but do not rely on it exclusively. Its value is highest when computed over 20+ game rolling windows where shot attempt samples are large enough to stabilize. In the first 10–15 games of a season, CF% has significant noise.

**Data source:** MoneyPuck (game-by-game team CSV includes CF% per game; rolling windows must be computed). Natural Stat Trick for verification.

---

### 1.2 Fenwick For % (FF%) at 5v5

**What it is:** Same as Corsi except blocked shots are excluded. FF% = (unblocked shot attempts for) / (unblocked shot attempts for + against).

**Predictive evidence:**  
Fenwick and Corsi track extremely closely in practice. Research on Hockey Graphs found that "adjusted Corsi is a better predictor of future success than adjusted Fenwick at all sample sizes" — meaning CF% is marginally preferred for predictive use. This is a nuanced finding and the difference is small.

**Practical note:** MoneyPuck's shot-level dataset uses Fenwick-equivalent events (unblocked shots). Team-level CF% (which includes blocked shots) must be computed from NHL API play-by-play or sourced from the MoneyPuck team CSV where it is pre-computed. For the baseline model, CF% and FF% are sufficiently correlated that including both would introduce multicollinearity. **Use CF% as the representative shot attempt metric; FF% is optional.**

**Data source:** MoneyPuck team-level game-by-game CSV.

---

### 1.3 Expected Goals For % (xGF%) at 5v5

**What it is:** Percentage of expected goals (model-generated probability that each shot becomes a goal) belonging to the home team at even strength. xGF% = xG for / (xG for + xG against).

**Predictive evidence:**  
xGF% is the most widely used team quality metric in modern public hockey prediction models. The core advantage over CF% is that it weights shots by their location, angle, shot type, and preceding event — not just their existence. A deflection in front of the net is not equal to a shot from the blue line; xGF% captures this.

The Evolving Hockey blog post "A New Expected Goals Model for Predicting Goals in the NHL" (the foundational document for their xG model) demonstrates that xG is a meaningful improvement over raw shot counts for isolating team quality. MoneyPuck's model (using GBM with 124+ shot attributes) is similarly validated in the community.

Research on Hockey-Statistics.com found: "xGF appear to be a better predictor of future results than xGA" — meaning xGF (offensive expected goals) carries slightly more signal than xGA (defensive expected goals allowed). A practical implication: when a single xGF% feature is used, it captures both sides, but separate offensive and defensive xG features may provide additional signal.

**Conflicting note:** Some research (Draglikepull's work cited on Hockey-Statistics.com) found Corsi slightly outperforms xGF% in certain predictive setups. This likely reflects the fact that at larger sample sizes, the quality-adjustment in xG becomes less impactful relative to the volume signal in Corsi. For game-by-game models (our use case), xGF% is preferred because it better reflects the actual scoring chance distribution in recent games.

**Recommended window:** 20-game rolling xGF% at 5v5 is the community standard for a "current team quality" signal.

**Data source:** MoneyPuck (xGF per game available in team game-by-game CSV; rolling xGF% must be computed from per-game values).

---

### 1.4 Goals For % (GF%) at 5v5, Power Play, and Penalty Kill

**What it is:**
- **GF% at 5v5:** Goals scored / (goals scored + goals allowed) at even strength
- **PP GF%:** Power play goals / (PP goals for + PP goals against) — not a standard percentage; more commonly represented as PP conversion rate (PP goals / PP opportunities)
- **PK GF%:** Penalty kill save rate (PK goals against / PK opportunities faced)

**Predictive evidence:**  
At 5v5, actual GF% is less stable than xGF% in small samples due to save percentage and shooting percentage variance. However, over longer windows (30+ games), GF% converges toward a team's true quality.

Special teams are a documented source of additional predictive signal. Research on Hockey-Statistics.com: "The metrics I use for special teams are on-ice PP G+/- above average and on-ice SH G+/- above average. I could have used xG+/- instead, but for special teams I think it's better to look at the actual results." This view is consistent with broader analytics consensus: special teams results are sticky enough to warrant inclusion as distinct features.

**Important:** PP% (conversion rate) and PK% (kill rate) vary significantly team to team and are measurable contributors to game outcomes. A team converting 25% of power plays is demonstrably different from a team converting 15%. These features belong in the model.

**Data source:** MoneyPuck team CSV includes separate columns for power play and penalty kill goals and opportunities. NHL API provides raw PP/PK stats.

---

### 1.5 PDO (Shooting % + Save %) — Luck / Regression Indicator

**What it is:** PDO (named after hockey blogger Tyler Dellow) = team shooting percentage + team save percentage at 5v5. League average is 1.000 (or 100.0 in percent format). PDO above 1.000 indicates a team is "running hot" (above-average finishing + goaltending); PDO below 1.000 indicates the reverse.

**Predictive evidence:**  
PDO is widely understood as a regression-to-mean indicator rather than a measure of skill. Sustained PDO divergence from 1.000 is difficult to maintain; teams with extreme PDOs tend to regress toward the mean as shooting percentages and save percentages normalize. The hockey analytics community (gamblingsite.com article on xG, The Hockey News betting analytics piece) describes PDO as follows: "PDO is used to evaluate a team's luck factor, as it indicates if they are outperforming or underperforming relative to their shot quality and goaltending."

**Use as a feature:** PDO has two distinct uses in this model:
1. **As a feature itself:** Recent PDO as a flag for a team likely to regress (high PDO = likely to get worse; low PDO = potential turnaround candidate)
2. **As a context flag:** A team with high recent PDO but strong underlying xGF% is a genuine contender; a team with high PDO but weak xGF% is a prime regression candidate. The interaction between PDO and xGF% is meaningful.

**Caution:** Including PDO directly in the model requires care. If a team's recent GF% is already included, shooting percentage and save percentage (which compose PDO) may introduce redundancy. Compute PDO but consider using it as a derived/flagging feature rather than a raw input.

**Data source:** Computable from MoneyPuck team game-by-game data (requires computing rolling SH% and SV% at 5v5 per team). Natural Stat Trick displays team PDO in summary tables.

---

### 1.6 Rolling Window Approach: Last 5, 10, 20 Games vs. Season-Long

**Evidence basis:**  
This is a foundational modeling decision. Research from Hockey-Statistics.com's game projection series found that "the preferred metrics should be goals and perhaps expected goals" when predicting the next single game using the preceding ~50 games. Research on Hockey Graphs (2014) shows predictive accuracy of Corsi improves as sample size grows, but diminishing returns set in past ~40–50 games.

**Recommended structure:**

| Window | Purpose | Signal type |
|---|---|---|
| Last 5 games | Momentum, hot/cold streaks, opponent-adjusted recent form | High noise, high recency |
| Last 10 games | Medium-term form, injury impact periods | Moderate |
| Last 20 games | Primary team quality estimate | Preferred for most features |
| Full season | Long-run baseline, regression anchor | Best for calibration |

**Important caveat:** Early-season games (weeks 1–4) have insufficient rolling window data. All rolling features will need a minimum sample floor (e.g., at least 5 games played) before being treated as meaningful. Games below this threshold should either be excluded from training or have rolling features imputed from the prior season's stats. **This is an open question for human decision — see Deliverable 3.**

---

## SECTION 2: GOALIE METRICS

### 2.1 Starting Goalie Save Percentage (Season, Recent, Career)

**What it is:** SV% = (shots faced - goals allowed) / shots faced. Computed at season level, rolling recent window, and career level.

**Predictive evidence:**  
Goaltending is arguably the highest-variance single-game factor in NHL prediction. "A confirmed starting goalie influences betting spreads by 20-30 points in moneyline markets" — this market reaction reflects genuine predictive value. The talent gap between an elite starter (e.g., Hellebuyck, Vasilevskiy) and a backup is substantial and persistent.

Simple SV% has known limitations: it does not adjust for shot quality. A team that defends poorly may put its goalie in harder situations, inflating their goals-against and deflating their SV% even if the goalie is performing well. Despite this, rolling SV% over 20 games is a widely used first-order goalie quality signal.

**Recommended features:**
- Season SV% (full season): baseline goalie quality
- Rolling 10-game SV%: recent form
- Career SV%: long-run talent anchor (most stable signal)

**Data source:** MoneyPuck goalie game-by-game CSV. NHL API goalie stats endpoint.

---

### 2.2 Goalie Confirmed vs. Projected — The Data Availability Problem

**This is one of the most important practical challenges in NHL moneyline modeling.**

**The problem:** NHL teams typically announce their starting goalie during or immediately after the morning skate on game day — usually between 10 AM and 2 PM ET for an evening game. The betting market reacts immediately to this confirmation, with moneylines shifting 20–30 points. If a model is designed to make pre-game predictions, it must decide: **does it use confirmed goalie data (available only hours before puck drop) or projected goalie data (available earlier but less reliable)?**

**How public models handle this:**
- Some models (e.g., Corsica's historical prediction model) were designed to incorporate confirmed starters
- Fantasy hockey sites (Daily Faceoff, GoaliePost, RotoWire) aggregate goalie confirmations as they are announced, with updates throughout the day
- The betting community explicitly tracks goalie confirmations as a source of edge — lines before confirmation are considered "soft"

**Practical recommendation for this project:**
The model's primary use case determines the approach:
- **If predicting at time of confirmed lineup (~90 min before puck drop):** Use confirmed starting goalie for both teams. This is the most accurate scenario but requires a data pipeline that polls goalie confirmation data near game time.
- **If predicting early in the day (morning):** Use the previous game's starting goalie as a proxy, with a back-to-back flag to handle cases where the starter is likely to rest.

**FLAG FOR HUMAN REVIEW:** Decide which prediction window is the project's target (morning of game vs. hours before puck drop). This decision affects the goalie feature architecture significantly.

**For training purposes:** Historical starting goalies can be extracted post-hoc from NHL API game data (`startingLineup: true` field in roster data). This is how the training set should be built — confirmed actual starters, not projections.

---

### 2.3 Goals Saved Above Expected (GSAx)

**What it is:** GSAx = xGoals Against (what the goalie was "expected" to allow based on shots faced) minus actual Goals Against. Positive GSAx means the goalie saved more than expected (above-average performance); negative means below average.

**Predictive evidence:**  
GSAx, developed and popularized by Evolving Hockey, is the strongest single goalie quality metric available because it adjusts for shot quality. Unlike raw SV%, GSAx isolates the goalie's contribution by removing the influence of their team's defensive system. "GSAx factors in a wide variety of potential external determinants like [shot distance, angle, type, etc.]" — The Hockey Writers.

From a regression-to-mean perspective, a goalie with sustained positive GSAx over multiple seasons is demonstrably talented (e.g., Carey Price 2014–16, Hellebuyck consistently). Short-term GSAx is noisier and should be viewed with caution.

**Recommended use:**
- Season-level GSAx: primary goalie quality feature (more stable than rolling SV%)
- Rolling 10–15 game GSAx: recent form signal
- Career cumulative GSAx: long-run talent anchor

**Note:** GSAx computation requires an xG model applied to shots-against. MoneyPuck's xG model applied to the goalie game-by-game data can produce an approximation; Evolving Hockey publishes pre-computed GSAx that is considered the standard reference.

**Data source:** Evolving Hockey (public tables, may require scraping or subscription for bulk access). Alternatively, computable from MoneyPuck shot data by applying xG values to goalie-specific shot sequences.

---

### 2.4 Back-to-Back Exposure (Goalie Fatigue)

**What it is:** Whether the team is playing on consecutive nights, and whether the starting goalie played in the previous game.

**Predictive evidence:**  
Back-to-back games are a well-documented situational factor. "Back-to-back situations almost always trigger a goalie change, meaning if you see your team's starter play on Monday night, expect the backup on Tuesday." — NHLInsight.com. The DailyFantasyFuel goalie tracker explicitly marks "Back to Back badge in orange" as an indication of poorer expected performance.

The effect is two-fold:
1. The backup goalie (who is statistically inferior) is likely to start
2. The team as a whole may be fatigued from travel and the previous game

**Feature engineering:** Create a binary flag `is_back_to_back` (1 if the team played the previous calendar day, 0 otherwise). A separate flag for `goalie_is_back_to_back` (1 if the confirmed goalie played the previous night) is useful if confirmed goalie data is available. Additionally, compute `days_rest` (integer: 0 = back-to-back, 1 = one day rest, 2 = two days, etc.) as a continuous feature.

**Data source:** Game schedules from NHL API. Rest days are derivable from game dates.

---

## SECTION 3: SITUATIONAL FACTORS

### 3.1 Rest Days Between Games

**What it is:** Number of calendar days between a team's previous game and the current game.

**Evidence basis:**  
Rest asymmetry is a known edge in NHL modeling. A team with 2+ days rest facing a team on a back-to-back has a documented advantage:
- The rested team's starter is more likely to be their number one goalie
- Player fatigue is lower
- Travel recovery is more complete

The betting market accounts for this in moneylines (oddsmakers adjust for back-to-back situations), but imperfectly — particularly for mid-season back-to-backs involving two non-marquee teams.

**Recommended encoding:**
- `home_days_rest`: Integer (0, 1, 2, 3+)
- `away_days_rest`: Integer (0, 1, 2, 3+)
- `rest_advantage`: (home_days_rest - away_days_rest) as a signed integer

**Data source:** Computable from NHL API schedule data (game dates per team).

---

### 3.2 Home vs. Away (Home Ice Advantage)

**What it is:** Binary indicator for whether the home team is the home team (always 1 by construction in this model).

**Quantified advantage:**  
Multiple research sources converge on the NHL home ice advantage:
- Pre-pandemic average: home teams won approximately **54–55% of regular season games** (theScore.com analysis: "home teams were 1,260–1,094" in two pre-pandemic seasons, a ~53.5% home win rate)
- A separate analysis since 2021: home teams enjoy an average boost of 5.5% in standings points earned vs. road
- Average home ice value: approximately 0.28 goals per game advantage (boydsbets.com, citing data since 2006)
- Elo-based research: "it takes about 2–3 places in the NHL standings to overcome the difference in playing at home"

**Declining trend:** Academic research (Swartz and Arce; Pollard and Pollard) documents that NHL home ice advantage has declined since approximately 1980. Post-pandemic recovery to pre-pandemic levels has been partial. **Use data from 2013–14 onward as the primary calibration period; earlier seasons may have inflated home ice advantage.**

**COVID adjustment:** The 2020–21 season with restricted or absent fans saw home win rates drop approximately 10% from the 6-season pre-pandemic baseline. This season should be flagged and handled carefully in training (either excluded from home ice feature calibration or separately modeled).

**Data source:** NHL API game schedule (home team is defined in the schedule endpoint). All game-by-game data in MoneyPuck is labeled with home/away designation.

---

### 3.3 Travel Distance or Timezone Change

**What it is:** Distance traveled by the away team from their previous game's location to the current game's location, or the number of timezone hours shifted.

**Evidence basis:**  
Travel effects in the NHL are plausible (cross-country flights, timezone shifts, red-eye travel) but harder to isolate empirically. The "NHL Home Ice Advantage" analysis on boydsbets.com notes: "if you are traveling a short distance and staying in the same time zone, you won't be behind the eight ball... if you are going from the East Coast all the way to the West Coast, playing a late game with a three-hour time zone difference, that's a big difference."

This feature is theoretically sound but **practically difficult to quantify cleanly.** Travel distance must be computed from arena locations, which is static data. Timezone crossing can be derived from arena time zones.

**Recommendation:** Include timezone delta (`timezone_change_away`) as a feature for the baseline model. Full travel distance calculation is a secondary enrichment. These are lower-priority features — prioritize team strength and goalie metrics first.

**Data source:** Static arena location data (not in any primary source — must be hand-coded or obtained from a venue dataset). Timezone data is publicly available.

---

### 3.4 Time of Season Effects

**What it is:** Effects related to where a game falls in the NHL's 82-game regular season — early-season sample instability, midseason form, and late-season tanking or load management.

**Evidence basis:**  
This is an underexplored but acknowledged factor:

1. **Early-season noise (games 1–20):** Team quality estimates are highly unstable. Rolling averages have small samples. Extreme xGF% or save percentage values in October often regress dramatically.

2. **Late-season tanking:** Teams eliminated from playoff contention in March/April may rest star players, reduce goalie workloads, or implicitly reduce effort. This systematically biases their statistics in late-season games relative to their actual roster strength. **This is a genuine data quality issue for prediction.**

3. **Playoff push intensity:** Teams on the playoff bubble in the final 2–3 weeks may play with elevated intensity and prioritize regular starters over balanced workloads.

**Recommended encoding:**
- `season_game_number`: Integer 1–82 (the game number in the season for each team)
- `games_remaining`: 82 minus games played
- Alternatively, a categorical `season_phase` (early: games 1–20, mid: 21–60, late: 61–82)

**Caveat:** The late-season tanking effect is real but difficult to model without team-level playoff elimination data. This is a known risk (documented in Deliverable 3 under KNOWN RISKS).

**Data source:** Derivable from NHL API schedule data and game counts per team.

---

## SECTION 4: BETTING MARKET SIGNALS

### 4.1 Closing Line as Feature vs. Validation Benchmark

**This distinction is critical and frequently misunderstood in sports modeling.**

**The closing line as a VALIDATION benchmark:**  
Pinnacle's closing moneyline is considered the most efficient public price in sports betting — it reflects the aggregated information of sharp and recreational bettors. The community standard for validating whether a sports model has edge is **closing line value (CLV):** if the model's implied win probabilities consistently beat the closing line (i.e., the model identifies the correct direction before the market does), the model has demonstrated real predictive content.

**IMPORTANT: The closing line is for validation, NOT for training.** If the closing line is used as a training feature, the model learns to replicate the market rather than predict outcomes from first principles. The closing line represents the market's opinion after all pre-game information is priced in — using it as a model input creates a form of circular reasoning and does not produce a model that can generate edge.

**Summary:**
- **Closing line purpose in this project:** Held-out validation benchmark (compare model probabilities to Pinnacle closing line to measure CLV)
- **NOT to be used as a feature in the model**

---

### 4.2 Opening Line Movement as a Signal

**What it is:** The shift in moneyline odds from market open to some intermediate point (e.g., 12 hours before puck drop).

**Evidence basis:**  
Opening line movement in the NHL is driven by sharp bettor action, injury news, and goalie confirmation. Research in sports betting analytics generally supports that sharp-driven line movement contains genuine information about true win probability. A line that opens at -115 and moves to -135 for the home team suggests sharp money on the home side.

**Use as a feature:** Early line movement (opening to intermediate, excluding the closing line) can be included as a feature without the circular-reasoning concern attached to the closing line, **but only if it reflects information that is available before the game.** Specifically, if goalie confirmation data is the primary driver of line movement, the opening line shift may be a proxy for goalie quality news — in which case it is better to include the goalie feature directly rather than the line movement proxy.

**Recommendation:** Include opening line as a feature only if a reliable, consistently structured historical opening line dataset is available (SBRO archive provides both opening and closing lines). Use opening line movement as a secondary feature, not a primary signal. **Do not use closing line as a feature under any circumstances.**

**Data source:** SBRO historical odds archive (opening moneyline column). The Odds API for recent seasons.

---

## SECTION 5: FEATURES TO EXPLICITLY AVOID

### 5.1 Same-Game Outcome Features (Data Leakage)

Any feature derived from the outcome of the game being predicted constitutes **target leakage** and must be excluded from training:
- Goals scored in the game
- Shots on goal in the game
- Save percentage in the game
- PDO for the game being predicted
- Any statistic that requires knowing the game result

**This seems obvious but is a real risk** in pipeline construction when rolling averages are computed. The pipeline must ensure that when computing, for example, "last 10 games xGF%," the current game is excluded from that window. This is the standard walk-forward validation requirement.

---

### 5.2 Closing Line as a Training Feature

As documented in Section 4.1, the closing moneyline must never be used as a training feature. It is the validation benchmark only.

---

### 5.3 Real-Time Confirmed Lineup Data (Conditional Leakage)

The confirmed starting lineup (all 6 forward lines, 3 defensive pairs, and confirmed goalie) is typically available only within 90 minutes of puck drop. If the model is designed to make predictions earlier in the day, using confirmed lineup data constitutes a form of temporal leakage — it uses information that would not have been available at prediction time.

**Resolution:**
- If predicting with same-day confirmed lineup: use confirmed data, ensure prediction is made after lineup confirmation
- If predicting the night before or morning of: use historical starting patterns and back-to-back flags to infer likely starters; do not use same-day confirmed lineup

---

### 5.4 NHL Edge Metrics (Availability Gap)

NHL Edge tracking data (skating speed, zone time, shot location heat maps) is only available from approximately 2021–22 onward. Including these features in the model limits the training set to 4 seasons — insufficient for robust model training. **Exclude NHL Edge features from the baseline model.** They may be worth exploring in a future model iteration with a post-2021 training set.

---

### 5.5 Salary Cap Data / Contract Situations

Theoretically, a team under cap stress (unable to make roster moves, playing injured players) might perform differently. In practice:
- This data is not systematically available in any primary source
- Cap situations are complex and rarely cause measurable in-season performance differences for prediction purposes
- **Exclude from baseline model.** Flag as a potential advanced feature for future iterations.

---

### 5.6 Head-to-Head Historical Records

A specific matchup's historical win/loss record (Team A vs. Team B all-time) is a commonly cited betting heuristic but has very weak predictive value in the analytics community. Reasons:
- NHL rosters turn over substantially year to year — the "same" matchup rarely involves the same players
- Sample sizes are small (teams meet 2–4 times per season)
- Any genuine matchup effect is already captured by team quality metrics (xGF%, etc.)

**Recommendation:** Exclude head-to-head historical records from the baseline model. They add noise without meaningful signal.

---

### 5.7 Player-Level Individual Stats (for Game-Level Prediction)

**A nuanced exclusion.** Individual player stats (points per game, star player health, etc.) are theoretically relevant to game outcomes. In practice, for the baseline model:
- The team-level advanced metrics (xGF%, CF%, PP%) already aggregate player-level contributions
- Adding individual player features dramatically expands the feature space and introduces injury-tracking complexity
- The incremental gain over team-level metrics in binary game prediction is modest

**Recommendation:** Build the baseline model on team-level features only. Individual player features (particularly star player absence/presence) are a meaningful advanced iteration but should not block the baseline.

**Exception:** Goalie is explicitly individual and must be tracked at the player level — this is already handled in Section 2.

---

## SECTION 6: RECOMMENDED FEATURE SET

### Baseline Feature Set — 20 Features

The following 20 features are recommended for the baseline model, ranked by expected importance based on community research and modeling practice. All features are computable from the primary data stack (MoneyPuck + NHL API + SBRO/The Odds API).

| Rank | Feature | Description | Window | Source |
|---|---|---|---|---|
| 1 | `xgf_pct_20g_home` | Home team xGF% at 5v5, last 20 games | Rolling 20 | MoneyPuck |
| 2 | `xgf_pct_20g_away` | Away team xGF% at 5v5, last 20 games | Rolling 20 | MoneyPuck |
| 3 | `goalie_sv_pct_season_home` | Home starting goalie SV%, current season | Season | MoneyPuck/NHL API |
| 4 | `goalie_sv_pct_season_away` | Away starting goalie SV%, current season | Season | MoneyPuck/NHL API |
| 5 | `goalie_sv_pct_10g_home` | Home starting goalie SV%, last 10 starts | Rolling 10 | MoneyPuck |
| 6 | `goalie_sv_pct_10g_away` | Away starting goalie SV%, last 10 starts | Rolling 10 | MoneyPuck |
| 7 | `home_is_back_to_back` | 1 if home team played previous calendar day | Binary | NHL API schedule |
| 8 | `away_is_back_to_back` | 1 if away team played previous calendar day | Binary | NHL API schedule |
| 9 | `cf_pct_20g_home` | Home team CF% at 5v5, last 20 games | Rolling 20 | MoneyPuck |
| 10 | `cf_pct_20g_away` | Away team CF% at 5v5, last 20 games | Rolling 20 | MoneyPuck |
| 11 | `pp_pct_20g_home` | Home team power play conversion rate, last 20 games | Rolling 20 | MoneyPuck |
| 12 | `pp_pct_20g_away` | Away team power play conversion rate, last 20 games | Rolling 20 | MoneyPuck |
| 13 | `pk_pct_20g_home` | Home team penalty kill rate, last 20 games | Rolling 20 | MoneyPuck |
| 14 | `pk_pct_20g_away` | Away team penalty kill rate, last 20 games | Rolling 20 | MoneyPuck |
| 15 | `pdo_10g_home` | Home team PDO, last 10 games (SH% + SV% at 5v5) | Rolling 10 | MoneyPuck |
| 16 | `pdo_10g_away` | Away team PDO, last 10 games | Rolling 10 | MoneyPuck |
| 17 | `home_days_rest` | Calendar days since home team's last game | Point-in-time | NHL API schedule |
| 18 | `away_days_rest` | Calendar days since away team's last game | Point-in-time | NHL API schedule |
| 19 | `season_game_number` | Game number in season (1–82) — captures early-season noise and late-season effects | Point-in-time | NHL API schedule |
| 20 | `opening_ml_home` | Home team opening moneyline (American odds, converted to implied probability) | Pre-game | SBRO archive / The Odds API |

### Secondary Feature Set (Phase 2 Candidates)

These features are theoretically sound and evidence-backed but are excluded from the baseline to reduce complexity. The model should be evaluated first with the 20-feature set before these are added:

| Feature | Description | Source | Why Deferred |
|---|---|---|---|
| `gsax_season_home_goalie` | Home starter's season GSAx | Evolving Hockey | Access complexity |
| `gsax_season_away_goalie` | Away starter's season GSAx | Evolving Hockey | Access complexity |
| `xgf_pct_10g_home` | Short-window (10-game) xGF% | MoneyPuck | Correlation with 20g version |
| `xgf_pct_season_home` | Full-season xGF% | MoneyPuck | Correlation with 20g version |
| `timezone_change_away` | Timezone hours shifted by away team | Static arena data | Lower priority |
| `goalie_career_sv_pct` | Career SV% for starting goalie | MoneyPuck player bio + career stats | Requires goalie ID join |
| `gf_pct_5v5_20g_home` | Actual 5v5 GF%, 20 games | MoneyPuck | Correlated with xGF% |
| `schedule_density_home` | Games played in last 7 days | NHL API | Lower priority |

### Notes on Feature Engineering

1. **All rolling features must be computed using only data available before the game being predicted** (strict temporal ordering — no future data leakage).

2. **Handle early-season games carefully.** For games 1–10 of the season, rolling windows will have fewer than the specified game count. Options: (a) use available data regardless, (b) carry forward prior-season stats for the first N games, (c) exclude early-season games from training. **FLAG FOR HUMAN REVIEW.**

3. **The 2020–21 COVID season features anomalous home ice advantage.** Consider either excluding this season from training or adding a `covid_season` indicator flag.

4. **Normalize continuous features** (SV%, CF%, xGF%) to consistent scales before model training. Most tree-based models (XGBoost, Random Forest) do not require normalization, but logistic regression does.

5. **Opening moneyline** should be converted to implied probability (removing the vig) before use as a feature. The standard vig removal method (assuming equal vig split between sides) should be documented and applied consistently.

---

*This document is complete. NHL-DataPipelineAgent should treat the 20-feature baseline set in Section 6 as the primary engineering target.*
