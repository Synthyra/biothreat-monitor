# Synthyra Biothreat Monitor: methods

Method version 0.3.0. Each number gives its source in parentheses: a published eval result
(`evals/results/<id>.json`), the source registry (`docs/source-registry.md`), or one stored reading (our stored
reading 5, date 2026-12-10), cited as "reading 5". The numbers taken from reading 5 and from the E3, E4, E5, E13 supplement and bridge results are
collected in `evals/numbers.json`, and we check that the text here matches it word for word; the other eval numbers
are quoted from their result files. Each eval run reads a
frozen copy of our database, whose sha256 is recorded in the result. The evaluation results are in
[EVALS.md](EVALS.md). Appendix A is the formal specification: every rule, formula, constant and sampling design,
enough to reimplement the method without our code.

## 1. Study design and target construct

**Design.** We publish a daily, judgment-based composite indicator, the Biothreat Index, with three components
that we evaluate separately: an outbreak-signal score built from public reports, an escalation forecaster for WHO
outbreak reporting, and a set of governance and capability-diffusion indicators for engineered biological risk.
The index is descriptive. It is not calibrated against outcomes, and it is not a probability.

**Two co-primary readings.** We report the index in two forms, side by side and with equal standing, in the API
(`readings`), on the page and here: with all three domains, and without the two domains whose threads are all set
by the authors' judgment (accidental and deliberate). Without them the domain weights are renormalised, so the
second reading equals the natural-disease domain, with its own propagated interval and level probabilities. The
first reading puts 60% of its weight on judgment; the second rests on outbreak reports and the severity priors. The surveillance
side follows the event-based surveillance model (WHO 2014), and we describe it against the usual attributes of a
surveillance system evaluation (German et al. 2001).

**Target construct of the index.** The index states the authors' structured judgment of how much biological
threat is present now and over the next 12 months, across three domains: natural and emerging disease,
accidental release, and deliberate misuse. It is a value index on 0 to 100; higher means more concern. It is
meant for biosecurity, public-health and policy readers who want a decomposed, auditable reading with its
reasons. It is not a measure of risk in the likelihood-times-consequence sense (Kaplan and Garrick 1981), and it
does not estimate expected harm.

**Levels.** The index is reported in five bands: Low (under 20), Guarded (20 to 40), Elevated (40 to 60), High
(60 to 80), Very high (80 and over). The bands are descriptive. No action is attached to a level, and the levels
are not an alert scale. We report the probability of each level (section 8) next to the level of the point.

**Target construct of each axis.** Each thread is scored on three axes (0 to 10) and a confidence (0 to 1). One
axis means one thing in every domain (Appendix A.4 to A.7):

| Axis | Construct | Outbreak threads | Structural threads | Engineered threads |
|---|---|---|---|---|
| Severity | Consequence per person affected or per event, conditional on occurrence. Excludes size and likelihood. | The pathogen's severity prior | Authors' judgment of the same per-person consequence | Authors' judgment (deliberate 8.0, inadvertent 6.5) |
| Scale | Breadth: people, places and countries involved if the event occurs | Cases (deaths only without a case count) or report volume, countries, expansion, a PHEIC in force | Authors' judgment of reach on the Scale anchors | Authors' judgment of reach on the Scale anchors (5.0 and 5.0) |
| Imminence | How soon harm occurs within 12 months, on the Imminence anchors | Placed on the anchors from recency (status) and the rate of reports or cases (trend) | Placed on the anchors by the authors, ±1 on a sharp change in signal volume | From the actor-signal and leakage factors, capped at the 4 anchor while no actor signal is measured |
| Confidence | Strength of evidence | Confidence ladder (section 5.4) | Authors' judgment on the same ladder | 0.2 + 0.6 × measured share of indicator weight, capped |

**Anchors.** Scale: 10 global and unbounded, 7 multi-region, 4 national, 1 a single site. Imminence, the same for
every thread: 10 occurring now and increasing; 7 occurring now at a steady or unknown rate, or likely to begin
within 12 months; 4 occurring and declining, or likely within 1 to 5 years; 1 speculative; 0 none expected.

**Kept out to avoid counting one thing twice.** WHO's graded risk and HealthMap's significance rating combine
likelihood with consequence and spread, so they would repeat Severity and Scale; they are shown with the thread
as context and not scored. Deaths are cases times fatality, so with a case count they would repeat the case term
and the severity prior; they count toward Scale only when no case count exists.

Confidence does not change the point estimate. It widens the thread's distribution in the interval (section 8).

**Changes in method 0.3.0, one line each.**
- Imminence has one definition and one set of anchors in every domain: under 0.2.0 it meant momentum for outbreak
  threads and likelihood within a horizon for structural threads, and the index summed the two.
- Outbreak Imminence drops WHO's graded risk and HealthMap's rating: both carry consequence and spread, which
  Severity and Scale already count.
- Engineered Scale is the authors' judgment of breadth: 10·√(D·A) measured how many actors have the opportunity,
  which bears on likelihood; breadth is how many people an event would reach. D and A stay in the paths (section 5.6).
- Deaths count toward Scale only without a case count: with one, they repeat the case term and the severity prior.

The effect of each change on the index, on the same frozen data, is in section 8 (bridge).

**Components evaluated separately.** The outbreak score (E2, E6), the growth readings (E1), the escalation model
(E10, and the pre-registered hold-out E13), the method's specified behaviour (E4) and the index's sensitivity (E3).
The index as a whole cannot be validated against outcomes: the catastrophic events it is about are too rare to
score (section 10).

## 2. Data sources and inclusion criteria

**Registry.** Every source, with its class, the rule that assigns the class, organisation, whether it is a
public-health authority, scope, language, URL, access method, polling cadence, first collection date and item
count, is in [docs/source-registry.md](docs/source-registry.md), generated from our source list and database. How each
source is read, filtered and dated is in [docs/spec/sources.md](docs/spec/sources.md).

**Counts by class** (registry, generated 2026-12-10 at reading 3; 77 sources, 2,412 stored items; the database held
2,439 items later that day and 2,463 at reading 5):

| Class | Rule | Sources | With items | Items |
|---|---|---|---|---|
| who | WHO Disease Outbreak News. The only source whose parsed case counts are used. | 1 | 1 | 43 |
| official | A government body or intergovernmental organisation on its own channel | 35 | 27 | 198 |
| curated | An outlet or journal with its own editorial selection or peer review | 10 | 10 | 262 |
| news | Media, aggregators (including HealthMap), forums, NGOs, institutes, funding and legislative feeds | 28 | 23 | 1,312 |
| social | Posts by individuals (Bluesky, Mastodon). Shown, never scored. | 2 | 2 | 476 |
| telegram | Public Telegram channels, state media included. Classified as claims. | 1 | 1 | 121 |

HealthMap (Brownstein et al. 2008) alone holds 1,059 of the 2,412 items (registry). 25 sources belong to organisations we class as
public-health authorities (registry, "Health authority" column).

**Inclusion criteria.** A source is included if it is public, free, readable without an account, and reports on
outbreaks, laboratory incidents, biosecurity policy, arms control, countermeasure funding or AI-and-biology
evaluation. Closed groups, chats and private accounts are excluded. Sources that block automated clients or
require sign-up are listed in the registry with no items.

**Exclusion rules.** Reports tagged `animal-health` (for example WOAH reports) and `social` posts never form
outbreak threads or events. An item older than its source's age window at ingest is dropped. The window is set per source, from 30 days
(social posts) to 3,650 days (funding and legislative feeds); each value is in `docs/spec/sources.md`. Duplicate
items (same identifier, derived from the link) are stored once.

**Period.** Live collection began on 2026-12-08 (registry, earliest "First collected"). Everything the monitor
holds about earlier dates was fetched after the fact from back-catalogues (section 3, knowledge time).

**WHO DON archive.** 3,211 WHO Disease Outbreak News reports, 1996 to 2026, from WHO's public API, kept in a
separate archive database apart from the live database. File sha256
`5c1e41de1a9537cd72db035c51b9e96fa39e3c7f2b3c1f10f68bc27fa9d51ffa`, items fingerprint `f1fa5c2b235b` (provenance
in E1, E2, E6 and E10 results). The archive is opened read-only by the evals.

**Datasets.** Weekly or periodic series: CDC NNDSS, CDC NWSS
wastewater (H5, measles, mpox), WHO FluNet, WHO mpox, UKHSA measles, CDC NREVSS, ECDC ERVISS, ClinicalTrials.gov,
NIH RePORTER, Nextstrain build dates, a Global.health line list stored as country totals only, and OpenFlights
routes (2014; route counts, not passenger volumes). Datasets feed the Analysis tab. Only H5 wastewater touches a
thread, and only as context (section 5.2).

## 3. Definitions

**Report (item).** One document from one source: title, link, publication date, source, and for official sources
the first sentence of the summary. Each item carries a region, a category (outbreak, lab-incident, policy, ai-bio,
research, funding), topic and pathogen tags, and parsed signals (counts, countries, WHO risk grade).

**Event.** One pathogen in one country, with reports at most 60 days apart by publication date
(Appendix A.3). Animal-health reports and social posts do not form events. Events are the unit of the
analysis layer and of E5.

**Thread.** The unit of the index. An outbreak thread is one pathogen tag in one region and category
(outbreak or lab-incident) over the last 60 days (Appendix A.4). A small regional offshoot of a
pathogen's dominant thread (under a quarter of its report volume and with no official report) is folded into
it. A structural thread is a standing threat scored by the authors (`assessment/structural.toml`). Two engineered
threads come from the engineered sub-index (section 5.5). Threads and events are different units: a thread can
contain several country-level events.

**Case.** A case count is parsed only from WHO DON text. The parser does not read case
definitions, so a count can mix confirmed, probable and suspected cases. Counts read from other official
bulletins by the extraction job (section 4) keep confirmed, probable and suspected in separate fields; they are
shown on the Analysis tab and do not enter thread scores.

**Official and unofficial.** "Official" is a source in class `who` or `official`. Only official sources whose
organisation is a public-health authority (registry, "Health authority" column; for example WHO, ECDC, US CDC, Africa CDC,
UKHSA, national health ministries) count as official evidence in confidence, and each organisation counts once
however many channels it has (WHO DON, WHO News, WHO regional offices and PAHO are all WHO). Official channels
that do not confirm outbreaks (ReliefWeb, the Federal Register, the White House, EU legislative feeds, NIST, State
Department, GOV.UK) count with the unofficial sources.

**Region.** One of 11 regions (Global, North America, Latin America, Europe, UK, Africa, Middle East, South Asia,
East Asia, Southeast Asia, Oceania). The classifier finds place names in three tiers: countries
and territories with their aliases and historic names; region names; weak signals such as sub-national places and
agencies. The region comes from the most specific tier that names anything (Appendix A.2). The country
list ([docs/spec/gazetteer.md](docs/spec/gazetteer.md)) holds all 193 UN member states, the two observer states and the inhabited
territories that reports name on their own, with aliases and historic names (Zaire, Burma, Ivory Coast,
Swaziland, Ceylon). Regions are geographic; Central Asia and the Caucasus, which have no geographic home among the
11, go to Europe as in WHO's European Region, and territories go to the region they sit in. Ebola species names
("Zaire ebolavirus", "Sudan virus") are not read as places, and Georgia is read as the US state when the text also
names the United States or a US place or agency. "Global" is a fallback bucket and not a place. Items filed under it
are re-resolved with the current list at each daily run, and only those whose text now names a place move. What remains in the fallback is in section 6.

