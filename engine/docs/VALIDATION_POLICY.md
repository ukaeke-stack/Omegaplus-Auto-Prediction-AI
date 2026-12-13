# Model Validation and Release Policy

## Baselines

Each market must be compared with a simple, reproducible baseline before a more complex model is considered. Goal markets should start with Poisson and Dixon-Coles-style goal-distribution baselines where appropriate. Count markets (corners, shots, shots on target, cards) need count-distribution baselines and must not inherit goal-model accuracy claims.

## Evaluation design

- Split chronologically by kickoff date; never random-split matches across time.
- Keep a final untouched test period.
- Tune only on earlier training/validation periods.
- Use rolling-origin backtests to measure stability across seasons and leagues.
- Report sample size, coverage, missingness, calibration and uncertainty.
- Evaluate probabilities with proper scoring rules (log loss and Brier score where applicable); use count deviance for count targets.
- Report top-pick hit rate only as a secondary metric. Accuracy alone is not a sufficient measure of probability quality.
- Compare against league/base-rate and market-implied baselines where odds are legally usable.
- De-vig bookmaker probabilities before comparison when the full market is available; document the method.
- Measure results by league, season, odds band, prediction confidence and market.

## Release gate per market

A market is **research-only** until all of the following are true:
1. labels and source provenance are verified;
2. sufficient sample size and feature coverage are documented;
3. chronological out-of-sample results beat a relevant baseline on the primary metric;
4. probability calibration is acceptable and checked on held-out data;
5. performance is not dependent on one league or a narrow time window;
6. leakage and duplicate-fixture checks pass;
7. model version and data cutoff are recorded.

A market can be released independently. Passing the goals gate does not pass the corners, shots, cards or correct-score gates.

## Operational monitoring

Track data freshness, missing-stat rates, feature drift, prediction distribution drift, calibration drift and realized performance. Suspend a market when feeds break or performance materially degrades. Return an explicit unavailable status rather than a fabricated probability.
