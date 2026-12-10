# E13 pre-registration: escalation model on the 1997–2007 hold-out

Registered 2026-12-10, before any hold-out result was computed. This file and `threat_monitor/evals/e13_holdout.py`
are committed together; the run happens once, after that commit, and its output is reported whatever it shows. The
commit hash of this file is recorded in the result (`evals/results/E13.json`, field `registered_commit`).

## Question

Does the escalation model (`escalation-v1`, `threat_monitor/predict.py` at the registering commit), fitted only on
later years, forecast WHO outbreak reporting in an era it was never scored on, better than counting recent reports?

## Data

- WHO Disease Outbreak News, 1996–2026: `data/archive.db` (WHO's public API, 3,211 reports) plus WHO DON items in the
  live monitor. Pathogen tags and countries as assigned by the monitor's classifier at the registering commit.
- Severity priors: `assessment/priors.toml` at the registering commit.

## What was seen during development

The model was specified (features, L2 penalty, horizon, sampling) while reading rolling-origin backtest scores for test
years 2008–2026. In those backtests, prediction dates from 1997–2007 were used as **training** rows but were never
**scored**. This is a hold-out of evaluation, not of all contact with the data; the specification may carry weak
information from that era through the fitted weights it was tuned against.

## Design

- **Hold-out (test) rows:** `predict.samples(start=1997-01-01, end=2007-12-31)`: one row per 30-day prediction date
  and active pathogen (WHO reported it in the prior 90 days), features from reports published by that date.
- **Training rows:** `predict.samples(start=2009-04-01, end=last resolved date)`. Training starts 15 months after the
  last hold-out date (365-day feature window + 90-day horizon), so no hold-out outcome appears in a training feature.
  This is a backcast: the model is fitted on the future and predicts the past. It tests whether the specification
  transfers to another era, not whether it forecasts in real time.
- **Models**, each fitted once on the training rows with `predict.fit` (L2 = 1, Newton):
  - `model`: the eight escalation-v1 features;
  - `count_only`: reports in the past 90 days only;
  - `base_rate`: the training outcome rate.

## Outcomes

- **Primary:** `continue`: WHO publishes another outbreak report on the disease within 90 days.
- **Secondary:** `spread`: WHO names a country it hadn't named for that disease in the past 365 days, within 90 days.

## Metrics and comparison

- **Primary metric:** mean Brier score. Primary comparison: `Δ = Brier(count_only) − Brier(model)` on `continue`.
- **Interval:** paired cluster bootstrap. Resample pathogens (clusters) with replacement, recompute Δ on all their
  rows; 2,000 replicates, seed 20261210; 95% percentile interval. Rows within a disease overlap in time (monthly dates,
  90-day horizon), so the disease is the unit of resampling.
- **Pass mark (primary):** the lower bound of the 95% interval for Δ is above 0. Anything else is reported as "no
  evidence that the model beats counting reports in the hold-out".
- **Secondary, reported without a pass mark:** the same Δ and interval for `spread`; Brier skill against the base rate;
  log score; AUC; Murphy decomposition (reliability, resolution, uncertainty) in 10 equal-width bins; number of rows,
  pathogens and positive outcomes.
- No other analyses of the hold-out will be reported as results. Anything added later is labelled exploratory.

## Limitations stated in advance

- Both outcomes are WHO's own publication decisions, not independent epidemiological events.
- WHO's reporting volume and style changed between eras (more reports per event in the 2000s).
- The classifier that tags pathogens and countries was developed on recent text.
