# Sources and input items

This document specifies how we turn public sources into the monitor's input item set. Together with the public source registry (source name, class, organisation, health-authority flag, URL, access method, cadence) it is meant to be enough for an independent reader to rebuild the same items from the same public endpoints. Classification, scoring and the WHO count parser are specified in their own documents; here we stop at the point where an item is stored.

## 1. Items

An item is one published record from one source. It carries:

- **source**: the source name as in the table in section 3.
- **title**: the headline as the source gives it, after the per-source rules below.
- **link**: the canonical URL of the record.
- **publication date**: an ISO date, YYYY-MM-DD.
- **summary**: the source's description text, used for classification; most sources never store it (section 7).
- **signals**: structured facts set at parse time (section 6).

**Identifier.** The item identifier is the first 16 hexadecimal characters (lower case) of the SHA-1 digest of the link, with leading and trailing whitespace trimmed, encoded as UTF-8. Two records with the same link are the same item. Within one run of one source, the second and later records with an identifier already seen are discarded; across runs, an identifier already stored is stored once and its row is refreshed with the newest title, summary, date, tags and signals.

**Dates.** We read the source's date field and normalise it to a calendar date, trying in order: RFC 822 (feed pubDate), ISO 8601 (a trailing Z is read as UTC), MM/DD/YYYY, the first eight characters as YYYYMMDD, and "DD Mon YYYY". The date is the calendar date in the timestamp's own offset; we do not convert to UTC. An item with no date, or a date none of these formats reads, is dropped.

**Age cut.** At ingest we drop any item whose publication date is earlier than today minus the source's maximum age in days (section 3). "Today" is the local date of the run. There is no upper bound: an item dated in the future is kept.

**Order of steps for each source run.** Fetch every endpoint of the source, parse each response (parse-time relevance filter and signals), pool the results, drop undated and duplicate items, apply the age cut, classify, apply the content guard (section 7), store. One failing source never stops the others. A source whose key or app name is not configured is skipped and logged as skipped.

## 2. Shared definitions

### 2.1 Tags and the relevance rule

Many filters below use the classifier's tags. The classifier assigns topic tags and pathogen tags to a text by pattern matching; the patterns are in [keywords.md](keywords.md). The tags are:

- Topic tags: synthesis-screening, export-control, select-agent, dual-use-research, lab-biosafety, ai-bio, eu-biotech-act, lab-automation, ai-misuse, biotech-supply-chain, biosecurity-policy, countermeasures, pandemic-preparedness.
- Pathogen tags (written pathogen:name): ebola, marburg, avian-influenza, influenza, mpox, measles, cholera, dengue, chikungunya, zika, nipah, mers, covid, sars, rsv, hantavirus, polio, anthrax, plague, yellow-fever, lassa, cchf, oropouche, west-nile, diphtheria, pertussis, tuberculosis, e-coli, salmonella, listeria, candida-auris, amr. When avian-influenza matches, influenza is removed. When mers or sars matches and the text does not name COVID-19 or SARS-CoV-2 explicitly, covid is removed.
- controlled-agent is added when any of the listed controlled agents is tagged; it never appears without a pathogen tag.

We use five relevance rules, named here once and referred to in the table:

- **Relevant**: the text carries at least one tag other than the weak tags countermeasures and ai-bio.
- **Relevant (policy weak set)**: the text carries at least one tag other than countermeasures, ai-bio and export-control. Used where general export-control rules (firearms, chips) would otherwise come in.
- **Relevant (preprint weak set)**: the text carries at least one tag other than countermeasures, ai-bio, export-control, pathogen:covid, pathogen:influenza, pathogen:tuberculosis, pathogen:amr, pathogen:salmonella, pathogen:e-coli, pathogen:listeria.
- **EU rule**: Relevant on title plus summary, or the lower-cased title plus summary contains any of these substrings: biotech, biosecurity, pandemic, health threat, health emergenc, dual-use, export control, outbreak, biological, hera, medical countermeasure.
- **Bio-policy rule**: the title matches any of the following (case-insensitive) or the title is Relevant, and the title is not a job posting. Terms: biolog, bwc (whole word), btwc (whole word), unsgm, secretary-general's mechanism (any character for the apostrophe), 1540, pathogen, pandemic, outbreak, biosecur, biosafe, synthesis screening, nucleic acid, gene synthesis, health security, countermeasure, epidemic, vaccine, biodefen. Job posting: the title contains hiring (whole word), a word starting vacanc, job opening, we're recruiting (any character for the apostrophe), or call for applications.

Unless stated, keyword matches are case-insensitive substring matches.

### 2.2 Feed readers

We read feeds with one of two readers.

