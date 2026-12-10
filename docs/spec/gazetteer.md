# Gazetteer: countries, region names and weak place signals

Part of the formal specification in [METHODOLOGY.md](../../METHODOLOGY.md), appendix A. Method 0.3.0.

Every place name the region classifier reads, in three tiers. Names are matched case-sensitively, as whole words (no Latin letter directly before or after the name), all tiers in one pass with the longest name tried first, so "Papua New Guinea" is never read as "Guinea" and "South America" never as "America". Because the word boundary looks only at Latin letters, a Cyrillic name also matches its inflected forms.

## Tier 1: countries and territories (233 entries)

The canonical name is what the classifier returns as a country. Aliases and historic names map to it. England, Scotland, Wales and Northern Ireland also rank as tier 1 for the region (UK) but are not returned as countries. Names written entirely in capitals (for example DPRK, USA, US) and names of three characters or fewer resolve a region but are not returned as countries.

| Canonical name | Region | Aliases and historic names |
|---|---|---|
| United States | North America | U.S., USA, US, United States of America |
| Canada | North America |  |
| Mexico | North America |  |
| Greenland | North America |  |
| Bermuda | North America |  |
| Antigua and Barbuda | Latin America | Antigua |
| Argentina | Latin America |  |
| Bahamas | Latin America |  |
| Barbados | Latin America |  |
| Belize | Latin America |  |
| Bolivia | Latin America |  |
| Brazil | Latin America | Brasil |
| Chile | Latin America |  |
| Colombia | Latin America |  |
| Costa Rica | Latin America |  |
| Cuba | Latin America |  |
| Dominica | Latin America |  |
| Dominican Republic | Latin America |  |
| Ecuador | Latin America |  |
| El Salvador | Latin America |  |
| Grenada | Latin America |  |
| Guatemala | Latin America |  |
| Guyana | Latin America |  |
| Haiti | Latin America |  |
| Honduras | Latin America |  |
| Jamaica | Latin America |  |
| Nicaragua | Latin America |  |
| Panama | Latin America |  |
| Paraguay | Latin America |  |
| Peru | Latin America |  |
| Saint Kitts and Nevis | Latin America | St Kitts and Nevis, St. Kitts and Nevis |
| Saint Lucia | Latin America | St Lucia, St. Lucia |
| Saint Vincent and the Grenadines | Latin America | St Vincent and the Grenadines, St. Vincent and the Grenadines |
| Suriname | Latin America | Surinam |
| Trinidad and Tobago | Latin America | Trinidad |
| Uruguay | Latin America |  |
| Venezuela | Latin America |  |
| Puerto Rico | Latin America |  |
| US Virgin Islands | Latin America | U.S. Virgin Islands, United States Virgin Islands |
| British Virgin Islands | Latin America |  |
| Cayman Islands | Latin America |  |
| Turks and Caicos Islands | Latin America | Turks and Caicos |
| Anguilla | Latin America |  |
| Montserrat | Latin America |  |
| Aruba | Latin America |  |
| Curaçao | Latin America | Curacao |
| Sint Maarten | Latin America | Saint Martin, St Martin, St. Martin |
| Guadeloupe | Latin America |  |
| Martinique | Latin America |  |
| French Guiana | Latin America |  |
| Falkland Islands | Latin America |  |
| South Georgia and the South Sandwich Islands | Latin America | South Georgia |
| United Kingdom | UK | UK, U.K., Great Britain |
| Isle of Man | UK |  |
| Albania | Europe |  |
| Andorra | Europe |  |
| Austria | Europe |  |
| Belarus | Europe | Byelorussia, Belorussia, Беларусь, Беларуси |
| Belgium | Europe |  |
| Bosnia and Herzegovina | Europe | Bosnia-Herzegovina, Bosnia |
| Bulgaria | Europe |  |
| Croatia | Europe |  |
| Cyprus | Europe |  |
| Czech | Europe | Czechia, Czech Republic |
| Denmark | Europe |  |
| Estonia | Europe |  |
| Finland | Europe |  |
| France | Europe |  |
| Germany | Europe |  |
| Greece | Europe |  |
| Hungary | Europe |  |
| Iceland | Europe |  |
| Ireland | Europe |  |
| Italy | Europe |  |
| Kosovo | Europe |  |
| Latvia | Europe |  |
| Liechtenstein | Europe |  |
| Lithuania | Europe |  |
| Luxembourg | Europe |  |
| Malta | Europe |  |
| Moldova | Europe | Moldavia, Republic of Moldova |
| Monaco | Europe |  |
| Montenegro | Europe |  |
| Netherlands | Europe | Holland |
| North Macedonia | Europe | Macedonia, FYROM |
| Norway | Europe |  |
| Poland | Europe |  |
| Portugal | Europe |  |
| Romania | Europe |  |
| Russia | Europe | Russian Federation, Россия, России, РФ |
| San Marino | Europe |  |
| Serbia | Europe |  |
| Slovakia | Europe |  |
| Slovenia | Europe |  |
| Spain | Europe |  |
| Sweden | Europe |  |
| Switzerland | Europe |  |
| Ukraine | Europe | Украина, Украине, Украины, Украину |
| Holy See | Europe | Vatican City, Vatican |
| Faroe Islands | Europe |  |
| Gibraltar | Europe |  |
| Armenia | Europe | Армения, Армении |
| Azerbaijan | Europe | Азербайджан |
| Georgia | Europe | Republic of Georgia, Tbilisi |
| Kazakhstan | Europe | Казахстан |
| Kyrgyzstan | Europe | Kyrgyz Republic, Kirghizia, Кыргызстан, Киргизия, Киргизии |
| Tajikistan | Europe | Таджикистан |
| Turkmenistan | Europe | Туркменистан |
| Uzbekistan | Europe | Узбекистан |
| Algeria | Africa |  |
| Angola | Africa |  |
| Benin | Africa | Dahomey |
| Botswana | Africa |  |
| Burkina Faso | Africa | Upper Volta |
| Burundi | Africa |  |
| Cabo Verde | Africa | Cape Verde |
| Cameroon | Africa |  |
| Central African Republic | Africa |  |
| Chad | Africa |  |
| Comoros | Africa |  |
| Congo | Africa |  |
| DR Congo | Africa | Zaire, DRC |
| Côte d'Ivoire | Africa | Cote d'Ivoire, Côte d’Ivoire, Cote d’Ivoire, Ivory Coast |
| Djibouti | Africa |  |
| Egypt | Africa |  |
| Equatorial Guinea | Africa |  |
| Eritrea | Africa |  |
| Eswatini | Africa | Swaziland |
| Ethiopia | Africa |  |
| Gabon | Africa |  |
| Gambia | Africa |  |
| Ghana | Africa |  |
| Guinea | Africa |  |
| Guinea-Bissau | Africa | Guinea Bissau |
| Kenya | Africa |  |
| Lesotho | Africa |  |
| Liberia | Africa |  |
| Libya | Africa |  |
| Madagascar | Africa |  |
| Malawi | Africa |  |
| Mali | Africa |  |
| Mauritania | Africa |  |
| Mauritius | Africa |  |
| Morocco | Africa |  |
| Mozambique | Africa |  |
| Namibia | Africa |  |
| Niger | Africa |  |
| Nigeria | Africa | Niger Delta |
| Rwanda | Africa |  |
| São Tomé and Príncipe | Africa | Sao Tome and Principe, São Tomé, Sao Tome |
| Senegal | Africa |  |
| Seychelles | Africa |  |
| Sierra Leone | Africa |  |
| Somalia | Africa |  |
| South Africa | Africa |  |
| South Sudan | Africa |  |
| Sudan | Africa |  |
| Tanzania | Africa | United Republic of Tanzania, Zanzibar |
| Togo | Africa |  |
| Tunisia | Africa |  |
| Uganda | Africa |  |
| Zambia | Africa |  |
| Zimbabwe | Africa | Rhodesia |
| Réunion | Africa | Reunion |
| Mayotte | Africa |  |
| Western Sahara | Africa |  |
| Saint Helena | Africa |  |
| Afghanistan | Middle East |  |
| Bahrain | Middle East |  |
| Iran | Middle East |  |
| Iraq | Middle East |  |
| Israel | Middle East |  |
| Jordan | Middle East |  |
| Kuwait | Middle East |  |
| Lebanon | Middle East |  |
| Oman | Middle East |  |
| Qatar | Middle East |  |
| Saudi Arabia | Middle East | KSA |
| Syria | Middle East | Syrian Arab Republic |
| Turkey | Middle East | Türkiye, Turkiye |
| UAE | Middle East | United Arab Emirates |
| Yemen | Middle East |  |
| Palestine | Middle East | State of Palestine, West Bank |
| Gaza | Middle East |  |
| Bangladesh | South Asia |  |
| Bhutan | South Asia |  |
| India | South Asia |  |
| Maldives | South Asia |  |
| Nepal | South Asia |  |
| Pakistan | South Asia |  |
| Sri Lanka | South Asia | Ceylon |
| China | East Asia | PRC |
| Japan | East Asia |  |
| Mongolia | East Asia |  |
| North Korea | East Asia | DPRK, Democratic People's Republic of Korea |
| Korea | East Asia | South Korea, Republic of Korea |
| Taiwan | East Asia |  |
| Hong Kong | East Asia |  |
| Macao | East Asia | Macau |
| Brunei | Southeast Asia |  |
| Cambodia | Southeast Asia | Kampuchea |
| Indonesia | Southeast Asia |  |
| Laos | Southeast Asia | Lao, Lao PDR |
| Malaysia | Southeast Asia |  |
| Myanmar | Southeast Asia | Burma |
| Philippines | Southeast Asia |  |
| Singapore | Southeast Asia |  |
| Thailand | Southeast Asia |  |
| Timor-Leste | Southeast Asia | East Timor, Timor |
| Vietnam | Southeast Asia | Viet Nam |
| Australia | Oceania |  |
| Fiji | Oceania |  |
| Kiribati | Oceania |  |
| Marshall Islands | Oceania |  |
| Micronesia | Oceania | Federated States of Micronesia |
| Nauru | Oceania |  |
| New Zealand | Oceania | Aotearoa |
| Palau | Oceania |  |
| Papua New Guinea | Oceania |  |
| Samoa | Oceania |  |
| Solomon Islands | Oceania |  |
| Tonga | Oceania |  |
| Tuvalu | Oceania |  |
| Vanuatu | Oceania |  |
| Guam | Oceania |  |
| Northern Mariana Islands | Oceania |  |
| American Samoa | Oceania |  |
| New Caledonia | Oceania |  |
| French Polynesia | Oceania | Tahiti |
| Wallis and Futuna | Oceania |  |
| Cook Islands | Oceania |  |
| Niue | Oceania |  |
| Tokelau | Oceania |  |

