# Method evals

How we test the Biothreat Monitor's method (method version 0.3.0), what each test found, and what the results
let us say. The method is in [METHODOLOGY.md](METHODOLOGY.md).

Results are in
`evals/results/E*.json`, each with the method version, commit, a dirty flag, the sha256 of every judgment file
and fingerprints of the data read. The runner refuses to write from a dirty tree. E1 to E6 and E10 were run on
2026-12-10 at commit `d58f6b1` (method 0.3.0), clean, on the frozen database `evals/snapshots/evals-2026-12-10.db.gz`
(sha256 `76d46242…65e370`); the E13 reporting items and the method bridge were run in the same run. E13 was
registered and run once at commit `6f0f03b` (`evals/results/E13.provenance.json`).

The index is about catastrophic biological events, which are too rare to score. So each eval tests one component
under the index, or how far the index moves when its inputs change. No eval validates the index itself.

## Scorecard

Primary metric of each eval, with its 95% interval and the number of independent clusters. E13 is the
pre-registered primary validation. The other primary metrics were declared in commit `3a0c1ac`, after earlier
versions of the same evals had been run on the same data, so they are secondary evidence.

| Eval | Question | Primary metric | Result [95% CI] | Clusters | Verdict | Source |
|---|---|---|---|---|---|---|
| **E13** | Does the escalation model beat counting reports on the untouched 1997–2007 era? | Brier(count-only) − Brier(model), `continue` | **+0.0347 [0.0209, 0.0538]** | 27 pathogens (716 rows) | **Pass** (pre-registered: lower bound > 0) | E13.json |
| E10 | Same model, rolling-origin backtest 2008–2026 | Brier(count-only) − Brier(model), `continue` | +0.0219 [0.0075, 0.0357] | 30 pathogens (1,438 forecasts) | Model better | E10.json |
| E1 | Does the fitted outbreak trend forecast the next WHO count? | WIS on log(1 + new cases): trend 0.673, persistence 0.597 | difference [0.029, 0.153] | 40 episodes (303 forecasts) | Persistence better | E1.json |
| E2 | Did the outbreak score rise before WHO's 8 PHEICs, 2009–2024? | AUC, silent weeks scored 0, against report count | 0.680 [0.555, 0.814] vs 0.686 [0.562, 0.822]; difference [−0.020, 0.005] | 8 events, 30 pathogens | No edge over counting reports | E2.json |
| E6 | Without WHO's grade, does the score rank graded reports as WHO does? | Spearman, all graded reports | 0.334 [−0.325, 0.615] | 78 threads (409 reports) | Not distinguishable from zero | E6.json |
| E5 | Does news see outbreaks before official sources? | Prospective pairs, knowledge-time clock | 1 pair (official first) | 302 events | Too early | E5.json |
| E3 | Which judgment inputs move the index? | First-order variance indices | largest: confidence widening 0.374 [0.352, 0.395] | n = 8,000 base draws | Descriptive | E3.json |
| E4 | Does the method do what it specifies? | Properties passed | 8 of 8 | one date | Pass | E4.json |

Running or planned, with no result yet: E1p and E9 (forecast logs), E11 (contest), E7 (human raters), E8
(screening challenge set), and the E0 audit's residual error rate.

---

## E13: escalation model on the 1997–2007 hold-out (pre-registered)

**Question.** Does the escalation model, fitted only on later years, forecast WHO outbreak reporting in an era it
was never scored on, better than counting recent reports?

**Design.** Registered in `evals/prereg/E13-holdout.md` before any hold-out result was computed. Test rows: one
per 30-day date and active pathogen, 1997-01-01 to 2007-12-31. Training rows: 2009-04-01 to the last resolved
date, so no hold-out outcome appears in a training feature. Three models fitted once: the eight-feature model,
count-only, base rate. Primary outcome `continue` (another WHO report within 90 days); secondary `spread` (a
newly named country within 90 days). Interval: paired pathogen-cluster bootstrap, 2,000 replicates, seed
20261210.

**Primary metric.** Δ = Brier(count-only) − Brier(model) on `continue`; pass if the 95% lower bound is above 0.

