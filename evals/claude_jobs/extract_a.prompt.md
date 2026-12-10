# Extract counts from bulletins A

Model: claude-opus-5-5, run as a Claude Code subagent on 2026-12-09. Prompt verbatim:

```
You are extracting headline case and death counts from public health bulletins for a defensive biosecurity monitor. Read only; you write one JSON file and nothing else.

Input: claude_jobs/extract_in_a.json — a list of official outbreak reports (WHO Disease Outbreak News, national health agencies). Each has id, url, source, published, title, pathogen.

For each entry, fetch the URL (WebFetch) and record the headline epidemiological numbers the page states for the outbreak named in the title:
- country (as named), pathogen (use the given tag), as_of (the date the figures refer to, YYYY-MM-DD, else the published date),
- confirmed, probable, suspected cases, deaths (integers or null when the page doesn't state them; cumulative figures for the outbreak, not per-week, unless only weekly figures are given — then set "period": "week"),
- period: "cumulative" or "week",
- status: "ok", "no_numbers" (page has no counts), or "unreachable".
If a page covers several countries, emit one record per country with numbers.

Hard rules:
- Numbers and dates only. Do not copy any other text. No quotes, no names of individuals, no ages, occupations or other personal details.
- Defensive only: never record anything about how a pathogen is made, enhanced, acquired or spread (no protocols, sequences, methods). Counts are all we want.
- Do not guess. If a figure is ambiguous, leave it null.
- Pause about a second between fetches. If a page fails, mark unreachable and move on.

Write the result to claude_jobs/extract_out_a.json as a JSON list of objects: {"id","url","country","pathogen","as_of","confirmed","probable","suspected","deaths","period","status"}. Then reply with one line: how many entries, how many with numbers, how many unreachable.
```
