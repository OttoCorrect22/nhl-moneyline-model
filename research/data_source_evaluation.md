# EQ Models NHL Moneyline — Data Source Evaluation
**Document Version:** 1.0  
**Prepared by:** NHL-ResearchAgent  
**Status:** Complete — Ready for NHL-DataPipelineAgent  

---

## PURPOSE

This document evaluates every candidate data source for the EQ Models NHL regular season moneyline prediction model. Each source is assessed on data coverage, access method, reliability, historical depth, and licensing constraints. The document concludes with a clear, reasoned recommendation that NHL-DataPipelineAgent must use as its directive.

No source is assumed to be the correct choice in advance. All claims are based on verified research as of April 2026.

---

## SOURCE 1: NHL Stats API (Official)

**URLs:**
- Web API: `https://api-web.nhle.com/v1/`
- Stats REST API: `https://api.nhle.com/stats/rest/en/`

### What it provides
The NHL operates two parallel public API endpoints that together cover nearly everything available in their official database:

- **Game schedule and results:** Full schedule by date, game state (live/final/upcoming), home/away team IDs, scores, game outcome type (regulation/OT/SO via `lastPeriodType` field)
- **Play-by-play:** Complete event-level data per game via `/v1/gamecenter/{gameId}/play-by-play` — includes every shot, goal, penalty, faceoff, hit, and blocked shot with x/y coordinates
- **Box scores and game summaries:** Team-level and player-level stats per game
- **Goalie stats:** Season-level and game-level save percentage, wins, GAA; historical by season
- **Skater stats:** Points, goals, assists, time on ice, plus/minus, correlated to season and game
- **Standings:** Real-time standings, point percentage, division rank
- **Rosters:** Dressed players including starting goalie indicator (via `startingLineup: true` field in game landing data — **NOTE:** this is only available post-game or very close to puck drop, not before)
- **NHL Edge data:** Advanced tracking metrics including skating speed, skating distance, shot location, zone time, and goalie shot location. These are newer (introduced ~2021) and limited to current/recent seasons
- **Team and player IDs:** Stable numeric IDs that can be used to build longitudinal datasets

### Historical depth
The new API (api-web.nhle.com) was introduced after the old statsapi.web.nhl.com was deprecated in 2023. Community documentation (Zmalski/NHL-API-Reference on GitHub, extensively maintained as of 2025) confirms:
- Schedule and game result data: accessible for multiple seasons going back through the modern era (game type `2` = regular season)
- Play-by-play data with coordinates: reliably available from approximately the 2010–11 season onward (the NHL began collecting RTSS coordinate data in that era)
- Advanced/Edge metrics: only available from 2021–22 season onward

### Update frequency
- Real-time during games (live play-by-play, live scores)
- Final box scores and stats updated within hours of game completion
- Season-level aggregates updated daily during the season

### Access method
**Free, unofficial but stable, no authentication required.** The API is undocumented by the NHL officially but is extremely well-documented by the community (two major public reference repositories on GitHub). The prior API (statsapi.web.nhl.com) was deprecated in 2023; the new API is the active one. Python wrappers exist (`nhl-api-py` on PyPI, `coreyjs/nhl-api-py` on GitHub, updated through 2025/2026 season).

### Known gaps and limitations
1. **No official documentation or SLA.** The NHL can change or break endpoints without notice. This has happened before (the 2023 deprecation of the v1 stats API was abrupt).
2. **No advanced shot metrics (xG) natively.** The API provides raw shot events with coordinates, but does not return pre-computed xGF%, CF%, or other advanced stats. Those must be computed or sourced elsewhere.
3. **Goalie identification pre-game:** The `startingLineup` field in game data is unreliable pre-game. It is only populated in real-time or post-game. Pre-game goalie confirmation requires outside sources.
4. **Play-by-play reliability pre-2011:** Data exists but coordinate and event quality degrades significantly before the 2010–11 season. The community generally treats 2007–08 onward as the functional floor, with caveats.
5. **No odds data.** The NHL API contains no betting market information.
6. **NHL Edge metrics limited to 2021–22+:** Cannot be used as historical training features without a cutoff.
7. **Rate limiting:** Not officially documented. The community reports being occasionally throttled during aggressive scraping. Polite request intervals are advised.

