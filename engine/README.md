# OMEGAPLUS Hybrid Multi-Market Football Engine

This directory is the isolated engine boundary inside the OMEGAPLUS Auto Prediction AI repository while a dedicated repository is unavailable through the connected GitHub operations. The engine must remain independently deployable and expose a stable prediction API; the web and Android applications are clients, not the source of model logic.

## Scope

The engine covers match result, double chance, goals, BTTS, correct score, half-time, corners, shots, shots on target, cards, Asian handicap, European handicap, and team goals. See [the market registry](markets/market-registry.json).

## Engineering rules

1. Shared match/team features may be reused, but every market has its own target definition, model evaluation, calibration and release gate.
2. Never treat bookmaker odds as ground-truth outcomes. Store odds as time-stamped market observations; use settled match statistics/results as labels.
3. Never train from a source until its licence and permitted use (including commercial use, redistribution and machine-learning training) have been checked.
4. Never silently impute missing event statistics. Preserve missingness and data provenance.
5. A market prediction is unavailable when its data coverage, sample size, calibration or out-of-sample performance fails its gate.
6. Keep chronological train/validation/test splits. Do not leak future odds, final scores or post-match statistics into pre-match features.
7. Record model version, feature snapshot, data cutoff, probability, uncertainty and validation status for every prediction.

## Current status

This is a foundation specification, not a trained or validated model. No historical dataset ingestion or accuracy claim is implied. The next implementation step is to audit candidate data providers and implement a provenance-aware ingestion contract before fitting models.