**Valid time and knowledge time.** Every item has a publication date (valid time: when the source says it
happened or was published) and `first_seen` (knowledge time: when the monitor first stored it). A reading for
date *t* computed on or after *t* from items the monitor held at *t* is **observed**. A reading for *t* computed
later from items fetched later is **reconstructed**. Thread history before 2026-12-08 is reconstructed and
flagged as such. Readings stored since method 0.2.0 (2026-12-10) are observed and
append-only. The two earlier readings (2026-12-08 and 2026-12-09) were computed on their dates but could be
replaced by a same-day re-run, so they may include items first seen later that day. A version log
records each change to an item's title, summary, date, tags or signals with its fetch time and a sha256, so a
later edit by a source does not silently replace what the monitor saw. It begins on 2026-12-10 and stores the text
after the content guard, so items first seen on 2026-12-08 and 2026-12-09 have no version from those dates. Region
and category are not versioned. Each stored run records two counts: `n_items`, the items
published by the date that the monitor had stored when the reading was made, and `n_items_known`, every item stored
by then, both on the knowledge clock (`first_seen` up to the reading's `computed_at`, or the end of the date for the
two earliest readings, which have none). Reconstructed runs record `n_items` on the publication clock and
`n_items_known` as what the monitor held on that date, which before 2026-12-08 is nothing.

## 4. Data processing and extraction

**Pipeline.** For each source: fetch, parse, drop items outside the age window, classify on the raw text, apply
the content guard, store (Appendix A.1). The guard keeps summaries only for official bodies (first sentence,
at most 280 characters), stores title, link and date only for everything else, and replaces any unbroken token
longer than 40 characters with "[removed]", titles included (titles are also cut at 300 characters).

**Classifier.** Deterministic rules (Appendix A.2; dictionaries in [docs/spec/keywords.md](docs/spec/keywords.md)):
regular expressions for pathogen names in English and the main languages of the feeds, the region tiers above, and category rules (for example, a newsroom item is an outbreak report
only when its headline reports an event). Pathogen tags come from the headline when it names any; a feed's own
label is used only when the headline is cut off, and is marked `feed-label`. Year-shaped numbers are not read as
counts when the preceding word marks them as a date. Our regression tests cover 21 region cases, every UN member
state, the aliases and historic names above, and the place names that method 0.2.0 did not recognise. We have not yet measured the classifier's error rate with a double-coded sample
(section 10).

**Count parser.** Regular expressions over WHO DON text for cumulative cases, deaths, PHEIC status and WHO's
graded risk (Appendix A.2). Counts are cleaned before growth is fitted (section 5.3).

**LLM jobs.** Three tasks were done once by Claude (model `claude-opus-5-5`) in a separate session on 2026-12-09
and imported as data. The monitor itself makes no model calls. The prompts are published verbatim in
`evals/claude_jobs/`. The inputs and outputs are collected items and derived records, and are not redistributed.

| Job | Prompt | Input | Output | Stored as |
|---|---|---|---|---|
| Classify state-media BWC statements | `claims.prompt.md` | 105 Telegram posts | allegation 53, BWC diplomacy 37, other 15 | `claims` |
| Extract counts from official bulletins | `extract_a.prompt.md`, `extract_b.prompt.md` | 44 + 44 reports | 104 records: ok 62, no numbers 31, unreachable 11 | `extracted_counts` (59 rows) |
| Forecasting contest (E11) | `contest.prompt.md` | 9 diseases | 18 probabilities | `predictions`, model `claude-contest-v1` |

(Counts from the output files.) Temperature was not set and is not recorded. The prompts
forbid technical content about pathogens and details about individuals, and require claims to be attributed and never
stated as fact. We have not audited the extraction or classification against a human coder.

## 5. Measures

### 5.1 Severity priors

Each pathogen tag has a severity prior on 0 to 10 in `assessment/priors.toml`, with a one-line basis
(case-fatality band, countermeasures, WHO priority status). A pathogen without a prior gets 3.0. A cluster with
no identified agent, or a report tagged as a novel agent, gets a floor of 6.5 (`NOVEL_SEVERITY_FLOOR`).

### 5.2 Outbreak threads

Each component is summed and the axis is clamped to 0 to 10 (Appendix A.4 gives every rule).

**Severity** = the prior (with the novel-agent floor).

**Scale**:
- case magnitude: 6 · log10(cases + 1) / log10(10,000), capped at 6, where cases are the largest WHO DON
  cumulative count published in the 60-day window minus the latest count published more than a year earlier;
  without counts, report volume stands in: 0.8 · log2(reports + 1), capped at 3;
- countries: 1.2 · log2(countries + 1), capped at 3;
- PHEIC: +1 when a report in the window names a public health emergency of international concern (a text match);
- deaths, only when there is no case count: +0.5 at 100, +1 at 1,000;
- expansion, capped at 3: 0.7 per country new in the last 14 days against the prior 46 (up to 2), 0.25 per new
  place in HealthMap's place field (up to 1), and 0.5 when reports from another region, other than Global, were
  folded in.

**Imminence** = status + trend, clamped to 0 to 10, which places the thread on the Imminence anchors (section 1):
- status: 7 ("occurring now") when the latest report is at most 21 days old, else 4 (the thread may be ending);
- trend from the reporting rate: the daily rate over the last 14 days against the prior 46. Above 2 is "rising
  fast" (+3, reaching the 10 anchor), above 1.2 "rising" (+1.5), below 0.5 on at least 3 prior reports
  "declining" (−3, reaching the 4 anchor), otherwise "steady or unknown" (0). Only sources whose earliest published item is at
  least 53 days old count; the others are in cold start. A thread with no prior-period reports has its denominator floored at 1/60 per day, so a new
  thread reads as rising fast;
- trend from case growth where WHO counts exist (section 5.3): doubling faster than every 60 days is "rising fast"
  (+3), halving every 60 days or faster "declining" (−3), anything between "steady" (0); the larger of growth and reporting trend is used.

WHO's graded risk and HealthMap's significance rating are shown in the thread's notes and not scored (section 1).