### Licensing and terms of service
The NHL has not published explicit API terms of use for these endpoints. The data is publicly accessible. Community consensus is that personal/research use is acceptable. Commercial redistribution of NHL data would likely violate NHL intellectual property rights. **FLAG FOR HUMAN REVIEW:** Verify acceptable use if the model outputs are ever productized or distributed commercially.

---

## SOURCE 2: MoneyPuck (moneypuck.com)

**URL:** `https://moneypuck.com/data.htm`

### What it provides
MoneyPuck, created by Peter Tanner, is the most model-ready pre-aggregated data source in the public hockey analytics ecosystem. Key offerings:

- **Season-level data by player type:** Skaters, goalies, line combinations, and team-level CSVs. Each CSV contains 100+ columns including all major advanced metrics.
- **Game-by-game level data:** Available for skaters, goalies, and lines/pairs for all seasons. One downloadable CSV covers all teams across all seasons — specifically `all_teams.csv` for team-level game-by-game.
- **Shot-level data:** 1,840,218+ individual unblocked shots from 2007–08 through the current season (2025–26). Each shot record contains 124 attributes including shooter, goalie, shot type, coordinates, arena-adjusted coordinates, time on ice, previous event type, and pre-computed xGoals probability from MoneyPuck's own gradient boosting model.
- **xGoals model:** MoneyPuck uses its own GBM-based xG model (documented in the hockey analytics community). The model includes a "flurry adjustment" for rebound shots, arena-adjusted coordinates, and pre-event context. This is a production-quality expected goals model.
- **Player bios:** Name, birthdate, height, weight, player ID for all players from 2007 onward.
- **Data dictionary:** Downloadable CSV explaining every column in both player and shot datasets.

### Historical depth
- Season-level data: **2008–09 through 2025–26** (current season updated nightly)
- Game-by-game data: **2008–09 through current season**
- Shot-level data: **2007–08 through current season**

This is the broadest historical coverage of any advanced-stats source, covering 17+ seasons as of the 2025–26 season.

### Update frequency
- Shot data for the current season: **updated nightly**
- Season and game-by-game CSVs: updated daily/nightly during the active season
- Historical seasons: static (no changes to completed seasons)

### Access method
**Free CSV download for non-commercial use.** Data is pre-packaged in `.csv` or `.zip` files with stable, predictable URLs that can be programmatically fetched. No authentication, no API key, no scraping of dynamic HTML required. This is the most pipeline-friendly data source available.

Licensing note: MoneyPuck explicitly states data is **free for non-commercial use** and requests credit. Commercial use requires written approval. Web scraping of the MoneyPuck website (beyond the data download page) requires prior approval and will be blocked otherwise.

### Known gaps and limitations
1. **Not truly real-time.** Data updates nightly, not live. The pipeline cannot use MoneyPuck for same-day game features without a lag.
2. **No odds data.** MoneyPuck does not publish betting market information.
3. **xG is MoneyPuck's proprietary model.** It is well-regarded and documented, but slight differences exist compared to Evolving Hockey's or Natural Stat Trick's xG models. For consistency, it is advisable to use one xG source throughout.
4. **Line combination data has caveats.** Actual ice time line combinations are inferred from play-by-play events, not from official team lineup submissions. Short-time-on-ice combinations may have noise.
5. **Shot data does not include blocked shots.** Corsi includes blocked shots; MoneyPuck's shot dataset uses Fenwick-equivalent (unblocked) events. To compute true CF% from shot data, blocked shots must be sourced from NHL API play-by-play.
6. **2012–13 lockout season:** Only 48 games played per team. Sample size is small and the season is structurally anomalous. Models should flag or handle this season carefully.
7. **2020–21 COVID season:** Abbreviated (56 games), intra-division only schedule, no fans. The absence of crowds demonstrably reduced home ice advantage by approximately 10% in that season. This season should be isolated or excluded in feature engineering.