**Result** (E13.json, run 2026-12-10, registered and run commit `6f0f03b`). Test rows 716, 27 pathogens; training
rows 1,379.

| Outcome | Model | Brier | Log loss | Skill vs base | Reliability | Resolution |
|---|---|---|---|---|---|---|
| continue (393 positive) | model | 0.1711 | 0.508 | 0.31 | 0.0045 | 0.0806 |
| | count-only | 0.2058 | 0.5955 | 0.17 | 0.0039 | 0.0456 |
| | base rate | 0.2478 | 0.6888 | 0.0 | 0.0002 | 0.0 |
| spread (266 positive) | model | 0.2098 | 0.6055 | 0.105 | 0.0058 | 0.0293 |
| | count-only | 0.2265 | 0.6445 | 0.034 | 0.0035 | 0.0117 |
| | base rate | 0.2345 | 0.6619 | 0.0 | 0.001 | 0.0 |

Uncertainty component: 0.2476 (`continue`), 0.2335 (`spread`). AUCs are in the result file.

- Primary: Δ = +0.0347 [0.0209, 0.0538]. **Pass.** Stored verdict: "the model beats counting reports in the
  hold-out".
- Secondary, no pass mark: `spread` Δ = +0.0167 [0.0042, 0.0300].

### Reporting items for the escalation model (TRIPOD)

Following TRIPOD (Collins et al. 2015), on E13's registered split. Results in
`evals/results/E13-supplement.json`; exploratory, and nothing in it
changes the registered model or E13.json.

- **Source of data and participants.** WHO Disease Outbreak News, 1996 onward (`data/archive.db`, sha256 in
  METHODOLOGY.md section 2). One row per active disease per 30-day date; a disease is active when WHO reported on it
  in the prior 90 days.
- **Outcomes.** `continue`: another WHO outbreak report on the disease within 90 days. `spread`: WHO names a country
  it has not named for that disease in the past 365 days, within 90 days.
- **Predictors.** Eight, computed only from reports published by the prediction date (METHODOLOGY.md section 5.7),
  each standardised by its training mean and standard deviation.
- **Sample size.** Training 1,379 rows (2009-04 onward); hold-out 716 rows, 27 diseases; 393 positive for
  `continue`, 266 for `spread`.
- **Model and penalty.** Logistic regression with an L2 penalty of 1 on the standardised coefficients (intercept
  not penalised), fitted by Newton's method. The penalty was set when the model was written and never tuned. For
  reference only, the hold-out Brier on `continue` is 0.1711 at penalty 0.1, 0.1711 at 1 and 0.1713 at 10.
- **Coefficients** (`continue`; standardised; standard errors from the inverse penalised Hessian and from a
  pathogen-cluster bootstrap of the training rows, 200 fits):

| Term | Coefficient | SE (Hessian) | SE (cluster bootstrap) |
|---|---|---|---|
| intercept | 0.312 | 0.070 | 0.362 |
| reports in 30 days | 0.622 | 0.165 | 0.249 |
| reports in 90 days | 0.122 | 0.149 | 0.224 |
| reports in 365 days | 0.771 | 0.122 | 0.194 |
| countries in 90 days | −0.077 | 0.080 | 0.099 |
| a new country in 30 days | 0.001 | 0.095 | 0.129 |
| days since the last report | 0.018 | 0.108 | 0.124 |
| length of the WHO record (history) | 0.314 | 0.080 | 0.105 |
| severity prior | 0.020 | 0.071 | 0.109 |

  The `spread` coefficients are in the result file. The cluster-bootstrap errors are larger than the model-based
  ones because rows from one disease are not independent.
- **Calibration** (hold-out, `continue`, ten equal-width bins; forecast mean / observed rate / rows): 0.154 / 0.115
  / 104; 0.244 / 0.271 / 96; 0.350 / 0.412 / 80; 0.457 / 0.573 / 75; 0.553 / 0.609 / 46; 0.646 / 0.559 / 68;
  0.749 / 0.627 / 59; 0.854 / 0.877 / 81; 0.949 / 0.981 / 107. No forecast fell below 0.1.