A round-up report naming *n* pathogens counts 1/*n* toward each thread's volume and contributes no counts. H5
wastewater (CDC NWSS) is shown on the H5 North America thread as context and does not change its scores, because
sewage cannot separate human from animal sources.

### 5.3 Epidemiological indicators

**Growth.** From successive WHO DON cumulative counts for one pathogen in one region: at least 4 points over at
least 14 days and at least 20 cases, reports under 3 days apart merged, downward revisions dropped
(Appendix A.5). The growth rate *r* comes from a quasi-Poisson GLM of new cases per interval with a
log(interval length) offset, fitted by IRLS; the slope's standard error is scaled by the Pearson dispersion (at
least 1), and the 95% interval is *r* ± t(n−2)·SE. No fit is returned when there are no new cases,
when the fit does not converge or its design is singular, or when |*r*| > 1 per day (which is what happens when
all cases sit in one end interval).

**Implied R.** R = (1 + *r*θ)^k with a gamma generation interval (Wallinga and Lipsitch 2007), reported only for
person-to-person transmission. Serial intervals stand in for generation intervals (`assessment/epi_params.toml`).
Only the Ebola value has a cited source (WHO Ebola Response Team 2014, Zaire species); the others are marked
"verify" in the file. Generation-interval uncertainty is not propagated, and we do not use a renewal-equation estimator (Cori et al.
2013); R fitted to irregular cumulative counts is fragile (King et al. 2015; Gostic et al. 2020), so R is shown
rounded and never triggers a score. Growth readings are descriptive: persistence forecasts the next count better
than the fitted trend (E1).

**Case fatality.** For the Ebola (Bundibugyo) outbreak, the naive CFR from the line-list totals is 0.452 (Wilson
95% interval 0.444 to 0.461), 5,634 deaths (confirmed and probable cases) over 12,457 confirmed cases; official DR Congo figures of 2026-12-02 give
0.494 (0.485 to 0.502) (on the database frozen for the eval run, `evals/numbers.json`). The naive figure is biased, and the direction depends on the data:
outcomes still blank while the outbreak is active pull it down, and a denominator of confirmed cases pushes it up
when mild cases go unconfirmed (Lipsitch et al. 2015). We cannot tell from these data which effect is larger. The
Wilson interval covers sampling error only, which is negligible next to these biases. No delay adjustment is
applied.

### 5.4 Confidence

Outbreak threads take the highest rung they meet (Appendix A.4):

| Confidence | Rung |
|---|---|
| 0.85 | Two or more public-health authorities (organisations), with official case counts |
| 0.7 | One authority with official counts plus a curated outlet; or two or more authorities without counts |
| 0.5 | One authority alone; or two or more curated outlets (distinct sources; we make no further independence test) |
| 0.3 | One curated outlet; or media that may echo one origin |
| 0.1 | Telegram only |

"Official case counts" stands in for "quantified under a stated case definition", because the parser does not
read case definitions. Structural threads use the same ladder, set by the authors, with caps: 0.35 for
capability-only evidence, 0.30 for engineered threads without an actor signal, 0.30 when the newest
authoritative source is over 18 months old. In reading 5, of 77 outbreak threads, 41 sit at 0.3, 28 at
0.5, 7 at 0.7 and 1 at 0.85.

### 5.5 Structural threads

Four structural threads are scored by the authors in `assessment/structural.toml` and
`assessment/engineered.toml`, each with a rationale, evidence links and, for Severity, a separate rationale
(section 7). They use the Imminence and Scale anchors of section 1, and Severity per person affected,
conditional on the event, on the same 0 to 10 range as the pathogen priors. A structural thread's Imminence
moves +1 when its topic's report count in the last 90 days is above 1.5 times the prior 90 days (the prior count
taken as at least 2), and −1 when it is below half the prior count. Values in reading 5:

| Thread | Domain | S | C | I | Confidence | Risk |
|---|---|---|---|---|---|---|
| Engineered agents · deliberate | deliberate | 8.0 | 5.0 | 4.0 | 0.30 | 56.4 |
| Engineered agents · inadvertent | accidental | 6.5 | 5.0 | 3.0 | 0.37 | 47.6 |
| High-containment lab expansion and oversight | accidental | 6.0 | 5.0 | 4.5 | 0.35 | 52.1 |
| State programs and BWC compliance | deliberate | 7.0 | 5.0 | 3.0 | 0.30 | 49.1 |

### 5.6 Engineered sub-index and screening indicators

**Question.** How far have the capability, access and guardrail conditions for designed or enhanced biological
agents moved? The sub-index uses governance, capability-diffusion and screening-performance indicators only
(section 12).

**Factors** (each 0 to 1, from indicators in `assessment/engineered.toml`, each with an evidence grade and
range): D design diffusion, A physical access, XI intentional actor signals, XU inadvertent actor signals, L
guardrail leakage. An indicator is normalised between two anchors and weighted within its factor. Some indicators
are context only and never move a score (for example, AI developers' misuse disclosures, so that more
transparency does not read as more risk). Today 29% of indicator weight is measured (documented values or live
counts); XI is unmeasured and a neutral 0.5 is used (reading 5). No screening telemetry has been imported.

**Paths.** P_deliberate = D^0.30 · A^0.25 · XI^0.15 · L^0.30 and P_inadvertent = D^0.25 · A^0.35 · XU^0.20 ·
L^0.20, with a floor of 0.05 per factor. In reading 5: deliberate 60.8, inadvertent 51.2. The paths are shown
on the Screening tab and do not enter the index directly.

**Threads.** The engineered threads take Scale from the authors (5.0 and 5.0, `assessment/engineered.toml`
[scale], with a rationale), Imminence = 10·XI^0.4·L^0.6 (deliberate) or 10·XU^0.5·L^0.5 (inadvertent), Severity
from the authors (8.0, 6.5) and Confidence = 0.2 + 0.6 × measured share. While an actor signal is unmeasured,
Imminence is capped at 4.0, the "within 1 to 5 years" anchor, and Confidence at 0.30. The deliberate thread's
Imminence sits at that cap in reading 5, so factor L does not move it; the inadvertent thread's Imminence
(3.0) does depend on L.

**Screening below the bar.** The bar is screening that has passed an independent test against AI-redesigned
designs. We do not know what share of screened volume meets it, so we report three stated assumptions: 0%, 50%
or 100% of screened volume treated as below the bar. With the unscreened share at 20% (IGSC self-report, range
10% to 35%) the below-the-bar share is 20%, 60% or 100%. Combined with the published post-patch miss rate of 3%
(Wittmann et al. 2025, in-silico subset), the share not caught is 22.4%, 61.2% or 100% (reading 5). No single value is published. Factor L needs one number and uses the 50% case (0.60) as an
input; that choice is the authors' and is disclosed in section 12.

### 5.7 Escalation model

For each disease WHO reported on in the past 90 days, the model gives the probability that within 90 days WHO
publishes another outbreak report on it (`continue`) and that WHO names a country it has not named for that
disease in the past 365 days (`spread`) (model `escalation-v1`, Appendix A.11). L2-regularised logistic
regression (penalty 1, Newton's method, standardised features) on eight features: WHO reports in the past 30, 90
and 365 days, countries named in 90 days, a new country in the past 30 days, days since the last report, the
length of the disease's WHO record, and its severity prior. One sample per active disease per 30-day date.
Baselines: the training base rate, and a count-only model (log reports in 90 days). Forecasts are logged daily,
append-only, and scored when their 90 days pass. Both outcomes are WHO's publication decisions. The model's
reporting items (coefficients with standard errors, how the penalty was set, a reliability table with counts,
ablations and recency baselines) are in EVALS.md (E13). The severity prior adds nothing to the model: dropping it
changes the hold-out Brier score on `continue` by −0.0003 [−0.0008, 0.0001]. It stays in the registered model,
which we do not change after registration.

### 5.8 Forecast log

Fifteen dated, resolvable questions in `assessment/forecasts.toml`, each with probabilities fixed when the
question opened (reading 5: 15 open, 0 resolved). Each question holds one to six of the authors' forecasts, labelled forecast A
to forecast F (six questions have all six and a first draft by the authors; nine have one or two lettered rows and
no first draft). The published probability is the geometric mean of odds over the lettered rows (Satopää et al.
2014), which for a single row is that row. The rows share their information, so we score the pool as one forecast
and never score a row on its own; the first draft is scored apart. A Brier score is shown once 10 questions have
resolved. The log tests near-term calibration only; it cannot validate rare catastrophic judgments.

## 6. Aggregation and weighting

**Thread risk** = 100 · (S/10)^0.4 · (C/10)^0.3 · (I/10)^0.3, a weighted geometric mean, so a low axis pulls the
risk down. The axes are bounded sums of point awards; the geometric form treats them as ratio scales, which they
are not strictly, and composites of ordinal scores depend on arbitrary spacing (Cox 2008). We report the effect
of the weights in section 8, following the composite-indicator handbook (OECD/JRC 2008).

**Domain score** = (R₁ + d·R₂ + d²·R₃) / (1 + d + d²) over the domain's top three thread risks, with d = 0.5 at
the central value. A domain with one thread scores 1/1.75 of it.

**Index** = 0.40 · natural + 0.20 · accidental + 0.40 · deliberate. The weights are the authors' judgment. They
give the two judgment-based domains 60% of the index. We have no external basis for weighting deliberate misuse
equal to natural disease; section 8 shows how much the weights matter.

**Mitigation.** A preparedness score (4.5 of 10, authors' judgment) is reported next to the index and not
subtracted, because national preparedness scores did not predict COVID-19 outcomes (Abbey et al. 2020; Haider
et al. 2020; COVID-19 National Preparedness Collaborators 2022).

**Setting.** The method allows a bounded adjustment of ±10 with a published rationale. None has been applied
(adjustment 0.0, reading 5).

**Missing factors.** An unmeasured engineered factor takes a neutral 0.5; factor scores have a floor of 0.05.

**Reading** (reading 5, 2026-12-10): index 59.6, Level 3 (Elevated); domains natural 80.9, accidental 43.4,
deliberate 46.3; 81 threads (77 outbreak, 4 structural). The two judgment-based domains contribute 0.2 · 43.4 +
0.4 · 46.3 = 27.2 of the 59.6 points. Without the two judgment-only domains the index is 80.9, Level 5 (Very high).

**Global fallback.** Before the full country list, 557 of 2,439 stored items and 6 of 79 outbreak threads sat
under "Global" (our database, 2026-12-10). Re-resolving the fallback with the list moved 68 items and left 4
threads there (chikungunya, dengue, RSV and Zika), each formed from WHO reports that name no country.

## 7. Judgment inputs

Every value not computed from data is the authors' judgment. These are:

| Input | File | What it records |
|---|---|---|
| Severity priors | `assessment/priors.toml` | value and basis per pathogen |
| Structural threads | `assessment/structural.toml` | S, C, I, confidence, rationale, severity rationale, evidence links |
| Engineered indicators, anchors, weights, exponents, severities | `assessment/engineered.toml`, Appendix A.7 | value, range, evidence grade, note, evidence |
| Axis weights, domain weights, decay, point tiers and caps | Appendix A.4 and A.8 | named constants |
| Generation intervals | `assessment/epi_params.toml` | mean, sd, source note |
| Uncertainty ranges | `assessment/uncertainty.toml` | ranges for section 8 |
| Forecast probabilities | `assessment/forecasts.toml` | per question: one to six lettered forecasts and, for six questions, the first draft |
| Preparedness score | `assessment/structural.toml` [mitigation] | value and rationale |

Each judgment value carries a rationale, and an evidence link where one exists. Drafting was assisted by AI
tools; the values are the authors' responsibility. No formal elicitation has been run. We plan a structured
elicitation of the priors, structural values and weights with named outside experts, using the IDEA protocol
(Hemming et al. 2018) or SHELF (O'Hagan et al. 2006), with conflict-of-interest declarations and between-expert
spread reported. Until then the interval in section 8 uses ranges set by the authors.

## 8. Uncertainty and sensitivity

**Propagated interval.** We draw seven input groups together (Appendix A.9), with ranges in
`assessment/uncertainty.toml`:

| Group | Draw |
|---|---|
| Severity priors | each prior ± uniform 1.0, plus one shared shift ± uniform 0.5 |
| Axis weights | Dirichlet around 0.4/0.3/0.3, concentration 30 |
| Domain weights | Dirichlet around 0.4/0.2/0.4, concentration 30 |
| Outbreak scoring constants | one multiplier per Scale and Imminence component, uniform 0.75 to 1.25, shared by all threads |
| Structural and engineered values | S, C and I each ± uniform 1.5, independent |
| Decay | second-thread weight uniform 0.25 to 0.75, third its square, renormalised in every draw |
| Confidence | each axis of each thread + normal(0, 3.0 × (1 − confidence)) |

2,000 draws, seed 20261210. The index is recomputed from the stored thread axes in each draw. We publish the 5th,
50th and 95th percentiles, the standard deviation and the share of draws in each level.

**Reading 5** (`interval`): 90% interval 47.1 to 70.3, median 59.5, sd 7.2. Level probabilities:
Level 2 0.010, Level 3 0.510, Level 4 0.479 (Levels 1 and 5 0.000). The point sits in Level 3, and the reading
is close to even between Levels 3 and 4. Without the judgment-only domains: 90% interval 76.3 to 92.0, median 84.5; probability of Level 5 0.815.

The ranges are the authors' judgment. They are not elicited distributions and include no measured parser or
classifier error. The interval therefore describes how far the index moves under the authors' stated doubts about
their own inputs.

**Variance decomposition (E3).** First-order and total-order variance-based indices by input group (Saltelli et
al. 2008; Saisana et al. 2005), n = 8,000 base draws, 72,000 index evaluations, bootstrap 95% intervals (E3.json):

| Group | First order [95% CI] | Total order |
|---|---|---|
| Confidence widening | 0.374 [0.352, 0.395] | 0.459 |
| Domain weights | 0.279 [0.264, 0.295] | 0.304 |
| Decay | 0.140 [0.131, 0.151] | 0.149 |
| Structural values | 0.057 [0.048, 0.066] | 0.093 |
| Axis weights | 0.044 [0.037, 0.050] | 0.059 |
| Outbreak constants | 0.028 [0.022, 0.034] | 0.037 |
| Severity priors | 0.009 [0.006, 0.012] | 0.009 |

First-order indices sum to 0.932; the rest is interaction. The largest single source of spread is the widening
for weak evidence: most threads sit at confidence 0.3 or 0.5. The severity priors matter least.

**Structural alternatives** (E3.json, exploratory): dividing each domain by the weights of the threads present
gives 64.1 (Level 4); top thread only per domain 67.5 (Level 4); equal domain weights 56.9 (Level 3); mitigation
subtracted 52.9 (Level 3). Two defensible alternatives change the level.

**Scenarios** (E3.json, exploratory). The whole method rerun from the items with one setting changed at a time:

| Setting | Central | Alternatives: index (90% interval) |
|---|---|---|
| Thread window | 60 days | 45 days: 59.6 (46.5–70.2); 90 days: 59.6 (47.1–70.4) |
| Velocity window | 14 days | 7 days: 60.0 (47.7–70.7); 21 days: 60.2 (47.3–70.5) |
| "Occurring now" cutoff | 21 days | 14 days: 59.6 (47.1–70.3); 30 days: 59.6 (47.1–70.4) |
| Confidence rungs | 0.85 … 0.1 | lower (0.7 … 0.05): 59.6 (47.6–71.0); higher (0.95 … 0.2): 59.6 (46.4–69.6) |
| Region granularity | 11 regions | one thread per pathogen: 59.3 (46.8–69.7); one per first country: 59.6 (47.4–70.2) |
| Screened volume below the bar, inside factor L | 50% | 0%: 59.4 (46.4–69.9); 100%: 59.7 (47.1–70.2) |
| `sd_at_zero` | 3.0 | 1.5: 59.6 (50.5–68.4); 4.5: 59.6 (42.7–72.3) |

Two settings move the index across the Level 4 line at 60: a 7-day or a 21-day velocity window gives 60.0 or
60.2 (Level 4). No setting moves the point index by more than 0.6 (59.3 to 60.2).
`sd_at_zero`, the widening per unit of missing confidence, sets the width of the interval: the 90% interval spans
17.9 points at 1.5 and 29.6 at 4.5, and the first-order share of confidence widening goes from
0.130 to 0.520. The level probabilities therefore depend on the authors' ranges, and on this constant
most. Confidence noise can lift a lower thread into a domain's top three, which can move the median away from the
point; the gap is reported in E3.json
(`median_minus_point`).

**Not yet varied.** Parser and classifier error (unmeasured), and generation-interval uncertainty (R is
descriptive and never scored).

**Bridge from v0.1 to 0.3.0** (`evals/results/bridge.json`). Each method version's own code (from git) run on one
frozen copy of the database (`bridge-2026-12-10`, sha256 recorded), as of 2026-12-10, one
change at a time. Each effect is the change from the row above.

| Step | Index | Effect | Natural domain (co-primary) | Effect |
|---|---|---|---|---|
| v0.1 code | 50.7 | | 71.2 | |
| 0.2.0: changes other than the two below (axis definitions, confidence ladder, deaths to Scale) | 48.7 | −2.0 | 66.1 | −5.1 |
| 0.2.0: structural severities lowered | 47.5 | −1.2 | 66.1 | 0.0 |
| 0.2.0: confidence discount removed | 58.8 | +11.3 | 74.7 | +8.6 |
| 0.3.0: engineered Scale as breadth | 57.1 | −1.7 | 74.7 | 0.0 |
| 0.3.0: deaths count only without a case count | 57.1 | 0.0 | 74.7 | 0.0 |
| 0.3.0: one Imminence definition; WHO grade and HealthMap rating out | 59.6 | +2.5 | 80.9 | +6.2 |
| 0.3.0: gazetteer re-places "Global" items | 59.6 | 0.0 | 80.9 | 0.0 |

The method changes together move the index from 50.7 to 59.6 (+8.9) on the same data. Removing the confidence
discount accounts for +11.3 of it: under v0.1 every thread's risk was multiplied by 0.6 + 0.4 × confidence, and
the judgment-only threads sit at confidence 0.30 to 0.37. The new data effect is separate: the v0.1 code gives 50.7
both on the items first seen by the end of 2026-12-09 and on all frozen items, and the stored v0.1 reading of
2026-12-09 is 50.4. The v0.1 code does not reproduce that stored reading exactly from today's copy of the same
items (0.3 apart): stored items have been retagged and re-placed since, and their earlier text is not versioned. The
new data collected after the freeze, up to reading 5 (0.3.0 code, 2,463 items), move the index by 0.0 and the
natural domain by 0.0 (`bridge.json`, `data.after_freeze`).

## 9. Validation

**Outcome hierarchy.** The **primary validation** is E13, registered in `evals/prereg/E13-holdout.md` before its
result was computed and run once (Nosek et al. 2018). Binary forecasts are scored with the Brier score and log
score, which are proper (Gneiting and Raftery 2007); count forecasts with the weighted interval score (Bracher et
al. 2021). Every other eval has a primary metric declared in
our eval runner at commit `3a0c1ac`. Those declarations were made after earlier
versions of the same evals had been run on the same data, so their results are secondary evidence. Everything
else is exploratory. Intervals are cluster-aware; the cluster is named in each row.

| Eval | Question | Primary metric | Result [95% CI] | Clusters | Verdict |
|---|---|---|---|---|---|
| **E13** (pre-registered) | Does the escalation model, fitted on 2009 onward, beat counting reports on the 1997–2007 hold-out? | Brier(count-only) − Brier(model), `continue` | **+0.0347 [0.0209, 0.0538]** | 27 pathogens, 716 rows | **Pass** (lower bound > 0) |
| E10 | Same model, rolling-origin backtest 2008–2026 | Brier(count-only) − Brier(model), `continue` | +0.0219 [0.0075, 0.0357] | 30 pathogens, 1,438 forecasts | Model better |
| E1 | Does the fitted trend forecast the next WHO count? | WIS on log(1 + new cases), trend − persistence | +0.076 (0.673 vs 0.597) [0.029, 0.153] | 40 episodes, 303 forecasts | Persistence better |
| E2 | Did the outbreak score rise before WHO's 8 PHEICs (2009–2024)? | AUC, silent weeks scored 0, vs report count | 0.680 [0.555, 0.814] vs 0.686 [0.562, 0.822]; difference [−0.020, 0.005] | 8 events, 30 pathogens | No edge over counting reports |
| E6 | Without WHO's grade, does the score rank WHO-graded reports as WHO does? | Spearman on all graded reports | 0.334 [−0.325, 0.615] | 78 threads, 409 reports | Not distinguishable from zero |
| E5 | Does news see outbreaks before official sources? | Prospective pairs on the knowledge-time clock | 1 pair | 302 events | Too early |
| E3 | Which inputs move the index? | First-order indices | section 8 | n/a | Descriptive |
| E4 | Does the method do what it specifies? | Properties passed | 8 of 8 | one date | Pass |

(Sources: E13.json; E10.json; E1.json; E2.json; E6.json; E5.json; E3.json; E4.json.)

**E13 in full** (E13.json, registered and run at commit `6f0f03b`, 2026-12-10). Hold-out rows 716 (27 pathogens,
393 positive for `continue`, 266 for `spread`); training rows 1,379 from 2009-04 on.

| Outcome | Model | Brier | Log loss | Skill vs base | Reliability | Resolution | Uncertainty |
|---|---|---|---|---|---|---|---|
| continue | model | 0.1711 | 0.508 | 0.31 | 0.0045 | 0.0806 | 0.2476 |
| continue | count-only | 0.2058 | 0.5955 | 0.17 | 0.0039 | 0.0456 | 0.2476 |
| continue | base rate | 0.2478 | 0.6888 | 0.0 | 0.0002 | 0.0 | 0.2476 |
| spread | model | 0.2098 | 0.6055 | 0.105 | 0.0058 | 0.0293 | 0.2335 |
| spread | count-only | 0.2265 | 0.6445 | 0.034 | 0.0035 | 0.0117 | 0.2335 |
| spread | base rate | 0.2345 | 0.6619 | 0.0 | 0.001 | 0.0 | 0.2335 |

Primary: Δ = +0.0347 [0.0209, 0.0538], pass; stored verdict "the model beats counting reports in the hold-out".
Secondary (`spread`, no pass mark): Δ = +0.0167 [0.0042, 0.0300]. AUCs are in the result file. E13 is a backcast:
the model is fitted on later years and predicts earlier ones, so it tests transfer across eras, not real-time
forecasting. The specification was developed while 1997–2007 rows were in the training data of the development
backtests, though never scored.

**Negative results, stated plainly.**
- The fitted outbreak trend forecasts worse than persistence (E1). Growth readings are descriptive.
- The outbreak score ranks pre-PHEIC weeks no better than counting WHO reports, on 8 events, in a
  period that shaped later design changes (E2). Severity priors add nothing to the ranking: current minus flat
  priors [−0.005, 0.008].
- The score's rank agreement with WHO's risk grades is not distinguishable from zero (E6). Mean blind risk by WHO
  grade is 30.1, 20.6, 26.4 and 66.3 from low to very high, so only the top grade separates.
- The escalation model does not beat counting reports on `spread` in the rolling backtest: −0.002 [−0.0134,
  0.0114] (E10). It did on the hold-out (E13, secondary).
- There is no evidence yet that news sees outbreaks first: 1 prospective pair, official first (E5).
- E4's knowledge-time replay recomputes each stored reading of this method version from the items first seen by
  the reading's time, in the text recorded by then, and fails on any difference. It cannot yet test readings older
  than the method version or classifier rules applied to text fetched before 2026-12-10.

**Not yet done.** A double-coded audit of at least 200 reports for pathogen, country, region and counts, LLM
extraction included; an independent outbreak list (not WHO's) for a false-negative audit; human rater agreement
on the axes (E7 protocol in EVALS.md); a screening challenge set held and scored by an independent party (E8).

The post-hoc change ledger is in EVALS.md.

## 10. Limitations

- **Construct.** The index is a judgment-based value index. It has no external criterion, and the catastrophic
  events behind the deliberate and accidental domains are too rare to validate against. Its levels should not be
  read as an alert scale.
- **Judgment inputs.** Priors, structural values, weights and uncertainty ranges are the authors' judgments, not
  elicited from outside experts. Two judgment-based domains carry 60% of the weight, which is why the reading
  without them is reported beside the index as a co-primary reading.
- **Selection.** WHO DON is the only count source and the outcome of E2, E6, E10 and E13. It reports the events
  WHO chooses to publish, skewed toward events of international concern and toward states with reporting capacity.
  Silence from low-capacity regions is not evidence of quiet; we apply no correction.
- **Language and media.** Most sources are English. HealthMap and news hold most items; report volume measures
  attention as well as epidemiology (Lazer et al. 2014).
- **Definitions.** Cases mix confirmed, probable and suspected. Threads merge distinct outbreaks of one pathogen
  within a region and do not split species or clades.
- **Measurement error.** Classifier, parser and LLM-extraction error rates are unmeasured.
- **Reconstruction.** Live collection began 2026-12-08. History before that is reconstructed from what sources
  still serve, and today's priors and rules are applied to past dates. Hindcasts (E2, E6) carry hindsight.
- **Post-hoc changes.** Several design changes followed eval results on the same data (EVALS.md ledger).
- **Conflict of interest.** See section 12.

## 11. Reproducibility

**The implementation is not public.** We publish the method in enough detail to reimplement it, not the code that
runs it. Appendix A is the formal specification; where it and the prose above differ, the appendix governs.

**What we publish.**

- The methods (this document) and the formal specification (Appendix A), with the source rules
  ([docs/spec/sources.md](docs/spec/sources.md)), the classification dictionaries
  ([docs/spec/keywords.md](docs/spec/keywords.md)) and the gazetteer ([docs/spec/gazetteer.md](docs/spec/gazetteer.md)).
- The settings: every judgment file in `assessment/` (severity priors, structural and engineered values, scheduled
  changes and their gating events, generation intervals, uncertainty ranges, forecasts, countermeasure facts).
- The source registry ([docs/source-registry.md](docs/source-registry.md)): every source with its class,
  organisation, public-health-authority flag, URL, access method, cadence, first collection date and item count.
- The results: every eval result in `evals/results/`, and `evals/numbers.json`, which collects every number this
  document and EVALS.md quote from a stored reading or a result file.
- The pre-registration of E13 (`evals/prereg/E13-holdout.md`) and the verbatim prompts of the three LLM jobs
  (`evals/claude_jobs/`).

**What a reimplementation needs.** Every source is public, free and listed in the registry, and the WHO Disease
Outbreak News archive is served by WHO's public API. A reimplementation collects its own items with the rules of
Appendix A.1 and `docs/spec/sources.md`, classifies them with A.2, and computes everything else from them and the
published settings. We do not redistribute the items we collected: most are third-party text, and social and
Telegram posts are by identifiable accounts. So the WHO-archive evals (E1, E2, E6, E10, E13) can be rerun from WHO's
API, while a reading of a past date, E3, E4, E5 and the method bridge depend on the items as we collected them,
including which items a source still served on each day. Those can be matched in method, not number for number. The method bridge is the exception: all its rows but the
last need the earlier method versions, which we do not publish (Appendix A.12).

**How our own numbers are fixed.**

- **Method version.** A semantic version (0.3.0), bumped on any change to a scoring path, a constant or a judgment
  value that a computation reads. Comments and rationale strings in the judgment files change their sha256, which
  every stamp records, and not the version.
- **Provenance.** Every stored reading, prediction and eval result records the method version, the code commit, a
  flag for uncommitted changes and the sha256 of every `assessment/*.toml`. Eval results also record fingerprints of
  the live items and of the archive. A result is not written from a tree with uncommitted changes. E13's result was
  written before results recorded provenance; `evals/results/E13.provenance.json` adds it (registered and run
  commit, the judgment files' sha256 at that commit, the archive's sha256) and leaves E13.json unchanged.
- **Frozen data.** Each eval run first freezes a copy of the live database and reads only that copy; every result
  records the copy's sha256 (`provenance.live.snapshot`). The method bridge reads its own frozen copy
  (`bridge-2026-12-10`).
- **Append-only storage.** Readings and forecasts are appended, never replaced; the first logged forecast is the
  one scored. The version log keeps every version of every item.
- **Archive.** The WHO DON archive file has sha256 `5c1e41de…d51ffa` (section 2) and is opened read-only.
- **Once-only run.** E13 was run once, at its registered commit, and its result is never overwritten.
- **Not yet available.** No public data deposit or DOI. The WHO DON archive and derived tables can be deposited;
  HealthMap, social and Telegram items can be shared only as identifiers and fetch times.

## 12. Ethics, data protection and dual use

**Human subjects.** The study uses published documents and public posts. It involves no human subjects, no
interaction with individuals and no private data. No ethics board review was sought.

**Data protection.** Social posts (Bluesky, Mastodon) are public posts by identifiable people. We store the first
line of the text, up to 200 characters, the link, the time and the author handle; posts are shown and never scored, mapped or used
to form events. The Global.health line list is stored only as totals by country, case status and outcome. We
have not yet done a formal data-protection assessment of the social collection, and we collect only through
public interfaces under each platform's terms.

**State-media claims.** Posts from state channels on Telegram are collected only by keyword search for
biological-weapons allegations. They are classified as claims (allegation, BWC diplomacy, denial or rebuttal,
other), each with one neutral English sentence that attributes the claim to its source. They are reported as
counts by month, never stated as fact, never restated in technical detail, and never scored into the index. A
thread supported only by Telegram sits at confidence 0.1.

**Dual use and information hazards.** The method uses only governance, capability-diffusion and public-health
indicators. It does not rank agents by ease of misuse. It does not model acquisition, production, enhancement or
delivery, and it holds no sequences. The guard stores no body text from research or news items. Screening
performance is evaluated only in aggregate: the planned challenge set (E8) is held and scored by an independent
party, and only aggregate miss and false-positive rates are reported. We follow the view that published
biosecurity analysis carries its own information hazards (Lewis et al. 2019).

**Conflict of interest.** Synthyra sells DNA synthesis screening. The screening indicators concern the problem
the company's product addresses. The screening bar (an independent test against AI-redesigned designs) was set by
the company. For that reason the share of synthesis below the bar and the share not caught are reported only as
ranges under three stated assumptions, with no headline value. Factor L uses the 50% assumption as an input
(section 5.6). Screening telemetry, if added, enters only as aggregates from at least five providers and at least
10,000 orders per figure, with no single provider above half (enforced on import).

**Use of AI.** An AI agent wrote most of the code and drafted the judgment files and this text under the authors'
direction. Three data-processing jobs used an LLM (section 4). The authors are responsible for every value.

## Appendix A. Formal specification (method 0.3.0)

This appendix states every rule, formula and constant the monitor uses, so that the index, its interval and every
evaluation can be rebuilt without our implementation. Three files under `docs/spec/` hold the long lists:
[sources.md](docs/spec/sources.md) (how each of the 77 sources is read and filtered),
[keywords.md](docs/spec/keywords.md) (the pathogen and topic dictionaries and the other classification patterns)
and [gazetteer.md](docs/spec/gazetteer.md) (233 countries and territories, region names and weak place signals).
The judgment values are in `assessment/*.toml`.

### A.0 Conventions

- A date is an ISO calendar date. An item's publication date *p* is the date the source gives, without the time of
  day. Its knowledge time is `first_seen`, the UTC time we first stored it.
- The reading date *t* is the calendar date (local time of the collecting machine, US Eastern time for every stored reading) of the daily run, which starts
  after 06:30. A window "the last *k* days" is the closed interval [*t* − *k*, *t*] on publication dates.
- A reading for *t* uses every stored item; the windows below select from them. Items are read newest first: by
  publication date descending, then `first_seen` descending. This order fixes the creation order of outbreak threads
  (A.4), which matters only for exact Monte Carlo draws and for E6's choice between threads with the same id. A replay of a stored reading uses
  the items with `first_seen` at or before the reading's computation time, each in the latest version recorded by
  then.
- clamp(*x*) = min(10, max(0, *x*)). log is the natural logarithm unless a base is written.
- Rounding: thread axes S, C and I are clamped and then rounded to one decimal; thread confidence to two decimals;
  domain scores to one decimal before they enter the index; the index to one decimal. Rounding is to nearest, ties to
  even, on the binary value.

### A.1 Items and ingest

An item has a source, title *T*, link, publication date, summary *U*, category, region, tags and signals. Its
identifier is the first 16 hexadecimal characters of the SHA-1 of the link with surrounding white space removed. At
each fetch, for each source:

1. Parse the response into items. Each source's parse-time relevance filter, search terms and signals are in
   `docs/spec/sources.md`.
2. Drop items with no publication date, and items published before (fetch date − the source's maximum age). The
   maximum age runs from 30 days (social posts) to 3,650 days (funding and legislative feeds); each source's value is
   in `docs/spec/sources.md`.
3. Classify on the raw title and summary (A.2).
4. Apply the content guard (section 4), then store. One row per identifier: a later fetch overwrites the stored
   fields and adds a version record when the title, summary, date, tags or signals changed.

Classification sees the raw summary; storage keeps only the guarded text. A reimplementation must therefore classify
at collection time.

### A.2 Classification

The patterns are in `docs/spec/keywords.md`; place names are in `docs/spec/gazetteer.md`.

**Tags.** Let *X* = *T* + ". " + *U*.

1. Topic tags: every topic whose pattern matches *X*, in dictionary order. Pathogen tags `pathogen:<tag>`: every
   pathogen whose pattern matches *X*, in dictionary order. If both `avian-influenza` and `influenza` match, drop
   `influenza`. If `covid` matches together with `mers` or `sars` and *X* does not match the COVID-strict pattern,
   drop `covid`.
2. Title priority. Let *P*_T be the pathogens step 1 finds in *T* alone. If *P*_T is not empty and *T* does not match
   the round-up pattern, keep only the pathogen tags in *P*_T.
3. Dates. If *p* is before 2019-12-01 and the item has `covid`: drop `covid`, and if neither `sars` nor `mers` is
   tagged and *p* is on or after 2012-06-01, add `mers` ("novel coronavirus" in 2012 and 2013 was MERS). Items
   without `covid` are not touched.
4. Add `novel-agent` if *T* matches the novel-agent pattern. If *T* matches the unknown-cause pattern and no pathogen
   tag remains, add `pathogen:unknown`.
5. Feed labels (HealthMap only; *U* is "label. place." from the feed's disease label and place). If *T* matches the
   animal-or-plant pattern, or *P*_T is empty and the label matches that pattern or is on the off-topic label list:
   keep only pathogen tags in *P*_T that are on the zoonotic list, and add `animal-health` if no pathogen tag remains.
   Otherwise, if *P*_T is empty and the item has pathogen tags: drop them all if *T* matches the untracked-disease
   pattern, or *T* looks English and is not cut off; else keep them and add `feed-label`. *T* looks English when it
   has no character outside U+0000 to U+024F and U+2010 to U+206F, and either has fewer than four words or at least
   8% of its words are English function words (a word is a run of Latin letters or apostrophes).
6. Items whose parser sets the animal-report flag get `animal-health`: WOAH animal reports, the animal-health
   Telegram channels and the animal-outbreak social accounts listed in `docs/spec/sources.md`. Bluesky and Mastodon
   posts get `social`.

The classifier also adds a display-only tag, `controlled-agent`, which no computation in this method reads.

For WHO DON reports, *U* is the raw Summary field (else Overview) as the API gives it, HTML included; HTML is
stripped only for the signal parser below and before storage.

"The first pathogen tag" of an item, used for events (A.3), is the first in this order.

**Region.** For a text, find every place name of the three tiers. The best region is taken from the lowest tier
that has any match: the region with the most matches in that tier (each occurrence counts, so a name named twice
counts twice), ties to the region whose first match is earliest in the text.
For an item with a feed place (HealthMap, WOAH): the best region of *T*, else of the place, else the general rule.
General rule: the best region of *T*, else of *U*, else the source's default region (`docs/spec/sources.md`).
Some parsers set the region themselves (stated in `docs/spec/sources.md`); then it is kept.

**Countries.** The canonical names of the tier-1 matches, excluding matches whose matched text is in capitals only
or three characters or fewer (so "USA" or "DPRK" in a text gives a region but no country, while "United Arab
Emirates" gives the country UAE) and the UK's constituent countries, with the Congo rule of the gazetteer. They are read from *T*
alone when the item has a feed place and *T* names a region, else from *T* + ". " + *U* + ". " + place. An empty
list is not stored.

**Global fallback.** Before each daily reading, every item filed under Global is re-resolved: the best region of its
title, else its stored summary, else its feed place. If that gives a region other than Global, the item moves there,
and its countries are set from the same text when it has none.

**Category.** The first rule that applies, with *c*₀ the source's default category:

1. *c*₀ is funding or research: *c*₀.
2. The source is a newsroom (list in `docs/spec/keywords.md`), Africa CDC or PAHO, and the item has no pathogen tag:
   policy.
3. The source is WHO News or GOV.UK, the item has a pathogen tag, and it has neither `pandemic-preparedness` nor
   `biosecurity-policy`: outbreak.
4. A newsroom with *c*₀ = outbreak whose title matches the guidance pattern: policy.
5. A newsroom with *c*₀ = outbreak whose title does not match the event-headline pattern: policy.
6. The item has `lab-biosafety`: lab-incident if the source is CIDRAP or GDELT; policy if GOV.UK or Federal Register.
7. The item has `ai-bio` and one of `biosecurity-policy`, `synthesis-screening`, `dual-use-research`: ai-bio.
8. *c*₀ = outbreak and the item has one of `synthesis-screening`, `export-control`, `select-agent`,
   `dual-use-research`: policy.
9. Otherwise *c*₀.

A category set by the parser (stated in `docs/spec/sources.md`; WHO DON reports are always outbreak) is kept.

**WHO DON signals.** The text is the HTML-stripped join of the report's Summary, Overview, Assessment and
Epidemiology fields.

- Cases: the largest number matched by the count-before-"cases" pattern (digits, optionally grouped in threes by a
  comma or space, followed by up to three words and "cases"). A four-digit number from 1900 to 2099 written without a
  separator is skipped when the 14 characters before it end with a year-context word. Matches are found left to
  right without overlap (a standard regular-expression scan); a skipped match is discarded whole and scanning resumes
  after it, so a count inside it ("in 2024 120 cases") is not read. Zero means no count.
- Deaths: the same with "deaths" and up to two words.
- Risk grade: the text is split into sentences after "." or ";". In each sentence containing "risk", every scoped
  match gives (level, scope); the scope becomes "regional" if it contains "regional", else its lower-case form. A
  sentence with no scoped match is tried with the unscoped pattern; its scope is the captured word or "overall". Per
  scope the highest level is kept (low < moderate < high < very high).
- PHEIC: the text names a public health emergency of international concern.

The risk grade is never scored. It is used only in E6.

### A.3 Events

One row per (item, country) for every item that has a pathogen tag and a publication date and is neither
`animal-health` nor `social`, all categories included. The row's pathogen is the item's first pathogen tag; its
countries are the stored countries, else the countries the A.2 country rule finds in the stored title and summary.
An item with no country gives no row. Rows are sorted by
publication date and grouped by (pathogen, country). Within a group a new event starts when a report is more than 60
days after the previous report in the group. A report is official when its source class is `who` or `official`.

### A.4 Outbreak threads

Constants: window *W* = 60 days, recent period *R* = 14 days, "occurring now" cutoff 21 days.

**Grouping.** Eligible items have category outbreak or lab-incident, *p* in [*t* − 60, *t*], at least one pathogen
tag, and neither `animal-health` nor `social` (Telegram items are eligible). An item with *n* pathogen tags joins
*n* groups with weight 1/*n*. A group is keyed (pathogen, region, category).

**Fold.** For each (pathogen, category), with volumes *V* = sum of weights taken before any merge: the dominant group
has the largest volume, ties to the alphabetically last region. Every other group with *V* < 0.25 · *V*_dom and no
item from a `who` or `official` source is merged into the dominant group, and its region is recorded as a merged
region. Thread id: pathogen:region (an outbreak and a lab-incident thread of one pathogen and region share the id;
they are still separate threads). Threads are created in the order in which their group key first appears when the
items are read in the A.0 order; a merged group's thread keeps the dominant group's place.

**Count series.** For pathogen *q* and region *r*, the WHO DON reports with exactly one pathogen tag, *q*, region *r*
and a case count, over the whole history and any category.

For each thread, with items *M*, weights *w* and own region *r*:

**Severity.** S = the prior of the pathogen in `assessment/priors.toml`, or 3.0 if it has none. If any item in *M* has
`novel-agent` and S < 6.5, then S = 6.5.

**Scale.** Let *M*₁ be the items of *M* with exactly one pathogen tag.

- Deaths *D* = the largest deaths signal in *M*₁ (0 if none).
- Cases *K*: 0 if *M*₁ is empty. Otherwise, from the count series of (pathogen, *r*): the largest count among
  reports published in [*t* − 60, *t*]; if there is none, *K* = 0; else subtract the count of the latest report
  published before *t* − 365 (0 if none) and floor at 0.
- Magnitude = min(6, 6 · log₁₀(*K* + 1) / log₁₀(10,000)) if *K* > 0, else min(3, 0.8 · log₂(*V* + 1)) with *V* the
  sum of weights in *M* after the fold.
- Countries = min(3, 1.2 · log₂(*N* + 1)), *N* the number of distinct countries over *M*.
- PHEIC = 1 if any item in *M* has the PHEIC signal, else 0.
- Deaths term = 0 if *K* > 0; else 1.0 if *D* ≥ 1,000, 0.5 if *D* ≥ 100, else 0.
- Expansion. Over *M*, split items into recent (*p* ≥ *t* − 14) and before (*p* < *t* − 14). New countries =
  countries in recent items not in before items, or none if before items name no country; new places likewise for
  the feed place field. Expansion = min(3, min(2, 0.7 · new countries) + min(1, 0.25 · new places) + 0.5 if the
  thread has a merged region other than Global), rounded to two decimals.
- C = clamp(magnitude + countries + PHEIC + deaths term + expansion).

**Imminence.**

- Status = 7 if *t* minus the latest publication date in *M* is at most 21 days, else 4.
- Baseline sources: the sources whose earliest published item, among all stored items, is on or before *t* − 53
  days. Others are in cold start and do not count toward the rate.
- *n*_recent = sum of weights of baseline-source items in *M* with *p* ≥ *t* − 14; *n*_prior = the same with
  *p* < *t* − 14.
- ρ = (*n*_recent / 14) / max(*n*_prior / 46, 1/60).
- Reporting trend: +3 if ρ > 2; else +1.5 if ρ > 1.2; else −3 if ρ < 0.5 and *n*_prior ≥ 3; else 0.
- Growth trend, for outbreak-category threads with a growth estimate *r* (A.5): +3 if *r* > ln 2 / 60; 0 if
  *r* > −ln 2 / 60; −3 otherwise.
- Trend = the larger of the two. I = clamp(status + trend).

The seven components (magnitude, countries, PHEIC, deaths term, expansion, status, trend) are kept for the interval
(A.9) as computed: unrounded, except expansion, which is the two-decimal value above.

**Confidence.** Over the items of *M*:

- authorities = the set of organisations of items whose source is a public-health authority (class `who` or
  `official` and marked "yes" in the registry's "Health authority" column). WHO DON, WHO News, the four WHO regional
  office channels and PAHO are one organisation, WHO; CDC MMWR is US CDC; every other source is its own organisation;
- counts = some WHO DON item has a case count;
- curated = the set of `curated`-class sources (distinct sources count as independent; no further test is made);
- media = the set of sources that are not health authorities, not curated and not Telegram (official channels that
  do not confirm outbreaks fall here).

| Confidence | First condition that holds |
|---|---|
| 0.85 | at least 2 authorities and counts |
| 0.7 | (at least 1 authority, counts and at least 1 curated source) or at least 2 authorities |
| 0.5 | at least 1 authority or at least 2 curated sources |
| 0.3 | at least 1 curated source or at least 1 media source |
| 0.1 | otherwise (Telegram only) |

**Domain.** Outbreak category: natural. Lab-incident category: accidental.

### A.5 Growth rate and implied R

For an outbreak thread, take the count series of (pathogen, own region) with *p* in [*t* − 120, *t*] and a positive
count, sorted by date. Clean it in order: drop a point whose count is below the last kept count; if a point is fewer
than 3 days after the last kept point, replace the last kept point by (this date, the larger count). An estimate needs
at least 4 points, at least 14 days from first to last, a last count of at least 20, and at least 3 intervals.

For interval *j* between successive points: new cases *y*ⱼ, length Δⱼ days, midpoint *x*ⱼ in days from the first
point. Fit log E[*y*ⱼ] = log Δⱼ + *a* + *r* *x*ⱼ by iteratively reweighted least squares, starting from
*a* = log(Σ*y* / ΣΔ), *r* = 0, with weights μⱼ (floored at 10⁻¹⁰), working response *a* + *r* *x*ⱼ + (*y*ⱼ − μⱼ)/μⱼ
and the linear predictor capped at 50 inside the exponential. Converged when *a* and *r* both change by less than
10⁻⁹; no estimate if there are no new cases in the series, if convergence takes more than 50 iterations, if the weighted design is singular, or if |*r*| > 1.
With μ at the fit and *n* intervals: Var(*r*) = Σμ / (Σμ · Σμ*x*² − (Σμ*x*)²); dispersion φ = max(1, Σ(*y* − μ)²/μ /
(*n* − 2)); SE = √(φ · Var(*r*)); 95% interval *r* ± *t*₀.₉₇₅,ₙ₋₂ · SE, with *t* quantiles to two decimals
(12.71, 4.30, 3.18, 2.78, 2.57, 2.45, 2.36, 2.31, 2.26, 2.23 for 1 to 10 df; the usual two-decimal values to 30 df;
2.0 above 30).

Implied R = (1 + *r*θ)^*k* with *k* = (*m*/*s*)² and θ = *s*²/*m*, from the mean *m* and sd *s* in
`assessment/epi_params.toml`; undefined when 1 + *r*θ ≤ 0; computed only for pathogens listed there; no interval
below 3 df. R is displayed and never scored.

### A.6 Structural threads

Each thread in `assessment/structural.toml` without `superseded_by` (in 0.3.0: lab expansion and state programs)
enters with its S, C, I, confidence and domain as written. If it names a `dynamic_topic`: *a* = number of stored items
of any source and category with that topic tag and *p* in [*t* − 90, *t*]; *b* = the same with *p* in
[*t* − 180, *t* − 90). I becomes clamp(I + 1) if *a* > 1.5 · max(*b*, 2), clamp(I − 1) if *a* < 0.5 · *b*, else
unchanged. The superseded threads are used only if the engineered sub-index cannot be computed.

### A.7 Engineered sub-index

**Indicator values** *v* (indicators in `assessment/engineered.toml`):

- public: the stated value; a schedule entry with a gate replaces it once its gating event in
  `assessment/events.toml` has an `occurred` date on or before *t*, whatever the entry's own date; an entry without a
  gate applies from its date; entries are applied in date order;
- dynamic: the number of stored items with *p* in [*t* − `days`, *t*] that carry every tag in `tags_all`, at least one
  tag in `tags_any`, come from a source in `sources` and have a category in `categories` (each condition only when
  given). With `exclude_hoax`, items with the hoax flag or "hoax" in the title are skipped. With `distinct_cases`, items
  are counted once per case key: the lower-case title cut before the first of the words sentenced, plead, pleads,
  charged, convicted, indicted, arrested, guilty; letters and spaces only; trimmed; first 40 characters. With
  `min_history_days` or `min_items`: among all stored items matching `tags_any` and `sources` (any date), if the days
  from the earliest publication date to *t* are fewer than `min_history_days` or the items fewer than `min_items`, the value is missing;
- telemetry: the latest imported aggregate; missing while none is imported (none is);
- derived (`below_tested_bar`): *u* + (1 − *u*)(1 − τ), with *u* the unscreened share and τ the tested-tool share.

Normalised value *z* = min(1, max(0, (*v* − low)/(high − low))), rounded to three decimals; missing when *v* is.

**Factors.** For F in D, A, XI, XU, L: the weighted mean of *z* over the factor's indicators with role "score" and a
value, rounded to three decimals; missing if none has a value. A missing factor is 0.5 wherever it is used.

**Measured share** *m* = (weight of role-"score" indicators with a value and grade documented, counted or telemetry)
/ (weight of all role-"score" indicators), rounded to two decimals.

**Paths** = 100 · Π max(0.05, F)^*e*, exponents in section 5.6, rounded to one decimal. Screening scenarios: below-bar
share *b*ₖ = *u* + (1 − *u*)*k* and share not caught *b*ₖ + (1 − *b*ₖ)μ for *k* = 0, 0.5, 1, with μ the published
miss rate.

**Threads.** Deliberate: I = 10 · max(0.05, XI)^0.4 · max(0.05, L)^0.6; S and C from `[severity]` and `[scale]`;
confidence = round(0.2 + 0.6*m*, 2); domain deliberate. Inadvertent: I = 10 · max(0.05, XU)^0.5 · max(0.05, L)^0.5;
domain accidental. I is rounded to one decimal. If the thread's actor factor (XI or XU) is missing, I = min(I, 4.0)
and confidence = min(confidence, 0.30).

### A.8 Aggregation and levels

Thread risk R = 100 · (S/10)^0.4 · (C/10)^0.3 · (I/10)^0.3 (0 if any axis is 0). For each domain, with R₁ ≥ R₂ ≥ R₃
its three largest risks (missing ones count 0): domain = (R₁ + 0.5R₂ + 0.25R₃)/1.75, rounded to one decimal; a domain
with no thread scores 0. Raw index = 0.4 · natural + 0.2 · accidental + 0.4 · deliberate. Mitigation is not applied
(if it were: raw × (1 − 0.25 · *p*/10)). Index = min(100, max(0, raw + adjustment)), the adjustment bounded to ±10.
Level: 5 if index ≥ 80, 4 if ≥ 60, 3 if ≥ 40, 2 if ≥ 20, else 1. The reading without the judgment-only domains is
min(100, max(0, natural + adjustment)).