### Licensing and terms of service
Explicitly stated on moneypuck.com/data.htm: free for non-commercial purposes and journalistic use with attribution. Commercial use requires inquiry and approval. The data download page itself is designed for direct access — this is not scraping.

---

## SOURCE 3: Natural Stat Trick (naturalstattrick.com)

**URL:** `https://www.naturalstattrick.com/`

### What it provides
Natural Stat Trick (NST) is one of the most widely referenced tools in the hockey analytics community. It provides:

- **Team and player stats** with extensive filtering: 5v5, power play, penalty kill, 4v4, 3v3, score states, home/away splits, leading/trailing, and custom date ranges
- **Game-by-game team and player reports:** CF%, FF%, SF%, xGF%, GF%, PDO, high-danger chances, medium-danger chances, zone starts, and more — all filterable by situation
- **WOWY (With or Without You) tables:** Player impact analysis
- **Line combination stats:** Forward line and defensive pairing metrics by strength state
- **Goalie game logs:** Including save percentage by shot danger (high/medium/low danger)
- **Date range filtering:** Precise rolling window capability (e.g., last 10, 20 games, or custom date spans) — critical for computing rolling feature windows

Data is available from **2007–08 through the current season.**

### Historical depth
**2007–08 through present.** NST is one of the longest-running publicly accessible advanced stats sites in hockey.

### Update frequency
The community reports NST updates **within hours** after games complete. For a predictive model, data from previous games is available the next morning reliably.

### Access method
**Web scraping only.** NST does not offer a downloadable CSV or a formal API. Data is available in HTML tables that can be scraped using standard tools (requests + BeautifulSoup, or `pd.read_html()`). The URL parameters are well-documented by the community and allow programmatic query construction. Example:
```
http://www.naturalstattrick.com/playerteams.php?fromseason=20232024&thruseason=20232024&stype=2&sit=5v5&...
```

An R package (`naturalstattrick` by pbulsink on GitHub) provides a convenience wrapper for game-level data. The site's creator supports a Patreon but does not restrict access for non-commercial use.

**Important:** NST blocks automated scraping if it detects abusive request rates. The site owner asks that heavy users support via Patreon. Aggressive scraping has been blocked in the past.

### Known gaps and limitations
1. **Scraping fragility.** HTML structure changes have broken scrapers in the past. This creates maintenance overhead for the pipeline agent.
2. **No CSV bulk download.** Every query is a single HTML page. Pulling multi-season game-by-game data requires many sequential requests.
3. **No odds data.**
4. **No official API or documented endpoints.** URL parameters are community-reverse-engineered and subject to change without notice.
5. **No pre-computed xGoals in downloadable format.** xG values are shown in tables but require individual requests per time window.
6. **Rate limiting risk:** Aggressive scraping is blocked. The pipeline must implement polite delays.

### Licensing and terms of service
No formal ToS published. Community understanding is that personal and research use is acceptable. The site owner asks for Patreon support from heavy users. Commercial redistribution is not authorized. **FLAG:** Verify with site owner before any commercial deployment that queries NST data in bulk.

---

## SOURCE 4: Hockey Reference (hockey-reference.com)

**URL:** `https://www.hockey-reference.com/`

### What it provides
Hockey Reference is operated by Sports Reference LLC and is the definitive source for NHL historical records. It provides:

- **Game logs going back to 1917–18:** Every NHL regular season box score since the league's founding — confirmed in a 2021 Sports Reference blog post
- **Team game logs:** Per-game wins/losses, goals for/against, home/away, rest days (derivable from game dates)
- **Player stats:** Season totals and game-by-game breakdowns going back decades
- **Advanced analytics section:** CF%, FF%, Corsi, Fenwick, shot location data going back to **2007–08** (the RTSS era). Visual shot charts for every box score since 2011–12.
- **Goalie stats:** Season-by-season and game-by-game GAA, SV%, wins — very deep historical record
- **Standings and schedule data:** Complete with game results, overtime/shootout indicators, attendance

### Historical depth
- Traditional box score data: **1917–18 through present**
- Advanced analytics (CF%, FF%, etc.): **2007–08 through present** (RTSS era)
- Shot charts: **2011–12 through present**