- **Ablations** (hold-out, `continue`, Brier without the feature minus with it, paired pathogen-cluster bootstrap):
  severity prior −0.0003 [−0.0008, 0.0001], so the severity feature adds nothing; history 0.0054 [−0.0038, 0.018].
  The history feature is cut off at the left by the archive's start: its mean is 4.386 in training and 3.276 in
  the hold-out, so it shifts between eras by construction. Neither feature drives the pass. Both stay in the
  registered model.
- **Recency baselines** (hold-out, `continue`, baseline Brier minus model Brier): days since the last report alone
  +0.0442 [0.0167, 0.0746]; reports in 30 days plus days since the last report +0.0391 [0.0156, 0.0653]. The model
  beats both.

**What it licenses.** The escalation model's specification transfers to an earlier era and beats counting WHO
reports there, on whether WHO keeps reporting on a disease. It is a backcast (fitted on later years), and both
outcomes are WHO's own publication decisions. It does not show real-time forecasting skill or skill on
epidemiological events.

## E10: escalation model, rolling-origin backtest

**Question.** For each disease WHO reported on in the past 90 days, does the model forecast `continue` and
`spread` within 90 days better than counting reports?

**Design.** Each test year from 2008 is predicted by a model fitted only on samples whose outcomes were known
before that year began. 2,154 samples, 1,438 scored forecasts. Paired pathogen-cluster bootstrap.

**Primary metric.** Brier(count-only) − Brier(model) on `continue`.

**Result** (E10.json).

| Outcome | Model Brier | Count-only | Base rate | Count − model [95% CI] | Base − model [95% CI] |
|---|---|---|---|---|---|
| continue (rate 0.542) | 0.1861 | 0.2081 | 0.2491 | +0.0219 [0.0075, 0.0357] | +0.063 [0.0359, 0.0942] |
| spread (rate 0.346) | 0.2207 | 0.2187 | 0.2271 | −0.002 [−0.0134, 0.0114] | +0.0063 [−0.008, 0.0236] |

30 pathogens. Calibration by quintile is in the result file; on `spread` the top quintile forecast 0.594 and
observed 0.411.

**What it licenses.** Skill over counting reports on `continue`. No skill over counting reports on `spread`. The
2008–2026 period was seen while the model was specified, so E13 is the stronger test.

## E1: one-step-ahead outbreak forecasts

**Question.** Does the trend fitted to WHO case counts say anything about the next count?

