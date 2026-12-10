# Classification dictionaries

Part of the formal specification in [METHODOLOGY.md](../../METHODOLOGY.md), appendix A. Method 0.3.0.

Patterns are regular expressions (Perl-compatible syntax: `\b` a word boundary, `(?<!x)` not preceded by x, `(?!x)` not followed by x, `\w` a word character, `\d` a digit). Unless stated otherwise they are matched case-insensitively anywhere in the text. A `|` separates alternatives. These are public-health surveillance and policy terms; the lists are exactly those the method uses.

## Pathogen tags (32 tags)

An item gets the tag `pathogen:<tag>` when its text matches the pattern. Names are given in English and, for common diseases, in Spanish, Portuguese, French, Italian, German, Dutch, Swedish, Russian, Ukrainian, Indonesian, Vietnamese, Arabic and Chinese.

| Tag | Pattern |
|---|---|
| ebola | `ebola\|bundibugyo\|sudan virus\|эбол\|إيبولا\|埃博拉` |
| marburg | `marburg\|марбург` |
| avian-influenza | `avian influenza\|avian flu\|bird flu\|h5n\d\|h7n9\|h9n2\|hpai\|птич\w* грипп\|gripe aviar\|influenza aviar\|grippe aviaire\|gripe das aves\|influenza avi[aá]ria\|vogelgrippe\|vogelgriep\|f[aå]gelinfluensa\|geflügelpest\|flu burung\|cúm gia cầm\|禽流感\|إنفلونزا الطيور\|انفلونزا الطيور` |
| influenza | `influenza(?!e)\|\bflu\b\|грипп\|\bgrippe\b\|\bgripe\b\|\bgripal\|الإنفلونزا\|الانفلونزا\|إنفلونزا\|انفلونزا\|流感\|\bcúm\b\|\bgriep\b\|influensa\|\bgrypa\b\|грип\b` |
| mpox | `mpox\|monkeypox\|оспа обезьян\|мпокс\|viruela del mono\|variole du singe\|var[ií]ola dos macacos\|cacar monyet\|đậu mùa khỉ\|猴痘\|جدري القردة` |
| measles | `measles\|\bкор[ьи]\b\|sarampi[oó]n\|sarampo\|rougeole\|morbillo\|masern\|mazelen\|m[aä]ssling\|кір\b\|campak\|\bsởi\b\|麻疹\|الحصبة` |
| cholera | `(?<!hog )(?<!swine )cholera\|холер\|c[oó]lera\|choléra\|kolera\|dịch tả(?! lợn)\|霍乱\|الكوليرا` |
| dengue | `dengue\|денге\|demam berdarah\|sốt xuất huyết\|登革热\|الضنك` |
| chikungunya | `chikungunya\|基孔肯雅` |
| zika | `\bzika` |
| nipah | `nipah\|نيباه\|尼帕` |
| mers | `mers-cov\|middle east respiratory` |
| covid | `covid\|sars-cov-2\|coronavirus\|коронавирус\|\bcorona\b` |
| sars | `\bsars\b(?!-cov-2)\|severe acute respiratory syndrome` |
| rsv | `\brsv\b\|respiratory syncytial` |
| hantavirus | `hantavirus\|andes virus\|хантавирус\|глпс` |
| polio | `polio\|полиомиелит\|poliomiel\|poliomyélite\|شلل الأطفال\|脊髓灰质炎\|bại liệt` |
| anthrax | `anthrax\|сибирск\w* язв` |
| plague | `\bplague\b\|yersinia pestis\|\bчум[аыуе]\b` |
| yellow-fever | `yellow fever\|fiebre amarilla\|febre amarela\|fièvre jaune\|febbre gialla\|黄热病\|الحمى الصفراء` |
| lassa | `lassa` |
| cchf | `crimean-congo\|cchf\|конго-крымск\|кклг\|ккгл` |
| oropouche | `oropouche` |
| west-nile | `west nile\|западного нила\|nilo occidental\|nil occidental\|nilo ocidental\|西尼罗\|غرب النيل` |
| diphtheria | `diphtheria\|дифтери` |
| pertussis | `pertussis\|whooping cough\|коклюш\|tos ferina\|coqueluche\|pertosse\|keuchhusten\|kinkhoest\|kikhosta\|百日咳\|السعال الديكي\|batuk rejan` |
| tuberculosis | `tuberculos[ie]s\|tubercolosi\|tuberkulose\|\btb\b\|туберкул\|结核` |
| e-coli | `e\. coli\|escherichia coli\|\bstec\b` |
| salmonella | `salmonella` |
| listeria | `listeria` |
| candida-auris | `candida auris\|c\. auris` |
| amr | `antimicrobial resistan\|carbapenem\|drug-resistant` |