This is the deepest historical source of any listed — ideal for establishing multi-decade baselines.

### Update frequency
Current season data is updated after each game. The site uses official NHL data for current seasons.

### Access method
**Web scraping.** Hockey Reference provides a "Get table as CSV" button on every data table, which makes scraping via Selenium or similar tools straightforward. Multiple community scrapers exist (the `hockeyR` R package, `rjcantrell/SportsDataScraper` on GitHub). Standard HTML table scraping with BeautifulSoup also works.

Sports Reference has rate limiting in place. The community standard is a minimum 3-second delay between requests to avoid being blocked.

### Known gaps and limitations
1. **No xGoals (xGF%).** Hockey Reference provides Corsi and Fenwick but not a pre-computed expected goals model. xG must be sourced from MoneyPuck or Evolving Hockey.
2. **Advanced stats limited to 2007–08 onward.** The traditional game logs exist for 100+ years but advanced metrics do not exist pre-RTSS.
3. **Rate limiting is strictly enforced.** Aggressive scraping triggers IP blocks from Sports Reference. Their ToS is explicit about this.
4. **No odds data.**
5. **No line combination data.** Player deployment and line combinations are not tracked.
6. **Stathead paywall for power features:** Advanced search tools (Player Finder, Game Finder, Span Finder) on Stathead require a paid subscription. Basic page scraping of individual team/player/game pages is free.

### Licensing and terms of service
Sports Reference publishes explicit Terms of Service (accessible at sports-reference.com). Key restrictions:
- **Automated scraping is subject to rate limits.** They can block IPs for excessive requests.
- **Data is copyrighted.** Personal and non-commercial research use is generally tolerated.
- **Commercial redistribution is prohibited** without a licensing agreement.
- Copyright notice: "Copyright © 2000–2026 Sports Reference LLC. All rights reserved."

**FLAG FOR HUMAN REVIEW:** If the pipeline fetches Hockey Reference data at scale during model training, consult the ToS carefully. A respectful scraping cadence (3–5 second delays, off-peak hours) is the community norm and significantly reduces risk.

---

## SOURCE 5: Evolving Hockey (evolving-hockey.com)

**URL:** `https://evolving-hockey.com/`

### What it provides
Evolving Hockey (run by the "Evolving Wild" team) is widely regarded as producing some of the most rigorous publicly available advanced hockey metrics. Offerings include:

- **Expected Goals (xG):** Their xG model is extensively documented in a published blog post ("A New Expected Goals Model for Predicting Goals in the NHL"). It uses features including shot distance, angle, shot type, preceding event type, and time context. The model is considered production-quality and is cited frequently in academic and analytical work.
- **Goals Above Replacement (GAR) and xGAR:** Player value metrics that combine multiple performance dimensions
- **RAPM (Regularized Adjusted Plus-Minus):** Ridge regression player impact model that separates individual contribution from teammates and opponents
- **GSAx (Goals Saved Above Expected):** Available from 2007–08 onward — this is the primary goalie quality metric used in the community
- **Goalie Tables:** Season-level and career-level GSAx, xG against, actual goals against — navigable at evolving-hockey.com
- **Skater and team tables:** Standard and advanced metrics by season and strength state

### Historical depth
- xG-based metrics: **2007–08 through present** (matches RTSS data availability)
- GSAx: **2007–08 through present**

### Update frequency
Updated during the active season. Exact cadence is not publicly documented but is generally within 24 hours of game completion based on community reports.

### Access method
**Partially paywalled.** This is a critical distinction:
- Some data tables are **freely accessible** on the website and can be scraped (consistent with the `hockeyR` R package, which credits the "Evolving Wild twins" as a data source)
- **Most detailed data and download capabilities are behind a subscription.** Pricing is not explicitly listed publicly; the site references a subscription model and has been used by bettors, journalists, and teams
- The GSAx data cited in community research is accessible via the goalie tables on the public-facing site, though bulk historical downloads require subscription