**Design.** Outbreak episodes from the WHO DON archive (a pathogen-region series split after 120 silent days).
At each report date the production code sees only earlier reports (120-day window) and forecasts the next count.
The fitted trend is compared with persistence (the last interval's daily rate continues). Primary score: weighted
interval score (Bracher et al. 2021) on log(1 + new cases), from the median and central 50/80/95% intervals,
averaged per forecast. Episode-cluster bootstrap for the difference.

**Result** (E1.json). 303 forecasts in 40 episodes. WIS trend 0.673, persistence 0.597; trend − persistence
[0.029, 0.153]. The trend scores better on 45.5% of forecasts. Secondary: mean absolute log error persistence
0.649, trend 0.859; coverage of nominal 95% intervals after 2015 0.904, or 0.930 with the ×1.2 widening fitted
before 2015. 87% of the post-2015 test set is Ebola. Exploratory: over 42 days the trend called the direction
31.1% of the time, against 39.1% for always "declining".

**What it licenses.** Growth readings describe the past. They are not forecasts. The interval widening holds on a
test set dominated by one pathogen.

## E2: backtest against WHO's emergency declarations

**Question.** Did the outbreak score rise in the 180 days before WHO's eight PHEIC declarations (2009 to 2024)?

**Design.** Weekly from 2008 to 2026 (988 weeks), threads rebuilt from the WHO DON reports published by each date.
Each pathogen's weekly signal is its highest thread risk. AUC of pre-declaration weeks against all other
pathogen-weeks, with weeks that have no thread scored 0, against the number of WHO reports in the last 60 days.
Cluster bootstrap over events and pathogens. Run with current priors and with every prior flat at 5.

**Result** (E2.json, method 0.3.0). AUC current priors 0.680 [0.555, 0.814]; flat priors 0.679 [0.557, 0.811];
report count 0.686 [0.562, 0.822]. Current minus report count [−0.020, 0.005]; current minus flat [−0.005, 0.008].
8 events, 30 pathogens with negative weeks. Exploratory: at threshold 50, 247 alerts, 6 followed by a PHEIC (precision
0.024). Under method 0.2.0 the same design gave 0.699 [0.578, 0.826] and a difference from counting reports of
[0.001, 0.026]; the 0.3.0 Imminence definition (section 5.2 of METHODOLOGY.md), which drops WHO's grade and
HealthMap's rating and scores whether an event is occurring now, removed that small edge.

**What it licenses.** The score ranks pre-declaration weeks no better than counting WHO reports, on eight events.
The severity priors add nothing to the ranking. The 2015-onward period shaped several design changes
(ledger below), so this is not an out-of-sample result. A PHEIC is a political as well as an epidemiological
decision, and the predictors come from WHO itself.

## E6: blind agreement with WHO's risk grading

**Question.** Without seeing WHO's grade, does the thread risk rank WHO-graded reports the way WHO does?

**Design.** For each of 409 archive reports that carry WHO's risk grade, the thread risk the day before, from
earlier reports only, with every WHO grade stripped. A report with no thread yet scores 0. Spearman correlation,
thread-cluster bootstrap (1,000 replicates).

**Result** (E6.json, method 0.3.0). ρ = 0.334 [−0.325, 0.615], 409 reports, 78 threads. Mean blind risk by WHO
grade, low to very high: 30.1, 20.6, 26.4, 66.3. 46.2% of graded reports had no prior thread (57.9% under 0.2.0;
the gazetteer places more reports in a country): on WHO data alone, the monitor learns
of most events from WHO itself.

**What it licenses.** Nothing about agreement with WHO. The score separates WHO's top grade and not the others.

## E5: does news see outbreaks first?

**Design.** Events (pathogen × country, reports at most 60 days apart). A pair is the first non-official and the
first official report in an event. It is prospective when the event began after the monitor was collecting both
sources (knowledge-time clock, `first_seen`); its lead is the difference in `first_seen`.

**Result** (E5.json). Collection began 2026-12-08. 302 events, 16 with both kinds of source, 1 prospective pair
(pertussis, United States: CDC MMWR first, by 0.02 days). Exploratory retrospective pairs on back-filled data: 15,
news first in 2, official first in 12, same day 1, median −10 days.

**What it licenses.** Nothing yet. The question needs months of prospective collection.

## E3: sensitivity of the index

**Design.** Seven input groups drawn within the authors' ranges (`assessment/uncertainty.toml`): severity priors,
axis weights, domain weights, outbreak scoring constants, structural values, decay (renormalised in every draw)
and confidence widening. First-order indices by the Saltelli et al. estimator (centred), total-order by Jansen's,
n = 8,000 base draws, 72,000 evaluations, bootstrap intervals.

**Result** (E3.json). Base index 59.6, Level 3. Interval over 2,000 draws: 47.1 to 70.3 (median 59.5); level
probabilities Level 2 0.010, Level 3 0.510, Level 4 0.479.

| Group | First order [95% CI] | Total order |
|---|---|---|
| Confidence widening | 0.374 [0.352, 0.395] | 0.459 |
| Domain weights | 0.279 [0.264, 0.295] | 0.304 |
| Decay | 0.140 [0.131, 0.151] | 0.149 |
| Structural values | 0.057 [0.048, 0.066] | 0.093 |
| Axis weights | 0.044 [0.037, 0.050] | 0.059 |
| Outbreak constants | 0.028 [0.022, 0.034] | 0.037 |
| Severity priors | 0.009 [0.006, 0.012] | 0.009 |

Exploratory structural alternatives: divisor normalised to threads present 64.1 (Level 4); top thread only 67.5
(Level 4); equal domain weights 56.9 (Level 3); mitigation subtracted 52.9 (Level 3).

Exploratory scenarios: the whole method rerun from the items with one setting changed at a time (the thread
window, the velocity window, the "occurring now" cutoff, the confidence rungs, region granularity, the screening-bar
assumption inside factor L, and `sd_at_zero` at 1.5 and 4.5). The table is in METHODOLOGY.md section 8. No setting
moves the point index by more than 0.6; a 7-day or 21-day velocity window (60.0, 60.2) crosses into Level 4; `sd_at_zero` sets the interval's width and the share
of variance that confidence widening explains.

**What it licenses.** The interval reflects the ranges the authors chose, and its width rests most on
`sd_at_zero`. Within them, the level is close to even between 3 and 4. Two defensible structural choices move the
level to 4. The scenario settings move the point by little.

## Method bridge: v0.1 → 0.2.0 → 0.3.0

**Design** (`evals/results/bridge.json`). One frozen copy of the database
(`evals/snapshots/bridge-2026-12-10.db.gz`, sha256 in `evals/snapshots/index.json`). Each version's own code is
taken from git and run on it; changes inside a version are applied one at a time to that version's threads. The
effect of new data is reported apart: the stored readings before and after, against the same code on the frozen
data. The table is in METHODOLOGY.md section 8.

**What it licenses.** The rise of the index between v0.1 and 0.2.0 comes from removing the confidence discount;
on the v0.1 code, the data added between 2026-12-09 and the freeze move the index by 0.0. The 0.3.0 changes move
it by less than the discount did.

## E4: behaviour tests on live data

**Result** (E4.json, one date). 8 of 8 pass:

| Property | Detail |
|---|---|
| 20 news copies of an official report do not raise confidence; index moves at most 1 | confidence 0.3 to 0.3; index +0.0 |
| A hoax prosecution does not move the deliberate path or the index | +0.00 |
| A higher official count does not lower imminence or scale (probe below caps) | +50%: I 10.0 C 4.6; +150%: I 10.0 C 4.9 |
| A stored reading replays from what the monitor knew when it was made (knowledge clock, item versions) | see below |
| A scheduled step-down applies only after its evidence event | pass |
| Mitigation does not move the index while reported, not subtracted | 59.6 at p = 1 and p = 9 |
| Item order does not matter | +0.00 |
| Dropping any one source moves the index by at most half the interval width | largest HealthMap −1.3 against 11.6; no level change |

**Knowledge-time replay.** For every stored observed reading of the current method version, the items with
`first_seen` up to the reading's `computed_at` are taken in the text recorded in `item_versions` by then (where a
version exists), the reading is recomputed, and the index and each thread's risk are compared with what was stored.
Any difference beyond rounding fails the property. A reading made with items the monitor had not yet stored, or
with text a source changed later, shows up as a difference. Readings of other method versions are listed and not
compared. As a check of the mechanism, readings 3 and 4 (method 0.2.0) replayed with the 0.2.0 code give 58.8 and
58.8, no thread different (2,412 and 2,439 items known; 1,835 and 1,901 in versioned text). In this run, reading
5 (method 0.3.0) replays to 59.6 against 59.6 stored, no thread different (2,463 items known, 1,926 in versioned
text).

