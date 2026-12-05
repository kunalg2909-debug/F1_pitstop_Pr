# F1 Race Pace & Pit-Stop Analysis

Predicting lap pace relative to the field, and analysing pit-stop performance,
from public Formula 1 lap data (2024, rounds 1-10).

**Interactive dashboard:** https://public.tableau.com/app/profile/kunal.gaupale/viz/shared/TZYP56GNW

![Dashboard](outputs/dashboard.png)

## Question
How does a driver's pace change over a race, and can recent pace plus stint and
grid context predict the next lap better than simple baselines?

## Data
- Source: Jolpica-F1 API (Ergast-compatible): laps, pit stops, results, circuits.
- 11,117 raw laps and 354 pit stops across 10 Grands Prix (2024, rounds 1-10).
- Not affiliated with Formula 1.

## Method
1. **Cleaning:** removed in-laps, out-laps, first laps and laps slower than 107% of
   the driver's median (9,651 laps kept). Pit stops over 40 s excluded as likely
   red-flag or repair stops (41 of 354).
2. **Target:** lap time minus the field median on that lap, which removes effects
   shared by all cars (fuel burn, track evolution, safety cars).
3. **Features:** laps since pit stop, stint, lap number, race fraction, previous two
   laps' deltas, previous position, grid position.
4. **Model:** HistGradientBoostingRegressor (absolute-error loss).
5. **Validation:** leave-one-race-out across 10 races (each race predicted by a
   model that never saw it).

## Results
| Method | Mean MAE (s) |
|---|---|
| Predict zero (same as the field) | 0.776 |
| Persistence (last lap's delta) | 0.496 |
| Gradient boosting | 0.431 |

- The model had lower error than persistence in all 10 held-out races (about 13% lower on average).
- After adjusting for the race, median pit lane time differs by about 1 s between the fastest and slowest team.
- Grid and finishing position are strongly correlated (Spearman 0.81).
- The model relies mainly on the previous lap's pace (permutation importance).

## Limitations
- No tyre compound, weather or telemetry data, so stint age is only a proxy for tyre wear.
- Predictions are relative to the field, not absolute lap times.
- Ten races from one season; the error varies by race.
- Pit lane length differs by circuit, which affects raw pit times.

## Files
- `01_f1_pace_analysis.ipynb`: data loading, cleaning, analysis, model, map and exports.
- `outputs/`: circuit map, GeoJSON and dashboard data.

## Run it
`pip install pandas numpy scikit-learn matplotlib geopandas plotly requests jupyter`,
then open the notebook and run all cells. The first run downloads data and caches it
locally.