A community note from The Hockey Writers confirms: "To find GSAx for every season since 2007-08, visit the 'Goalie Tables' dropdown under 'Standard' at evolvinghockey.com." — this implies the table is publicly viewable, but batch/programmatic access is unclear.

### Known gaps and limitations
1. **Partial paywall creates pipeline uncertainty.** If key data requires subscription, the pipeline must either purchase access or replicate the underlying calculations from raw data (which is feasible using NHL API play-by-play + MoneyPuck shot data).
2. **GAR and RAPM are not needed for the baseline model.** These player-level value metrics are sophisticated but add complexity that may not be warranted for game-level binary prediction.
3. **No odds data.**
4. **Website scraping may be restricted by ToS.** Not fully investigated. **FLAG FOR HUMAN REVIEW.**
5. **The xG model methodology is documented** but the exact model weights/parameters are proprietary. MoneyPuck's xG model is equally well-regarded and its outputs are freely downloadable without reverse engineering.

### Licensing and terms of service
Not explicitly published on the public site. The site notes it is used by "teams, journalists, bettors, and fans." **FLAG FOR HUMAN REVIEW:** Contact Evolving Hockey before building an automated pipeline that queries their site. Subscription purchase may be the correct path if their xG or GSAx data is required at scale.

---

## SOURCE 6: Corsica / Evolving Wild (Historical Reference)

**URL:** `https://www.corsicahockey.com/` (largely defunct for live data)

### What it provides
Corsica (created by Manny Perry, also known as Emmanuel Perry) was a landmark site in public hockey analytics, housing advanced metrics from approximately 2007–08 through the 2017–18 era. It developed one of the first widely-used xG models for hockey. Corsica is referenced extensively in the analytics literature.

### Current status
**Largely inactive for live data.** The site has not been consistently maintained since approximately 2018–2019. The prediction model documentation remains online as a historical reference. The underlying data has largely been superseded by MoneyPuck and Evolving Hockey.

### Assessment for this project
**Not recommended as a primary data source** for this project. Its historical data is replicated in MoneyPuck (which uses a similar methodological approach and covers the same seasons) and Evolving Hockey. Corsica is valuable as a literature reference — particularly for understanding the history of xG modeling in hockey — but not as a data pipeline input.

---

## SOURCE 7: The Odds API (the-odds-api.com)

**URL:** `https://the-odds-api.com/`  
**NHL-specific:** `https://the-odds-api.com/sports-odds-data/nhl-odds.html`

### What it provides
The Odds API aggregates odds from 40+ bookmakers (including Pinnacle, DraftKings, FanDuel, BetMGM, Bet365) and exposes them via a JSON REST API. For NHL:
- **Current and upcoming game moneylines (h2h), puck lines (spreads), and totals (over/under)**
- **Multiple bookmakers per game**, enabling closing line analysis
- **Historical odds snapshots:** Available from **late 2020** onward for featured markets including NHL moneyline

### Historical depth
- Live and upcoming odds: real-time, no historical limitation
- Historical odds: **approximately October 2020 through present** via the `/v4/historical/sports/icehockey_nhl/odds/` endpoint

**This is a critical limitation.** The project requires training data going back to at least 2013–14 (or further). The Odds API can cover only the most recent ~5 seasons for odds data.

### Update frequency
Real-time for current and upcoming games. Historical snapshots are point-in-time.

### Access method
**Free tier:** 500 credits/month. Historical odds cost 10 credits per request per market per region, making historical bulk download expensive on the free tier.  
**Paid plans:** Starting at $30/month. Historical odds are only accessible on paid plans.

The API is well-documented, stable, and widely used. Authentication via API key.

### Known gaps and limitations
1. **Historical depth limited to ~2020.** Cannot provide pre-2020 odds for model training.
2. **Cost scales with volume.** Pulling historical odds across all NHL games across 5 seasons at snapshot intervals is API-credit-intensive.
3. **Snapshots, not continuous.** The historical API provides point-in-time snapshots, not a continuous record of every odds movement. The closest snapshot to a given time is returned.
4. **Closing line specifically:** Best practice is to use closing line (final odds before puck drop) as the benchmark. The snapshot system can approximate this but may not capture the exact closing moment.