Tier-1 names that are constituent countries of the UK: England, Northern Ireland, Scotland, Wales (region UK).

## Tier 2: region names

| Region | Names |
|---|---|
| North America | North America |
| Latin America | Latin America, South America, Central America, Caribbean, Americas |
| UK | (none) |
| Europe | Europe, European, EU, EU/EEA, Balkans, Scandinavia, Nordic, Caucasus, Central Asia, Soviet Union, USSR, Yugoslavia, Czechoslovakia |
| Africa | Africa, Sahel |
| Middle East | Middle East, Eastern Mediterranean, Arabian Peninsula, Gulf states |
| South Asia | South Asia |
| East Asia | East Asia |
| Southeast Asia | Southeast Asia, South-East Asia, South East Asia, ASEAN |
| Oceania | Oceania, Pacific Islands |

## Tier 3: weak signals (sub-national places, agencies, adjectives)

| Region | Names |
|---|---|
| North America | America, California, Texas, New York, Washington, Florida, Ohio, Michigan, Minnesota, Arizona, Colorado, Oregon, Illinois, New England, Atlanta, Georgia Department of Public Health, CDC, FDA, USDA, HHS, NIH, BARDA, DARPA, OSTP, NIST, Midwest, Midwestern, Alabama, Alaska, Arkansas, Connecticut, Delaware, Hawaii, Idaho, Indiana, Iowa, Kansas, Kentucky, Louisiana, Maine, Maryland, Massachusetts, Mississippi, Missouri, Montana, Nebraska, Nevada, New Hampshire, New Jersey, New Mexico, North Carolina, North Dakota, Oklahoma, Pennsylvania, Rhode Island, South Carolina, South Dakota, Tennessee, Utah, Vermont, Virginia, West Virginia, Wisconsin, Wyoming, Alberta, British Columbia, Manitoba, New Brunswick, Newfoundland, Nova Scotia, Ontario, Quebec, Québec, Saskatchewan |
| Latin America | PAHO |
| UK | UKHSA, GOV.UK, Britain, British |
| Europe | ECDC |
| Africa | Africa CDC |
| Middle East | (none) |
| South Asia | Kerala, Telangana, Maharashtra, Karnataka, Tamil Nadu, Gujarat, Rajasthan, Uttar Pradesh, Bihar, West Bengal, Odisha, Assam, Andhra Pradesh, Madhya Pradesh, Haryana, Delhi, Mumbai, Kolkata |
| East Asia | Chinese |
| Southeast Asia | (none) |
| Oceania | New South Wales, Queensland, Western Australia, Northern Territory, Tasmania |

## Special readings

- **Ebola species names are not places.** Before matching, any of Zaire, Sudan, Bundibugyo or Reston followed by a space or hyphen and then "virus", "strain" or "species" (optionally with "Ebola" or "ebola" in between), and Zaire or Sudan directly after "Ebola " or "Ebola-", are blanked out.
- **Georgia.** "Georgia" is read as the US state (tier 3, North America) when the same text names any tier-1, tier-2 or tier-3 name of North America other than Georgia itself, or contains one of: "Georgia residents", "Georgia state", "Georgia governor", "Georgia county", "Georgia counties", "Georgia health department" (each also with "Georgia's"), "state of Georgia", "Georgians". Otherwise it is the country (tier 1, Europe).
- **The two Congos.** After matching, a bare "Congo" country is removed and replaced as follows (case insensitive): "Democratic Republic of Congo", "Democratic Republic of the Congo", "DR Congo", "DRCongo", "DRC" or "Congo-Kinshasa"/"Congo Kinshasa" give DR Congo; "Republic of Congo" or "Republic of the Congo" not preceded by "Democratic ", or "Congo-Brazzaville"/"Congo Brazzaville", give Republic of the Congo; a remaining bare word "Congo" gives DR Congo unless the Republic is named. Both countries are in Africa.
