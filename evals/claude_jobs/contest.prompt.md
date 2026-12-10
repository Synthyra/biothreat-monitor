# Forecasting contest answers

Model: claude-opus-5-5, run as a Claude Code subagent on 2026-12-09. Prompt verbatim:

```
You are one entrant in a small forecasting contest for a defensive biosecurity monitor. Answer as a careful, calibrated forecaster. Read only; write one JSON file. You may use your own background knowledge; do not fetch anything.

Input: claude_jobs/contest_in.json. It gives the date the forecasts are made ("made", 2026-12-09), when they resolve ("resolves", 90 days later), and for each of 9 diseases the WHO Disease Outbreak News reports on it over the past year with the countries each named.

For each disease answer two questions, both about WHO Disease Outbreak News (the series at who.int/emergencies/disease-outbreak-news) between the made date (exclusive) and the resolve date (inclusive):
1. continue: Will WHO publish at least one more Disease Outbreak News report on this disease?
2. spread: Will a Disease Outbreak News report on this disease name a country that no Disease Outbreak News report on this disease named in the 365 days before the made date?

Base rates from 2008–2026 for diseases WHO reported on in the prior 90 days: continue happened 54% of the time, spread 35%. Use these as a starting point and adjust per disease using the history given and what you know about each disease's current situation and seasonality.

Give probabilities strictly between 0.02 and 0.98, and one short reason each (no technical detail about pathogens beyond epidemiology).

Write claude_jobs/contest_out.json as {"model": "claude-contest-v1", "made": "...", "resolves": "...", "forecasts": [{"pathogen", "continue", "spread", "reason"}]}. Reply with one line listing pathogen: continue/spread.
```
