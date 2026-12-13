# Historical Data Contract

## Canonical entities

- **Competition**: provider ID, canonical name, country/region, season, competition tier.
- **Team**: provider ID, canonical team ID, aliases, validity dates.
- **Fixture**: provider ID, competition, season, home/away team, scheduled kickoff with timezone, actual kickoff, status, neutral-venue flag.
- **Match result**: home/away goals, half-time goals, extra-time and penalty fields kept separate.
- **Event statistics**: corners, shots, shots on target, cards, fouls, possession and other statistics with provider, definition and observation timestamp.
- **Odds quote**: bookmaker/provider, market and selection identifiers, line/handicap, decimal odds, quote timestamp, pre-match/live flag and market status.
- **Source record**: provider, dataset/version, retrieval timestamp, licence URL/text reference, permitted purposes, attribution requirement, redistribution restriction, commercial-use status, ML-training status, retention policy and checksum.

## Required provenance

Every imported row must be traceable to a source record and provider record ID. Preserve raw source payloads or immutable source extracts where the licence permits. Store normalized values separately from raw values. Record parser version and import batch ID.

## Time and leakage controls

- Store timestamps in UTC; retain the provider's original timezone and raw timestamp.
- A pre-match feature snapshot may contain only information available at the declared prediction cutoff.
- Odds must be timestamped; closing odds cannot be used for a prediction made earlier.
- Full-time and post-match statistics are labels only, never pre-match features.
- Separate regulation-time goals from extra-time and penalty shootouts.
- Do not combine incompatible provider definitions without an explicit mapping.

## Missingness and quality

Missing event statistics remain NULL with a missingness reason; never convert missing to zero. Detect duplicate fixtures, team-name collisions, impossible values, inconsistent kickoff times and conflicting results. Quarantine unresolved conflicts rather than silently choosing a value.

## Provider approval gate

A source is not approved for ingestion/training until its current terms have been reviewed for:
1. collection and automated access;
2. commercial use;
3. machine-learning/model training;
4. storage and retention;
5. redistribution/display;
6. attribution and derivative-data obligations.

A publicly downloadable file is not automatically licensed for commercial AI training. Record the decision and evidence before ingestion.
