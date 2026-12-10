# A daily composite index of biological threat built from public reports: construction, uncertainty analysis and evaluation against the WHO outbreak record

**Running title:** A daily composite index of biological threat

**Authors:** [Author names and degrees to be added by the authors]

**Affiliation:** Synthyra [department, city and country to be added by the authors]

**Corresponding author:** [Name, postal address, email and telephone to be added by the authors]

**Word count:** abstract 300 words; main text 4,629 words; 7 tables; 0 figures; 60 references.

**Keywords:** biosecurity; event-based surveillance; epidemic intelligence; composite indicators; expert judgement; forecast evaluation; pre-registration; sensitivity analysis

## Abstract

**Background.** National health security indices measure capacity and did not predict COVID-19 outcomes.
Event-based surveillance detects outbreak signals without combining them into a judgement of current threat. We built a daily composite index of biological threat from public reports and evaluated its components
against WHO's outbreak record.

**Methods.** We collected reports daily from 77 public sources and used 3,211 WHO Disease Outbreak News reports
(1996–2026). Threats were scored on severity, scale and imminence and combined into natural, accidental and
deliberate domains and an index from 0 to 100; the accidental and deliberate domains were set by expert judgement.
We propagated input uncertainty by Monte Carlo simulation. The pre-registered primary analysis tested, on a
1997–2007 hold-out, whether a model forecasting further WHO reports on a disease within 90 days beat a model counting
recent reports. Secondary analyses covered case-count forecasts and the eight Public Health Emergencies of
International Concern (PHEICs) of 2009–2024.

**Results.** On 10 December 2026 the index was 59.6 (90% interval 47.5 to 70.6), and 80.9 (76.7 to 92.3) without
the expert-judgement domains. In the hold-out (716 forecasts, 27 diseases) the Brier score was 0.1711 for the model
and 0.2058 for the count model (difference 0.0347, 95% CI 0.0209 to 0.0538), meeting the pre-specified criterion.
Fitted growth trends forecast case counts worse than persistence (weighted interval score 0.673 v 0.597; difference
0.076, 95% CI 0.029 to 0.153). Before PHEICs, the outbreak score ranked weeks no better than a count of WHO reports (area
under the curve 0.680 v 0.686; difference −0.006, 95% CI −0.020 to 0.005).

**Conclusions.** A simple model forecast continued WHO reporting better than report counts in a hold-out era. The outbreak score and growth trends did no better than simple baselines. The index has no external
criterion and depends on expert judgement not yet assessed independently.

## Introduction

Governments, funders and public-health agencies need a current view of biological threats that covers natural
outbreaks, laboratory accidents and deliberate misuse [1]. Two kinds of tool exist. The first measures
capacity. The Global Health Security (GHS) Index [2,3], the WHO Joint External Evaluation [4] and
the State Party Self-Assessment Annual Reporting tool [5] under the International Health Regulations [6]
score national preparedness, and the Epidemic Preparedness Index ranks countries on similar inputs [7].
These scores change slowly and describe what countries could do. Several analyses found
that they did not predict COVID-19 outcomes [8–10], and their construction has been
questioned [11].

The second kind of tool detects events. Event-based surveillance collects unstructured reports from media, official
channels and informal networks and triages them for verification [12–14]. ProMED [15],
HealthMap [16,17], the Global Public Health Intelligence Network [18] and WHO's
Epidemic Intelligence from Open Sources initiative [19] are established examples. These systems report signals
and events. They do not state how much threat the signals amount to, and they do not cover accidental and
deliberate threats in the same frame as natural disease. Risk indices such as INFORM Epidemic Risk [20]
combine hazard, exposure and vulnerability by country, again on a slow cycle.

Composite indicators are an accepted way to summarise a multidimensional construct, provided that the
construct, the weighting, the aggregation and the uncertainty are stated and tested [21–23].
Expert judgement is a normal input to such indices, for weights and for components without direct data [21].
Volume-based signals from online sources need separate checks because report counts track attention as well as
disease [24].

To our knowledge, no published index combines current outbreak reports with judgements on accidental and deliberate
threats, reports its uncertainty, and tests its data-driven components against an external record. Our aim was to
construct such an index from public sources, to quantify how far its value depends on its inputs, and to evaluate
the components that can be tested against WHO's outbreak record, with one pre-registered primary analysis.

## Methods

### Design and setting

We developed a descriptive composite indicator, computed daily from public reports. Live collection began on
8 December 2026; the index reported here was computed on 10 December 2026. Historical analyses used an archive of
WHO Disease Outbreak News (DON) reports from 1996 to 2026 [25], a record used before as a research dataset
[26]. The surveillance component follows the event-based surveillance model [12]. Of the attributes used
to evaluate surveillance systems [27], we measured only timeliness; simplicity, flexibility, data quality,
acceptability, sensitivity, positive predictive value, representativeness and stability were not evaluated.

The target construct is the authors' structured judgement of how much biological threat is present now and over the
next 12 months, in three domains: natural and emerging disease, accidental release, and deliberate misuse. The index
runs from 0 to 100, and higher values mean more concern. It is a value index, not calibrated against outcomes, and does not estimate risk as likelihood times consequence
[28]. We report the index in five
descriptive levels: Level 1, Low (0 to <20); Level 2, Guarded (20 to <40); Level 3, Elevated (40 to <60); Level 4,
High (60 to <80); and Level 5, Very high (80 to 100). No action is attached to a level.

### Data sources

We included a source if it was public and free, could be read without an account, and reported on outbreaks,
laboratory incidents, biosecurity policy, arms control, countermeasure funding or the evaluation of artificial
intelligence (AI) models in biology. Closed groups, chats and private accounts were excluded. Each source was assigned one of six classes
(Table 1). WHO DON was the only source whose parsed case counts entered any score. Reports tagged as animal health
and posts by individuals on social platforms were collected but never formed outbreak threats or events. Reports
older than a source-specific age window (30 days for social posts to 3,650 days for funding and legislative feeds)
were dropped at collection, and duplicates were stored once.

**Table 1.** Sources and stored reports by source class, 10 December 2026.

| Class | Definition | Sources | With reports | Reports |
|---|---|---|---|---|
| WHO | WHO Disease Outbreak News; the only source of parsed case counts | 1 | 1 | 43 |
| Official | A government body or intergovernmental organisation on its own channel | 35 | 27 | 198 |
| Curated | An outlet or journal with editorial selection or peer review | 10 | 10 | 262 |
| News | Media, aggregators (including HealthMap), forums, non-governmental organisations, institutes, funding and legislative feeds | 28 | 23 | 1,312 |
| Social | Posts by individuals (Bluesky, Mastodon); shown, never scored | 2 | 2 | 476 |
| Messaging channel | Public Telegram channels, state media included; classified as claims | 1 | 1 | 121 |

