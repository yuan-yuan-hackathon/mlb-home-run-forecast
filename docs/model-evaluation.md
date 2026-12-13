# Model evaluation

## Dashboard's reported 2026 held-out results

The dashboard reports player-week home-run forecasts for a held-out 2026 season.

| Metric | Baseline | Blended model | Change |
|---|---:|---:|---:|
| MAE (HR per player-week) | 0.5338 | 0.5316 | −0.0022 |
| RMSE | 0.7105 | 0.7093 | −0.0012 |
| R² | 0.2356 | 0.2381 | +0.0025 |

The blended model's MAE is about **0.4% lower** than the baseline. This is a modest improvement and does not by itself show that the model improves waiver decisions.

The page also reports 5,490 total predicted home runs against 5,356 actual, an overestimate of 134 (about 2.5% of the actual total).

## Procedure described in the dashboard

1. Train on 2024 data.
2. Use 2025 data to select the Tweedie settings and blend weight.
3. Refit using 2024–2025 data and evaluate on 2026.
4. Blend 20% Tweedie predictions with 80% baseline predictions.

The listed Tweedie settings are power = 1.5 and alpha = 0.001. Listed features include rolling batting average, batting-order position, batter/pitcher handedness, park home-run factor, and starting-pitcher statistics.

## Interpretation and limits

- The MAE reduction is small; report it as a slight improvement, not a decisive gain.
- The dashboard does not establish that every feature was available at the actual forecast cutoff. In particular, the timing and construction of rolling features, batting order, park factors, and pitcher statistics should be audited before describing this as a leakage-free prospective test.
- The page does not yet report top-k waiver recommendation quality, calibration by player/week, or uncertainty intervals.
- A retrospective postseason view uses lineups known after the fact. It is explicitly a retrospective extrapolation, not a forecast that was saved before those games.
- Results are specific to the reported player-week setup and should not be generalized to other time windows or categories.
- The Statcast V2 notebook contains a separate walk-forward experiment for Fantasy 5×5 targets. Its results are not the source of the dashboard metrics above.

## Next validation steps

1. Freeze a weekly cutoff and prove that each input was available by that time.
2. Compare the baseline and blend on the same eligible player pool and weeks.
3. Report MAE/RMSE alongside calibration and top-k ranking metrics for waiver decisions.
4. Save predictions with timestamps and model versions so future evaluations can be reproduced.
