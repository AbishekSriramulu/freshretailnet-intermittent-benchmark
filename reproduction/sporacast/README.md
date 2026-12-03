# Sporacast in the FreshRetailNet-LT benchmark

The package is [Sporacast](https://github.com/AbishekSriramulu/sporacast), with one ordinary install: `python -m pip install sporacast==0.3.0`. Base and optional forecast-feature inputs are configurations of this package, not separate products or distributions.

## Evaluated results versus the current release

The existing base hourly/daily and forecast-feature daily scores were evaluated with **0.2.0.dev0**, commit `1f321d023bc755dd5affd5149616b1033942fe7d`, wheel SHA-256 `69b295e52156646fc3e9da7102ef1decf3126fe19850409c6e24a4d8bf33e2b7`. The wheel's 39 Python modules match the evaluated source snapshots and three completed run specifications exactly. This source audit is not a prediction replay.

[The benchmark's immutable historical archive](https://github.com/AbishekSriramulu/freshretailnet-intermittent-benchmark/tree/0538eee0740319dd647ac4ebe1d42fb192adba63/reproduction/sporacast/2026-11-21) retains the exact wheel, source ZIP, licenses and source checksums. Replacement downloads were independently hashed before retiring the old benchmark-specific package release. Historical scores and participant IDs remain unchanged.

The [ordinary published release is 0.3.0](https://github.com/AbishekSriramulu/sporacast/releases/tag/v0.3.0), commit `9bc4eb7a8bb399e586d88d16c3b43cfedad866d9`. Its published wheel SHA-256 is `ae0bac08ce0bf5501e0dd8dcc2eb48eb60f007972a5e1e698402556c576bb6b4`. Both full daily configurations and the base hourly configuration were installed from this same wheel and replayed through ordinary public fit/update/predict. Each daily configuration covers 26 origins, 824,047 required rows and 823,276 observed targets; all 8,240,470 point and decile values exactly match its historical forecast. The hourly base covers 182 origins, 19,783,176 required rows and 19,768,080 observed targets; all 197,831,760 point and decile values exactly match its historical forecast. Independent saved-output scoring also passes. These three current rows identify the measured 0.3.0 results and retain earlier receipts/scores. [Daily replay evidence](https://github.com/AbishekSriramulu/freshretailnet-intermittent-benchmark/blob/main/reproduction/sporacast/2026-12-02/replay-summary.json) and [hourly base replay evidence](https://github.com/AbishekSriramulu/freshretailnet-intermittent-benchmark/blob/main/reproduction/sporacast/2026-12-03/hourly-base-replay-summary.json) record package, result, verification and comparison hashes. The hourly forecast-feature configuration remains unscored while its bank is paused.

## Inputs and two benchmark rows

**Sporacast** uses recorded sales, future calendar/holidays and assumed-known discount, historical realized weather/activity/stock annotations, availability indicators and prefix-fitted hierarchy encodings. Missing source records receive the benchmark's declared causal input completion; actual test labels remain unknown when missing. Observed zero sales and recorded sales during stockouts are retained.

**Sporacast with zero-shot forecast features** has the same sales labels and permitted input policy, plus two frozen sources:

| Source | Checkpoint revision |
|---|---|
| CIProto, `ContinuousIntelligence/ci-proto` | `ee3031351a151e3f6febf8c62b53e6ea1008bef6` |
| t0-gamma, `theforecastingcompany/t0-gamma` | `fef67abad3eed4f227c7b536a6e8ee4e9ab1080d` |

Each supplies its point and nine labelled deciles for the **same series, issue and lead**. These are 20 predictors. Sporacast fits observed recorded sales; foundation forecasts do not replace the labels. The participant ID remains `sporacast-v2-ci-gamma-features` for historical continuity.

Foundation predictions are usable immediately at issuance. Actual training outcomes must have matured by the fitting cutoff. Historical training/validation windows therefore need their own zero-shot forecasts, generated from their own permissible prefixes. No nearest-issue match, future-observed context or target-date-only join is allowed. A missing predictor fails the declared run rather than becoming zero.

## What the benchmark adapter does

The adapter loads and prepares FreshRetailNet, declares covariate roles and actual information clocks, supplies frozen issue-time forecast providers and scores complete forecasts. Source/model/configuration/runtime checksums and the native requested-window union are retained in the forecast banks. Known future inputs are calendars/holidays and assumed-known discount; realized weather remains historical.

The historical 0.2.0.dev0 feature experiment used a benchmark-owned native-design integration, documented in `src/cdb/intermittent_feature_inputs.py` and `src/cdb/intermittent_v2_sporacast_features.py`. That historical adapter is distinct from the released package API. Its sealed results remain evidence of that implementation only.

From 0.3.0 onward the package owns feature integration through `Sporacast(..., zero_shot_forecasters={...})`. The adapter must use ordinary public fit/predict, not patch internals, load another wheel or implement a parallel Sporacast. The optional general `direct_row_budget` controls retained training rows. Provider objects are reinjected explicitly on model reload; they are not silently downloaded or serialized as weights. Omitted/empty providers preserve ordinary behavior with no external model inference or dependencies. The [public API manual](https://github.com/AbishekSriramulu/sporacast/blob/v0.3.0/docs/zero-shot-forecasters.md) defines keys, context, release clocks and validation.

The daily historical bank is complete (534 issues and 6,269,277 requested keys per source); its consumer completed all 26 test origins. Hourly source-bank generation remains incomplete. Six-hour totals use a separate frozen protocol; the measured base configuration and its verification are described below. The six-hour forecast-feature configuration still needs its own complete source archive. Hourly marginal quantiles cannot be summed to create six-hour quantiles.

Uses ci-proto, released by Continuous Intelligence. Continuous Intelligence does not endorse or approve this product or service. Pretraining overlap remains unverified where source inventories are incomplete.

## Six-hour extension

The base configuration has completed all 182 six-hour issues from the same published 0.3.0 wheel, with 3,297,196 required forecasts and 3,294,680 observed targets. Independent verification gives RMSSE 0.6341345593065204 and CRPS-9 0.1439517365429881. It forecasts four consecutive six-hour totals directly for the next 24 hours. The forecast-feature configuration remains unscored until its complete six-hour source archive and native consumer proof are available. [Six-hour base verification](https://abisheksriramulu.github.io/freshretailnet-intermittent-benchmark/downloads/intermittent-6hour-sporacast-v2-planned-verification.json) records the evaluated package and result identities.
