# Supplementary material

Supplement to: A daily composite index of biological threat built from public reports: construction, uncertainty
analysis and evaluation against the WHO outbreak record.

Reference numbers in square brackets refer to the reference list of the main text. Equations in this supplement
are numbered S1 to S19; equations (1) to (4) are in the main text.

## Supplementary data

Supplementary Appendix S1 is the formal specification of the method. Section S2 gives additional results, and
Supplementary Tables S1 to S15 are numbered in order of citation from the main text; Tables S3 and S6 are part of
Appendix S1 and the others follow Section S2. The supplementary data files are in
the repository at https://github.com/Synthyra/biothreat-monitor.

Supplementary data files:

- Supplementary Data 1: source registry (class, organisation, public-health-authority flag, access method, polling
  interval, first collection date, report count) and per-source reading and filtering rules
  (`docs/source-registry.md`, `docs/spec/sources.md`).
- Supplementary Data 2: gazetteer of 233 countries and territories, region names and weak place signals
  (`docs/spec/gazetteer.md`).
- Supplementary Data 3: pathogen and topic dictionaries and other classification patterns (`docs/spec/keywords.md`).
- Supplementary Data 4: pre-registration of the hold-out analysis (`evals/prereg/E13-holdout.md`).
- Supplementary Data 5: settings files with every expert-judgement value, its rationale and evidence
  (`assessment/*.toml`).
- Supplementary Data 6: stored evaluation results with provenance, and the collected numbers cited in the paper
  (`evals/results/*.json`, `evals/numbers.json`).
- Supplementary Data 7: prompts of the three language-model tasks (`evals/claude_jobs/`).

**Provenance.** The index reported in the main text is stored reading 6 of 10 December 2026. The secondary
evaluations and the sensitivity analysis read a frozen copy of the database of the same date (sha256
`76d46242…65e370`), run at commit `d58f6b1`. The hold-out analysis was registered and run once at commit
`6f0f03b`. The WHO DON archive file has sha256 `5c1e41de1a9537cd72db035c51b9e96fa39e3c7f2b3c1f10f68bc27fa9d51ffa`.
Every stored reading and result records the code commit, a flag for uncommitted changes, and the sha256 of every
settings file.

## Supplementary Appendix S1. Formal specification

This appendix states every rule, formula and constant the method uses, so that the index, its interval and every
evaluation can be rebuilt without our implementation. Where it and the main text differ, this appendix governs.
The long lists are in Supplementary Data 1 (how each of the 77 sources is read and filtered), 2 (gazetteer) and 3
(dictionaries and patterns). The expert-judgement values are in Supplementary Data 5.

### S1.1 Conventions

- A date is an ISO calendar date. A report's publication date *p* is the date the source gives, without the time of
  day. Its knowledge time is `first_seen`, the UTC time we first stored it.
- The reading date *t* is the calendar date (local time of the collecting machine, US Eastern time for every stored reading) of the daily run, which starts
  after 06:30. A window "the last *k* days" is the closed interval [*t* − *k*, *t*] on publication dates.
- A *reading* is the index and its components computed for one date. A reading for *t* uses every stored report; the windows below select from them. Reports are read newest first: by
  publication date descending, then `first_seen` descending. This order fixes the creation order of outbreak threats
  (S1.5), which matters only for exact Monte Carlo draws and for the agreement analysis's choice between threats with the same id. A replay of a stored reading uses
  the reports with `first_seen` at or before the reading's computation time, each in the latest version recorded by
  then.
- $\operatorname{clamp}(x) = \min(10, \max(0, x))$. log is the natural logarithm unless a base is written.
- Rounding: threat dimensions S, C and I are clamped and then rounded to one decimal; threat evidence strength to two decimals;
  domain scores to one decimal before they enter the index; the index to one decimal. Rounding is to nearest, ties to
  even, on the binary value.

### S1.2 Reports and ingest

A report has a source, title *T*, link, publication date, summary *U*, category, region, tags and signals. Its
identifier is the first 16 hexadecimal characters of the SHA-1 of the link with surrounding white space removed. At
each fetch, for each source:

1. Parse the response into reports. Each source's parse-time relevance filter, search terms and signals are in
   Supplementary Data 1.