Note: Sources, sources collected; With reports, sources with at least one stored report on 10 December 2026.

HealthMap supplied 1,059 of the 2,412 reports. Twenty-five sources belonged to organisations we classed as
public-health authorities. The WHO DON archive held 3,211 reports from WHO's public interface. Weekly surveillance
series (national notifiable disease, influenza and wastewater data) were collected for display and did not enter
the index. Every source, with its class, organisation, access method, polling interval and first
collection date, is listed in Supplementary Data 1.

### Definitions

A *report* was one document from one source. An *event* was one pathogen in one country, with reports at most 60
days apart. An *outbreak threat* was one pathogen in one region and category (outbreak or laboratory incident),
built from the reports of the last 60 days; a small regional offshoot of a pathogen's largest threat (under a quarter
of its report volume and with no official report) was merged into it. A *standing threat* was a persistent threat
assessed by the authors, such as the expansion of high-containment laboratories. Events were the unit of the
timeliness analysis; threats were the unit of the index. A public health emergency of international concern
(PHEIC) is an event so declared by the WHO Director-General under the International Health Regulations [6].

A case count was parsed only from WHO DON text. The parser did not read case definitions, so a count could combine
confirmed, probable and suspected cases. Official evidence came only from public-health authorities (for example
WHO, the European Centre for Disease Prevention and Control, the US Centers for Disease Control and Prevention,
Africa CDC and national ministries of health), and each organisation counted once however many channels it had.

Reports were placed in one of 11 regions using a gazetteer, compiled by the authors, of all UN member states,
observer states and inhabited territories with their aliases and historic names (Supplementary Data 2). When a report described one country acting on another
country's outbreak (travel measures, donations, statements), the acting country was not taken as the place of the
outbreak. Each report carried a publication date and the time we first stored it. We call an index
computed from reports held on its date *observed*, and one computed later from reports fetched later
*reconstructed*. All historical analyses were reconstructed.

### Processing

Each source was fetched, parsed, filtered by age, classified and stored. Before storage a content filter kept
summaries only for official bodies (first sentence, at most 280 characters) and kept title, link and date for all
other reports. Classification used deterministic rules: regular expressions for pathogen names in English and the
main languages of the feeds, the place tiers of the gazetteer, and category rules (Supplementary Data 2 and 3).
Pathogen tags were taken from the headline when it named any. A count parser read cumulative cases, deaths,
PHEIC status and WHO's risk grade from WHO DON text.

Three tasks were run once with a large language model and imported as data: classification of 105 state-media
posts about the Biological Weapons Convention, extraction of case counts from 88 official bulletins, and a set of
18 probability forecasts held for later scoring (Supplementary Table S1). The prompts are published. The outputs
have not been audited against a human coder. The daily computation makes no model calls.

### Index construction

**Dimensions.** Each threat was scored from 0 to 10 on three dimensions and given an evidence-strength value from 0
to 1 (Table 2). Severity was the consequence per person affected, given that the event occurs. Scale was breadth:
the people, places and countries involved. Imminence was how soon harm occurs within 12 months, placed on fixed
anchors: 10 occurring now and increasing; 7 occurring now at a steady or unknown rate, or likely within 12 months;
4 declining, or likely within 1 to 5 years; 1 speculative; 0 none expected. WHO's risk grade [29] and the
significance rating that HealthMap attaches to its alerts [17] are already judgements of risk, so we displayed
them and did not score them. Deaths counted toward scale only when no case count existed.

**Table 2.** Scoring dimensions by threat type.

| Dimension | Construct | Outbreak threats | Standing threats | Engineered-agent threats |
|---|---|---|---|---|
| Severity | Consequence per person affected, given occurrence | Pathogen severity prior | Expert judgement | Expert judgement |
| Scale | People, places and countries involved | Cases (or report volume), countries, new countries, a PHEIC in force | Expert judgement | Expert judgement |
| Imminence | How soon harm occurs within 12 months | Recency of reports and trend in reports or cases | Expert judgement, ±1 on a sharp change in report volume | From actor-signal and screening factors, capped while actor signals are unmeasured |
| Evidence strength | Strength of evidence (0 to 1) | Rules on the number and kind of sources | Expert judgement on the same rules | 0.2 + 0.6 × measured share of indicator weight |

**Outbreak threats.** Severity was a prior for each pathogen (0 to 10) with a stated basis (case-fatality band,
countermeasures, WHO priority status [30]); a pathogen without a prior received 3.0, and a cluster of unknown cause
received at least 6.5. Scale summed a case term, $6 \log_{10}(\text{cases} + 1) / 4$ capped at 6 (report volume
stood in when there were no counts), a country term, one point when a PHEIC was in force, and up to 3 points for
countries newly named in the last 14 days. Imminence was 7 when the latest report was at most 21 days old and 4
otherwise, plus a trend: +3 when the reporting rate in the last 14 days was more than twice the rate in the
preceding 46 days or cases were doubling faster than every 60 days, +1.5 for a smaller rise, and −3 for a fall.

Growth rates were estimated from successive WHO DON cumulative counts with a quasi-Poisson regression of new cases
per interval [31], and converted to an implied reproduction number with a gamma-distributed generation
interval [32]. Only the Ebola generation interval had a cited source [33]; the others were set by the authors without a
cited source (Supplementary Table S2). Because reproduction numbers
fitted to irregular cumulative counts are unreliable [34–36], we displayed them and did not score them.
Case fatality ratios were displayed with Wilson intervals [37] and were not scored, because naive ratios
during an outbreak are biased [38] (Supplementary Section S2).

**Evidence strength.** Outbreak threats took the highest rung they met (Supplementary Table S3): 0.85 for two or more public-health
authorities with official case counts; 0.7 for one authority with counts and a curated outlet, or two authorities;
0.5 for one authority or two curated outlets; 0.3 for one curated outlet or news media; 0.1 for messaging channels
only. Evidence strength widened the threat's distribution in the uncertainty analysis and left the point estimate
unchanged.

**Standing threats and the engineered-agent sub-index.** Two standing threats (high-containment laboratory expansion
and oversight; state biological-weapons programmes and treaty compliance) were scored by the authors, each with a
written rationale and evidence links, and their imminence moved by one point when related report volume rose or fell
sharply. Two further threats, deliberate and inadvertent harm from engineered agents, came from a sub-index of
governance, capability-diffusion and screening indicators. Each indicator was normalised between two anchors and
weighted within one of five factors: design diffusion (capability evaluations of AI models in biology, safeguards on
biological design models and the share of orders for designed sequences), physical access (growth in gene synthesis,
benchtop synthesisers without screening and automated laboratories), intentional actor signals (disclosed misuse
attempts, prosecutions and unresolved flagged orders), inadvertent actor signals (laboratory incident reports and
concern flags on orders from legitimate customers), and gaps in DNA synthesis screening. The two threats' severity
and scale were expert judgement; imminence came from the actor-signal and screening factors, and evidence strength
from the measured share of indicator weight (Table 2; Supplementary Appendix S1.8). Twenty-nine per cent of
indicator weight was measured from documents or counts; the rest was expert judgement, and the intentional actor
factor was unmeasured and set to a neutral 0.5.