### A.9 Monte Carlo interval

Inputs: the reading's threads in descending order of point risk (ties keep creation order: outbreak threads, then
structural, then engineered), each with S, C, I, confidence, kind, pathogen and, for outbreak threads, the seven
unrounded components. Ranges are in `assessment/uncertainty.toml`.

**One draw**, sampled in this order:

1. priors: for each distinct pathogen of the outbreak threads, in alphabetical order, δ_q ~ U(−1, 1); then one shared
   δ ~ U(−0.5, 0.5);
2. axis weights ~ Dirichlet(30 · (0.4, 0.3, 0.3)), drawn as three Gamma(30 · *w*, 1) variables divided by their sum;
3. domain weights ~ Dirichlet(30 · (0.4, 0.2, 0.4)) in the order natural, accidental, deliberate, drawn the same way;
4. constants: seven multipliers ~ U(0.75, 1.25), in the order magnitude, countries, PHEIC, deaths term, expansion,
   status, trend;
5. structural: for each structural or engineered thread in thread order, three shifts ~ U(−1.5, 1.5) for S, C, I;
6. decay: *d* ~ U(0.25, 0.75);
7. confidence: for each thread in thread order, three standard normals *z*_S, *z*_C, *z*_I.

**Axes in a draw.** Outbreak thread: S' = S + δ_q + δ; C' = C + Σ(*k*ⱼ − 1) · componentⱼ over the five Scale
components; I' = I + Σ(*k*ⱼ − 1) · componentⱼ over status and trend. Structural and engineered thread: each axis plus
its shift. Every thread then adds 3.0 · (1 − confidence) · *z* to each axis, and each axis is clamped to [0, 10]. S, C
and I here are the published (clamped, rounded) axes.