### Licensing and terms of service
Standard commercial API terms. The free tier is a permanent plan (not a trial). Data is intended for analysis use. Redistribution restrictions likely apply — review ToS.

---

## SOURCE 8: Sports Book Reviews Online (SBRO) — Historical Odds Archive

**URL:** `https://www.sportsbookreviewsonline.com/scoresoddsarchives/nhl/nhloddsarchives.htm`

### What it provides
SBRO has historically maintained a free archive of NHL scores and betting odds including:
- Opening and closing moneylines
- Pucklines (spread equivalent)
- Over/under totals
- Final scores

The archive covered multiple NHL seasons in Excel/HTML format.

### Current status
**Important caveat:** The SBRO page now explicitly states "NHL scores and odds archive will not be updated." This indicates the archive has been discontinued for future updates. The historical data that existed on the site remains, but as of 2026, it is a static resource that does not cover recent seasons.

### Historical depth
The archive covered multiple seasons through approximately 2022–23 based on community references (exact cutoff unconfirmed — **FLAG FOR HUMAN REVIEW to verify current state of archive**). A Princeton University library catalog entry references NHL data from "2008–2023" with opening and closing moneylines.

### Assessment for this project
**Useful for historical model training (2008–2022 range) if the archive is still accessible and downloadable.** Not viable as a live odds source for ongoing prediction. The data format (Excel/HTML) requires preprocessing but is straightforward. This was the most commonly used free historical odds source in public hockey modeling work as recently as 2022.

---

## SOURCE 9: Pinnacle Historical Odds (via Third Parties)

**Note:** Pinnacle is considered the sharpest, most efficient sportsbook — its closing lines are widely used as the gold standard for "true" win probability in the analytics community.

Pinnacle itself does not provide a public historical odds API. However:
- **The Odds API** (Source 7) includes Pinnacle among its bookmakers for recent history (2020+)
- **Community datasets** on platforms like Kaggle occasionally include Pinnacle closing lines compiled from SBRO or other sources
- **Closing line value (CLV)** — the practice of comparing model-generated odds to Pinnacle's closing line — is a standard model validation technique in the hockey betting community

### Assessment for this project
Pinnacle historical odds are not independently accessible at scale for pre-2020 seasons. The best available proxy is SBRO (Source 8) for pre-2020 historical odds. For 2020+, The Odds API can provide Pinnacle's lines directly.

---

## ADDITIONAL SOURCES NOTED

### BigDataBall (bigdataball.com)
Paid data service offering NHL game-by-game datasets with box scores and odds combined into spreadsheets. Pricing is per-season. Useful as a convenience tool but adds cost for data that can be assembled from free sources.

### Daily Faceoff / GoaliePost
These sites aggregate goalie confirmation data. Useful for manual lookup but not structured for automated pipeline integration. **Relevant as a validation check** on goalie start data pulled from the NHL API.

### hockeyR (R Package)
Open-source R package (danmorse314/hockeyR on GitHub) that provides play-by-play data from the NHL API from 2010–11 onward and can also scrape Hockey Reference. Includes its own expected goals model. Not a data source itself but a well-tested wrapper around NHL API and Hockey Reference data.

---

## SUMMARY COMPARISON TABLE

| Source | Data Type | Historical Depth | Access | Cost | Advanced Stats | Odds | Reliability |
|---|---|---|---|---|---|---|---|
| NHL API | PBP, box scores, results, rosters | 2007–08+ (PBP 2010–11+) | Free API | Free | Raw only (xG must be computed) | No | High (unofficial) |
| MoneyPuck | Shot-level, game-by-game, season-level, xG | 2007–08+ | CSV download | Free (non-commercial) | Yes (xG, CF%, FF%, GSAx-comparable) | No | Very High |
| Natural Stat Trick | Team/player advanced stats, rolling windows | 2007–08+ | Web scraping | Free (Patreon encouraged) | Yes (CF%, xGF%, PDO, etc.) | No | High |
| Hockey Reference | Game logs, basic/advanced stats | 1917–18+ (advanced: 2007–08+) | Web scraping | Free (rate-limited) | CF%, FF% | No | Very High |
| Evolving Hockey | xG, GSAx, GAR, RAPM | 2007–08+ | Partial paywall | Free/Subscription | Yes (xG, GSAx, GAR) | No | Very High |
| Corsica | xG, advanced stats | 2007–08 to ~2018 | Static/defunct | Free | Yes (historical) | No | Low (defunct) |
| The Odds API | Moneylines, spreads, totals | 2020+ | REST API | Free tier / $30+/mo | No | Yes | High |
| SBRO Archive | Opening/closing ML, puckline, O/U | ~2008–2022 (discontinued) | Static HTML/Excel | Free | No | Yes (historical) | Medium |