The screening factor uses the share of synthesis not caught by screening. That share depends on how much screened
volume runs through tools not shown, in a test by a party other than their developer, to catch AI-redesigned
sequences. This standard was set by the authors' company, which sells DNA synthesis screening (Declarations). The
share of screened volume below the standard is unknown, so we reported three stated assumptions (0%, 50% and 100%
below the standard), which with a published miss rate of 3% [39] give 22.4%, 61.2% and 100% not caught, and
used the 50% case as the factor input. Data from screening providers have not been added; if added, they will enter
only as aggregates from at least five providers and at least 10,000 orders per figure, with no single provider
above half.

**Aggregation.** Threat risk was a weighted geometric mean of the three dimensions,

$$R = 100 \left(\frac{S}{10}\right)^{0.4} \left(\frac{C}{10}\right)^{0.3} \left(\frac{I}{10}\right)^{0.3}, \tag{1}$$

where $S$, $C$ and $I$ are severity, scale and imminence, so a low value on one dimension lowers the risk. Each
domain score combined its three highest threat risks with geometric decay,

$$D = \frac{R_1 + d R_2 + d^2 R_3}{1 + d + d^2}, \qquad d = 0.5, \tag{2}$$

and the index was

$$\text{Index} = 0.40 \cdot D_\text{natural} + 0.20 \cdot D_\text{accidental} + 0.40 \cdot D_\text{deliberate}. \tag{3}$$

The dimensions are bounded sums of point awards, and the geometric form treats them as ratio scales, which they are
not strictly; composites of ordinal scores depend on the spacing chosen [40]. A national preparedness score was
reported beside the index and not subtracted, because such scores did not predict COVID-19 outcomes
[8–10]. The method allowed the authors a manual adjustment of up to ±10 points, to be published with its reason; none
was applied.

**Expert-judgement components.** As in other composite indicators, the developers set the weights and the
components without direct data [21,23]. These were the pathogen severity priors, the standing-threat
values, the engineered-agent indicator anchors, weights and severities, the dimension and domain weights, the decay
constant, the scoring thresholds, the uncertainty ranges and the preparedness score (Supplementary Table S2). Each
value was recorded with a rationale and, where one existed, an evidence link. An AI agent drafted the values and
rationales under the authors' direction (Declarations), and the authors adopted them; no formal elicitation was run.

**Primary and sensitivity analyses.** The accidental and deliberate domains consist only of expert-judgement
threats and have 60% of the weight in equation (3). The primary analysis used all three domains. A sensitivity
analysis excluded the two expert-judgement domains and renormalised the weights, which reduces the index to the
natural domain, with its own uncertainty interval.

### Uncertainty and sensitivity analysis

We propagated uncertainty by Monte Carlo simulation, following practice for composite indicators [21,22].
Seven input groups were drawn together within ranges set by the authors: severity priors (each ±1.0, plus a shared
shift of ±0.5), dimension weights and domain weights (Dirichlet around the central weights, concentration 30),
outbreak scoring constants (multipliers from 0.75 to 1.25), standing-threat values (±1.5 on each dimension), the decay
constant (0.25 to 0.75), and evidence strength, which added normal noise with standard deviation
$3.0 \times (1 - \text{evidence strength})$ to each dimension (Supplementary Table S4). We used 2,000 draws and
reported the 5th, 50th and 95th percentiles and the share of draws in each level.

We apportioned the variance of the index among the seven groups with first-order and total-order variance-based
sensitivity indices [41–43], using 8,000 base draws (72,000 evaluations) and 300
bootstrap replicates for 95% intervals. In exploratory analyses we recomputed the index under four alternative
aggregation choices and reran the whole method with one setting changed at a time (Supplementary Table S5).
Parser and classifier error were not varied, because they have not been measured.

### Escalation model

For each disease that WHO had reported on in the past 90 days, a model gave the probability that WHO would publish
another DON report on it within 90 days (primary outcome, "continued reporting") and that WHO would name a country not
named for that disease in the previous 365 days (secondary outcome, "spread to a new country"). The model was an
L2-penalised logistic regression (penalty 1, set in advance and not tuned) on eight standardised predictors
(Supplementary Table S6): reports
in the past 30, 90 and 365 days, countries named in 90 days, a new country in the past 30 days, days since the last
report, the length of the disease's WHO record, and its severity prior. Samples were taken every 30 days for each
active disease. The comparators were the training base rate and a count model, a logistic regression with one
predictor (reports in the past 90 days). We report the model according to TRIPOD [44] (Supplementary Table S7).

### Evaluation design

We could not validate the index as a whole, because the catastrophic events it addresses are too rare to score.
We therefore evaluated the components that can be tested against an external record (Table 3).

**Table 3.** Evaluations, their questions and primary metrics.

| Evaluation | Question | Data | Primary metric |
|---|---|---|---|
| Hold-out validation of the escalation model (pre-registered, primary) | Does the model, fitted on 2009 onward, beat the count model in 1997–2007? | WHO DON archive | Brier(count model) − Brier(model), continued reporting |
| Rolling-origin backtest | Does the model beat the count model year by year, 2008–2026? | WHO DON archive | As above |
| One-step-ahead case-count forecasts | Does the fitted growth trend forecast the next WHO count? | WHO DON archive | Weighted interval score, trend − persistence |
| PHEIC backtest | Did the outbreak score rise in the 180 days before each PHEIC (2009–2024)? | WHO DON archive | Area under the receiver operating characteristic curve (AUC), against a count of WHO reports |
| Agreement with WHO risk grades | Without WHO's grade, does the score rank graded reports as WHO does? | WHO DON archive | Spearman correlation |
| Timeliness | Do news sources report events before official sources? | Live collection | Prospective pairs of first reports |
| Specification tests | Does the computation behave as specified? | Live reports | Properties passed |

Note: Brier(count model) − Brier(model), the count model's Brier score minus the escalation model's, so positive
values favour the escalation model; persistence, the last observed daily rate of new cases carried forward.

**Primary validation.** We registered the hold-out analysis [45] on 10 December 2026 as a time-stamped entry in
the study's version-controlled repository (Supplementary Data 4), before any hold-out result was computed, and ran it once. Test rows were prediction dates from 1997 to 2007 and training rows dates from
April 2009 onward, so no hold-out outcome entered a training predictor. The primary metric was