**Index in a draw.** Risks with the drawn axis weights; each domain = (R₁ + *d*R₂ + *d*²R₃)/(1 + *d* + *d*²) over its
top three (no rounding); index = Σ drawn weight × domain, then mitigation and adjustment as in A.8. The reading
without the judgment-only domains restricts the domain weights to natural and renormalises, so it is the natural
domain in each draw.

**Summary.** 2,000 draws. p05, p50 and p95 are linear-interpolation quantiles of the sorted draws (position
(*n* − 1)·*q*); the sd is the population standard deviation; each level's probability is the share of draws in it, with each draw's level taken from its unrounded index.

**Generator.** Seed 20261210, a fresh generator for each interval (the full reading and the reading without the
judgment-only domains each start from the seed). We use the Mersenne Twister generator of the Python standard
library (`random.Random`, with its `uniform`, `gammavariate` and `gauss` methods). Matching our published decimals
exactly needs that generator and the draw order above; any other generator gives the same distributions and differs
only by Monte Carlo error.

Every bootstrap below uses the same generator. A cluster resample draws one cluster at a time with `choice` from
the sorted cluster list, as many times as there are clusters; a row resample (E3) draws row indices with
`randrange`. Each resample pools the rows of the drawn clusters, a cluster drawn twice counting twice.