2. Drop reports with no publication date, and reports published before (fetch date − the source's maximum age). The
   maximum age runs from 30 days (social posts) to 3,650 days (funding and legislative feeds); each source's value is
   in Supplementary Data 1.
3. Classify on the raw title and summary (S1.3).
4. Apply the content guard (main text, Processing), then store. One row per identifier: a later fetch overwrites the stored
   fields and adds a version record when the title, summary, date, tags or signals changed.

Step 3 runs on the raw summary and step 4 stores only the guarded text, so a reimplementation has to classify at
collection time.

### S1.3 Classification

The patterns are in Supplementary Data 3; place names are in Supplementary Data 2.

**Tags.** Let *X* = *T* + ". " + *U*.

1. Topic tags: every topic whose pattern matches *X*, in dictionary order. Pathogen tags `pathogen:<tag>`: every
   pathogen whose pattern matches *X*, in dictionary order. If both `avian-influenza` and `influenza` match, drop
   `influenza`. If `covid` matches together with `mers` or `sars` and *X* does not match the COVID-strict pattern,
   drop `covid`.
2. Title priority. Let $P_T$ be the pathogens step 1 finds in *T* alone. If $P_T$ is not empty and *T* does not match
   the round-up pattern, keep only the pathogen tags in $P_T$.
3. Dates. If *p* is before 2019-12-01 and the report has `covid`: drop `covid`, and if neither `sars` nor `mers` is
   tagged and *p* is on or after 2012-06-01, add `mers` ("novel coronavirus" in 2012 and 2013 was MERS). Reports
   without `covid` are not touched.
4. Add `novel-agent` if *T* matches the novel-agent pattern. If *T* matches the unknown-cause pattern and no pathogen
   tag remains, add `pathogen:unknown`.
5. Feed labels (HealthMap only; *U* is "label. place." from the feed's disease label and place). If *T* matches the
   animal-or-plant pattern, or $P_T$ is empty and the label matches that pattern or is on the off-topic label list:
   keep only pathogen tags in $P_T$ that are on the zoonotic list, and add `animal-health` if no pathogen tag remains.
   Otherwise, if $P_T$ is empty and the report has pathogen tags: drop them all if *T* matches the untracked-disease
   pattern, or *T* looks English and is not cut off; else keep them and add `feed-label`. *T* looks English when it
   has no character outside U+0000 to U+024F and U+2010 to U+206F, and either has fewer than four words or at least
   8% of its words are English function words (a word is a run of Latin letters or apostrophes).
6. Reports whose parser sets the animal-report flag get `animal-health`: WOAH animal reports, the animal-health
   Telegram channels and the animal-outbreak social accounts listed in Supplementary Data 1. Bluesky and Mastodon
   posts get `social`.

The classifier also adds a display-only tag, `controlled-agent`, which no computation in this method reads.

For WHO DON reports, *U* is the raw Summary field (else Overview) as the API gives it, HTML included; HTML is
stripped only for the signal parser below and before storage.

"The first pathogen tag" of a report, used for events (S1.4), is the first in this order.

**Region.** For a text, find every place name of the three tiers. The best region is taken from the lowest tier
that has any match: the region with the most matches in that tier (each occurrence counts), ties to the region whose first match is earliest in the text.
For a report with a feed place (HealthMap, WOAH): the best region of *T*, else of the place, else the general rule.
General rule: the best region of *T*, else of *U*, else the source's default region (Supplementary Data 1).
Some parsers set the region themselves (stated in Supplementary Data 1); then it is kept.
Remote actions: if *T* matches the remote-action pattern (travel, visa, entry and border measures; lifting or easing
restrictions or bans; donations, donors, pledges, condolences, solidarity), a place is the actor when it is followed
by a possessive that is not about an outbreak ("Qatar's decision"), by an acting verb, or by an agency or government
word ("Taiwan CDC"), or is preceded by "Government of", "Ministry of", "State of" or "Embassy of"; a place preceded
by on, to, for, in, from, into, against, over, with or toward is never the actor. Actors are dropped, and within a
tier the places after those prepositions win. With no place left in *T* or *U*, the region is "Global", not the
source's default.

**Countries.** The canonical names of the tier-1 matches, excluding matches whose matched text is in capitals only
or three characters or fewer (so "USA" or "DPRK" in a text gives a region but no country, while "United Arab
Emirates" gives the country UAE) and the UK's constituent countries, with the Congo rule of the gazetteer. They are read from *T*
alone when the report has a feed place and *T* names a region, else from *T* + ". " + *U* + ". " + place. An empty
list is not stored.

**Global fallback.** Before each daily reading, every report filed under Global is re-resolved: the best region of its
title, else its stored summary, else its feed place. If that gives a region other than Global, the report moves there,
and its countries are set from the same text when it has none.

**Category.** The first rule that applies, with *c*₀ the source's default category:

1. *c*₀ is funding or research: *c*₀.
2. The source is a newsroom (list in Supplementary Data 3), Africa CDC or PAHO, and the report has no pathogen tag:
   policy.
3. The source is WHO News or GOV.UK, the report has a pathogen tag, and it has neither `pandemic-preparedness` nor
   `biosecurity-policy`: outbreak.
4. A newsroom with *c*₀ = outbreak whose title matches the guidance pattern: policy.
5. A newsroom with *c*₀ = outbreak whose title does not match the event-headline pattern: policy.
6. The report has `lab-biosafety`: lab-incident if the source is CIDRAP or GDELT; policy if GOV.UK or Federal Register.
7. The report has `ai-bio` and one of `biosecurity-policy`, `synthesis-screening`, `dual-use-research`: ai-bio.
8. *c*₀ = outbreak and the report has one of `synthesis-screening`, `export-control`, `select-agent`,
   `dual-use-research`: policy.
9. Otherwise *c*₀.

A category set by the parser (stated in Supplementary Data 1; WHO DON reports are always outbreak) is kept.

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

The risk grade is never scored. It is used only in the agreement analysis (S1.13).

### S1.4 Events

One row per (report, country) for every report that has a pathogen tag and a publication date and is neither
`animal-health` nor `social`, all categories included. The row's pathogen is the report's first pathogen tag; its
countries are the stored countries, else the countries the S1.3 country rule finds in the stored title and summary.
A report with no country gives no row. Rows are sorted by
publication date and grouped by (pathogen, country). Within a group a new event starts when a report is more than 60
days after the previous report in the group. A report is official when its source class is `who` or `official`.

### S1.5 Outbreak threats

Constants: window *W* = 60 days, recent period *R* = 14 days, "occurring now" cutoff 21 days.

**Grouping.** Eligible reports have category outbreak or lab-incident, *p* in [*t* − 60, *t*], at least one pathogen
tag, and neither `animal-health` nor `social` (Telegram reports are eligible). A report with *n* pathogen tags joins
*n* groups with weight 1/*n*. A group is keyed (pathogen, region, category). A remote-action report (S1.3) is grouped
under the region S1.3 gives its title and summary, with the acting country taken out of its countries, and is not
eligible when that region is "Global"; every other report keeps its stored region.

**Fold.** For each (pathogen, category), with volumes *V* = sum of weights taken before any merge: the dominant group
has the largest volume, ties to the alphabetically last region. Every other group with *V* < 0.25 · $V_\text{dom}$ and no
report from a `who` or `official` source is merged into the dominant group, and its region is recorded as a merged
region. Threat id: pathogen:region (an outbreak and a lab-incident threat of one pathogen and region share the id;
they are still separate threats). Threats are created in the order in which their group key first appears when the
reports are read in the S1.1 order; a merged group's threat keeps the dominant group's place.

**Count series.** For pathogen *q* and region *r*, the WHO DON reports with exactly one pathogen tag, *q*, region *r*
and a case count, over the whole history and any category.

For each threat, with reports *M*, weights *w* and own region *r*:

**Severity.** S = the prior of the pathogen in the severity-prior settings, or 3.0 if it has none. If any report in *M* has
`novel-agent` and S < 6.5, then S = 6.5.

**Scale.** Let *M*₁ be the reports of *M* with exactly one pathogen tag.

- Deaths *D* = the largest deaths signal in *M*₁ (0 if none).
- Cases *K*: 0 if *M*₁ is empty. Otherwise, from the count series of (pathogen, *r*): the largest count among
  reports published in [*t* − 60, *t*]; if there is none, *K* = 0; else subtract the count of the latest report
  published before *t* − 365 (0 if none) and floor at 0.
- Magnitude $= \min\bigl(6,\ 6 \log_{10}(K + 1) / \log_{10}(10{,}000)\bigr)$ if $K > 0$, else $\min\bigl(3,\ 0.8 \log_2(V + 1)\bigr)$ with $V$ the
  sum of weights in *M* after the fold.
- Countries $= \min\bigl(3,\ 1.2 \log_2(N + 1)\bigr)$, $N$ the number of distinct countries over *M*.
- PHEIC = 1 if any report in *M* has the PHEIC signal, else 0.
- Deaths term = 0 if *K* > 0; else 1.0 if *D* ≥ 1,000, 0.5 if *D* ≥ 100, else 0.
- Expansion. Over *M*, split reports into recent (*p* ≥ *t* − 14) and before (*p* < *t* − 14). New countries =
  countries in recent reports not in before reports, or none if before reports name no country; new places likewise for
  the feed place field. Expansion $= \min\bigl(3,\ \min(2, 0.7 \cdot \text{new countries}) + \min(1, 0.25 \cdot \text{new places}) + 0.5 \text{ if the threat has a merged region other than Global}\bigr)$,
  rounded to two decimals.
- $C = \operatorname{clamp}(\text{magnitude} + \text{countries} + \text{PHEIC} + \text{deaths term} + \text{expansion})$.

**Imminence.**

- Status = 7 if *t* minus the latest publication date in *M* is at most 21 days, else 4.
- Baseline sources: the sources whose earliest published report, among all stored reports, is on or before *t* − 53
  days. Others are in cold start and do not count toward the rate.
- $n_\text{recent}$ = sum of weights of baseline-source reports in *M* with $p \ge t - 14$; $n_\text{prior}$ = the same with
  $p < t - 14$.
- $\rho = \dfrac{n_\text{recent} / 14}{\max(n_\text{prior} / 46,\ 1/60)}$.
- Reporting trend: +3 if $\rho > 2$; else +1.5 if $\rho > 1.2$; else −3 if $\rho < 0.5$ and $n_\text{prior} \ge 3$; else 0.
- Growth trend, for outbreak-category threats with a growth estimate *r* (S1.6): +3 if $r > \ln 2 / 60$; 0 if
  $r > -\ln 2 / 60$; −3 otherwise.
- Trend = the larger of the two. $I = \operatorname{clamp}(\text{status} + \text{trend})$.

The seven components (magnitude, countries, PHEIC, deaths term, expansion, status, trend) are kept for the interval
(S1.10) as computed: unrounded, except expansion, which is the two-decimal value above.

**Evidence strength.** Over the reports of *M*:

- authorities = the set of organisations of reports whose source is a public-health authority (class `who` or
  `official` and marked "yes" in the registry's "Health authority" column). WHO DON, WHO News, the four WHO regional
  office channels and PAHO are one organisation, WHO; CDC MMWR is US CDC; every other source is its own organisation;
- counts = some WHO DON report has a case count;
- curated = the set of `curated`-class sources (distinct sources count as independent; we do not test independence further);
- media = the set of sources that are not health authorities, not curated and not Telegram (official channels that
  do not confirm outbreaks fall here).

**Table S3.** Evidence strength rules for outbreak threats.

| Evidence strength | First condition that holds |
|---|---|
| 0.85 | at least 2 authorities and counts |
| 0.7 | (at least 1 authority, counts and at least 1 curated source) or at least 2 authorities |
| 0.5 | at least 1 authority or at least 2 curated sources |
| 0.3 | at least 1 curated source or at least 1 media source |
| 0.1 | otherwise (Telegram only) |

**Domain.** Outbreak category: natural. Lab-incident category: accidental.

### S1.6 Growth rate and implied R

For an outbreak threat, take the count series of (pathogen, own region) with *p* in [*t* − 120, *t*] and a positive
count, sorted by date. Clean it in order: drop a point whose count is below the last kept count; if a point is fewer
than 3 days after the last kept point, replace the last kept point by (this date, the larger count). An estimate needs
at least 4 points, at least 14 days from first to last, a last count of at least 20, and at least 3 intervals.

For interval $j$ between successive points: new cases $y_j$, length $\Delta_j$ days, midpoint $x_j$ in days from the first
point. Fit

$$\log \mathrm{E}[y_j] = \log \Delta_j + a + r x_j \tag{S1}$$

by iteratively reweighted least squares, starting from
$a = \log(\sum y / \sum \Delta)$, $r = 0$, with weights $\mu_j$ (floored at $10^{-10}$), working response $a + r x_j + (y_j - \mu_j)/\mu_j$
and the linear predictor capped at 50 inside the exponential. Converged when $a$ and $r$ both change by less than
$10^{-9}$; no estimate if there are no new cases in the series, if convergence takes more than 50 iterations, if the weighted design is singular, or if $\lvert r \rvert > 1$.
With $\mu$ at the fit and $n$ intervals:

$$\begin{aligned} \operatorname{Var}(r) &= \frac{\sum \mu}{\sum \mu \cdot \sum \mu x^2 - \left(\sum \mu x\right)^2}, \\ \varphi &= \max\!\left(1,\ \frac{\sum (y - \mu)^2/\mu}{n - 2}\right), \\ \mathrm{SE} &= \sqrt{\varphi \cdot \operatorname{Var}(r)}, \end{aligned} \tag{S2}$$

with $\varphi$ the dispersion; 95% interval $r \pm t_{0.975,\,n-2} \cdot \mathrm{SE}$, with $t$ quantiles to two decimals
(12.71, 4.30, 3.18, 2.78, 2.57, 2.45, 2.36, 2.31, 2.26, 2.23 for 1 to 10 df; the usual two-decimal values to 30 df;
2.0 above 30).

Implied R $= (1 + r\theta)^{k}$, with $k = (m/s)^2$ and $\theta = s^2/m$, from the mean $m$ and sd $s$ in
the generation-interval settings; undefined when $1 + r\theta \le 0$; computed only for pathogens listed there; no interval
below 3 df. R is displayed and never scored.

### S1.7 Standing threats

Each threat in the standing-threat settings without `superseded_by` (laboratory expansion and oversight; state programmes and treaty compliance)
enters with its S, C, I, evidence strength and domain as written. If it names a `dynamic_topic`: *a* = number of stored reports
of any source and category with that topic tag and *p* in [*t* − 90, *t*]; *b* = the same with *p* in
[*t* − 180, *t* − 90). I becomes $\operatorname{clamp}(I + 1)$ if $a > 1.5 \cdot \max(b, 2)$, $\operatorname{clamp}(I - 1)$ if $a < 0.5 \cdot b$, else
unchanged. The superseded threats are used only if the engineered sub-index cannot be computed.

### S1.8 Engineered sub-index

**Indicator values** *v* (indicators in the engineered-agent settings):

- public: the stated value; a schedule entry with a gate replaces it once its gating event in
  the gating-event settings has an `occurred` date on or before *t*, whatever the entry's own date; an entry without a
  gate applies from its date; entries are applied in date order;
- dynamic: the number of stored reports with *p* in [*t* − `days`, *t*] that carry every tag in `tags_all`, at least one
  tag in `tags_any`, come from a source in `sources` and have a category in `categories` (each condition only when
  given). With `exclude_hoax`, reports with the hoax flag or "hoax" in the title are skipped. With `distinct_cases`, reports
  are counted once per case key: the lower-case title cut before the first of the words sentenced, plead, pleads,
  charged, convicted, indicted, arrested, guilty; letters and spaces only; trimmed; first 40 characters. With
  `min_history_days` or `min_items`: among all stored reports matching `tags_any` and `sources` (any date), if the days
  from the earliest publication date to *t* are fewer than `min_history_days` or the reports fewer than `min_items`, the value is missing;
- telemetry: the latest imported aggregate; missing while none is imported (none is);
- derived (`below_tested_bar`): $u + (1 - u)(1 - \tau)$, with $u$ the unscreened share and $\tau$ the tested-tool share.

Normalised value

$$z = \min\!\left(1,\ \max\!\left(0,\ \frac{v - \text{low}}{\text{high} - \text{low}}\right)\right), \tag{S3}$$

rounded to three decimals; missing when *v* is.

**Factors.** For F in D (design diffusion), A (physical access), XI (intentional actor signals), XU (inadvertent
actor signals) and L (gaps in DNA synthesis screening): the weighted mean of *z* over the factor's indicators with role "score" and a
value, rounded to three decimals; missing if none has a value. A missing factor is 0.5 wherever it is used.

**Measured share** *m* = (weight of role-"score" indicators with a value and grade documented, counted or telemetry)
/ (weight of all role-"score" indicators), rounded to two decimals.

**Paths** (one summary score for each route, displayed and not used in the index)

$$P = 100 \prod_F \max(0.05, F)^{e_F}, \tag{S4}$$

with exponents $e_F$ of 0.30 (D), 0.25 (A), 0.15 (XI) and 0.30 (L) for the deliberate path and 0.25 (D), 0.35 (A),
0.20 (XU) and 0.20 (L) for the inadvertent path, rounded to one decimal. Screening scenarios: below-bar
share $b_k = u + (1 - u)k$ and share not caught $b_k + (1 - b_k)\mu$ for $k$ = 0, 0.5, 1, with $\mu$ the published
miss rate.

**Threats.** Deliberate:

$$I_\text{deliberate} = 10 \cdot \max(0.05, \mathit{XI})^{0.4} \cdot \max(0.05, L)^{0.6}; \tag{S5}$$

S and C from `[severity]` and `[scale]`;
evidence strength $= \operatorname{round}(0.2 + 0.6m, 2)$; domain deliberate. Inadvertent:

$$I_\text{inadvertent} = 10 \cdot \max(0.05, \mathit{XU})^{0.5} \cdot \max(0.05, L)^{0.5}; \tag{S6}$$

domain accidental. I is rounded to one decimal. If the threat's actor factor (XI or XU) is missing, $I = \min(I, 4.0)$
and evidence strength $= \min(\text{evidence strength}, 0.30)$.

### S1.9 Aggregation and levels

Threat risk $R$ is equation (1) of the main text (0 if any dimension is 0). For each domain, with $R_1 \ge R_2 \ge R_3$
its three largest risks (missing ones count 0):

$$\text{domain} = \frac{R_1 + 0.5 R_2 + 0.25 R_3}{1.75}, \tag{S7}$$

rounded to one decimal; a domain
with no threat scores 0.

$$\text{raw index} = 0.4 \cdot \text{natural} + 0.2 \cdot \text{accidental} + 0.4 \cdot \text{deliberate}. \tag{S8}$$

Mitigation is not applied
(if it were: $\text{raw} \times (1 - 0.25 \cdot p/10)$). $\text{Index} = \min(100, \max(0, \text{raw} + \text{adjustment}))$, the adjustment bounded to ±10.
Level: 5 if index ≥ 80, 4 if ≥ 60, 3 if ≥ 40, 2 if ≥ 20, else 1. The reading without the expert-judgement domains is
$\min(100, \max(0, \text{natural} + \text{adjustment}))$.

### S1.10 Monte Carlo interval

Inputs: the reading's threats in descending order of point risk (ties keep creation order: outbreak threats, then
standing, then engineered-agent), each with S, C, I, evidence strength, kind, pathogen and, for outbreak threats, the seven
unrounded components. Ranges are in the uncertainty settings.

**One draw**, sampled in this order:

1. priors: for each distinct pathogen of the outbreak threats, in alphabetical order, $\delta_q \sim U(-1, 1)$; then one shared
   $\delta \sim U(-0.5, 0.5)$;
2. dimension weights $\sim \operatorname{Dirichlet}(30 \cdot (0.4, 0.3, 0.3))$, drawn as three $\operatorname{Gamma}(30 \cdot w, 1)$ variables divided by their sum;
3. domain weights $\sim \operatorname{Dirichlet}(30 \cdot (0.4, 0.2, 0.4))$ in the order natural, accidental, deliberate, drawn the same way;
4. constants: seven multipliers $k_j \sim U(0.75, 1.25)$, in the order magnitude, countries, PHEIC, deaths term, expansion,
   status, trend;
5. standing values: for each standing or engineered-agent threat in threat order, three shifts $\sim U(-1.5, 1.5)$ for S, C, I;
6. decay: $d \sim U(0.25, 0.75)$;
7. evidence strength: for each threat in threat order, three standard normals $z_S$, $z_C$, $z_I$.

**Dimensions in a draw.** Outbreak threat:

$$\begin{aligned} S' &= S + \delta_q + \delta, \\ C' &= C + \textstyle\sum_j (k_j - 1) \cdot \text{component}_j \quad \text{over the five Scale components}, \\ I' &= I + \textstyle\sum_j (k_j - 1) \cdot \text{component}_j \quad \text{over status and trend}. \end{aligned} \tag{S9}$$

Standing and engineered-agent threat: each dimension plus
its shift. Every threat then adds $\sigma_0 \cdot (1 - \text{evidence strength}) \cdot z$, with the noise scale $\sigma_0 = 3.0$, to each dimension, and each dimension is clamped to [0, 10]. S, C
and I here are the published (clamped, rounded) dimensions.

**Index in a draw.** Risks (equation (1) of the main text) with the drawn dimension weights; each domain

$$\text{domain} = \frac{R_1 + d R_2 + d^2 R_3}{1 + d + d^2} \tag{S10}$$

over its
top three (no rounding); index = Σ drawn weight × domain, then mitigation and adjustment as in S1.9. The reading
without the expert-judgement domains restricts the domain weights to natural and renormalises, so it is the natural
domain in each draw.

**Summary.** 2,000 draws. p05, p50 and p95 are linear-interpolation quantiles of the sorted draws (position
(*n* − 1)·*q*); the sd is the population standard deviation; each level's probability is the share of draws in it, with each draw's level taken from its unrounded index.

**Generator.** Seed 20261210, a fresh generator for each interval (the full reading and the reading without the
expert-judgement domains each start from the seed). We use the Mersenne Twister generator of the Python standard
library (`random.Random`, with its `uniform`, `gammavariate` and `gauss` methods). Matching our published decimals
exactly needs that generator and the draw order above; any other generator gives the same distributions and differs
only by Monte Carlo error.

Every bootstrap below uses the same generator. A cluster resample draws one cluster at a time with `choice` from
the sorted cluster list, as many times as there are clusters; a row resample (sensitivity analysis) draws row indices with
`randrange`. Each resample pools the rows of the drawn clusters, a cluster drawn twice counting twice.

### S1.11 Sensitivity analysis

The sensitivity analysis computes the threats once for the run date from the frozen data. The base index is recomputed by the S1.10 draw
function at the central values (no shifts, no noise, *d* = 0.5, central weights), without rounding the domains.

**Variance indices.** A generator seeded 20261211 draws matrix A (8,000 draws), then matrix B (8,000 draws).
$A_B^{(i)}$ is A with group $i$ taken from the same row of B. With $f$ the index: $V$ = population variance of the 16,000
values $f(A)$ and $f(B)$, $f_0$ their mean. First order and total order:

$$S_i = \frac{\operatorname{mean}\bigl[(f(B) - f_0)\,(f(A_B^{(i)}) - f(A))\bigr]}{V}, \qquad S_{Ti} = \frac{\operatorname{mean}\bigl[(f(A) - f(A_B^{(i)}))^2\bigr]}{2V}, \tag{S11}$$

each mean over rows. Bootstrap: 300 replicates, each one resample of the *n* row indices (drawn with `randrange(n)`) shared by all
seven groups, with replacement, by a generator seeded 17, *V* and *f*₀ recomputed in each; 95% interval from the 2.5% and 97.5%
linear-interpolation quantiles.

**Alternative aggregation choices** (point values): each domain divided by the sum of the decay weights of the threats
present (1, 1.5 or 1.75); the top threat only per domain; domain weights 1/3 each; mitigation subtracted
(raw × (1 − 0.25 · 4.5/10), domains rounded). The first three use the threat risks of the reading, with domains
not rounded and no clamp; all four add the setting adjustment, and the index is rounded to one decimal at the end.

**Scenarios.** The whole reading recomputed from the reports with one change: threat window 45 or 90 days (the prior
period of the rate becomes *W* − *R*, the rate floor 1/*W*, the cold-start edge *t* − (*W* − 7), and expansion uses *W*; the
case-count window in Scale stays 60 days); recent period 7 or 21 days (the rate and the expansion split both use it); "occurring now" 14 or 30 days;
outbreak-threat evidence strength rungs (0.7, 0.55, 0.35, 0.2, 0.05) or (0.95, 0.85, 0.65, 0.45, 0.2), standing and
engineered-agent evidence-strength values unchanged; every report's region set to Global (applied to the reports after the stored Global re-resolution of S1.3, which
is not rerun inside a scenario); every report's region
set to its first stored country (alphabetical) where it has one; tested-tool share 1 or 0 (0% or 100% of screened
volume below the bar); the evidence-strength noise scale $\sigma_0$ at 1.5 or 4.5. Each scenario reports its index and the S1.10 interval; the central run
and the two noise-scale runs also report first-order indices with 2,000 base draws, generator seeded 20261211,
and no bootstrap.

### S1.12 Escalation model

**Reports.** Every WHO Disease Outbreak News report: the full public archive (WHO's Disease Outbreak News API, English, ordered by publication time ascending, 100
records per request, skipping 0, 100, 200, ... until a request returns none)
plus reports collected live, de-duplicated by link, each classified with S1.3. A report contributes one record per
pathogen tag, with its date and its set of stored countries.

**Rows.** Prediction dates *d* = start + 30*k* (*k* = 0, 1, ...) up to the end date. For each date and pathogen *q*,
with age *a* = *d* − report date over reports dated on or before *d*: the pathogen is active if its latest report has
*a* ≤ 90. Features of an active pathogen:

**Table S6.** Features of the escalation model.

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
Minimise

$$-\sum_i \bigl[y_i \log p_i + (1 - y_i) \log(1 - p_i)\bigr] + \tfrac{1}{2} \lambda \sum_j \beta_j^2 \tag{S12}$$

with $\lambda = 1$ and the intercept not penalised, by
Newton's method from zero, at most 25 steps, stopping when every step component is below 10⁻⁶; the linear predictor
is clipped to ±30 inside the logistic. Count-only model: the same fit on n90 alone. Base rate: the training mean of
the outcome.

**Scores.** Brier $= \operatorname{mean}(p - y)^2$. Log loss with $p$ and $1 - p$ floored at $10^{-6}$. AUC = probability that a
positive scores above a negative, ties counted half. Skill $= 1 - \text{Brier} / \text{Brier(base rate)}$.

**Paired cluster bootstrap** (rolling-origin backtest, hold-out and its exploratory analyses): per row

$$\delta = (p_\text{other} - y)^2 - (p_\text{model} - y)^2; \tag{S13}$$

point =
mean $\delta$. Each of 2,000 replicates draws as many pathogens as there are, with replacement, from the alphabetically
sorted list, pools their rows and takes the mean; generator seeded 20261210, fresh for each comparison. The interval is
the 51st and 1,950th of the sorted replicates.

**Live forecasts.** Each day the model is fitted on all rows from 1997-01-01 to 90 days before the earlier of today and
the latest report, every active pathogen is forecast at today, and each forecast is logged once; the first logged
forecast is scored after 90 days.

### S1.13 Evaluations

**Rolling-origin backtest.** Rows from 1997-01-01 to 90 days before the latest report. For each year *Y* ≥ 2008 with rows:
train on rows with *d* before 1 January *Y* minus 90 days (skip the year if fewer than 50), predict the rows of *Y*.
Calibration: forecasts sorted and cut into chunks of ⌊*N*/5⌋, the remainder forming a last chunk.

**Pre-registered hold-out.** The severity values in the severity-prior settings at the registering commit are
the published ones; only rationale and attribution strings in the file have changed since, which is why its sha256
differs. Test rows: dates 1997-01-01 + 30*k* up to 2007-12-31. Training rows: dates
2009-04-01 + 30*k* up to 90 days before the latest report. Murphy decomposition in ten bins $[b/10, (b + 1)/10)$,
the last including 1:

$$\begin{aligned} \text{reliability} &= \frac{1}{N} \sum_k n_k (\bar p_k - \bar o_k)^2, \\ \text{resolution} &= \frac{1}{N} \sum_k n_k (\bar o_k - \bar o)^2, \\ \text{uncertainty} &= \bar o (1 - \bar o). \end{aligned} \tag{S14}$$

**Hold-out, exploratory reporting items.** Hessian standard errors: $\sqrt{\operatorname{diag}(H^{-1})}$, $H = \sum p(1 - p)\, z z^\top$ + $\lambda$ on the non-intercept
diagonal, at the fit. Bootstrap standard errors: 200 refits on pathogen-cluster resamples of the training rows
(generator seeded 20261210, fresh for each outcome; 200 resamples are drawn and one with a single outcome class
is skipped, so fewer than 200 fits can remain), sample sd. Penalty check at λ = 0.1, 1, 10.
Ablations: the model refitted without severity, or without history, against the full model by the paired cluster
bootstrap. Recency baselines: models on {days_since} and on {n30, days_since}. Reliability: the ten bins above.

**One-step-ahead case-count forecasts.** Data: the WHO DON archive. Episodes: reports with exactly one pathogen tag and a positive
case count, grouped by (pathogen, region), in date order; a new episode starts when a report is more than 120 days
after the previous one or its count is below half the episode's largest count so far; episodes with fewer than 5
reports (before cleaning) are dropped. For each episode, the full series is the S1.6 cleaning of all its reports. At each point *k*
except the last, the forecast origin is its date *d*ₖ; the visible series is the S1.6 cleaning of the episode's
reports dated within [*d*ₖ − 120, *d*ₖ]; the origin is used only if S1.6 gives an estimate for it. Trend model (`ols_120d`): ordinary
least squares of

$$y_j = \ln\bigl(\max(\Delta\text{cases}_j / \Delta_j,\ 0.5 / \Delta_j)\bigr) \tag{S15}$$

on the midpoints $x_j$, slope $r$, with $s^2 = \mathrm{RSS} / \max(n - 2, 1)$.
The S1.6 quasi-Poisson fit only decides whether the origin is used; the forecast uses this OLS slope. The
target is the next point of the full series, $\Delta$ days after the last visible point, at midpoint $x_\text{new}$. Trend centre and sd:

$$\text{centre} = \bar y + r (x_\text{new} - \bar x), \qquad \text{sd} = s \sqrt{1 + \frac{1}{n} + \frac{(x_\text{new} - \bar x)^2}{S_{xx}}}. \tag{S16}$$

Persistence centre: the last $y$; sd: the root mean
square of successive differences of $y$. For $\alpha$ = 0.5, 0.2, 0.05 the interval on new cases is

$$\exp(\text{centre} \pm z_\alpha \cdot \text{sd}) \cdot \Delta, \qquad z_\alpha = \Phi^{-1}(1 - \alpha/2) \cdot t_{0.975,\,\max(n-2,1)} / 1.96; \tag{S17}$$

the median is $\exp(\text{centre}) \cdot \Delta$.
Observed new cases = max(0, next count − last visible count). WIS [47] on $\log(1 + \cdot)$ of the
observation, median $m$ and bounds $l$, $u$:

$$\mathrm{WIS} = \frac{1}{3.5} \Bigl(0.5 \lvert y - m \rvert + \sum_\alpha \tfrac{\alpha}{2} \Bigl[(u - l) + \tfrac{2}{\alpha} (l - y)^+ + \tfrac{2}{\alpha} (y - u)^+\Bigr]\Bigr). \tag{S18}$$
Episode bootstrap: 1,000 replicates over (pathogen, region, episode start), generator seeded 11; each replicate
takes the mean of the per-forecast differences WIS(trend) − WIS(persistence) over the pooled forecasts; interval
from the 26th and 975th sorted values. `trend_better_share` is the share of forecasts with the lower WIS for the
trend. Secondary: absolute error |log(1 + predicted new cases) − log(1 + observed new cases)|, predicted new cases =
exp(centre) · Δ, for persistence, the trend, `damped_half` (centre $y_\text{last} + 0.5\, r\, (x_\text{new} - x_\text{last})$) and
`mean_last3` (log of the mean of exp(*y*) over the last three intervals); `persistence_beats_trend_share` compares
these absolute errors. Coverage: $\lvert (y_\text{obs} - \text{trend centre}) / \text{sd} \rvert \le k \cdot t_{0.975,\,n-2}$ on the log incidence scale;
the widening *k* is the smallest of 1.00, 1.05, ... reaching 95% on origins before 2015-01-01. Direction: growing if
a slope exceeds ln 2/60, declining if below −ln 2/60, else flat. The trend's direction uses *r*; `last_change` uses
$(y_\text{last} - y_\text{prev}) / \max(x_\text{last} - x_\text{prev}, 1)$; the realised direction uses the same OLS slope of log daily
incidence computed on the full-series points dated from the last visible point to 42 days after it, when there are
at least 3.

**PHEIC backtest.** Data: the WHO DON archive. Weekly dates from 2008-01-06 to 2026-12-06. At each date
with at least one report in the last 60 days, S1.5 runs on the reports published by then, with WHO DON as the only
baseline source; a pathogen's weekly value is its largest natural-domain threat risk over regions. The eight PHEICs:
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

**Agreement with WHO risk grades.** Data: the WHO DON archive. For each report with a risk grade and exactly one pathogen tag:
*d* = its date minus one day; S1.5 runs at *d* on reports published by *d* with every risk grade removed; the score is
the risk of the first threat with id pathogen:region of the report, or 0 if there is none. The archive holds only WHO DON
reports, so WHO DON is the only source in the cold-start rule. WHO's level is the highest over scopes (low 1 to
very high 4). The reports are read oldest first for threat creation order. Spearman correlation with average ranks for ties. Bootstrap: 1,000 replicates over
the threat ids of all rows (sorted, with replacement), generator seeded 6, replicates with 3 or fewer rows skipped;
interval at positions ⌊0.025*N*⌋ and ⌊0.975*N*⌋ − 1 of the sorted values. Secondary, on the rows with a
non-zero score (the reports with a prior threat): Spearman correlations with WHO's level of the severity prior
(3.0 when none), of the report count (archive reports carrying the pathogen tag, in the report's region, published
in [*d* − 60, *d*]), of their average (the mean of their 0-based average ranks) and of the score; a bootstrap over
this subset's threat ids (1,000 replicates, generator seeded 5) gives the interval for the score's correlation and for
the score minus the average.

**Timeliness of news and official reports.** Events as in S1.4 on the live reports. A source's collection start is the earliest `first_seen`
of its reports. For an event with official and non-official reports, take the first of each by publication date; among reports
with the same date, the first in the S1.1 order (the latest `first_seen`), and a report naming several countries
keeps its country order. The
pair is prospective when the event's first publication date is on or after the later of the two sources' collection
starts; its lead is the earliest `first_seen` among the event's official reports minus the earliest among its
non-official reports, in days (positive: news first). Other pairs are retrospective and use publication dates.

**Specification tests** (on the run date's reports; index tolerance 0.05 points):

1. Echo: take the highest-risk outbreak threat (ties by id) with evidence strength below 0.75 for which some stored report
   from a `who` or `official` source carries its pathogen tag and region (any date); add 20 copies of the first such
   report, *k* = 0 to 19, each with its own link, source HealthMap, date *t* − (*k* mod 7), no signals, and the
   original's title, tags, region and category (not reclassified). Pass if the threat's evidence strength does not rise and the index moves at most 1.
2. Hoax: add a DOJ report two days old with the hoax flag. Pass if the deliberate path and the index move at most 0.05.
3. Monotone cases: copy the WHO DON reports with case counts of the highest-risk outbreak threat that has a growth
   estimate into a probe pathogen tag with no prior (severity 3.0), region Oceania, counts divided by 100 (integer
   division, at least 1) and country Fiji, each with its own link; add a report dated *t* copying the latest probe
   report with its count × 1.5 (run 1), or instead × 2.5 (run 2). Pass if run 2's I and C are at least run 1's and
   run 1's C is below 10.
4. Knowledge replay: recompute each stored reading made with the current rules from the reports first seen by its
   computation time, in their versioned text; pass if the index is within 0.05 and every threat risk within 0.1, with
   no threat missing or extra.
5. Gated step-down: the unscreened-share indicator evaluated on 2027-08-01 with no event recorded keeps its value;
   with its gating event occurred on 2027-05-01 it takes the scheduled value; on 2027-04-01 with the same event it
   keeps its value.
6. Mitigation: the index at preparedness 1 and 9 differs by at most 0.05 while mitigation is not applied.
7. Order: shuffling the reports (generator seeded 3) moves the index by at most 0.05.
8. Source ablation: dropping any one source moves the index by at most half the width of the 90% interval.

**Forecast log.** Pooled probability $= \operatorname{logistic}\bigl(\operatorname{mean} \operatorname{logit}(p)\bigr)$ over the authors' forecasts the question has (labelled A to F),
one to six, rounded to three decimals; a question with one such forecast publishes it. The first draft, where a
question has one, is scored apart. A question with `auto = who_cases` resolves true when a WHO DON report tagged
with its pathogen and published on or between its opening and resolution dates has a parsed case count (S1.3)
above the threshold, false once the resolution date has passed,
and stays open otherwise. The Brier score is the mean over resolved questions, shown from 10 resolved.

**Logged count forecasts.** At each reading, for each outbreak threat with a growth estimate, the visible series
is its S1.6 series; for targets 7, 14 and 28 days after its last point, the logged cumulative forecast is the last
count plus the new-case forecast of the trend model of the case-count analysis (centre and 95% interval with $t_{0.975,\,n-2}$ and the ×1.2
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
suspected). Wilson interval with $z = 1.96$:

$$\frac{\hat p + \dfrac{z^2}{2n} \pm z \sqrt{\dfrac{\hat p (1 - \hat p)}{n} + \dfrac{z^2}{4n^2}}}{1 + \dfrac{z^2}{n}}. \tag{S19}$$

## S2. Additional results

Supplementary Table S14 lists every evaluation with its primary metric. The row labels (E1 to E13) are the
identifiers used in the stored results (Supplementary Data 6).

### One-step-ahead case-count forecasts

There were 303 forecasts in 40 episodes. The trend scored better than persistence on 45.5% of forecasts. Mean
absolute error on the log scale was 0.649 for persistence, 0.859 for the trend, 0.706 for a trend damped by half
and 0.729 for the mean of the last three intervals. Coverage of nominal 95% intervals on origins from 2015 was
0.904, or 0.930 with the widening factor of 1.2 fitted on origins before 2015; 87% of the forecasts from 2015 were
for Ebola. Over 42 days the trend called the direction of change 31.1% of the time, against 39.1% for always
predicting decline.

### PHEIC backtest

The analysis covered 988 weeks. With every severity prior set to 5, the AUC was 0.679 (0.557 to 0.811). In an
exploratory alert analysis at a risk threshold of 50, there were 247 alerts, of which 6 were followed by a PHEIC of
the same pathogen within 180 days (precision 0.024).

### Agreement with WHO risk grades

The 409 graded reports comprised 129 low, 48 moderate, 148 high and 84 very high grades. For 46.2% of them no
earlier threat existed, so they scored 0.

### Timeliness of news and official reports

Collection began on 8 December 2026. Of 302 events, 16 had both kinds of source and 1 pair was prospective
(pertussis, United States: CDC first, by 0.02 days). In an exploratory analysis of 15 retrospective pairs on
back-filled data, news was first in 2, official sources in 12 and both on the same day in 1 (median −10 days).

### Specification tests

All eight properties passed (Supplementary Table S8). The knowledge-time replay recomputes each stored reading
from the reports first seen by its computation time, in the text recorded by then, and fails on any difference:
the stored index of 10 December 2026 replayed to 59.6 against 59.6 stored, with no threat different. Region and
category are not versioned, and text first seen before 10 December 2026 has no recorded version, so the replay does
not test classifier changes applied to that text.

### Other exploratory analyses

Adding direct flight-route connectivity did not improve forecasts of spread to a new country over the count model;
no result was stored. Weekly US measles wastewater positivity against notified cases over 56 weeks gave a largest
Spearman correlation of 0.118, with wastewater 4 weeks behind; every lead of wastewater over cases gave a negative
correlation. This covered one season, without pre-whitening.

### Forecast log

The log held 15 dated questions with probabilities fixed when each question opened (15 open, 0 resolved on
10 December 2026). Probabilities are pooled by the geometric mean of odds [60], and a Brier score will
be reported once 10 questions have resolved.

### Case fatality

For the Ebola (Bundibugyo) outbreak, the naive case fatality ratio from the totals of the Global.health public line
list (https://github.com/globaldothealth/outbreak-data, accessed 10 December 2026) was
0.452 (Wilson 95% interval 0.444 to 0.461), 5,634 deaths (confirmed and probable cases) over 12,457 confirmed
cases; the official DR Congo figures of 2 December 2026, taken from the language-model extraction of official
bulletins (Table S1), gave 0.494 (0.485 to 0.502). Neither source entered a score, which is why the main text names
WHO DON as the only source of scored case counts. The naive figure is biased in a
direction that depends on the data: outcomes still blank while the outbreak is active pull it down, and a
denominator of confirmed cases pushes it up when mild cases go unconfirmed [38]. The Wilson interval
[37] covers sampling error only. No delay adjustment was applied, and the figure is displayed and not
scored.

## Supplementary tables

**Table S1.** Language-model tasks, each run once and imported as data.

| Task | Prompt (Supplementary Data 7) | Input | Output |
|---|---|---|---|
| Classify state-media posts on the Biological Weapons Convention | `claims.prompt.md` | 105 Telegram posts | Allegation 53, treaty diplomacy 37, other 15 |
| Extract case counts from official bulletins | `extract_a.prompt.md`, `extract_b.prompt.md` | 44 + 44 reports | 104 records: 62 with counts, 31 with no numbers, 11 unreachable (59 rows stored) |
| Probability forecasts for later scoring | `contest.prompt.md` | 9 diseases | 18 probabilities, to be scored from 9 March 2027 |

Note: the tasks were run on 9 December 2026 with Claude (Anthropic; model claude-opus-5-5) in a separate session. The
sampling temperature was not set or recorded. The prompts forbid technical content about pathogens and details
about individuals, and require claims to be attributed and never stated as fact.

**Table S2.** Expert-judgement inputs and where they are recorded (Supplementary Data 5).

| Input | Settings file | What it records |
|---|---|---|
| Severity priors | `assessment/priors.toml` | Value and basis per pathogen |
| Standing threats | `assessment/structural.toml` | Severity, scale, imminence, evidence strength, rationale, severity rationale, evidence links |
| Engineered-agent indicators, anchors, weights, exponents, severities | `assessment/engineered.toml`, Appendix S1.8 | Value, range, evidence grade, note, evidence |
| Dimension weights, domain weights, decay, point tiers and caps | Appendix S1.5 and S1.9 | Named constants |
| Generation intervals | `assessment/epi_params.toml` | Mean, standard deviation, source note |
| Uncertainty ranges | `assessment/uncertainty.toml` | Ranges for the Monte Carlo analysis |
| Forecast probabilities | `assessment/forecasts.toml` | One to six lettered forecasts per question and, for six questions, a first draft |
| Preparedness score | `assessment/structural.toml` | Value (4.5 of 10) and rationale |

**Table S4.** Input groups drawn in the Monte Carlo uncertainty analysis.

| Group | Draw |
|---|---|
| Severity priors | Each prior ± uniform 1.0, plus one shared shift ± uniform 0.5 |
| Dimension weights | Dirichlet around 0.4/0.3/0.3, concentration 30 |
| Domain weights | Dirichlet around 0.4/0.2/0.4, concentration 30 |
| Outbreak scoring constants | One multiplier per scale and imminence component, uniform 0.75 to 1.25, shared by all threats |
| Standing and engineered-agent values | Severity, scale and imminence each ± uniform 1.5, independent |
| Decay | Second-threat weight uniform 0.25 to 0.75, third its square, renormalised in every draw |
| Evidence strength | Each dimension of each threat + normal(0, 3.0 × (1 − evidence strength)) |

**Table S5.** Scenarios: the whole method rerun with one setting changed at a time. Index and 90% interval,
computed on a copy of the database taken before the place-assignment correction (index 59.6, 90% interval 47.1 to
70.3).

| Setting | Central value | Alternatives: index (90% interval) |
|---|---|---|
| Threat window | 60 days | 45 days: 59.6 (46.5–70.2); 90 days: 59.6 (47.1–70.4) |
| Reporting-trend window | 14 days | 7 days: 60.0 (47.7–70.7); 21 days: 60.2 (47.3–70.5) |
| "Occurring now" cut-off | 21 days | 14 days: 59.6 (47.1–70.3); 30 days: 59.6 (47.1–70.4) |
| Evidence-strength rungs | 0.85 … 0.1 | lower (0.7 … 0.05): 59.6 (47.6–71.0); higher (0.95 … 0.2): 59.6 (46.4–69.6) |
| Region granularity | 11 regions | one threat per pathogen: 59.3 (46.8–69.7); one per first country: 59.6 (47.4–70.2) |
| Screened volume below the standard, in the screening factor | 50% | 0%: 59.4 (46.4–69.9); 100%: 59.7 (47.1–70.2) |
| Evidence-strength noise scale $\sigma_0$ | 3.0 | 1.5: 59.6 (50.5–68.4); 4.5: 59.6 (42.7–72.3) |

Note: at $\sigma_0$ = 1.5 and 4.5 the first-order share of evidence-strength widening was 0.130 and 0.520. Noise can lift a
lower threat into a domain's top three, which moves the median away from the point (median minus point −0.1).

**Table S7.** TRIPOD checklist for the escalation model (development and validation in separate eras).

| Item | Recommendation | Where reported |
|---|---|---|
| 1 | Title identifies development and validation of a prediction model | Not met: the title names the evaluation against the WHO record; the abstract identifies the model's development and validation |
| 2 | Abstract summary | Abstract (Methods, Results) |
| 3a | Background and rationale | Introduction |
| 3b | Objectives | Introduction, last paragraph |
| 4a | Study design and data source, separately for development and validation | Methods, Escalation model; Evaluation design; Appendix S1.12 and S1.13 |
| 4b | Key study dates | Training from April 2009; hold-out 1997–2007 (Methods, Evaluation design) |
| 5a | Setting and centres | WHO Disease Outbreak News, worldwide (Methods, Data sources) |
| 5b | Eligibility criteria | A disease WHO reported on in the past 90 days, sampled every 30 days (Appendix S1.12) |
| 5c | Treatments received | Not applicable |
| 6a | Outcome definition, including how and when assessed | Methods, Escalation model; Appendix S1.12 |
| 6b | Blinding of outcome assessment | Outcomes computed by rule from WHO reports; no human assessment |
| 7a | Predictor definitions | Methods, Escalation model; Table S6 |
| 7b | Blinding of predictor assessment | Predictors computed by rule from reports published by the prediction date |
| 8 | Sample size | No sample-size calculation; the sizes were fixed by the archive, all eligible prediction dates in each era (716 hold-out rows with 393 events, 1,379 training rows) (Results, Primary validation) |
| 9 | Missing data | None by construction: predictors are counts of reports; a disease without a prior takes severity 0.5 |
| 10a | Handling of predictors | Standardised by training mean and SD (Appendix S1.12) |
| 10b | Model type, building and internal validation | L2-penalised logistic regression, penalty set in advance; no selection (Methods; Appendix S1.12) |
| 10c | How predictions were calculated in validation | Coefficients from the training rows applied to hold-out rows (Appendix S1.12) |
| 10d | Measures of performance and model comparison | Brier score, log loss, AUC, Murphy decomposition; paired cluster bootstrap (Methods, Statistical analysis) |
| 10e | Model updating | Not done |
| 11 | Risk groups | Not applicable |
| 12 | Differences between development and validation data | Era of WHO reporting; the length-of-record predictor shifts by construction (Results; Table S12) |
| 13a | Flow of participants | Rows per era and positives (Results, Primary validation) |
| 13b | Characteristics of the development and validation data | Rows, diseases and outcome rates (Results; Table 5) |
| 13c | Comparison of development and validation data | Mean of the length-of-record predictor in each era (Results) |
| 14a | Number of participants and outcome events | Results, Primary validation |
| 14b | Unadjusted associations | Not reported |
| 15a | Full model | Table S11 (continued reporting); spread to a new country in Supplementary Data 6 |
| 15b | How to use the model | Appendix S1.12 (live forecasts) |
| 16 | Performance with confidence intervals | Table 5; Table S13; Table S12 |
| 17 | Model updating results | Not applicable |
| 18 | Limitations | Discussion, Strengths and limitations |
| 19a | Interpretation of validation results | Discussion, Principal findings |
| 19b | Overall interpretation | Discussion; Conclusions |
| 20 | Implications | Discussion, Implications |
| 21 | Supplementary information | Supplementary material; Data availability |
| 22 | Funding | Declarations |

**Table S8.** Specification tests on live data, 10 December 2026.

| Property | Result |
|---|---|
| Twenty news copies of an official report do not raise evidence strength, and the index moves at most 1 | Evidence strength 0.3 to 0.3; index +0.0 |
| A hoax prosecution does not move the deliberate path or the index | +0.00 |
| A higher official count does not lower imminence or scale | +50%: imminence 10.0, scale 4.6; +150%: imminence 10.0, scale 4.9 |
| A stored reading replays from what the monitor knew when it was made | 59.6 replayed, 59.6 stored |
| A scheduled step-down applies only after its evidence event | Pass |
| The preparedness score does not move the index while it is reported and not subtracted | 59.6 at 1 and at 9 |
| Report order does not matter | +0.00 |
| Dropping any one source moves the index by at most half the interval width | Largest: HealthMap −1.3 against 11.6; no level change |

**Table S9.** The ten construction steps of the OECD/JRC handbook and where each is reported.

| Step | Handbook step | Where reported |
|---|---|---|
| 1 | Theoretical framework | Methods, Design and setting (target construct, three domains) |
| 2 | Data selection | Methods, Data sources; Supplementary Data 1 |
| 3 | Imputation of missing data | Missing indicators set to neutral values; a pathogen without a prior receives 3.0 (Methods, Index construction; Appendix S1.5 and S1.8) |
| 4 | Multivariate analysis | Not done; dimensions and domains are set by the framework |
| 5 | Normalisation | Point-award scales of 0 to 10; engineered-agent indicators normalised between anchors (Methods; Appendix S1.8) |
| 6 | Weighting and aggregation | Methods, Index construction, equations (1) to (3) |
| 7 | Uncertainty and sensitivity analysis | Methods, Uncertainty and sensitivity analysis; Results, Sensitivity analysis |
| 8 | Back to the data | Results, Index on 10 December 2026 (domain and threat values); Table S10 |
| 9 | Links to other indicators | National preparedness score reported beside the index (Methods); agreement with WHO risk grades (Results) |
| 10 | Visualisation of the results | Index, interval and level probabilities (Table 4) |

**Table S10.** Standing and engineered-agent threat values, 10 December 2026.

| Threat | Domain | Severity | Scale | Imminence | Evidence strength | Risk |
|---|---|---|---|---|---|---|
| Engineered agents, deliberate | deliberate | 8.0 | 5.0 | 4.0 | 0.30 | 56.4 |
| Engineered agents, inadvertent | accidental | 6.5 | 5.0 | 3.0 | 0.37 | 47.6 |
| High-containment laboratory expansion and oversight | accidental | 6.0 | 5.0 | 4.5 | 0.35 | 52.1 |
| State programmes and Biological Weapons Convention compliance | deliberate | 7.0 | 5.0 | 3.0 | 0.30 | 49.1 |

**Table S11.** Escalation model coefficients for continued reporting (standardised predictors).

| Term | Coefficient | SE (penalised Hessian) | SE (disease-cluster bootstrap) |
|---|---|---|---|
| Intercept | 0.3121 | 0.0695 | 0.3615 |
| Reports in 30 days | 0.6221 | 0.1646 | 0.2489 |
| Reports in 90 days | 0.1222 | 0.1492 | 0.2240 |
| Reports in 365 days | 0.7707 | 0.1220 | 0.1941 |
| Countries in 90 days | −0.0768 | 0.0799 | 0.0990 |
| A new country in 30 days | 0.0006 | 0.0949 | 0.1290 |
| Days since the last report | 0.0182 | 0.1079 | 0.1237 |
| Length of the WHO record | 0.3135 | 0.0796 | 0.1051 |
| Severity prior | 0.0197 | 0.0705 | 0.1086 |

Note: bootstrap: 200 refits on disease-cluster resamples of the training rows. The coefficients for spread to a new
country are in Supplementary Data 6. Hold-out Brier score on continued reporting at penalties 0.1, 1 and 10:
0.1711, 0.1711 and 0.1713.

**Table S12.** Exploratory analyses of the hold-out, continued reporting: ablations and recency baselines.

| Comparison | Brier difference (95% CI) |
|---|---|
| Severity prior removed (without minus with) | −0.0003 (−0.0008 to 0.0001) |
| Length of record removed (without minus with) | 0.0054 (−0.0038 to 0.018) |
| Days since the last report alone, minus model | +0.0442 (0.0167 to 0.0746) |
| Reports in 30 days and days since the last report, minus model | +0.0391 (0.0156 to 0.0653) |

Note: paired disease-cluster bootstrap. For each removed predictor the 95% CI of the Brier difference included 0,
and both stay in the registered model.

**Table S13.** Calibration of the escalation model in the hold-out, continued reporting, ten equal-width bins.

| Bin | Mean forecast | Observed rate | Rows |
|---|---|---|---|
| 0.1–0.2 | 0.154 | 0.115 | 104 |
| 0.2–0.3 | 0.244 | 0.271 | 96 |
| 0.3–0.4 | 0.350 | 0.412 | 80 |
| 0.4–0.5 | 0.457 | 0.573 | 75 |
| 0.5–0.6 | 0.553 | 0.609 | 46 |
| 0.6–0.7 | 0.646 | 0.559 | 68 |
| 0.7–0.8 | 0.749 | 0.627 | 59 |
| 0.8–0.9 | 0.854 | 0.877 | 81 |
| 0.9–1.0 | 0.949 | 0.981 | 107 |

Note: no forecast fell below 0.1.

**Table S14.** All evaluations with their primary metric.

| Label | Evaluation | Primary metric | Result (95% CI) | Status |
|---|---|---|---|---|
| E13 | Hold-out validation of the escalation model, 1997–2007 | Brier(count model) − Brier(model), continued reporting | +0.0347 (0.0209 to 0.0538) | Pre-registered primary; criterion met |
| E10 | Rolling-origin backtest, 2008–2026 | As above | +0.0219 (0.0075 to 0.0357) | Secondary |
| E1 | One-step-ahead case-count forecasts | Weighted interval score, trend − persistence | +0.076 (0.029 to 0.153) | Secondary |
| E2 | PHEIC backtest | AUC, outbreak score − report count | −0.006 (−0.020 to 0.005) | Secondary |
| E6 | Agreement with WHO risk grades | Spearman correlation | 0.334 (−0.325 to 0.615) | Secondary |
| E5 | Timeliness of news and official reports | Prospective pairs | 1 pair | Secondary |
| E3 | Sensitivity analysis | First-order variance indices | Largest 0.374 (0.352 to 0.395) | Descriptive |
| E4 | Specification tests | Properties passed | 8 of 8 | Descriptive |

Note: The labels are those of the stored result files. Labels E7, E8, E9, E11 and E12 belong to analyses with no
result in this paper: E7, agreement between independent raters on the scoring anchors, and E8, an independently
held challenge set for DNA synthesis screening, have not been run; E9, scoring of the forecast log, and E11, a
forecasting comparison, await resolved questions; E12, wastewater against notified cases, is reported under Other
exploratory analyses (Section S2). For E2 the point difference is the difference of the two AUCs.

**Table S15.** Rolling-origin backtest, 2008–2026 (1,438 forecasts, 30 diseases).

| Outcome | Model Brier | Count model | Base rate | Count − model (95% CI) | Base − model (95% CI) |
|---|---|---|---|---|---|
| Continued reporting (rate 0.542) | 0.1861 | 0.2081 | 0.2491 | +0.0219 (0.0075 to 0.0357) | +0.063 (0.0359 to 0.0942) |
| Spread to a new country (rate 0.346) | 0.2207 | 0.2187 | 0.2271 | −0.002 (−0.0134 to 0.0114) | +0.0063 (−0.008 to 0.0236) |

Note: on spread to a new country, the top quintile forecast 0.594 and observed 0.411.