**Simple RSS reader.** Reads every RSS item element: title (trimmed), link (trimmed; a link starting with "/" is prefixed with the source's site root where one is given in section 4), description as the summary (raw, HTML included), date from pubDate or else dc:date. Items with no title or no link are skipped.

**General feed reader.** Reads RSS 2.0, RSS 1.0 (RDF) and Atom. For each item or entry: the first link element whose rel is absent or "alternate" (its href, else its text), or else the RDF about attribute; the first title; the first description or summary; the first of pubDate, date, updated or published as the date. A feed with no per-item date falls back to the channel's first pubDate, lastBuildDate or date. Titles and summaries are HTML-unescaped up to four times, inline i, b, em, sub and sup tags and escaped CDATA markers are removed, HTML is stripped and whitespace collapsed. The summary is cut to 600 characters. A link starting with "/" is prefixed with the site root where given. EUR-Lex links have "/./" after ".eu" collapsed to "/". Items with an empty title or a link that does not start with https:// are skipped.

### 2.3 Region and category

Each source has a default region and a default category. A parser may set the region or category of an item (noted below). The classifier then fills any region still unset from the place named in the title, then from a place signal, then from the text, and falls back to the source's default region. It fills any category still unset from the tags, falling back to the source's default category.

## 3. Source table

77 sources. Max age is in days. "Title + summary" means the title and summary joined with a space, as the parser has them before the content guard.

| # | Source | Default region | Default category | Max age | Relevance filter at parse time |
|---|---|---|---|---|---|
| 1 | WHO DON | Global | outbreak | 365 | No filter. |
| 2 | ECDC | Europe | outbreak | 365 | No filter. |
| 3 | CDC MMWR | North America | outbreak | 180 | Relevant on title + summary. |
| 4 | CIDRAP | Global | outbreak | 365 | Relevant on title + summary. |
| 5 | EU institutions | Europe | policy | 730 | Lower-cased title + summary contains one of the EU rule substrings (keyword part only; tags alone do not qualify). |
| 6 | White House | North America | policy | 1100 | Relevant (policy weak set) on the title only. |
| 7 | WHO News | Global | policy | 365 | Relevant on title + summary. |
| 8 | Federal Register | North America | policy | 1100 | Link present and Relevant (policy weak set) on title + summary. |
| 9 | GOV.UK | UK | policy | 730 | Link present and Relevant on title + summary. |
| 10 | NIST | North America | policy | 730 | Title + summary contains one of: biosecurity, nucleic acid, biolog, pathogen, synthesis, biotech. |
| 11 | Europe PMC | Global | research | 400 | The search query is the filter (section 4.3). Then drop any record whose title contains livestock, poultry, farm, swine, porcine, cattle, aquaculture, horse or invasive. |
| 12 | Grants.gov | North America | funding | 3650 | Title is Relevant, or the agency name contains (case-sensitive) Threat Reduction, Defense Advanced Research, DARPA, Preparedness and Response, Homeland Security or BARDA. |
| 13 | GDELT | Global | lab-incident | 60 | Article language English or not given; link present; title is Relevant. |
| 14 | HealthMap | Global | outbreak | 60 | Dated, and Relevant on title + summary (summary is "disease. place."). |
| 15 | Africa CDC | Africa | outbreak | 365 | Relevant on title + summary. |
| 16 | PAHO | Latin America | outbreak | 365 | Relevant on title + summary. |
| 17 | Telegram | Global | outbreak | 60 | Relevant on title + first 300 characters of the post text (section 5). |
| 18 | Congress.gov | North America | policy | 3650 | No filter (a fixed bill watchlist). |
| 19 | State Dept | North America | policy | 730 | Title contains biological, bioweapon, chemical and biological, arms control, nonproliferation, weapons of mass destruction or compliance report, or the whole word BWC. |
| 20 | Preprints | Global | research | 60 | Relevant (preprint weak set) on the title only. |
| 21 | arXiv | Global | research | 400 | Link present, and either the title is Relevant (policy weak set) or the abstract carries one of biosecurity-policy, synthesis-screening, dual-use-research, lab-biosafety. |
| 22 | SAM.gov | North America | funding | 365 | No filter beyond the title search terms (section 4.9). |
| 23 | ReliefWeb | Global | outbreak | 365 | Relevant on title + summary (summary is the disaster type names). |
| 24 | AI developers | Global | ai-bio | 730 | Title matches the misuse terms, and also matches the biology terms or contains malicious or threat report (section 4.11). |
| 25 | AI Incident Database | Global | ai-bio | 365 | Title matches the biology terms (section 4.11). |
| 26 | DOJ | North America | policy | 1100 | Link present and title matches the DOJ terms (section 4.12). |
| 27 | UKHSA | UK | outbreak | 365 | Relevant on title + summary. |
| 28 | WHO AFRO | Africa | outbreak | 365 | Relevant on title + summary. |
| 29 | WHO EMRO | Middle East | outbreak | 365 | Relevant on title + summary. |
| 30 | WHO WPRO | East Asia | outbreak | 365 | Relevant on the title (the endpoint gives no summary). |
| 31 | WHO SEARO | South Asia | outbreak | 365 | Relevant on the title (the endpoint gives no summary). |
| 32 | EUR-Lex | Europe | policy | 730 | EU rule. |
| 33 | European Parliament | Europe | policy | 730 | EU rule. |
| 34 | Council of the EU | Europe | policy | 730 | EU rule. |
| 35 | DG SANTE | Europe | policy | 730 | EU rule. |
| 36 | WOAH | Global | outbreak | 90 | Report id present and Relevant on disease name + subtype. |
| 37 | WOAH news | Global | outbreak | 365 | Relevant on title + summary. |
| 38 | HK CHP | East Asia | outbreak | 180 | Title starts with "CHP" (case-sensitive), and Relevant on title + summary. |
| 39 | Taiwan CDC | East Asia | outbreak | 365 | Relevant on title + summary. |
| 40 | China CDC Weekly | East Asia | research | 400 | Relevant on title + summary. |
| 41 | Japan JIHS | East Asia | outbreak | 365 | Drop a title that names a year two or more years before the listing's date; then Relevant on the title. |
| 42 | CEPI | Global | research | 400 | No filter (link must start with https://). |
| 43 | UKRI | UK | funding | 730 | Relevant on title + summary. |
| 44 | DARPA | North America | policy | 730 | Relevant on title + summary. |
| 45 | News search | Global | outbreak | 60 | Per query (section 4.17): lab-incident query hits need the lab-biosafety tag on the title and a biology word in the title; other hits need a Relevant title or the eu-biotech-act tag on the title. |
| 46 | PHAC | North America | outbreak | 365 | Relevant on the title only. |
| 47 | NICD | Africa | outbreak | 365 | Relevant on the title only. |
| 48 | Uganda MOH | Africa | outbreak | 365 | Relevant on the title only. |
| 49 | RKI | Europe | outbreak | 365 | Link contains (case-sensitive) Epidemiologisches-Bulletin, Meldungen-PM, RKI-Ratgeber, Infektionskrankheiten or Ausbr; then Relevant on the title. |
| 50 | RIVM | Europe | outbreak | 365 | Relevant on the title only. |
| 51 | Folkhälsomyndigheten | Europe | outbreak | 365 | Relevant on the title only. |
| 52 | Brazil MoH | Latin America | outbreak | 365 | Relevant on the title only. |
| 53 | Peru CDC | Latin America | outbreak | 365 | Relevant on the title only. |
| 54 | Saudi MOH | Middle East | outbreak | 365 | Relevant on the title only. |
| 55 | Singapore MOH | Southeast Asia | outbreak | 365 | Relevant on the title only. |
| 56 | Eurosurveillance | Europe | research | 400 | Relevant on the title only. |
| 57 | EID journal | Global | research | 400 | Relevant on the title only. |
| 58 | Avian Flu Diary | Global | outbreak | 365 | Relevant on the title only. |
| 59 | Outbreak News Today | Global | outbreak | 365 | Relevant on the title only. |
| 60 | FluTrackers | Global | outbreak | 60 | Drop if title + first 80 characters of the summary contains cyber, politic, economy, weather, earthquake, off-topic or off topic; then Relevant on the title. |
| 61 | Global Biodefense | Global | outbreak | 365 | Relevant on the title only. |
| 62 | NCDC Nigeria | Africa | outbreak | 365 | Relevant on the title only. |
| 63 | UN News | Global | outbreak | 365 | Relevant on the title only. |
| 64 | Pandora Report | Global | policy | 730 | No filter. |
| 65 | VERTIC | Global | policy | 730 | Bio-policy rule. |
| 66 | UNIDIR | Global | policy | 730 | Bio-policy rule. |
| 67 | IBBIS | Global | policy | 730 | No filter. |
| 68 | Council on Strategic Risks | North America | policy | 730 | Bio-policy rule. |
| 69 | STAT | North America | outbreak | 365 | Relevant on the title only. |
| 70 | Contagion Live | Global | outbreak | 365 | Relevant on the title only. |
| 71 | GOV.UK biosecurity | UK | policy | 730 | No filter (the search keyword is the filter). |
| 72 | GAO | North America | policy | 730 | Bio-policy rule. |
| 73 | UNODA | Global | policy | 730 | Bio-policy rule. |
| 74 | UNODA meetings | Global | policy | 730 | Meeting title contains biolog, toxin or 1540, or the whole word BWC or BTWC. |
| 75 | UK Parliament | UK | policy | 365 | Bio-policy rule on the built title. |
| 76 | Bluesky | Global | outbreak | 30 | Relevant on the first 400 characters of the post text. |
| 77 | Mastodon | Global | outbreak | 30 | Relevant on the first 400 characters of the post text. |

## 4. Endpoints, query parameters and per-source parsing

The registry lists one URL per source. Here we give every endpoint and every query parameter, and the fields each parser takes. Where the registry URL is complete and the source is read with a feed reader and no further rule, we do not repeat it.

### 4.1 WHO DON

One request to the WHO Disease Outbreak News API, English culture, ordered by PublicationDateAndTime descending, top 100. For each record with a UrlName (else DonId): title is OverrideTitle, else Title, else the slug; link is https://www.who.int/emergencies/disease-outbreak-news/item/ followed by the slug; date is PublicationDateAndTime, else PublicationDate; summary is the Summary field, else Overview. Category is set to outbreak. The count, risk and PHEIC parser runs on the concatenation, separated by spaces, of the Summary, Overview, Assessment and Epidemiology fields of the record (section 6).

### 4.2 Simple RSS sources

- **ECDC**: two feeds, https://www.ecdc.europa.eu/en/taxonomy/term/1307/feed and https://www.ecdc.europa.eu/en/taxonomy/term/1310/feed. Site root https://www.ecdc.europa.eu.
- **CDC MMWR**: one feed (registry URL).
- **CIDRAP**: nine topic feeds, https://www.cidrap.umn.edu/news/{topic}/rss for topic ids 50 (Biosecurity Issues), 51 (Bioterrorism), 62 (Dual-Use Research), 49 (Avian Influenza), 64 (Ebola), 77 (Marburg), 230556 (Mpox), 232665 (Nipah), 31175 (Misc Emerging Topics), one second apart.
- **EU institutions**: https://ec.europa.eu/commission/presscorner/api/rss?language=en and https://www.europarl.europa.eu/rss/doc/press-releases/en.xml.
- **White House**: the news feed https://www.whitehouse.gov/news/feed/ plus five site searches as RSS, https://www.whitehouse.gov/?s={term}&feed=rss2 with the term form-encoded (spaces as +), for: nucleic acid synthesis; biosecurity; biological research; biodefense; pandemic preparedness. One second apart.
- **WHO News**, **NIST**, **Africa CDC**: one feed each (registry URL).
- **PAHO**: one feed, site root https://www.paho.org.
- **State Dept**: https://www.state.gov/rss-feed/press-releases/feed/.
- **AI developers**: https://openai.com/news/rss.xml. Summary is emptied.
- **AI Incident Database**: https://incidentdatabase.ai/rss.xml. Summary is emptied.

### 4.3 Europe PMC

One request to the Europe PMC REST search with format json, pageSize 40, sort "P_PDATE_D desc", resultType lite, and this query, where start is today (UTC) minus 365 days and end is today (UTC):

```text
(TITLE:"synthesis screening" OR TITLE:"nucleic acid synthesis" OR TITLE:"DNA synthesis screening" OR TITLE:"dual-use research" OR TITLE:"dual use research" OR TITLE:"pandemic pathogens" OR TITLE:"biological weapons" OR TITLE:"bioweapons" OR TITLE:"biosecurity screening" OR (TITLE:"biosecurity" AND (TITLE:"artificial intelligence" OR TITLE:"AI" OR TITLE:"policy" OR TITLE:"governance" OR TITLE:"synthetic biology" OR TITLE:"protein design")) OR (TITLE:"biosafety" AND (TITLE:"oversight" OR TITLE:"governance" OR TITLE:"incident" OR TITLE:"laboratory-acquired" OR TITLE:"policy"))) AND FIRST_PDATE:[{start} TO {end}]
```

Only the first page is read. Title is the record title with a trailing full stop removed; link is https://doi.org/{doi}, or https://europepmc.org/article/{source}/{id} when there is no DOI; date is firstPublicationDate; summary is empty. Category research.

### 4.4 Federal Register

One request per term to the Federal Register documents API with conditions[term] = the term, per_page 20, order newest, and fields title, publication_date, html_url, agencies, abstract, type. Terms, exactly (quotes are part of the term):

`"nucleic acid synthesis"`, `"select agents"`, `biosecurity`, `"Australia Group"`, `"gain-of-function"`, `"biological weapons"`, `"BIOSECURE"`

Title is title; link is html_url; date is publication_date; summary is abstract, or "{type} from {agency names}." when there is no abstract.

### 4.5 GOV.UK

One request per term to the GOV.UK search API with q = the term, count 15, order -public_timestamp, fields title,link,public_timestamp,description. Terms: biosecurity; biological security strategy; gene synthesis screening; AI biosecurity; high consequence infectious disease; export control biological. Links starting with "/" are prefixed with https://www.gov.uk. Date is public_timestamp; summary is description.

### 4.6 Grants.gov

One POST per keyword to the Grants.gov search2 API with a JSON body: keyword = the keyword, rows 25, oppStatuses "forecasted|posted". Keywords: biodefense; biosecurity; biological threat; medical countermeasures; pandemic preparedness; biosurveillance. Title is the opportunity title; link is https://www.grants.gov/search-results-detail/{id}; date is openDate; summary is "{agency} opportunity {number}; status {status}; closes {closeDate or n/a}." Category funding.

### 4.7 GDELT

Two queries to the GDELT DOC 2.0 API, each with " sourcelang:english" appended, mode artlist, format json, maxrecords 50, timespan 4w, sort datedesc, six seconds apart. On HTTP 429 we wait 15 seconds and retry once. A non-JSON reply (GDELT's rate-limit text) yields no items. Queries, exactly:

- `("lab leak" OR "laboratory leak" OR "lab accident" OR "laboratory accident")`
- `(biosafety OR "high-containment laboratory" OR "BSL-4")`

Title is title; link is url; date is seendate; summary is empty.

### 4.8 HealthMap

One request to https://www.healthmap.org/getAlerts.php. We read the listview_by_alert object: for each alert id, the first row that has at least five fields and whose third field holds a link to the alert page. Title is that link's text (HTML stripped, double-encoded UTF-8 repaired where it round-trips); link is https://www.healthmap.org/ai.php?{alert id}; date is the second field; disease is the fourth field with HTML stripped; place is the text of the first link in the fifth field; significance rating is the single digit inside a span in the last field, if any. Summary is "{disease}. {place}." (used for tagging; not stored). Signals: see section 6.

### 4.9 Key-gated and watchlist APIs

- **Congress.gov**: requires a free API key. One request per bill on the watchlist to the Congress.gov v3 bill endpoint, format json. The watchlist is one bill: 119th Congress, S. 3741. One item per latest action: title "{type}.{number} {bill title}: {latest action text}"; link https://www.congress.gov/bill/119th-congress/senate-bill/3741 followed by "#latest-{action date}", so each new latest action is a new item; date is the latest action date; summary "Latest action {date}: {text}". Category policy. Signals: bill (for example S.3741) and latest_action (the action text).
- **SAM.gov**: requires a free API key. One request per keyword to the SAM.gov opportunities v2 search, with title = the keyword, limit 50, postedFrom today minus 60 days and postedTo today (MM/DD/YYYY), one second apart. Keywords: biodefense; biosecurity; biological threat; medical countermeasure; biosurveillance; pathogen. Title is title; link is uiLink, else https://sam.gov/opp/{noticeId}/view; date is postedDate; summary "{fullParentPathName}; {type}; responses due {responseDeadLine or n/a}." Category funding.
- **ReliefWeb**: requires a free registered app name. One POST to the ReliefWeb v2 disasters endpoint with limit 50, sort date.created descending, filter type.name = Epidemic, fields name, url, date.created, type.name. Title is name; link is url, else https://reliefweb.int/disaster/{id}; date is date.created; summary is the type names joined by ", ". Category outbreak.

### 4.10 Preprints and arXiv

- **Preprints (bioRxiv and medRxiv)**: the bioRxiv details API, https://api.biorxiv.org/details/{server}/{start}/{end}/{cursor}, for server biorxiv then medrxiv, start = today minus 7 days, end = today (local dates). We page by advancing the cursor by the returned count until the cursor reaches the reported total, at most 15 pages per server, half a second apart. Title is title; link is https://doi.org/{doi}; date is date; summary is empty. Category research. Signal: server.
- **arXiv**: one request to the arXiv API, sortBy submittedDate, sortOrder descending, max_results 60, with this search_query, exactly:

```text
(abs:biosecurity OR abs:"biological risk" OR abs:"dual-use" OR abs:"biological weapons" OR abs:"pandemic" OR (abs:"self-driving laboratory" AND abs:biolog*) OR (abs:"autonomous laboratory" AND abs:biolog*) OR abs:"cloud laboratory") AND (cat:cs.AI OR cat:cs.CL OR cat:cs.LG OR cat:cs.CY OR cat:cs.CR OR cat:q-bio.QM OR cat:q-bio.BM OR cat:q-bio.PE)
```

Title is the entry title with whitespace collapsed; link is the alternate link, else the entry id; date is published; summary is the abstract (used for the filter and tagging; never stored). Category research.

### 4.11 AI developer and AI incident titles

Misuse terms (title): malicious, misuse, threat report, disrupt, bug bounty, safeguard, preparedness, biodefen, biosecur, jailbreak, red team or red-team.

Biology terms (title): bio (whole word), biolog, biosecur, biodefen, bioweapon, pathogen, a word starting virus, protein, dna (whole word), toxin, ricin, abrin, anthrax, select agent, "lab " or "laboratory " (followed by a space).

### 4.12 DOJ

One request per term to the Department of Justice press releases API with parameters[title] = the term, pagesize 50, sort date, direction DESC, one second apart. Terms: ricin; abrin; biological agent; biological weapon; toxin; anthrax; select agent; pathogen. Title is title with HTML entities decoded; link is url; date is the Unix timestamp in the date field converted to a calendar date in the collecting machine's local time zone (records without a readable timestamp are dropped). Within one response a link is kept once.

DOJ terms (title, whole words where marked): ricin (whole word), abrin (whole word), biological agent, biological weapon, biological toxin, bioweapon, select agent, toxin or toxins (whole word), anthrax (whole word), pathogen or pathogens (whole word), biological material.

### 4.13 UKHSA and WHO regional offices

- **UKHSA**: general feed reader on the GOV.UK news-and-communications Atom feed filtered to the UK Health Security Agency (registry URL).
- **WHO AFRO**: general feed reader on https://www.afro.who.int/rss/featured-news.xml.
- **WHO EMRO**: general feed reader on https://www.emro.who.int/media/news/feed/rss/.
- **WHO WPRO** and **WHO SEARO**: the WHO news items API with sf_provider newsProvider2 (WPRO) or newsProvider16 (SEARO), sf_culture en, $top 30, $orderby "PublicationDateAndTime desc", $select Title,ItemDefaultUrl,NewsType,PublicationDateAndTime. Title is Title; link is https://www.who.int/westernpacific/news/item (WPRO) or https://www.who.int/southeastasia/news/item (SEARO) followed by ItemDefaultUrl; date is PublicationDateAndTime; no summary.

For all four offices a link is kept once, and the region is set by the parser to the place named in the title, else the office's default region.

### 4.14 EU legislative feeds

All read with the general feed reader, one second apart where there are several feeds.

- **EUR-Lex**: https://eur-lex.europa.eu/EN/display-feed.rss?rssId=161 and ...?rssId=162. A title beginning "CELEX: {number}: " has that prefix removed, and "CELEX {number}. " is put in front of the summary. Items with no per-item date take the channel date.
- **European Parliament**: committee feeds for SANT, ENVI and ITRE, https://www.europarl.europa.eu/rss/committee/{sant|envi|itre}/en.xml.
- **Council of the EU** and **DG SANTE**: one feed each (registry URL).

### 4.15 WOAH

- **WOAH (WAHIS)**: one POST to the WAHIS public event filtered-list API (language en) with every filter list empty, dates and sort unset, pageSize 100, pageNumber 0. For each report with a report id: disease is the disease name with "(Inf. with)" removed; title "{country}: {disease} {subtype} ({kind})", where kind is immediate notification (IN), follow-up report (FUR), final report (FR), else the raw report type; link https://wahis.woah.org/#/in-review/{eventId}?reportId={reportId}; date is submissionDate; summary "{reason}. Event status: {eventStatus or n/a}."; region set by the parser from the country, else Global; category outbreak.
- **WOAH news**: general feed reader on https://www.woah.org/en/feed/.

### 4.16 Asia and funding pages

- **HK CHP**: general feed reader on the Hong Kong government general press release feed (registry URL); region set to East Asia.
- **Taiwan CDC**: general feed reader (registry URL); region set to the place in the title, else East Asia.
- **China CDC Weekly**: general feed reader on the current-issue feed; region set to the place in the title, else East Asia; category set to research.
- **Japan JIHS**: the English updates page, parsed for list entries with a date (YYYY/M/D) and a title; link resolved against https://id-info.jihs.go.jp/en/; region set to the place in the title, else East Asia. A title that contains a year (20xx) smaller than the entry's year minus one is dropped, because the list re-posts old reports with new dates.
- **CEPI**: the news page https://cepi.net/news, parsed for the news list embedded in the page (title, url, summary, date YYYY-MM-DD). Relative links are prefixed with https://cepi.net. Category is set to funding when the title contains one of the whole words fund, funding, call for, calls for, invest, award, grant, proposal or proposals; otherwise research.
- **UKRI**: general feed reader on https://www.ukri.org/opportunity/feed/; category set to funding.
- **DARPA**: general feed reader on https://www.darpa.mil/rss.xml; category set to funding when the title carries the funding words above, else policy.

### 4.17 News search (Google News RSS)

Three Google News RSS searches with hl en-US, gl US, ceid US:en, two seconds apart. Queries, exactly, with the category each sets:

| Query | Category |
|---|---|
| `"lab-acquired infection" OR "laboratory exposure" OR "biosafety lapse" OR "lab accident" OR "laboratory incident" when:30d` | lab-incident |
| `"EU Biotech Act" when:30d` | policy |
| `"Health Alert Network" CDC when:60d` | outbreak |

General feed reader. The category is chosen by matching the first 24 characters of the lower-cased query (without the when: part) inside the feed's channel title; no match means outbreak. A trailing " - {publisher}" (2 to 60 characters, no hyphen) is removed from the title; summary is emptied. For lab-incident hits the title must carry the lab-biosafety tag and contain one of: biosafety, biosecurity, pathogen, virus, viral, bacteri, infect, plague, anthrax, ebola, tubercul, smallpox, bsl-3, bsl3, bsl-4, bsl4, high-containment, influenza, toxin.

### 4.18 National agencies, journals and trackers

All read with the general feed reader, one second apart where there are several URLs. For every source in this group: the summary is emptied after the source-specific fixes, so the filter and classification see the title only; a link is kept once; a title written entirely in capitals is converted to title case; RKI soft hyphens are removed from titles.

- **PHAC**: the Government of Canada news API, department publichealthagencyofcanada, sort publishedDate, orderBy desc, pick 50, format atom.
- **NICD**: https://www.nicd.ac.za/feed/; query strings are removed from links.
- **Uganda MOH**: https://health.go.ug/feed/; links written as http://localhost:8080/ are rewritten to https://health.go.ug/.
- **RKI**: https://www.rki.de/SiteGlobals/Functions/RSS/RSS-EpidBull.xml and https://www.rki.de/SiteGlobals/Functions/RSS/RSS-neue-Dokumente.xml; link filter as in the table.
- **RIVM**, **Folkhälsomyndigheten**, **Peru CDC**, **Singapore MOH**, **EID journal**, **Avian Flu Diary**, **Outbreak News Today**, **FluTrackers**, **Global Biodefense**: one feed each (registry URL). EID journal: category set to research.
- **Brazil MoH**: the Ministry's monthly RSS folders, https://www.gov.br/saude/pt-br/assuntos/noticias/{year}/{month}/RSS, for the current month and the previous month, with month names janeiro, fevereiro, marco, abril, maio, junho, julho, agosto, setembro, outubro, novembro, dezembro.
- **Saudi MOH**: the Ministry's English news RSS generator (registry URL). When the link contains "news-YYYY-MM-DD", that date replaces the feed date (the feed date is the last edit).
- **Eurosurveillance**: latest-articles RSS; query strings removed from links; category set to research.
- **NCDC Nigeria**: two HTML pages, https://ncdc.gov.ng/news/press and https://ncdc.gov.ng/diseases/sitreps. Press entries: title from the heading, with any leading "DD Month YYYY |" removed and all-capital titles converted to capitalised words (NCDC and EVD kept in capitals); date from the "Ddd DD Mon YYYY" line; link https://ncdc.gov.ng/news/{id}/... . Situation reports: from each downloadable PDF named "{disease update}_DDMMYY_WW.pdf", title "{disease update} (situation report, week {WW})", date 20YY-MM-DD, category outbreak.

### 4.19 Policy, arms-control and specialist news feeds

All read with the general feed reader. For each: a leading escaped CDATA marker and a leading "STAT+: " are removed from titles; the summary is emptied; anything from "?utm_" onward is removed from links; the category is set where the source's default category is policy (Pandora Report, VERTIC, UNIDIR, IBBIS, Council on Strategic Risks, GOV.UK biosecurity, GAO).

| Source | Endpoint |
|---|---|
| UN News | https://news.un.org/feed/subscribe/en/news/topic/health/feed/rss.xml |
| Pandora Report | https://pandorareport.org/feed/ |
| VERTIC | https://www.vertic.org/feed/ |
| UNIDIR | https://unidir.org/feed/ |
| IBBIS | https://ibbis.bio/feed/ |
| Council on Strategic Risks | https://councilonstrategicrisks.org/feed/ |
| STAT | https://www.statnews.com/topic/infectious-disease/feed/ |
| Contagion Live | https://www.contagionlive.com/rss.xml |
| GOV.UK biosecurity | GOV.UK search Atom feed, keywords "biological security" (with the quotes), order updated-newest |
| GAO | https://www.gao.gov/rss/reports.xml |

- **UNODA**: the HTML updates page https://disarmament.unoda.org/en/updates, parsed for each entry's time datetime, link and title; link prefixed with https://disarmament.unoda.org; category policy; region Global.
- **UNODA meetings**: the HTML front page https://meetings.unoda.org/, parsed for each meeting's title, start date, optional end date and location. Title "{meeting}, {start} to {end}, {location}" (the "to {end}" part only when there is an end date); link prefixed with https://meetings.unoda.org; date is the first day; category policy.
- **UK Parliament**: one request per term to the UK Parliament written questions API with searchTerm = the term, take 40, tabledWhenFrom today minus 60 days. Terms: biosecurity; biological weapons; biological security; pandemic preparedness. For each question with a uin and a heading: title "{heading} ({house} question)"; link https://questions-statements.parliament.uk/written-questions/detail/{date tabled}/{uin}; date is the date tabled; summary "To {answering body}."; category policy; region UK. The search also matches answer text, so the bio-policy rule is applied to the title.

### 4.20 Bluesky and Mastodon

- **Bluesky**: post searches on api.bsky.app (searchPosts) with sort latest and limit 40 for each query, exactly: `H5N1`, `Nipah`, `Ebola`, `Marburg`, `"biological weapons"`, `BWC`. Author feeds on public.api.bsky.app (getAuthorFeed) with limit 40 and filter posts_no_replies for: ban-cbw.bsky.social, cidrap.bsky.social, animaldiseaseoutbreaks.com. Reposts in author feeds are skipped. One second between requests. Link https://bsky.app/profile/{handle}/post/{record key}; date is the record's createdAt. Posts from ban-cbw.bsky.social get category policy; posts from animaldiseaseoutbreaks.com get the animal-report flag.
- **Mastodon**: tag timelines on mastodon.social, limit 40, for the tags H5N1, outbreak and birdflu, one second apart. The text is the link card title (if any) and a line break, then the post content with HTML stripped. Link is the status url, else its uri; date is created_at.

For both, the title is the first line of the text with URLs removed, leading and trailing spaces, "#", "-", en dash and ":" trimmed, the "#" removed from hashtags, stray "#" marks and space-preceded commas or semicolons removed, runs of spaces collapsed, and cut to 200 characters. Posts with an empty title are dropped. Summary is empty.

## 5. Telegram

We read public Telegram channels only, through Telegram's public web preview at https://t.me/s/{channel}, with no account. There are 25 configured channels; 24 are read and one is paused.

| Channel | What it is | Language | Kind | Hours between reads | Search terms |
|---|---|---|---|---|---|
| rospotrebnadzor_ru | Rospotrebnadzor (Russia) | ru | official-health | 1 | none |
| minzdrav_ru | Ministry of Health (Russia) | ru | official-health | 3 | none |
| DenMinPR | Ministry of Health (Kazakhstan) | ru | official-health | 3 | none |
| MinZdravKR | Ministry of Health (Kyrgyzstan) | ru | official-health | 6 | none |
| ssvuz | Ministry of Health (Uzbekistan) | uz | official-health | 6 | none |
| minzdravbelarus | Ministry of Health (Belarus) | ru | official-health | 6 | none |
| mozofficial | Ministry of Health (Ukraine) | uk | official-health | 6 | none |
| NCDCgov | Nigeria Centre for Disease Control | en | official-health | 6 | none |
| cprckkm | Ministry of Health crisis centre (Malaysia) | ms | official-health | 12 | none |
| MOHreport | Ministry of Health (Israel) | he | official-health | 6 | none (paused, not read) |
| MINSAPCuba | Ministry of Public Health (Cuba) | es | official-health | 24 | none |
| MinisteroSalute | Ministry of Health (Italy) | it | official-health | 24 | none |
| vademecum_live | Vademecum health-sector news (Russia) | ru | aggregator | 2 | none |
| outbreaknewstoday | Outbreak News Today | en | aggregator | 24 | none |
| mod_russia | Ministry of Defence (Russia) | ru | state-claims | 12 | биолаборатор; военно-биологическ; биологического оружия |
| mod_russia_en | Ministry of Defence (Russia, English) | en | state-claims | 24 | biolab; biological weapon; biological activity |
| MID_Russia | Ministry of Foreign Affairs (Russia) | ru | state-claims | 12 | биолаборатор; биологического оружия; КБТО |
| MFARussia | Ministry of Foreign Affairs (Russia, English) | en | state-claims | 24 | biolab; biological weapon; BTWC |
| MariaVladimirovnaZakharova | Foreign Ministry spokesperson (Russia) | ru | state-claims | 12 | биолаборатор; биологического оружия |
| RussiaUN | Permanent Mission of Russia to the UN | ru | state-claims | 12 | биологическ; КБТО |
| RusEmbUS | Embassy of Russia in the USA | en | state-claims | 24 | biolab; biological weapon |
| rusembchina | Embassy of Russia in China | ru | state-claims | 24 | биолаборатор; биологическ |
| fsvps_official | Rosselkhoznadzor (Russia, veterinary) | ru | animal-health | 3 | none |
| mcx_ru | Ministry of Agriculture (Russia) | ru | animal-health | 12 | none |
| dpssgovua | State Food and Veterinary Service (Ukraine) | uk | animal-health | 6 | none |

**Reading.** A channel is read when at least its interval (less five minutes) has passed since its last read; channels are read 1.5 seconds apart. A channel with search terms is read only through its preview search, https://t.me/s/{channel}?q={term} (term percent-encoded), one page per term, 1.5 seconds apart. A channel without search terms is read from https://t.me/s/{channel}, which shows about the latest 20 posts; when the oldest post on the page is more than one id newer than the last post id we saw, we read older pages with ?before={oldest id}, at most three extra pages. Separately, the monitor has a one-off history backfill for the searched (state-claims) channels: for each search term it pages back with ?before={id}, at most 12 pages, keeping posts dated 2022-01-01 or later; it uses the same parser, classification and guard but skips the 60-day age cut. Items from those channels may therefore be older than 60 days.

**From post to item.** Every post on a page is read: channel handle, post id, the datetime of its time element, the message text block (HTML), and whether it is marked as forwarded. Then:

- **Title**: the post text is divided at line breaks; each line has HTML stripped and leading non-word characters (emoji, flags, bullets, punctuation) removed, and empty lines are dropped. If there is more than one line and the first ends with ":" and is shorter than 60 characters (a header such as a forwarding embassy's name), the second line is used. The title is cut to 200 characters. A post with no text line (for example media only) gives no item.
- **Link**: https://t.me/{channel}/{post id}.
- **Date**: the post's datetime.
- **Summary**: the full post text with HTML stripped (used for the filter and classification; never stored).
- **Filter**: Relevant on the title plus the first 300 characters of the summary.
- **Signals**: channel (handle), channel_kind (official-health, aggregator, state-claims or animal-health), lang (the channel's language), forwarded (true when the post is forwarded), and the animal-report flag for animal-health channels.
- **Category**: set to policy for every post from a state-claims channel. For official-health and aggregator channels, set to policy when the title contains no outbreak-event word (the event-headline pattern in [keywords.md](keywords.md)); otherwise left to the classifier.

The state-claims kind is the state-media flag: these posts are statements by state bodies, recorded as claims, not findings.

## 6. Signals set at parse time

| Source | Signal | Meaning and use downstream |
|---|---|---|
| WHO DON | who_risk, cases, deaths, pheic | Produced by the WHO count, risk and PHEIC parser, which runs on the concatenation of the Summary, Overview, Assessment and Epidemiology fields of the WHO DON API record. The parser is specified separately. Only these numbers and levels are kept from that text. |
| HealthMap | hm_disease | HealthMap's own disease label for the alert. The classifier uses it alongside the title to set pathogen tags. |
| HealthMap | place | HealthMap's place name for the alert. The classifier uses it for region and country when the title names no place. |
| HealthMap | hm_rating | HealthMap's significance rating, 1 to 5, or empty when the alert has none. |
| WOAH | animal_report (true), place | Marks a WOAH animal-disease report. The classifier adds the animal-health tag, so the item is shown but never enters human outbreak threads or scoring. Place is the reporting country. |
| Telegram (animal-health channels), Bluesky (animaldiseaseoutbreaks.com) | animal_report (true) | As for WOAH. |
| Bluesky, Mastodon | social (true), author, lang | Marks a social post. The classifier adds the social tag; social posts are shown but never scored or mapped. Author is the handle or account; lang is the post's stated language. |
| DOJ | hoax (true) | Set when the title contains a word starting with "hoax" (case-insensitive). Marks hoax cases (threats with fake agents) as distinct from cases involving a real agent. |
| Telegram | channel, channel_kind, lang, forwarded | See section 5. |
| Preprints | server | biorxiv or medrxiv as the API reports it. |
| Congress.gov | bill, latest_action | The bill number and the text of its latest action. |

## 7. Content guard before storage

Classification runs on the raw title and summary as each parser produced them (section 4), before the guard. The guard then reduces what is stored. The stored title and summary are therefore not the text that was classified; anyone rebuilding the tags must classify the parser output, not the stored text. Several parsers already empty the summary before classification (noted in section 4); for those, classification sees the title only.

The guard applies these steps to every item:

1. **HTML stripping.** HTML entities are decoded, every tag is replaced by a space, entities are decoded again, and whitespace runs are collapsed to one space and trimmed.
2. **Long runs.** Any unbroken run of 41 or more non-space characters is replaced by "[removed]", then whitespace is collapsed again. This applies to titles and to kept summaries.
3. **Title.** After steps 1 and 2 the title is truncated to its first 300 characters (no ellipsis added).
4. **Summary.** A summary is kept only for these 16 sources: WHO DON, WHO News, White House, Africa CDC, PAHO, State Dept, Congress.gov, SAM.gov, ReliefWeb, EU institutions, ECDC, CDC MMWR, Federal Register, GOV.UK, NIST, Grants.gov. For every other source the stored summary is empty, and the item is marked as withheld when the parser's summary was not blank. For the 16 sources, after steps 1 and 2 we keep only the first sentence: the text up to the first whitespace that follows ".", "!" or "?" and precedes a capital letter A to Z. If that sentence is longer than 280 characters, we take its first 279 characters, cut back to the last space (dropping the partial word), and append "…" (a single ellipsis character). If there is no space in those 279 characters, all 279 are kept before the ellipsis.

No other text of the record is stored.