### A.10 Sensitivity analysis (E3)

E3 computes the threads once for the run date from the frozen data. The base index is recomputed by the A.9 draw
function at the central values (no shifts, no noise, *d* = 0.5, central weights), without rounding the domains.

**Variance indices.** A generator seeded 20261211 draws matrix A (8,000 draws), then matrix B (8,000 draws).
A_B^(i) is A with group *i* taken from the same row of B. With *f* the index: *V* = population variance of the 16,000
values *f*(A) and *f*(B), *f*₀ their mean. First order Sᵢ = mean over rows of (*f*(B) − *f*₀)(*f*(A_B^(i)) − *f*(A)) / *V*.
Total order STᵢ = mean of (*f*(A) − *f*(A_B^(i)))² / (2*V*). Bootstrap: 300 replicates, each one resample of the *n* row indices (drawn with `randrange(n)`) shared by all
seven groups, with replacement, by a generator seeded 17, *V* and *f*₀ recomputed in each; 95% interval from the 2.5% and 97.5%
linear-interpolation quantiles.

**Structural alternatives** (point values): each domain divided by the sum of the decay weights of the threads
present (1, 1.5 or 1.75); the top thread only per domain; domain weights 1/3 each; mitigation subtracted
(raw × (1 − 0.25 · 4.5/10), domains rounded). The first three use the thread risks of the reading, with domains
not rounded and no clamp; all four add the setting adjustment, and the index is rounded to one decimal at the end.