$$\Delta = \operatorname{Brier}(\text{count model}) - \operatorname{Brier}(\text{model}) \tag{4}$$

on continued reporting, with the pre-specified criterion that the lower bound of its 95% interval exceed 0.
The model's specification was developed by the authors while rolling-origin scores for 2008–2026 were being read.
In those development runs, 1997–2007 dates served as training rows and were never scored, so outcomes from the
hold-out era informed model fitting during development, although no hold-out score was seen before registration.

**Secondary evaluations.** The rolling-origin backtest predicted each year from 2008 with a model fitted only on
samples whose outcomes were known before the year began [46]. The case-count analysis split WHO DON series
into episodes and, at each report, compared the fitted trend with persistence of the last daily rate, scoring
median and central 50%, 80% and 95% intervals with the weighted interval score on log(1 + new cases) [47].
The PHEIC backtest rebuilt outbreak threats weekly from 2008 to 2026 from the WHO reports published by each date and
compared pre-declaration pathogen-weeks with all other pathogen-weeks [6,48]. The agreement analysis
scored 409 WHO-graded reports [29] from earlier reports only, with every grade removed. The timeliness analysis
paired the first official and first non-official report of each event and counted a pair as prospective only when
both sources were already being collected when the event began. The specification tests checked eight properties
of the computation on live data (Supplementary Table S8).

**Analysis decisions made after seeing the data.** The primary metrics of the secondary evaluations were fixed
after earlier analyses of the same data, so those evaluations are secondary evidence. The PHEIC backtest scores weeks with no threat as 0, a choice made after its first run; the agreement analysis uses all 409
graded reports, including those with no earlier threat; the count forecasts are scored on the log scale
because scores on raw counts were dominated by a few fits; the forecast intervals were widened by a factor of 1.2
fitted on origins before 2015; the severity floor for clusters of unknown cause was added after inspecting the
COVID-19 period of the PHEIC backtest; and imminence takes the larger of the case and report trends after the
count-forecast and PHEIC analyses. Only the hold-out era was kept for a single registered run.

### Statistical analysis

Binary forecasts were scored with the Brier score and the logarithmic score (reported as log loss), which are proper
scoring rules
[49,50], and the Brier score was decomposed into reliability, resolution and uncertainty [51].
Intervals for differences in scores came from paired cluster bootstraps [52] with diseases (escalation model),
outbreak episodes (count forecasts), events and pathogens (PHEIC backtest) or threats (agreement analysis) as
clusters. Bootstrap and simulation seeds are given in Supplementary Appendix S1, which specifies every rule,
formula and constant. All computation used the Python standard library, with its Mersenne Twister generator
[53].

### Reporting guidelines

The escalation model is reported according to the 2015 TRIPOD statement [44], applied by analogy because the
unit of prediction is a disease, not a person (Supplementary Table S7). Its update, TRIPOD+AI [54], was not
completed for this model. The forecasting components (case-count forecasts, escalation forecasts and the forecast
log) were reported with reference to EPIFORGE 2020 [55], without a completed checklist. The index follows the
ten construction steps of the OECD/JRC handbook [21], mapped to this paper in Supplementary Table S9.

### Ethics

The study used published documents and public posts and involved no human participants and no private data, so
ethics review was not required [basis for this determination, such as the institutional policy or national rule
applied, to be added by the authors]. Collection used each platform's public interface [compliance with the terms
of service of Bluesky, Mastodon instances, Telegram and HealthMap to be confirmed by the authors]. Social posts were stored as their first line (up to 200 characters), link, time
and handle, and were displayed but never scored. State-media posts were collected only by keyword search for
biological-weapons allegations, attributed to their source, reported as monthly counts and never scored. The method
uses only governance, capability-diffusion and public-health indicators. It does not rank agents by ease of misuse,
model acquisition, production, enhancement or delivery, or hold sequences, in line with guidance on information
hazards in biosecurity analysis [56].

## Results

### Index on 10 December 2026

On 10 December 2026 the index was 59.6, Level 3 (Elevated), computed from 80 threats (76 outbreak threats, 2
standing threats and 2 engineered-agent threats) (Table 4). The two expert-judgement domains contributed 27.2 of the
59.6 points. Of the 76 outbreak threats, 41 had evidence strength 0.3, 27 had 0.5, 7 had 0.7 and 1 had 0.85.
The two engineered-agent threats had risks of 56.4 (deliberate) and 47.6 (inadvertent). No manual adjustment was
applied.

**Table 4.** Index and domain scores, 10 December 2026, with 90% uncertainty intervals and level probabilities from
2,000 Monte Carlo draws.

| Analysis | Index | 90% interval | Median | Level of the point | Probability by level |
|---|---|---|---|---|---|
| Primary (three domains) | 59.6 | 47.5 to 70.6 | 60.0 | 3 (Elevated) | Level 2 0.008; Level 3 0.492; Level 4 0.498; Level 5 0.001 |
| Sensitivity analysis excluding the expert-judgement domains | 80.9 | 76.7 to 92.3 | 84.6 | 5 (Very high) | Level 4 0.169; Level 5 0.832 |

Note: Level 1, 0 to <20; Level 2, 20 to <40; Level 3, 40 to <60; Level 4, 60 to <80; Level 5, 80 to 100. The
domain scores were natural 80.9, accidental 43.4 and deliberate 46.3; intervals were not computed for single
domains.

The primary index lay close to the boundary between Levels 3 and 4: the draws divided almost equally between the
two (standard deviation 7.18). Without the expert-judgement domains the index was 21.3 points higher and in
Level 5. The values of the standing and engineered-agent threats are in Supplementary Table S10.

### Primary validation: pre-registered hold-out

The hold-out had 716 rows from 27 diseases, with 393 positive for continued reporting and 266 for spread to a new
country; the model was trained on 1,379 rows (Table 5). On continued reporting, the model's Brier score was 0.1711
and the count model's 0.2058, a difference of +0.0347 (95% CI 0.0209 to 0.0538). The lower bound exceeded 0, so the
pre-specified criterion was met. The model's AUC was 0.826. On spread to a new country (secondary, no criterion)
the difference was +0.0167 (95% CI 0.0042 to 0.0300).

**Table 5.** Hold-out scores (1997–2007) for the escalation model and its comparators.

| Outcome | Model | Brier score | Log loss | Brier skill v base rate | Reliability | Resolution |
|---|---|---|---|---|---|---|
| Continued reporting (393 of 716) | Escalation model | 0.1711 | 0.508 | 0.31 | 0.0045 | 0.0806 |
| | Count model | 0.2058 | 0.5955 | 0.17 | 0.0039 | 0.0456 |
| | Base rate | 0.2478 | 0.6888 | 0.0 | 0.0002 | 0.0 |
| Spread to a new country (266 of 716) | Escalation model | 0.2098 | 0.6055 | 0.105 | 0.0058 | 0.0293 |
| | Count model | 0.2265 | 0.6445 | 0.034 | 0.0035 | 0.0117 |
| | Base rate | 0.2345 | 0.6619 | 0.0 | 0.001 | 0.0 |