---

## RECOMMENDATION

### Primary Stack (Required)

**RECOMMENDATION: Use MoneyPuck as the primary advanced stats backbone, supplemented by the NHL API for game structure data and SBRO archive for historical odds. Add The Odds API for recent-season and forward-going odds coverage.**

#### Rationale:

**1. MoneyPuck (Primary advanced stats source)**  
MoneyPuck provides the single most complete, model-ready dataset available in the public domain. It covers 17 seasons (2008–09 through current), provides pre-computed xGoals from a production-grade GBM model, delivers game-by-game team and goalie logs, and distributes data as simple CSV files with no scraping, no rate limits, and no authentication. The data dictionary is explicit. The update cadence (nightly) aligns with a daily prediction pipeline. For the baseline model, MoneyPuck's team-level game-by-game CSV alone provides the majority of the feature set described in Deliverable 2.

**2. NHL API (Game structure, scheduling, and rosters)**  
The NHL API is the authoritative source for game schedules, confirmed results, home/away designation, game outcome type (regulation/OT/SO), and team/player IDs. It must be used to build the master game index that links all other datasets. The play-by-play endpoint provides raw event data if the pipeline agent ever needs to compute custom metrics not available from MoneyPuck. Rate-limit politely (2–3 seconds between calls).

**3. SBRO Historical Odds Archive (Historical training labels + feature)**  
For model training covering pre-2020 seasons, SBRO's historical odds archive (2008–2022, approximately) provides opening and closing moneylines. **Verify the archive is still downloadable before the pipeline is built.** This data, combined with MoneyPuck's game-by-game stats, allows the model to train against market-implied probabilities and to compute closing line value during validation.

**4. The Odds API (Recent and live odds, 2020–present)**  
For the 2020–21 through current season window, The Odds API provides Pinnacle and multi-book closing lines. A paid plan ($30/month) is recommended if historical odds from 2020 onward are needed in bulk. This bridges the gap between the SBRO archive cutoff and the present day.

### Optional Supplement

**Evolving Hockey (GSAx for goalie quality)**  
If goalie quality features prove important in model development (expected — see Deliverable 2), Evolving Hockey's goalie tables provide the most rigorous GSAx values. Before automated scraping is built, the pipeline agent should verify whether a subscription provides bulk CSV export. If not, MoneyPuck's goalie game-by-game CSVs provide save percentage and other goalie metrics sufficient for the baseline model.

**Natural Stat Trick (Rolling window validation)**  
NST is most valuable for manual verification of rolling window calculations during development. It is not recommended as the primary pipeline data source due to scraping fragility. Use it as a QA tool to cross-check computations derived from MoneyPuck.

### Sources Explicitly Not Recommended for Primary Pipeline

- **Corsica:** Defunct for live data. Historical value only.
- **Hockey Reference as primary advanced stats source:** Its advanced metrics (CF%, FF%) are available in MoneyPuck. Hockey Reference's unique value is extreme historical depth (pre-2007 seasons) which is not needed for this project's scope.
- **BigDataBall:** Paid, redundant given the free sources above.
- **NHL Edge metrics:** Limited to 2021–22+, breaking the training data continuity.

---

*This document is complete. NHL-DataPipelineAgent should treat the four-source primary stack (MoneyPuck + NHL API + SBRO + The Odds API) as its build directive, and verify the SBRO archive accessibility as its first action.*