**Scenarios.** The whole reading recomputed from the items with one change: thread window 45 or 90 days (the prior
period of the rate becomes *W* − *R*, the rate floor 1/*W*, the cold-start edge *t* − (*W* − 7), and expansion uses *W*; the
case-count window in Scale stays 60 days); recent period 7 or 21 days (the rate and the expansion split both use it); "occurring now" 14 or 30 days;
outbreak-thread confidence rungs (0.7, 0.55, 0.35, 0.2, 0.05) or (0.95, 0.85, 0.65, 0.45, 0.2), structural and
engineered confidences unchanged; every item's region set to Global (applied to the items after the stored Global re-resolution of A.2, which
is not rerun inside a scenario); every item's region
set to its first stored country (alphabetical) where it has one; tested-tool share 1 or 0 (0% or 100% of screened
volume below the bar); `sd_at_zero` 1.5 or 4.5. Each scenario reports its index and the A.9 interval; the central run
and the two `sd_at_zero` runs also report first-order indices with 2,000 base draws, generator seeded 20261211,
and no bootstrap.

### A.11 Escalation model

**Reports.** Every WHO Disease Outbreak News report: the full public archive (WHO's Disease Outbreak News API, English, ordered by publication time ascending, 100
records per request, skipping 0, 100, 200, ... until a request returns none)
plus reports collected live, de-duplicated by link, each classified with A.2. A report contributes one record per
pathogen tag, with its date and its set of stored countries.

**Rows.** Prediction dates *d* = start + 30*k* (*k* = 0, 1, ...) up to the end date. For each date and pathogen *q*,
with age *a* = *d* − report date over reports dated on or before *d*: the pathogen is active if its latest report has
*a* ≤ 90. Features of an active pathogen:

| Feature | Definition |
|---|---|
| n30, n90, n365 | ln(1 + number of reports with *a* < 30, < 90, < 365) |
| countries90 | ln(1 + number of distinct countries named in reports with *a* < 90) |
| new_country30 | 1 if reports with *a* < 30 name a country absent from reports with 30 ≤ *a* < 395, else 0 |
| days_since | *a* of the latest report / 90 |
| history | ln(1 + number of reports with *a* ≥ 0) |
| severity | the severity prior / 10, or 0.5 when the pathogen has no prior |

Outcomes: `continue` = 1 if a report on *q* is dated in (*d*, *d* + 90]; `spread` = 1 if such a report names a
country not named in reports on *q* dated in (*d* − 365, *d*].

**Fit.** Standardise each feature by its training mean and population standard deviation (floored at 10⁻⁹).
Minimise Σᵢ −[*y*ᵢ log *p*ᵢ + (1 − *y*ᵢ) log(1 − *p*ᵢ)] + ½ λ Σⱼ βⱼ² with λ = 1 and the intercept not penalised, by
Newton's method from zero, at most 25 steps, stopping when every step component is below 10⁻⁶; the linear predictor
is clipped to ±30 inside the logistic. Count-only model: the same fit on n90 alone. Base rate: the training mean of
the outcome.

**Scores.** Brier = mean (*p* − *y*)². Log loss with *p* and 1 − *p* floored at 10⁻⁶. AUC = probability that a
positive scores above a negative, ties counted half. Skill = 1 − Brier / Brier(base rate).

**Paired cluster bootstrap** (E10, E13, supplement): per row *δ* = (*p*_other − *y*)² − (*p*_model − *y*)²; point =
mean *δ*. Each of 2,000 replicates draws as many pathogens as there are, with replacement, from the alphabetically
sorted list, pools their rows and takes the mean; generator seeded 20261210, fresh for each comparison. The interval is
the 51st and 1,950th of the sorted replicates.

**Live forecasts.** Each day the model is fitted on all rows from 1997-01-01 to 90 days before the earlier of today and
the latest report, every active pathogen is forecast at today, and each forecast is logged once; the first logged
forecast is scored after 90 days.

### A.12 Evaluations

**E10, rolling origin.** Rows from 1997-01-01 to 90 days before the latest report. For each year *Y* ≥ 2008 with rows:
train on rows with *d* before 1 January *Y* minus 90 days (skip the year if fewer than 50), predict the rows of *Y*.
Calibration: forecasts sorted and cut into chunks of ⌊*N*/5⌋, the remainder forming a last chunk.

**E13, hold-out** (as registered). The severity values in `assessment/priors.toml` at the registering commit are
the published ones; only rationale and attribution strings in the file have changed since, which is why its sha256
differs. Test rows: dates 1997-01-01 + 30*k* up to 2007-12-31. Training rows: dates
2009-04-01 + 30*k* up to 90 days before the latest report. Murphy decomposition in ten bins [*b*/10, (*b* + 1)/10),
the last including 1: reliability = Σ *n*ₖ(*p̄*ₖ − *ō*ₖ)²/*N*, resolution = Σ *n*ₖ(*ō*ₖ − *ō*)²/*N*, uncertainty =
*ō*(1 − *ō*).

**E13 supplement.** Hessian standard errors: √diag(*H*⁻¹), *H* = Σ *p*(1 − *p*) *z zᵀ* + λ on the non-intercept
diagonal, at the fit. Bootstrap standard errors: 200 refits on pathogen-cluster resamples of the training rows
(generator seeded 20261210, fresh for each outcome; 200 resamples are drawn and one with a single outcome class
is skipped, so fewer than 200 fits can remain), sample sd. Penalty check at λ = 0.1, 1, 10.
Ablations: the model refitted without severity, or without history, against the full model by the paired cluster
bootstrap. Recency baselines: models on {days_since} and on {n30, days_since}. Reliability: the ten bins above.

**E1, one-step forecasts.** Data: the WHO DON archive. Episodes: reports with exactly one pathogen tag and a positive
case count, grouped by (pathogen, region), in date order; a new episode starts when a report is more than 120 days
after the previous one or its count is below half the episode's largest count so far; episodes with fewer than 5
reports (before cleaning) are dropped. For each episode, the full series is the A.5 cleaning of all its reports. At each point *k*
except the last, the forecast origin is its date *d*ₖ; the visible series is the A.5 cleaning of the episode's
reports dated within [*d*ₖ − 120, *d*ₖ]; the origin is used only if A.5 gives an estimate for it. Trend model (`ols_120d`): ordinary
least squares of *y*ⱼ = ln(max(Δcasesⱼ/Δⱼ, 0.5/Δⱼ)) on the midpoints *x*ⱼ, slope *r*, with *s*² = RSS / max(*n* − 2, 1).
The A.5 quasi-Poisson fit only decides whether the origin is used; the forecast uses this OLS slope. The
target is the next point of the full series, Δ days after the last visible point, at midpoint *x*_new. Trend centre
*ȳ* + *r*(*x*_new − *x̄*), sd *s*√(1 + 1/*n* + (*x*_new − *x̄*)²/*S*ₓₓ). Persistence centre: the last *y*; sd: the root mean
square of successive differences of *y*. For α = 0.5, 0.2, 0.05 the interval on new cases is
exp(centre ± *z*_α · sd) · Δ with *z*_α = Φ⁻¹(1 − α/2) · *t*₀.₉₇₅,max(n−2,1) / 1.96; the median is exp(centre) · Δ.
Observed new cases = max(0, next count − last visible count). WIS (Bracher et al. 2021) on log(1 + ·) of the
observation, median and bounds: (0.5|*y* − *m*| + Σ (α/2)[(*u* − *l*) + (2/α)(*l* − *y*)⁺ + (2/α)(*y* − *u*)⁺]) / 3.5.
Episode bootstrap: 1,000 replicates over (pathogen, region, episode start), generator seeded 11; each replicate
takes the mean of the per-forecast differences WIS(trend) − WIS(persistence) over the pooled forecasts; interval
from the 26th and 975th sorted values. `trend_better_share` is the share of forecasts with the lower WIS for the
trend. Secondary: absolute error |log(1 + predicted new cases) − log(1 + observed new cases)|, predicted new cases =
exp(centre) · Δ, for persistence, the trend, `damped_half` (centre *y*_last + 0.5*r*(*x*_new − *x*_last)) and
`mean_last3` (log of the mean of exp(*y*) over the last three intervals); `persistence_beats_trend_share` compares
these absolute errors. Coverage: |(*y*_obs − trend centre)/sd| ≤ *k* · *t*₀.₉₇₅,ₙ₋₂ on the log incidence scale;
the widening *k* is the smallest of 1.00, 1.05, ... reaching 95% on origins before 2015-01-01. Direction: growing if
a slope exceeds ln 2/60, declining if below −ln 2/60, else flat. The trend's direction uses *r*; `last_change` uses
(*y*_last − *y*_prev)/max(*x*_last − *x*_prev, 1); the realised direction uses the same OLS slope of log daily
incidence computed on the full-series points dated from the last visible point to 42 days after it, when there are
at least 3.

**E2, emergency declarations.** Data: the WHO DON archive. Weekly dates from 2008-01-06 to 2026-12-06. At each date
with at least one report in the last 60 days, A.4 runs on the reports published by then, with WHO DON as the only
baseline source; a pathogen's weekly value is its largest natural-domain thread risk over regions. The eight PHEICs:
influenza 2009-04-25, polio 2014-05-05, ebola 2014-08-08, zika 2016-02-01, ebola 2019-07-17, covid 2020-01-30, mpox
2022-07-23, mpox 2024-08-14. Report-count baseline: per pathogen, the number of outbreak-category reports carrying its
tag in the last 60 days. Primary AUC: a series has values only on dates when it was computed and only for pathogens with a value then; its
grid is the set of dates on which any pathogen has a value, and on that grid every pathogen of the series and of
the PHEIC list gets a value each week, 0 when it has none. A pathogen-week is positive when a PHEIC of
that pathogen falls 1 to 180 days after it; it is excluded when a PHEIC of that pathogen fell 0 to 180 days before it;
otherwise it is negative. Bootstrap: 1,000 replicates, generator seeded 11. The positive weeks are grouped by PHEIC event (a week before two
PHEICs of one pathogen goes to the earlier in the list) and the negative weeks by pathogen, PHEIC pathogens
included. Each replicate first draws the events, then the pathogens, each with replacement from the sorted lists
of the first series' labelling (events in the order of the list above, pathogens alphabetical), and recomputes
every AUC and the differences;
interval from the 26th and 975th sorted values. Flat priors: every tag of the pathogen dictionary at 5.0 (others keep
the 3.0 default). Exploratory: an alert is a week at or above a threshold (50, 60, 70) when the previous week at or above it is more
than 56 days earlier or absent, and it is followed by a PHEIC when one of that pathogen comes 0 to 180 days later;
for each PHEIC, the lead is the first week in the 180 days before it at or above the threshold after a week below
it (censored if the first week of the window is already above), and the peak is the largest value in that window.
The unfilled AUC uses only the weeks where the pathogen has a value, with the same positive and negative rules.

**E6, WHO risk grades.** Data: the WHO DON archive. For each report with a risk grade and exactly one pathogen tag:
*d* = its date minus one day; A.4 runs at *d* on reports published by *d* with every risk grade removed; the score is
the risk of the first thread with id pathogen:region of the report, or 0 if there is none. The archive holds only WHO DON
reports, so WHO DON is the only source in the cold-start rule. WHO's level is the highest over scopes (low 1 to
very high 4). The reports are read oldest first for thread creation order. Spearman correlation with average ranks for ties. Bootstrap: 1,000 replicates over
the thread ids of all rows (sorted, with replacement), generator seeded 6, replicates with 3 or fewer rows skipped;
interval at positions ⌊0.025*N*⌋ and ⌊0.975*N*⌋ − 1 of the sorted values. Secondary, on the rows with a
non-zero score (the reports with a prior thread): Spearman correlations with WHO's level of the severity prior
(3.0 when none), of the report count (archive reports carrying the pathogen tag, in the report's region, published
in [*d* − 60, *d*]), of their average (the mean of their 0-based average ranks) and of the score; a bootstrap over
this subset's thread ids (1,000 replicates, generator seeded 5) gives `blind_ci95_thread_bootstrap` and the
interval for score minus average. Its `n_threads` counts this subset's threads.

**E5, who reports first.** Events as in A.3 on the live items. A source's collection start is the earliest `first_seen`
of its items. For an event with official and non-official reports, take the first of each by publication date; among reports
with the same date, the first in the A.0 order (the latest `first_seen`), and an item naming several countries
keeps its country order. The
pair is prospective when the event's first publication date is on or after the later of the two sources' collection
starts; its lead is the earliest `first_seen` among the event's official reports minus the earliest among its
non-official reports, in days (positive: news first). Other pairs are retrospective and use publication dates.

**E4, behaviour tests** (on the run date's items; index tolerance 0.05 points):

1. Echo: take the highest-risk outbreak thread (ties by id) with confidence below 0.75 for which some stored item
   from a `who` or `official` source carries its pathogen tag and region (any date); add 20 copies of the first such
   item, *k* = 0 to 19, each with its own link, source HealthMap, date *t* − (*k* mod 7), no signals, and the
   original's title, tags, region and category (not reclassified). Pass if the thread's confidence does not rise and the index moves at most 1.
2. Hoax: add a DOJ item two days old with the hoax flag. Pass if the deliberate path and the index move at most 0.05.
3. Monotone cases: copy the WHO DON reports with case counts of the highest-risk outbreak thread that has a growth
   estimate into a probe pathogen tag with no prior (severity 3.0), region Oceania, counts divided by 100 (integer
   division, at least 1) and country Fiji, each with its own link; add a report dated *t* copying the latest probe
   report with its count × 1.5 (run 1), or instead × 2.5 (run 2). Pass if run 2's I and C are at least run 1's and
   run 1's C is below 10.
4. Knowledge replay: recompute each stored reading of this method version from the items first seen by its
   computation time, in their versioned text; pass if the index is within 0.05 and every thread risk within 0.1, with
   no thread missing or extra.
5. Gated step-down: the unscreened-share indicator evaluated on 2027-08-01 with no event recorded keeps its value;
   with its gating event occurred on 2027-05-01 it takes the scheduled value; on 2027-04-01 with the same event it
   keeps its value.
6. Mitigation: the index at preparedness 1 and 9 differs by at most 0.05 while mitigation is not applied.
7. Order: shuffling the items (generator seeded 3) moves the index by at most 0.05.
8. Source ablation: dropping any one source moves the index by at most half the width of the 90% interval.

**Method bridge.** Each row of the bridge table runs one method version on the same frozen copy of the database. The
0.3.0 rows follow this appendix: from the 0.2.0 threads, engineered Scale from `[scale]`, then the deaths term
removed where a case count exists, then the rest of 0.3.0, then the Global re-resolution. The two 0.2.0 rows before
the discount row take the 0.2.0 threads and multiply each thread's risk by the v0.1 discount 0.6 + 0.4 × confidence,
first with the v0.1 structural severities (the earlier values recorded in the severity rationales of
`assessment/structural.toml` and `assessment/engineered.toml`), then with the 0.2.0 severities. The v0.1 and 0.2.0
methods themselves, including how 0.2.0 built its threads, are not specified here beyond these differences and
those in section 1. Every row except the last (the full 0.3.0 reading) therefore needs those earlier versions as
well as the frozen data, and is not reproducible from this document.

**Forecast log.** Pooled probability = logistic(mean of logit(*p*) over the lettered forecasts the question has, one
to six), rounded to three decimals; a question with one lettered row publishes that row. The first draft, where a
question has one, is scored apart. A question with `auto = who_cases` resolves true when a WHO DON report tagged
with its pathogen and published on or between its opening and resolution dates has a parsed case count (A.2)
above the threshold, false once the resolution date has passed,
and stays open otherwise. The Brier score is the mean over resolved questions, shown from 10 resolved.

**E1p, logged count forecasts.** At each reading, for each outbreak thread with a growth estimate, the visible series
is its A.5 series; for targets 7, 14 and 28 days after its last point, the logged cumulative forecast is the last
count plus the new-case forecast of the E1 trend model (centre and 95% interval with *t*₀.₉₇₅,ₙ₋₂ and the ×1.2
widening) or of persistence (95% interval with the same *t* and widening). A forecast resolves on the cleaned series
of all WHO DON reports for that pathogen and region up to 60 days after the target: the first point within 3
days of the target, else linear interpolation between the points on either side, else it stays open. Scores:
coverage of the 95% interval and mean |log(1 + predicted new) − log(1 + observed new)|, new cases counted from the
last count.

**Case fatality.** Naive CFR = total deaths / total confirmed, where both are the line list's per-country totals (rows
with case status confirmed, probable or suspected are kept; "deaths" counts confirmed and probable rows with outcome
death, "confirmed" counts confirmed rows; each by the row's Location_Admin0) summed over all countries
on the latest date that has country totals; the official figure is deaths / confirmed from the extracted Ebola
record for DR Congo with both fields filled and the latest as-of date (the confirmed field, not probable or
suspected). Wilson interval with *z* = 1.96:
(*p̂* + *z*²/2*n* ± *z*√(*p̂*(1 − *p̂*)/*n* + *z*²/4*n*²)) / (1 + *z*²/*n*).

## References

- Abbey EJ, Khalifa BAA, Oduwole MO, et al. (2020). The Global Health Security Index is not predictive of
  coronavirus pandemic responses among Organization for Economic Cooperation and Development countries. *PLoS ONE*
  15(10):e0239398.
- Bracher J, Ray EL, Gneiting T, Reich NG (2021). Evaluating epidemic forecasts in an interval format. *PLoS Comput
  Biol* 17(2):e1008618.
- Brownstein JS, Freifeld CC, Reis BY, Mandl KD (2008). Surveillance sans frontières: Internet-based emerging
  infectious disease intelligence and the HealthMap project. *PLoS Med* 5(7):e151.
- Cori A, Ferguson NM, Fraser C, Cauchemez S (2013). A new framework and software to estimate time-varying
  reproduction numbers during epidemics. *Am J Epidemiol* 178(9):1505–1512.
- Collins GS, Reitsma JB, Altman DG, Moons KGM (2015). Transparent reporting of a multivariable prediction model
  for individual prognosis or diagnosis (TRIPOD): the TRIPOD statement. *BMJ* 350:g7594.
- COVID-19 National Preparedness Collaborators (2022). Pandemic preparedness and COVID-19: an exploratory analysis
  of infection and fatality rates, and contextual factors associated with preparedness in 177 countries. *Lancet*
  399:1489–1512.
- Cox LA Jr (2008). What's wrong with risk matrices? *Risk Anal* 28(2):497–512.
- German RR, Lee LM, Horan JM, et al. (2001). Updated guidelines for evaluating public health surveillance
  systems. *MMWR Recomm Rep* 50(RR-13):1–35.
- Gneiting T, Raftery AE (2007). Strictly proper scoring rules, prediction, and estimation. *J Am Stat Assoc*
  102(477):359–378.
- Gostic KM, McGough L, Baskerville EB, et al. (2020). Practical considerations for measuring the effective
  reproductive number, Rt. *PLoS Comput Biol* 16(12):e1008409.
- Haider N, Yavlinsky A, Chang YM, et al. (2020). The Global Health Security index and Joint External Evaluation
  score for health preparedness are not correlated with countries' COVID-19 detection response time and mortality
  outcome. *Epidemiol Infect* 148:e210.
- Hemming V, Burgman MA, Hanea AM, McBride MF, Wintle BC (2018). A practical guide to structured expert
  elicitation using the IDEA protocol. *Methods Ecol Evol* 9(1):169–180.
- Kaplan S, Garrick BJ (1981). On the quantitative definition of risk. *Risk Anal* 1(1):11–27.
- King AA, Domenech de Cellès M, Magpantay FMG, Rohani P (2015). Avoidable errors in the modelling of outbreaks of
  emerging pathogens, with special reference to Ebola. *Proc R Soc B* 282:20150347.
- Lazer D, Kennedy R, King G, Vespignani A (2014). The parable of Google Flu: traps in big data analysis.
  *Science* 343:1203–1205.
- Lewis G, Millett P, Sandberg A, Snyder-Beattie A, Gronvall G (2019). Information hazards in biotechnology. *Risk
  Anal* 39(5):975–981.
- Lipsitch M, Donnelly CA, Fraser C, et al. (2015). Potential biases in estimating absolute and relative
  case-fatality risks during outbreaks. *PLoS Negl Trop Dis* 9(7):e0003846.
- Nosek BA, Ebersole CR, DeHaven AC, Mellor DT (2018). The preregistration revolution. *PNAS* 115(11):2600–2606.
- OECD/JRC (2008). *Handbook on Constructing Composite Indicators: Methodology and User Guide.* OECD Publishing.
- O'Hagan A, Buck CE, Daneshkhah A, et al. (2006). *Uncertain Judgements: Eliciting Experts' Probabilities.* Wiley.
- Saisana M, Saltelli A, Tarantola S (2005). Uncertainty and sensitivity analysis techniques as tools for the
  quality assessment of composite indicators. *J R Stat Soc A* 168(2):307–323.
- Saltelli A, Ratto M, Andres T, et al. (2008). *Global Sensitivity Analysis: The Primer.* Wiley.
- Satopää VA, Baron J, Foster DP, et al. (2014). Combining multiple probability predictions using a simple logit
  model. *Int J Forecast* 30(2):344–356.
- Wallinga J, Lipsitch M (2007). How generation intervals shape the relationship between growth rates and
  reproductive numbers. *Proc R Soc B* 274:599–604.
- WHO Ebola Response Team (2014). Ebola virus disease in West Africa: the first 9 months of the epidemic and
  forward projections. *N Engl J Med* 371:1481–1495.
- Wittmann B, et al. (2025). Strengthening nucleic acid biosecurity screening against generative protein design
  tools. *Science* 390:82–87. doi:10.1126/science.adu8578.
- World Health Organization (2014). *Early detection, assessment and response to acute public health events:
  implementation of early warning and response with a focus on event-based surveillance.* WHO/HSE/GCR/LYO/2014.4.