Note: Count model, logistic regression on reports in the past 90 days; base rate, training prevalence; log loss,
mean negative log probability of the outcome; Brier skill v base rate, 1 − Brier(model)/Brier(base rate);
reliability and resolution, components of the Brier decomposition (Brier = reliability − resolution + uncertainty;
lower reliability and higher resolution are better). The uncertainty component of the Brier score was 0.2476 for continued reporting and 0.2335 for spread to a
new country.

The coefficients for reports in the past 30 and 365 days and for the length of the WHO record were the largest
(Supplementary Table S11). Standard errors from a disease-cluster bootstrap were larger than model-based errors,
because rows from one disease are not independent. In exploratory analyses (Supplementary Table S12), removing the
severity prior changed the hold-out Brier score on continued reporting by −0.0003 (95% CI −0.0008 to 0.0001), and the model
also outperformed baselines built on recency alone. The length-of-record predictor is truncated by the start of the
archive: its mean, on the scale ln(1 + earlier WHO reports on
the disease), was 4.386 in training and 3.276 in the hold-out. Calibration by decile is in Supplementary
Table S13.

### Secondary evaluations

Table 6 summarises the secondary evaluations, and Supplementary Table S14 lists every evaluation. In the rolling-origin backtest (2008–2026, 1,438 forecasts, 30
diseases), the escalation model again beat the count model on continued reporting (+0.0219; 95% CI 0.0075 to
0.0357) but not on spread to a new country (−0.002; −0.0134 to 0.0114) (Supplementary Table S15).

**Table 6.** Secondary evaluations: primary metric with 95% confidence interval where one was computed.

| Evaluation | Primary metric | Result (95% CI) | Units of analysis | Finding |
|---|---|---|---|---|
| Rolling-origin backtest, 2008–2026 | Brier(count model) − Brier(model), continued reporting | +0.0219 (0.0075 to 0.0357) | 30 diseases; 1,438 forecasts | Model better |
| One-step-ahead case-count forecasts | Weighted interval score, trend v persistence | 0.673 v 0.597; difference 0.076 (0.029 to 0.153) | 40 episodes; 303 forecasts | Persistence better |
| PHEIC backtest, 8 declarations | AUC, outbreak score v report count | 0.680 (0.555 to 0.814) v 0.686 (0.562 to 0.822); difference −0.006 (−0.020 to 0.005) | 8 events; 30 pathogens | No difference from counting reports |
| Agreement with WHO risk grades | Spearman correlation | 0.334 (−0.325 to 0.615) | 78 threats; 409 reports | Not distinguishable from zero |
| Timeliness of news v official reports | Prospective pairs | 1 pair, official first | 302 events | Too few pairs |
| Specification tests | Properties passed | 8 of 8 | One date | All passed |

Note: Clusters for the intervals were diseases (rolling-origin), outbreak episodes (case counts), events and
pathogens (PHEIC) and threats (WHO grades). No interval was computed for the timeliness count or the specification
tests. v, versus; AUC, area under the receiver operating characteristic curve.

The fitted growth trend forecast the next WHO count worse than persistence. It scored better on 45.5% of
forecasts, and its mean absolute log error was 0.859 against 0.649 for persistence. Before the eight PHEICs, the
outbreak score ranked pre-declaration weeks no better than the number of WHO reports in the previous 60 days, and
replacing the severity priors with a flat prior did not change the ranking (difference −0.005 to 0.008). Mean
outbreak risk by WHO grade, from low to very high, was 30.1, 20.6, 26.4 and 66.3, so only the highest grade was
separated. No earlier threat existed for 46.2% of graded reports, so on WHO data alone the graded report was the first report
we held on these events. In the timeliness analysis, 16 of 302 events had both kinds of source and
one pair was prospective (a US pertussis event, reported first by CDC). Further detail is in Supplementary
Section S2.

### Sensitivity analysis

The sensitivity analysis and specification tests were run on a frozen copy of the database taken on 10 December
2026, before a correction to the rule that places reports of one country acting on another's outbreak. On that copy
the index was also 59.6, with a 90% interval of 47.1 to 70.3. Evidence-strength widening and the domain weights
explained most of the variance (Table 7). First-order indices summed to 0.932; the remainder was interaction. The
severity priors explained the least.

**Table 7.** First-order and total-order variance-based sensitivity indices of the index by input group, computed
on a copy of the database taken before the place-assignment correction (index 59.6, 90% interval 47.1 to 70.3).

| Input group | First order (95% CI) | Total order (95% CI) |
|---|---|---|
| Evidence-strength widening | 0.374 (0.352 to 0.395) | 0.459 (0.444 to 0.475) |
| Domain weights | 0.279 (0.264 to 0.295) | 0.304 (0.293 to 0.314) |
| Decay constant | 0.140 (0.131 to 0.151) | 0.149 (0.144 to 0.155) |
| Standing-threat values | 0.057 (0.048 to 0.066) | 0.093 (0.088 to 0.097) |
| Dimension weights | 0.044 (0.037 to 0.050) | 0.059 (0.056 to 0.062) |
| Outbreak scoring constants | 0.028 (0.022 to 0.034) | 0.037 (0.036 to 0.039) |
| Severity priors | 0.009 (0.006 to 0.012) | 0.009 (0.009 to 0.009) |

Among four alternative aggregation choices, dividing each domain by the decay weights of the threats present gave
64.1 (Level 4), the top threat only per domain 67.5 (Level 4), equal domain weights 56.9 (Level 3), and subtracting
the preparedness score 52.9 (Level 3). The first two moved the index from Level 3 to Level 4. In the one-at-a-time
scenarios, no setting moved the point index by more than 0.6 points; a 7-day or 21-day window for the reporting
trend gave 60.0 or 60.2, just inside Level 4 (Supplementary Table S5). The noise scale for weak evidence set the
width of the interval: its 90% range spanned 17.9 points at half the central value and 29.6 points at one and a half
times it.

## Discussion

### Principal findings

We built a daily composite index of biological threat from public reports, published its full specification and
quantified its uncertainty. On 10 December 2026 the index was 59.6, with a 90% interval that spanned the Elevated
and High levels almost equally. Of the components that could be tested against WHO's record, one passed its
pre-registered test: a simple model forecast whether WHO would keep reporting on a disease better than counting
recent reports, in an era it had not been fitted on. The outbreak score did no better than counting WHO reports
before past emergencies, fitted growth trends forecast worse than persistence, and the score did not reproduce
WHO's risk grades.

