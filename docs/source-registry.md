# Source registry

Generated from the source catalogue and the monitor's database.

First collected is the earliest time the monitor stored an item from the source (knowledge time, the `first_seen` clock), not the publication date of the oldest item. Language is what the stored translation notes show (share of noted items), or what the endpoint states; blank means not known.

## Class rules

- **who** (1 source): WHO Disease Outbreak News: WHO's own outbreak reports. The only source whose parsed case counts are used (epi.COUNT_SOURCES).
- **official** (35 sources): Published by a government body or an intergovernmental organisation on its own channel. Counts as official evidence in an outbreak thread's confidence only if the body is a public-health authority (HEALTH_AUTHORITY), and then once per organisation, however many channels it has.
- **curated** (10 sources): An outlet or journal with its own editorial selection or peer review of outbreak and biosecurity reporting.
- **news** (28 sources): Media, aggregators, forums, NGOs, research institutes, and funding or legislative feeds. On their own, news sources raise confidence no higher than 0.3, however many there are (the confidence ladder, METHODOLOGY section 5.4).
- **social** (2 sources): Posts by individuals. Shown, never scored or mapped.
- **telegram** (1 source): Public Telegram channels, state media included. Statements are classified as claims, not findings.

Animal-health reports and social posts are classed by tag (`animal`, `social`) whatever their source, and never form outbreak threads or events.

## Sources