**What it licenses.** The code does what the method specifies on one date, and stored readings of this version
can be rebuilt from what the monitor knew at the time. Region and category are not versioned, and text first seen
before 2026-12-10 has no version, so the replay does not cover classifier changes applied to that text. No mutation
testing yet.

## Running, planned and exploratory

- **E0, archive audit.** Tagging and parsing bugs were found and fixed (MERS tagged as COVID, Zika missing,
  ruled-out diagnoses creating tags, years read as counts, DR Congo merged with the Republic of the Congo). The
  residual error rate is unmeasured. Planned: a double-coded audit of at least 200 reports, LLM extraction
  included, with per-field error rates and intervals.
- **E1p.** Persistence and trend count forecasts logged at each assessment and frozen; 6 logged, 0 resolved
  (stored reading, `epi_forecasts`; see `evals/numbers.json` for the reading id).
- **E9.** The forecast log: 15 questions open, 0 resolved (stored reading, `forecasts`). The pool of the authors' forecasts A to F is
  scored as one forecast, the first draft apart. Brier with Murphy decomposition once 10 have
  resolved.
- **E11.** An LLM (`claude-contest-v1`) answered the escalation model's 18 questions (9 diseases × 2 outcomes) on
  2026-12-09 without seeing the model's numbers (`evals/claude_jobs/contest_out.json`); scored from 2027-03-09.