## Topic tags (13 tags)

| Tag | Pattern |
|---|---|
| synthesis-screening | `nucleic acid synthesis\|gene synthesis screening\|dna synthesis screening\|(?<!evidence )synthesis screening\|gene synthesis provider\|sequence screening\|benchtop synthes\|synthetic nucleic\|igsc\|sequences of concern` |
| export-control | `export control\|export administration\|bureau of industry and security\|\bbis\b\|australia group\|dual-use\|commerce control list\|entity list` |
| select-agent | `select agent\|federal select agent\|biological agents and toxins` |
| dual-use-research | `gain-of-function\|gain of function\|dual use research\|\bdurc\b\|\bpepp\b\|enhanced potential pandemic\|dangerous research\|security of biological research` |
| lab-biosafety | `biosafety\|lab leak\|laboratory leak\|lab accident\|laboratory accident\|laboratory-acquired\|lab-acquired\|bsl-?[34]\|containment lab\|high-containment\|laboratory incident\|lab incident\|biocontainment` |
| ai-bio | `artificial intelligence\|\bai\b\|machine learning\|protein design\|biological ai\|foundation model\|language model\|biodesign` |
| eu-biotech-act | `biotech act` |
| lab-automation | `cloud lab\|self-driving lab\|autonomous lab\|lab automation\|laboratory automation\|robotic lab\|automated lab\|automated experiment\|ai scientist\|closed-loop (?:experiment\|design)` |
| ai-misuse | `malicious use\|misuse\|threat report\|bug bounty\|jailbreak\|red[- ]team\|uplift` |
| biotech-supply-chain | `biosecure\|biotechnology companies of concern\|covered nation\|foreign adversar` |
| biosecurity-policy | `biosecurity\|biodefen[cs]e\|biological weapons?\|bioweapon\|\bbwc\b\|\bbtwc\b\|biolab\|unsgm\|secretary-general.s mechanism\|биолаборатор\|военно-биологическ\|биологическ\w* оружи\|биологической безопасност\|\bкбто\b\|біолабораторі\|біологічн\w* збро\|biological security\|biothreat\|biological threat` |
| countermeasures | `countermeasure\|vaccine\|therapeutic\|antiviral\|monoclonal\|diagnostic` |
| pandemic-preparedness | `pandemic preparedness\|pandemic agreement\|pandemic fund\|international health regulations\|\bihr\b\|pheic` |

## Other patterns used by the tag rules