### Comparison with other work

Capacity indices such as the GHS Index and the Joint External Evaluation describe preparedness, and their scores did
not predict COVID-19 outcomes [8–10]. Our index addresses a different question, the threat
present now, and like them it depends on judgement in its weights. Event-based surveillance systems detect and
verify signals [15,17,19]. Our timeliness analysis had one prospective pair, so we cannot yet say
whether the collected news sources report events before official ones. Counting WHO reports matched the outbreak score before PHEICs, and persistence beat fitted trends for the next count, in line
with the known fragility of growth estimates from irregular counts [35,36]. Report volume tracks attention as
well as disease [24], and the PHEIC result suggests that the outbreak score mostly reflects WHO's own reporting
volume.

### Strengths and limitations

The strengths are a complete public specification, a pre-registered primary analysis run once, uncertainty
propagated to the published value with a variance decomposition, a sensitivity analysis that removes the
expert-judgement domains, and negative results reported alongside the positive one.

The study has several limitations. First, the index has no external criterion, and the accidental and deliberate
domains concern events too rare to validate against. Second, its weights, priors, standing-threat values and
uncertainty ranges are the authors' judgement, first drafted by an AI agent, and were not elicited from independent
experts; the domain weights
alone explained 28% of the variance, and the expert-judgement domains moved the index by 21.3 points. Third, WHO DON
was the only source of case counts and the outcome of four evaluations. It reflects WHO's publication decisions,
which favour events of international concern and countries with reporting capacity, and we applied no correction.
Fourth, both escalation outcomes are WHO publication decisions. The hold-out is a backcast: the model was fitted on
later years and predicted earlier ones, so it tests transfer across eras; real-time forecasting is untested. Fifth, most sources are in English, and HealthMap and news outlets supplied most
reports. Sixth, the error rates of the classifier, the count parser and the language-model extraction were not
measured. Seventh, historical threat series were reconstructed with current rules, so the PHEIC and WHO-grade
analyses used rules set with hindsight, and several analysis decisions were made after seeing the same data. Eighth,
live collection had run for three days, so no prospective forecast has resolved. Finally, the authors' company
sells DNA synthesis screening, set the screening standard used in the deliberate domain, and its product addresses
the problem the screening indicators measure.

### Implications

The index records the authors' judgement, broken down by domain and threat; it is not calibrated against outcomes,
and no action is attached to its levels. Only the escalation model had external support: it added information beyond
report counts about whether WHO would keep reporting on a disease. Users who need to know whether an outbreak is growing
should use the reported counts, because the fitted trend forecast worse than persistence.

### Future work

We plan a structured elicitation of the priors, standing-threat values and weights with named outside experts
using structured elicitation [57] with the IDEA protocol [58] or SHELF [59], with declarations of interest and between-expert spread
reported; a double-coded audit of at least 200 reports for pathogen, country, region and counts; an outbreak list
independent of WHO for a false-negative audit; an inter-rater agreement study of the scoring anchors; an
independently held challenge set for DNA synthesis screening, reported only as aggregate miss and false-positive
rates; and prospective scoring of the logged forecasts as they resolve, including 15 dated questions whose pooled
probabilities [60], from forecasts made by the authors, were fixed when each question opened.

## Conclusions

We built a daily composite index of biological threat from public sources, published its full specification and
reported its uncertainty. Its one externally validated component, a model of continued WHO reporting, passed a pre-registered
hold-out test. The outbreak score and growth trends did not outperform simple baselines, and the index as a whole
remains an expert judgement that independent experts have yet to assess.

## Declarations

### Funding

[To be completed by the authors: funding sources and grant numbers, or a statement that the work was funded by
Synthyra with no external funding.]

### Competing interests