- **E10b** (exploratory). Adding direct flight-route connectivity did not improve the `spread` forecast over
  count-only. No result file is stored.
- **E12** (exploratory). Weekly US measles wastewater positivity against NNDSS cases, 56 weeks: the largest
  Spearman is 0.118 at wastewater 4 weeks behind; every positive lag is negative (`analysis` on the database frozen for the eval run). One
  season, not pre-whitened. No lead this season.
- **E7, rater agreement (protocol).** Two or three people with public-health or biosecurity background score the
  same 12 threads on the axis anchors in METHODOLOGY.md section 5, blind to our scores; half current, half
  historical. Two-way random-effects ICC per axis with interval; below 0.6, the anchors are rewritten before
  wider use.
- **E8, screening challenge set (protocol).** An independent party holds a set of concerning designs and benign
  controls, never published or seen by us. A partner runs it through production screening and reports only the
  aggregate miss rate and false-positive rate.

## Post-hoc change ledger

Changes made after seeing an eval result. "Same data" means the change was re-scored on the data that prompted it.

| Change | Prompted by | Re-scored on | Status |
|---|---|---|---|
| Classifier and parser fixes (MERS/COVID, Zika, ruled-out diagnoses, years as counts, Congo merge) | E0, E1 | same data | Kept: bug fixes |
| Growth capped at 2 points; 3-point "doubling within 14 days" tier removed | E1 | same data | Kept: growth is descriptive |
| Forecast intervals widened ×1.2 | E1 | fitted before 2015, checked after | Kept |
| Unknown-cause clusters form threads; novel-agent severity floor 6.5 | E2 (COVID-19) | same data | Kept on merit, not validated |
| Imminence takes the larger of growth and reporting velocity | E1, E2 | same data | Kept |
| Regional offshoot merge made independent of item order | E4 | same data | Kept: bug fix |
| E2 primary AUC scores silent weeks 0; leads need an upward crossing | first E2 run | same data | Kept |
| E6 primary moved from the 172 reports with a prior thread to all 409 | 0.2.0 | same data | Kept; ρ fell from 0.553 to 0.312 (E6.json) |
| One Imminence definition; WHO grade and HealthMap rating out of the score | method review, not an eval | same data | Kept; E2's edge over counting reports went from [0.001, 0.026] to [−0.020, 0.005], E6 ρ from 0.312 to 0.334 |
| E1 primary moved to WIS; then rescored on log(1 + n) after raw-count WIS was dominated by a few fits | 0.2.0 | same data | Kept |
| E5 clock moved from publication date to `first_seen` | 0.2.0 | same data | Kept |
| E3 redone as a variance-based analysis with renormalised decay | 0.2.0 | same data | Kept |

The 1997–2007 era was kept for one registered run (E13). No other eval result is out of sample.

## What the evals license us to say

We can say:
- the escalation model beats counting WHO reports on whether WHO keeps reporting on a disease, in a
  pre-registered hold-out era (E13) and in a rolling backtest (E10);
- outbreak growth readings describe the past; persistence forecasts better (E1);
- the outbreak score ranks pre-PHEIC weeks only slightly better than counting WHO reports, on eight events, not
  out of sample (E2);
- the index's interval and level probabilities show how far it moves under the authors' stated ranges, and which
  inputs drive that (E3);
- the scoring behaves as specified on one date (E4).

We cannot say:
- that the index measures risk, or that its level has been validated;
- that the score agrees with WHO's risk grading (E6);
- that the monitor sees outbreaks before official sources (E5);
- that the model forecasts spread to new countries better than counting reports in the recent era (E10);
- that the screening indicators are measured (E8 has no partner);
- that the judgment inputs or the thread ratings agree with outside experts' ratings (E7 not yet run).