| Source | Class | Organisation | Health authority | Region or scope | Watches | Language | URL | Access | Cadence | First collected | Items |
|---|---|---|---|---|---|---|---|---|---|---|---|
| WHO DON | who | WHO | yes | Global | outbreaks | en | https://www.who.int/api/news/diseaseoutbreaknews?sf_culture=en&$orderby=PublicationDateAndTime%20desc&$top=100 | API (JSON) | 3 h | 2026-12-08 | 43 |
| Africa CDC | official | Africa CDC | yes | Africa | outbreaks and policy (Africa) | en | https://africacdc.org/feed/ | RSS/Atom feed | 6 h | 2026-12-08 | 2 |
| Brazil MoH | official | Brazil MoH | yes | Latin America | Brazil Ministry of Health news | pt |  | web page (parsed) | 12 h | 2026-12-09 | 3 |
| CDC MMWR | official | US CDC | yes | North America | outbreaks | en | https://tools.cdc.gov/api/v2/resources/media/342778.rss | RSS/Atom feed | 1 d | 2026-12-08 | 25 |
| Council of the EU | official | European Union |  | Europe | Council press releases | en | https://www.consilium.europa.eu/en/rss/pressreleases.ashx | RSS/Atom feed | 1 d | not yet | 0 |
| DG SANTE | official | European Union |  | Europe | EU public health updates | en | https://health.ec.europa.eu/node/2/rss_en | RSS/Atom feed | 1 d | 2026-12-09 | 5 |
| ECDC | official | ECDC | yes | Europe | outbreaks | en | https://www.ecdc.europa.eu/en/taxonomy/term/1307/feed | RSS/Atom feed | 6 h | 2026-12-08 | 19 |
| EU institutions | official | European Union |  | Europe | EU policy (Commission, Parliament) | en | https://ec.europa.eu/commission/presscorner/api/rss?language=en | RSS/Atom feed | 1 d | not yet | 0 |
| EUR-Lex | official | European Union |  | Europe | EU proposals and adopted acts | en | https://eur-lex.europa.eu/EN/display-feed.rss?rssId=161 | RSS/Atom feed | 1 d | not yet | 0 |
| European Parliament | official | European Union |  | Europe | EP health, environment and industry committees |  | https://www.europarl.europa.eu/rss/committee/sant/en.xml | RSS/Atom feed | 1 d | 2026-12-09 | 5 |
| Federal Register | official | US federal government |  | North America | US policy and regulation | en | https://www.federalregister.gov/api/v1/documents.json?conditions%5Bterm%5D=%22nucleic+acid+synthesis%22&per_page=20&order=newest&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=html_url&fields%5B%5D=agencies&fields%5B%5D=abstract&fields%5B%5D=type | API (JSON) | 12 h | 2026-12-08 | 20 |
| Folkhälsomyndigheten | official | Folkhälsomyndigheten | yes | Europe | Sweden public health agency (infectious disease) | sv | https://www.folkhalsomyndigheten.se/nyheter-och-press/nyhetsarkiv/?topic=smittskydd-och-sjukdomar&syndication=rss | RSS/Atom feed | 12 h | 2026-12-09 | 8 |
| GOV.UK | official | UK government |  | UK | UK policy and guidance | en | https://www.gov.uk/api/search.json?q=biosecurity&count=15&order=-public_timestamp&fields=title%2Clink%2Cpublic_timestamp%2Cdescription | API (JSON) | 6 h | 2026-12-08 | 7 |
| HK CHP | official | HK CHP | yes | East Asia | Hong Kong Centre for Health Protection | en | https://www.info.gov.hk/gia/rss/general_en.xml | RSS/Atom feed | 6 h | 2026-12-10 | 2 |
| Japan JIHS | official | Japan JIHS | yes | East Asia | Japan infectious disease surveillance (English) | en | https://id-info.jihs.go.jp/en/updates.html | web page (parsed) | 1 d | 2026-12-09 | 4 |
| NCDC Nigeria | official | NCDC Nigeria | yes | Africa | Nigeria Centre for Disease Control press releases and situation reports |  | https://ncdc.gov.ng/news/press | web page (parsed) | 6 h | 2026-12-09 | 11 |
| NICD | official | NICD | yes | Africa | South Africa NICD |  | https://www.nicd.ac.za/feed/ | RSS/Atom feed | 6 h | 2026-12-09 | 8 |
| NIST | official | US federal government |  | North America | US standards (screening) |  | https://www.nist.gov/news-events/news/rss.xml | RSS/Atom feed | 1 d | not yet | 0 |
| PAHO | official | WHO | yes | Latin America | outbreaks and policy (Americas) | en | https://www.paho.org/en/rss.xml | RSS/Atom feed | 6 h | 2026-12-08 | 4 |
| PHAC | official | PHAC | yes | North America | Public Health Agency of Canada news | en | https://api.io.canada.ca/io-server/gc/news/en/v2?dept=publichealthagencyofcanada&sort=publishedDate&orderBy=desc&pick=50&format=atom | RSS/Atom feed | 12 h | 2026-12-09 | 13 |
| Peru CDC | official | Peru CDC | yes | Latin America | Peru CDC (DGE) | es | https://www.dge.gob.pe/portalnuevo/feed/ | RSS/Atom feed | 12 h | not yet | 0 |
| RIVM | official | RIVM | yes | Europe | Netherlands RIVM news | nl | https://www.rivm.nl/nieuws/rss.xml | RSS/Atom feed | 6 h | 2026-12-09 | 1 |
| RKI | official | RKI | yes | Europe | Robert Koch Institute (bulletin and new documents) | de | https://www.rki.de/SiteGlobals/Functions/RSS/RSS-EpidBull.xml | RSS/Atom feed | 12 h | 2026-12-09 | 10 |
| ReliefWeb | official | ReliefWeb (UN OCHA) |  | Global | epidemic disasters (appname) |  | https://api.reliefweb.int/v2/disasters? | API (JSON) | 1 d | not yet | 0 |
| Saudi MOH | official | Saudi MOH | yes | Middle East | Saudi Ministry of Health news | en | https://www.moh.gov.sa/_Layouts/moh/RssGenerator.aspx?WebSiteUrl=/En/Ministry/MediaCenter/News/&ListUrl=En/Ministry/MediaCenter/News/Pages/&ViewName=RSSView&RssTitle=&RssDescription=&DescriptionField=BriefDesc | RSS/Atom feed | 12 h | not yet | 0 |
| Singapore MOH | official | Singapore MOH | yes | Southeast Asia | Singapore Ministry of Health |  | https://www.moh.gov.sg/newsroom/rss.xml | RSS/Atom feed | 12 h | 2026-12-09 | 7 |
| State Dept | official | US federal government |  | North America | arms control, biological weapons |  | https://www.state.gov/rss-feed/press-releases/feed/ | RSS/Atom feed | 12 h | not yet | 0 |
| Taiwan CDC | official | Taiwan CDC | yes | East Asia | Taiwan CDC (English) | en | https://www.cdc.gov.tw/En/RSS/RssXml/sOn2_m9QgxKqhZ7omgiz1A?type=1 | RSS/Atom feed | 12 h | 2026-12-09 | 9 |
| UKHSA | official | UKHSA | yes | UK | UK health security news |  | https://www.gov.uk/search/news-and-communications.atom?organisations%5B%5D=uk-health-security-agency | RSS/Atom feed | 6 h | 2026-12-09 | 7 |
| Uganda MOH | official | Uganda MOH | yes | Africa | Uganda Ministry of Health |  | https://health.go.ug/feed/ | RSS/Atom feed | 12 h | 2026-12-09 | 1 |
| WHO AFRO | official | WHO | yes | Africa | WHO regional office (Africa) |  | https://www.afro.who.int/rss/featured-news.xml | RSS/Atom feed | 6 h | 2026-12-09 | 5 |
| WHO EMRO | official | WHO | yes | Middle East | WHO regional office (Middle East) |  | https://www.emro.who.int/media/news/feed/rss/ | RSS/Atom feed | 6 h | 2026-12-09 | 4 |
| WHO News | official | WHO | yes | Global | global health policy | en | https://www.who.int/rss-feeds/news-english.xml | RSS/Atom feed | 6 h | 2026-12-08 | 1 |
| WHO SEARO | official | WHO | yes | South Asia | WHO regional office (South Asia) |  | https://www.who.int/api/news/newsitems?sf_provider=newsProvider16&sf_culture=en&$top=30&$orderby=PublicationDateAndTime+desc&$select=Title,ItemDefaultUrl,NewsType,PublicationDateAndTime | API (JSON) | 6 h | 2026-12-09 | 10 |
| WHO WPRO | official | WHO | yes | East Asia | WHO regional office (East Asia) |  | https://www.who.int/api/news/newsitems?sf_provider=newsProvider2&sf_culture=en&$top=30&$orderby=PublicationDateAndTime+desc&$select=Title,ItemDefaultUrl,NewsType,PublicationDateAndTime | API (JSON) | 6 h | 2026-12-09 | 4 |
| White House | official | US federal government |  | North America | US executive policy |  | https://www.whitehouse.gov/news/feed/ | RSS/Atom feed | 6 h | 2026-12-08 | 3 |
| Avian Flu Diary | curated | Avian Flu Diary |  | Global | Avian Flu Diary (curated blog) |  | https://afludiary.blogspot.com/feeds/posts/default?alt=rss | RSS/Atom feed | 3 h | 2026-12-09 | 18 |
| CEPI | curated | CEPI |  | Global | vaccine R&D and funding news |  | https://cepi.net/news | web page (parsed) | 1 d | 2026-12-09 | 84 |
| CIDRAP | curated | CIDRAP |  | Global | outbreaks, lab incidents, policy news | en | https://www.cidrap.umn.edu/news/50/rss | RSS/Atom feed | 3 h | 2026-12-08 | 69 |
| China CDC Weekly | curated | China CDC Weekly |  | East Asia | China CDC Weekly (current issue, titles) |  | https://weekly.chinacdc.cn/rss/current.xml | RSS/Atom feed | 1 d | 2026-12-09 | 2 |
| EID journal | curated | EID journal |  | Global | Emerging Infectious Diseases, ahead of print (titles) |  | https://wwwnc.cdc.gov/eid/rss/ahead-of-print.xml | RSS/Atom feed | 1 d | 2026-12-09 | 3 |
| Europe PMC | curated | Europe PMC |  | Global | publications | en | https://www.ebi.ac.uk/europepmc/webservices/rest/search? | web page (parsed) | 1 d | 2026-12-08 | 38 |
| Eurosurveillance | curated | Eurosurveillance |  | Europe | Eurosurveillance (titles) |  | https://www.eurosurveillance.org/rss/content/eurosurveillance/latestarticles?fmt=rss | RSS/Atom feed | 1 d | 2026-12-09 | 5 |
| Preprints | curated | Preprints |  | Global | bioRxiv and medRxiv (titles only) | en | https://api.biorxiv.org/details/ | API (JSON) | 1 d | 2026-12-08 | 25 |
| WOAH news | curated | WOAH news |  | Global | WOAH news | en | https://www.woah.org/en/feed/ | RSS/Atom feed | 1 d | 2026-12-09 | 4 |
| arXiv | curated | arXiv |  | Global | AI and bio safety papers (titles only) | en | https://export.arxiv.org/api/query? | API (JSON) | 1 d | 2026-12-08 | 14 |
| AI Incident Database | news | AI Incident Database |  | Global | AI incidents touching biology (titles) |  | https://incidentdatabase.ai/rss.xml | RSS/Atom feed | 1 d | 2026-12-10 | 1 |
| AI developers | news | AI developers |  | Global | AI lab misuse and bio-safeguard disclosures (titles) |  | https://openai.com/news/rss.xml | RSS/Atom feed | 1 d | 2026-12-08 | 7 |
| Congress.gov | news | Congress.gov |  | North America | bill watchlist | en | https://api.congress.gov/v3/bill/ | API (JSON) | 1 d | 2026-12-08 | 1 |
| Contagion Live | news | Contagion Live |  | Global | Contagion Live |  | https://www.contagionlive.com/rss.xml | RSS/Atom feed | 6 h | 2026-12-09 | 13 |
| Council on Strategic Risks | news | Council on Strategic Risks |  | North America | Council on Strategic Risks |  | https://councilonstrategicrisks.org/feed/ | RSS/Atom feed | 1 d | 2026-12-09 | 1 |
| DARPA | news | DARPA |  | North America | DARPA news |  | https://www.darpa.mil/rss.xml | RSS/Atom feed | 1 d | not yet | 0 |
| DOJ | news | DOJ |  | North America | prosecutions involving biological agents or toxins (titles) |  | https://www.justice.gov/api/v1/press_releases.json?parameters%5Btitle%5D=ricin&pagesize=50&sort=date&direction=DESC | API (JSON) | 1 d | 2026-12-08 | 10 |
| FluTrackers | news | FluTrackers |  | Global | FluTrackers forum (thread titles) |  | https://flutrackers.com/forums/-/index.rss | RSS/Atom feed | 4 h | 2026-12-09 | 35 |
| GAO | news | GAO |  | North America | GAO reports |  | https://www.gao.gov/rss/reports.xml | RSS/Atom feed | 1 d | not yet | 0 |
| GDELT | news | GDELT |  | Global | lab incidents (news) |  | https://api.gdeltproject.org/api/v2/doc/doc? | API (JSON) | 6 h | not yet | 0 |
| GOV.UK biosecurity | news | GOV.UK biosecurity |  | UK | GOV.UK search: biological security | en | https://www.gov.uk/search/all.atom?keywords=%22biological+security%22&order=updated-newest | RSS/Atom feed | 1 d | 2026-12-08 | 11 |
| Global Biodefense | news | Global Biodefense |  | Global | Global Biodefense news |  | https://globalbiodefense.com/feed/ | RSS/Atom feed | 1 d | 2026-12-09 | 5 |
| Grants.gov | news | Grants.gov |  | North America | funding calls |  | https://api.grants.gov/v1/api/search2 | API (JSON) | 7 d | 2026-12-08 | 4 |
| HealthMap | news | HealthMap |  | Global | event-based outbreak surveillance | en 65%, es 28%, ar 3%, pt 2% | https://www.healthmap.org/getAlerts.php | web page (parsed) | 1 h | 2026-12-08 | 1059 |
| IBBIS | news | IBBIS |  | Global | IBBIS (synthesis screening) |  | https://ibbis.bio/feed/ | RSS/Atom feed | 1 d | 2026-12-09 | 10 |
| News search | news | News search |  | Global | lab incidents, EU Biotech Act, CDC health alerts (Google News) |  | https://news.google.com/rss/search?q=%22lab-acquired+infection%22+OR+%22laboratory+exposure%22+OR+%22biosafety+lapse%22+OR+%22lab+accident%22+OR+%22laboratory+incident%22+when%3A30d&hl=en-US&gl=US&ceid=US%3Aen | RSS/Atom feed | 2 h | 2026-12-09 | 25 |
| Outbreak News Today | news | Outbreak News Today |  | Global | Outbreak News Today (Substack) |  | https://outbreaknewstoday.substack.com/feed | RSS/Atom feed | 3 h | 2026-12-09 | 20 |
| Pandora Report | news | Pandora Report |  | Global | Pandora Report (George Mason biodefense weekly) |  | https://pandorareport.org/feed/ | RSS/Atom feed | 1 d | 2026-12-09 | 10 |
| SAM.gov | news | SAM.gov |  | North America | DARPA, BARDA, DTRA solicitations (key) |  | https://api.sam.gov/opportunities/v2/search? | API (JSON) | 1 d | not yet | 0 |
| STAT | news | STAT |  | North America | STAT News, infectious disease |  | https://www.statnews.com/topic/infectious-disease/feed/ | RSS/Atom feed | 6 h | 2026-12-09 | 16 |
| UK Parliament | news | UK Parliament |  | UK | written questions on biosecurity |  | https://questions-statements-api.parliament.uk/api/writtenquestions/questions? | API (JSON) | 1 d | 2026-12-09 | 6 |
| UKRI | news | UKRI |  | UK | UK funding opportunities |  | https://www.ukri.org/opportunity/feed/ | RSS/Atom feed | 3 d | not yet | 0 |
| UN News | news | UN News |  | Global | UN News, health | en | https://news.un.org/feed/subscribe/en/news/topic/health/feed/rss.xml | RSS/Atom feed | 6 h | 2026-12-09 | 18 |
| UNIDIR | news | UNIDIR |  | Global | UN Institute for Disarmament Research |  | https://unidir.org/feed/ | RSS/Atom feed | 1 d | 2026-12-09 | 1 |
| UNODA | news | UNODA |  | Global | UN Office for Disarmament Affairs updates | en | https://disarmament.unoda.org/en/updates | web page (parsed) | 1 d | 2026-12-09 | 8 |
| UNODA meetings | news | UNODA meetings |  | Global | UNODA Meetings Place: BWC, 1540 and other biological-weapons meetings |  | https://meetings.unoda.org/ | web page (parsed) | 1 d | 2026-12-09 | 2 |
| VERTIC | news | VERTIC |  | Global | VERTIC (verification, BWC) |  | https://www.vertic.org/feed/ | RSS/Atom feed | 1 d | 2026-12-09 | 1 |
| WOAH | news | WOAH |  | Global | animal-disease reports (shown, not scored) and WOAH news | en | https://wahis.woah.org/api/v1/pi/event/filtered-list?language=en | API (JSON) | 3 h | 2026-12-09 | 48 |
| Bluesky | social | Bluesky |  | Global | posts on H5N1, Nipah, Ebola, Marburg, BWC; CIDRAP, ban-cbw, animal outbreaks (social) |  | https://api.bsky.app/xrpc/app.bsky.feed.searchPosts? | API (JSON) | 1 h | 2026-12-09 | 378 |
| Mastodon | social | Mastodon |  | Global | #H5N1, #outbreak, #birdflu (social) |  | https://mastodon.social/api/v1/timelines/tag/H5N1?limit=40 | API (JSON) | 1 h | 2026-12-09 | 98 |
| Telegram | telegram | Telegram |  | Global | public outbreak/official channels | ru | https://t.me/s/ | web page (parsed) | 1 h | 2026-12-09 | 121 |

77 sources, 2,412 stored items.