[To be completed by the authors: each author's employment by or equity in Synthyra.] Synthyra sells DNA synthesis
screening, and the screening indicators concern the problem the company's product addresses. The screening standard
used in the engineered-agent sub-index was set by the company (Methods). [Whether the index is offered as a Synthyra
product or service, and on what terms, to be stated by the authors; ICMJE disclosure forms to be supplied by every
author.]

### Data availability

The stored evaluation results, the settings files that record every expert-judgement value, the source registry,
the classification dictionaries and gazetteer, the pre-registration of the hold-out analysis and the prompts of the
three language-model tasks (Supplementary Data 1–7) are available at https://github.com/Synthyra/biothreat-monitor
[archived release and DOI to be added by the authors]. The WHO DON archive can be
rebuilt from WHO's public interface. The reports we collected are not redistributed, because most are third-party
text and social posts are by identifiable people; they can be shared as identifiers and fetch times.

### Code availability

The method is published in enough detail to reimplement it (Supplementary Appendix S1) together with all settings
(Supplementary Data 5) and the stored results (Supplementary Data 6). The implementation is not public [the authors
to state the reason and whether code is available to editors and reviewers in confidence].

### Author contributions

[To be completed by the authors using the CRediT taxonomy: conceptualisation, methodology, software, validation,
formal analysis, investigation, data curation, writing (original draft), writing (review and editing),
visualisation, supervision, project administration, funding acquisition.]

### Use of AI tools

An AI agent (Claude, Anthropic) wrote most of the software, drafted the settings files that record the
expert-judgement values, and drafted this manuscript under the authors' direction. The same tool checked the
references against bibliographic databases. Three data-processing tasks used a large language model (Claude,
Anthropic), as described in the Methods. [Model versions and dates of use to be added by the authors.] The authors
are responsible for every value and for the content.

## References

1. Schoch-Spana M, Cicero A, Adalja A, Gronvall G, Kirk Sell T, Meyer D, et al. Global catastrophic biological risks: toward a working definition. Health Secur. 2017;15(4):323-8. doi:10.1089/hs.2017.0038
2. Cameron EE, Nuzzo JB, Bell JA. Global Health Security Index: building collective action and accountability [Internet]. Nuclear Threat Initiative; Johns Hopkins Center for Health Security; 2019 [cited 2026 Dec 10]. Available from: https://www.ghsindex.org/
3. Bell JA, Nuzzo JB. Global Health Security Index: advancing collective action and accountability amid global crisis [Internet]. Nuclear Threat Initiative; Johns Hopkins Center for Health Security; 2021 [cited 2026 Dec 10]. Available from: https://www.ghsindex.org/
4. World Health Organization. Joint external evaluation tool: International Health Regulations (2005) [Internet]. 3rd ed. Geneva: World Health Organization; 2022 [cited 2026 Dec 10]. Available from: https://iris.who.int/handle/10665/357087
5. World Health Organization. International Health Regulations (2005): state party self-assessment annual reporting tool [Internet]. 2nd ed. Geneva: World Health Organization; 2021 [cited 2026 Dec 10]. Available from: https://iris.who.int/handle/10665/350218
6. World Health Organization. International Health Regulations (2005) [Internet]. 3rd ed. Geneva: World Health Organization; 2016 [cited 2026 Dec 10]. Available from: https://iris.who.int/handle/10665/246107
7. Oppenheim B, Gallivan M, Madhav NK, Brown N, Serhiyenko V, Wolfe ND, et al. Assessing global preparedness for the next pandemic: development and application of an Epidemic Preparedness Index. BMJ Glob Health. 2019;4(1):e001157. doi:10.1136/bmjgh-2018-001157
8. Abbey EJ, Khalifa BAA, Oduwole MO, Ayeh SK, Nudotor RD, Salia EL, et al. The Global Health Security Index is not predictive of coronavirus pandemic responses among Organization for Economic Cooperation and Development countries. PLoS One. 2020;15(10):e0239398. doi:10.1371/journal.pone.0239398
9. Haider N, Yavlinsky A, Chang YM, Hasan MN, Benfield C, Osman AY, et al. The Global Health Security index and Joint External Evaluation score for health preparedness are not correlated with countries' COVID-19 detection response time and mortality outcome. Epidemiol Infect. 2020;148:e210. doi:10.1017/S0950268820002046
10. COVID-19 National Preparedness Collaborators. Pandemic preparedness and COVID-19: an exploratory analysis of infection and fatality rates, and contextual factors associated with preparedness in 177 countries, from Jan 1, 2020, to Sept 30, 2021. Lancet. 2022;399(10334):1489-512. doi:10.1016/S0140-6736(22)00172-6
11. Razavi A, Erondu NA, Okereke E. The Global Health Security Index: what value does it add? BMJ Glob Health. 2020;5(4):e002477. doi:10.1136/bmjgh-2020-002477
12. World Health Organization. Early detection, assessment and response to acute public health events: implementation of early warning and response with a focus on event-based surveillance: interim version [Internet]. Geneva: World Health Organization; 2014 [cited 2026 Dec 10]. WHO/HSE/GCR/LYO/2014.4. Available from: https://iris.who.int/handle/10665/112667
13. Paquet C, Coulombier D, Kaiser R, Ciotti M. Epidemic intelligence: a new framework for strengthening disease surveillance in Europe. Euro Surveill. 2006;11(12):212-4. doi:10.2807/esm.11.12.00665-en
14. Balajee SA, Salyer SJ, Greene-Cramer B, Sadek M, Mounts AW. The practice of event-based surveillance: concept and methods. Glob Secur (Abingdon). 2021;6(1):1-9. doi:10.1080/23779497.2020.1848444
15. Madoff LC. ProMED-mail: an early warning system for emerging diseases. Clin Infect Dis. 2004;39(2):227-32. doi:10.1086/422003
16. Brownstein JS, Freifeld CC, Reis BY, Mandl KD. Surveillance sans frontières: Internet-based emerging infectious disease intelligence and the HealthMap project. PLoS Med. 2008;5(7):e151. doi:10.1371/journal.pmed.0050151
17. Freifeld CC, Mandl KD, Reis BY, Brownstein JS. HealthMap: global infectious disease monitoring through automated classification and visualization of Internet media reports. J Am Med Inform Assoc. 2008;15(2):150-7. doi:10.1197/jamia.M2544
18. Mykhalovskiy E, Weir L. The Global Public Health Intelligence Network and early warning outbreak detection: a Canadian contribution to global public health. Can J Public Health. 2006;97(1):42-4. doi:10.1007/BF03405213
19. Williams GS, Koua EL, Abdelmalik P, Kambale F, Kibangou E, Nguna J, et al. Evaluation of the epidemic intelligence from open sources (EIOS) system for the early detection of outbreaks and health emergencies in the African region. BMC Public Health. 2025;25(1):857. doi:10.1186/s12889-025-21998-9
20. Poljanšek K, Marin-Ferrer M, Vernaccini L, Messina L. Incorporating epidemics risk in the INFORM Global Risk Index. Luxembourg: Publications Office of the European Union; 2019. EUR 29603 EN. doi:10.2760/990429
21. OECD, European Union, Joint Research Centre - European Commission. Handbook on constructing composite indicators: methodology and user guide. Paris: OECD Publishing; 2008. doi:10.1787/9789264043466-en
22. Saisana M, Saltelli A, Tarantola S. Uncertainty and sensitivity analysis techniques as tools for the quality assessment of composite indicators. J R Stat Soc Ser A Stat Soc. 2005;168(2):307-23. doi:10.1111/j.1467-985X.2005.00350.x
23. Greco S, Ishizaka A, Tasiou M, Torrisi G. On the methodological framework of composite indices: a review of the issues of weighting, aggregation, and robustness. Soc Indic Res. 2019;141(1):61-94. doi:10.1007/s11205-017-1832-9
24. Lazer D, Kennedy R, King G, Vespignani A. The parable of Google Flu: traps in big data analysis. Science. 2014;343(6176):1203-5. doi:10.1126/science.1248506
25. World Health Organization. Disease Outbreak News [Internet]. Geneva: World Health Organization; c2026 [cited 2026 Dec 10]. Available from: https://www.who.int/emergencies/disease-outbreak-news
26. Carlson CJ, Boyce MR, Dunne M, Graeden E, Lin J, Abdellatif YO, et al. The World Health Organization's Disease Outbreak News: a retrospective database. PLOS Glob Public Health. 2023;3(1):e0001083. doi:10.1371/journal.pgph.0001083
27. German RR, Lee LM, Horan JM, Milstein RL, Pertowski CA, Waller MN; Guidelines Working Group Centers for Disease Control and Prevention (CDC). Updated guidelines for evaluating public health surveillance systems: recommendations from the Guidelines Working Group. MMWR Recomm Rep. 2001;50(RR-13):1-35. Available from: https://pubmed.ncbi.nlm.nih.gov/18634202/
28. Kaplan S, Garrick BJ. On the quantitative definition of risk. Risk Anal. 1981;1(1):11-27. doi:10.1111/j.1539-6924.1981.tb01350.x
29. World Health Organization. Rapid risk assessment of acute public health events [Internet]. Geneva: World Health Organization; 2012 [cited 2026 Dec 10]. WHO/HSE/GAR/ARO/2012.1. Available from: https://iris.who.int/handle/10665/70810
30. World Health Organization. Pathogens prioritization: a scientific framework for epidemic and pandemic research preparedness [Internet]. Geneva: World Health Organization; 2024 [cited 2026 Dec 10]. Available from: https://www.who.int/publications/m/item/pathogens-prioritization-a-scientific-framework-for-epidemic-and-pandemic-research-preparedness
31. McCullagh P, Nelder JA. Generalized linear models. 2nd ed. London: Chapman and Hall; 1989. doi:10.1007/978-1-4899-3242-6
32. Wallinga J, Lipsitch M. How generation intervals shape the relationship between growth rates and reproductive numbers. Proc Biol Sci. 2007;274(1609):599-604. doi:10.1098/rspb.2006.3754
33. WHO Ebola Response Team. Ebola virus disease in West Africa: the first 9 months of the epidemic and forward projections. N Engl J Med. 2014;371(16):1481-95. doi:10.1056/NEJMoa1411100
34. Cori A, Ferguson NM, Fraser C, Cauchemez S. A new framework and software to estimate time-varying reproduction numbers during epidemics. Am J Epidemiol. 2013;178(9):1505-12. doi:10.1093/aje/kwt133
35. King AA, Domenech de Cellès M, Magpantay FMG, Rohani P. Avoidable errors in the modelling of outbreaks of emerging pathogens, with special reference to Ebola. Proc Biol Sci. 2015;282(1806):20150347. doi:10.1098/rspb.2015.0347
36. Gostic KM, McGough L, Baskerville EB, Abbott S, Joshi K, Tedijanto C, et al. Practical considerations for measuring the effective reproductive number, Rt. PLoS Comput Biol. 2020;16(12):e1008409. doi:10.1371/journal.pcbi.1008409
37. Wilson EB. Probable inference, the law of succession, and statistical inference. J Am Stat Assoc. 1927;22(158):209-12. doi:10.1080/01621459.1927.10502953
38. Lipsitch M, Donnelly CA, Fraser C, Blake IM, Cori A, Dorigatti I, et al. Potential biases in estimating absolute and relative case-fatality risks during outbreaks. PLoS Negl Trop Dis. 2015;9(7):e0003846. doi:10.1371/journal.pntd.0003846
39. Wittmann BJ, Alexanian T, Bartling C, Beal J, Clore A, Diggans J, et al. Strengthening nucleic acid biosecurity screening against generative protein design tools. Science. 2025;390(6768):82-7. doi:10.1126/science.adu8578
40. Cox LA Jr. What's wrong with risk matrices? Risk Anal. 2008;28(2):497-512. doi:10.1111/j.1539-6924.2008.01030.x
41. Saltelli A, Ratto M, Andres T, Campolongo F, Cariboni J, Gatelli D, et al. Global sensitivity analysis: the primer. Chichester: John Wiley & Sons; 2008. doi:10.1002/9780470725184
42. Saltelli A, Annoni P, Azzini I, Campolongo F, Ratto M, Tarantola S. Variance based sensitivity analysis of model output. Design and estimator for the total sensitivity index. Comput Phys Commun. 2010;181(2):259-70. doi:10.1016/j.cpc.2009.09.018
43. Jansen MJW. Analysis of variance designs for model output. Comput Phys Commun. 1999;117(1-2):35-43. doi:10.1016/S0010-4655(98)00154-4
44. Collins GS, Reitsma JB, Altman DG, Moons KGM. Transparent reporting of a multivariable prediction model for individual prognosis or diagnosis (TRIPOD): the TRIPOD statement. BMJ. 2015;350:g7594. doi:10.1136/bmj.g7594
45. Nosek BA, Ebersole CR, DeHaven AC, Mellor DT. The preregistration revolution. Proc Natl Acad Sci U S A. 2018;115(11):2600-6. doi:10.1073/pnas.1708274114
46. Tashman LJ. Out-of-sample tests of forecasting accuracy: an analysis and review. Int J Forecast. 2000;16(4):437-50. doi:10.1016/S0169-2070(00)00065-0
47. Bracher J, Ray EL, Gneiting T, Reich NG. Evaluating epidemic forecasts in an interval format. PLoS Comput Biol. 2021;17(2):e1008618. doi:10.1371/journal.pcbi.1008618
48. Hanley JA, McNeil BJ. The meaning and use of the area under a receiver operating characteristic (ROC) curve. Radiology. 1982;143(1):29-36. doi:10.1148/radiology.143.1.7063747
49. Brier GW. Verification of forecasts expressed in terms of probability. Mon Weather Rev. 1950;78(1):1-3. doi:10.1175/1520-0493(1950)078<0001:VOFEIT>2.0.CO;2
50. Gneiting T, Raftery AE. Strictly proper scoring rules, prediction, and estimation. J Am Stat Assoc. 2007;102(477):359-78. doi:10.1198/016214506000001437
51. Murphy AH. A new vector partition of the probability score. J Appl Meteorol. 1973;12(4):595-600. doi:10.1175/1520-0450(1973)012<0595:ANVPOT>2.0.CO;2
52. Field CA, Welsh AH. Bootstrapping clustered data. J R Stat Soc Series B Stat Methodol. 2007;69(3):369-90. doi:10.1111/j.1467-9868.2007.00593.x
53. Matsumoto M, Nishimura T. Mersenne twister: a 623-dimensionally equidistributed uniform pseudo-random number generator. ACM Trans Model Comput Simul. 1998;8(1):3-30. doi:10.1145/272991.272995
54. Collins GS, Moons KGM, Dhiman P, Riley RD, Beam AL, Van Calster B, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. doi:10.1136/bmj-2023-078378
55. Pollett S, Johansson MA, Reich NG, Brett-Major D, Del Valle SY, Venkatramanan S, et al. Recommended reporting items for epidemic forecasting and prediction research: the EPIFORGE 2020 guidelines. PLoS Med. 2021;18(10):e1003793. doi:10.1371/journal.pmed.1003793
56. Lewis G, Millett P, Sandberg A, Snyder-Beattie A, Gronvall G. Information hazards in biotechnology. Risk Anal. 2019;39(5):975-81. doi:10.1111/risa.13235
57. O'Hagan A, Buck CE, Daneshkhah A, Eiser JR, Garthwaite PH, Jenkinson DJ, et al. Uncertain judgements: eliciting experts' probabilities. Chichester: John Wiley & Sons; 2006. doi:10.1002/0470033312
58. Hemming V, Burgman MA, Hanea AM, McBride MF, Wintle BC. A practical guide to structured expert elicitation using the IDEA protocol. Methods Ecol Evol. 2018;9(1):169-80. doi:10.1111/2041-210X.12857
59. Gosling JP. SHELF: the Sheffield elicitation framework. In: Dias LC, Morton A, Quigley J, editors. Elicitation: the science and art of structuring judgement. Cham: Springer; 2018. p. 61-93. doi:10.1007/978-3-319-65052-4_4
60. Satopää VA, Baron J, Foster DP, Mellers BA, Tetlock PE, Ungar LH. Combining multiple probability predictions using a simple logit model. Int J Forecast. 2014;30(2):344-56. doi:10.1016/j.ijforecast.2013.09.009