| Name | Use | Pattern |
|---|---|---|
| COVID strict | keeps `covid` beside `mers` or `sars` | `covid\|sars-cov-2\|коронавирус` |
| Unknown cause | adds `pathogen:unknown` to a title naming no pathogen | `unknown (cause\|a?etiology\|origin)\|undetermined (a?etiology\|cause)\|undiagnosed\|unexplained\|mystery (illness\|disease)\|unidentified (illness\|disease\|pathogen)` |
| Novel agent | adds the `novel-agent` tag (title only) | `\bnovel (coronavirus\|influenza\|virus\|pathogen\|agent\|disease\|h\d+n\d+)\|unknown (cause\|a?etiology\|origin)\|undetermined (a?etiology\|cause)\|undiagnosed\|unexplained\|mystery (illness\|disease)\|unidentified (illness\|disease\|pathogen)` |
| Round-up | a title that keeps all its pathogen tags | `quick takes\|news scan\|round-?up\|digest\|in brief\|weekly` |
| Animal or plant | feed-label rule | `swine fever\|peste (?:porcina\|suina\|porcine)\|schweinepest\|tả lợn\|猪瘟\|(?<!hand, )(?<!hand )foot[- ]and[- ]mouth\|fiebre aftosa\|febre aftosa\|fièvre aphteuse\|lumpy skin\|dermatosis nodular\|bluetongue\|lengua azul\|fièvre catarrhale\|petits ruminants\|newcastle disease\|\bequine\|\bequin[ae]\b\|\bpigs?\b\|\bpork\b\|\bhogs?\b\|\bcerdos?\b\|livestock\|\bganado\b\|\bbovine\|\bbovin[ae]\b\|cattle\|chronic wasting\|\bpepper\b\|pimienta\|blight\|\bcrops?\b\|locust\|citrus greening` |
| Untracked disease | feed-label rule | `malaria\|paludism\|leptospir\|hepatitis\|\brabies\b\|\brabia\b\|meningit\|typhoid\|tifoidea\|scabies\|norovirus\|rotavirus\|hand,? foot\|\bhfmd\b\|leishmania\|chagas\|scarlet fever\|mycoplasma\|legionell\|shigell\|botulism\|syphilis\|\bhiv\b\|\baids\b\|el ni[nñ]o\|heat ?wave\|air quality\|النينيو\|厄尔尼诺\|التهاب السحايا\|الالتهاب الكبدي\|الملاريا\|疟疾\|sốt rét` |
| English function words | feed-label rule (share of words) | `\b(the\|of\|and\|in\|to\|for\|on\|with\|as\|is\|are\|after\|new\|cases?\|outbreak)\b` |
| Headline cut off | feed-label rule (title ends in an ellipsis, optionally followed by " - " and up to 40 non-hyphen characters) | `(\.\.\.\|…)\s*$\|\.\.\.\s*-\s*[^-]{0,40}$\|…\s*-\s*[^-]{0,40}$` |
| Event headline | category rule for newsrooms | `outbreak\|\bcases?\b\|cluster\|confirm\|alert\|(?:has \|have )?spread(?:s\|ing)? (?:to\|in\|across)\|deaths?\b\|\bdie[sd]?\b\|epidemic\|surge\|\brise\|rising\|double\|hospitali[sz]\|detected\|transmission\|(?<!global )response\|investigat\|border\|travel (?:notice\|advisory\|alert)\|suspend\|in japan\|situation\|update\|ausbruch\|f[aä]lle\|uitbraak\|gevallen\|golf van\|utbrott\|\bfall\b\|s[aä]song\|surto\|casos\|brote\|\bcaso\|alerta\|aumento\|increase\|случа\|вспышк\|заболе\|выявлен\|ситуац\|рост\|спалах\|випадк\|захвор\|\bkes\b\|wabak\|penularan\|peningkatan` |
| Guidance headline | category rule for newsrooms | `case definitions?\|guidelines?\b\|guidance\|\bprotocol for\b\|standard operating` |

Zoonotic agents kept on animal or plant items: anthrax, avian-influenza, cchf, ebola, hantavirus, marburg, mpox, nipah, west-nile.

HealthMap disease labels that are never a human outbreak of a tracked agent: Bite, Bluetongue, Bovine TB, Chronic/Non-Infectious Disease, Cold, Environmental, Equine Infectious Anemia, Equine Influenza, Mammalian tuberculosis, Pests.

Newsroom sources (an item is an outbreak report only when its headline reports an event): Avian Flu Diary, Brazil MoH, Contagion Live, FluTrackers, Folkhälsomyndigheten, Global Biodefense, HK CHP, Japan JIHS, NCDC Nigeria, NICD, Outbreak News Today, PHAC, Peru CDC, RIVM, RKI, STAT, Saudi MOH, Singapore MOH, Taiwan CDC, UKHSA, UN News, Uganda MOH, WHO AFRO, WHO EMRO, WHO SEARO, WHO WPRO, WOAH news.

Weak tags (not enough on their own to make an item relevant at ingest): ai-bio, countermeasures.

## WHO Disease Outbreak News signal parser

Applied to the HTML-stripped concatenation of a report's Summary, Overview, Assessment and Epidemiology fields.

| Signal | Pattern |
|---|---|
| Count before "cases" | `(\d{1,3}(?:[ ,]\d{3})+\|\d+)\s+(?:\w+\s+){0,3}?cases` |
| Count before "deaths" | `(\d{1,3}(?:[ ,]\d{3})+\|\d+)\s+(?:\w+\s+){0,2}?deaths` |
| Year context (the 14 characters before a 4-digit number from 1900 to 2099 end with this) | `(?:\b(?:in\|since\|during\|from\|to\|until\|between\|and\|year\|early\|late\|mid\|end\|january\|february\|march\|april\|may\|june\|july\|august\|september\|october\|november\|december)\|\)\|-\|–)\s*$` |
| Risk with a scope | `\b(very high\|high\|moderate\|low)\b[^.;]{0,40}?\bat\s+the\s+(national\|sub-?regional\|regional\|global)` |
| Risk without a scope | `risk\b[^.;]{0,120}?\b(?:as\|is\|remains\|be)\s+(very high\|high\|moderate\|low)\b(?:[^.;]{0,30}?\b(national\|regional\|global)\b)?` |
| PHEIC | `public health emergency of international concern\|\bPHEIC\b` |
