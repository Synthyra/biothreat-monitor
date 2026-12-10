# Classify state BWC claims

Model: claude-opus-5-5, run as a Claude Code subagent on 2026-12-09. Prompt verbatim:

```
You are classifying public statements for a defensive biosecurity monitor that tracks allegations about biological weapons as a policy signal. Read only; write one JSON file and nothing else. Do not fetch anything: work only from the text given.

Input: claude_jobs/claims_in.json — 105 posts from Russian state Telegram channels (defence ministry, foreign ministry, spokesperson, UN mission, embassies), found by keyword search for biolabs and biological weapons. Fields: id, url, date, channel, text (Russian or English, truncated).

For each post decide:
- is_allegation: true if the post alleges or repeats an allegation that some state or organisation runs biological-weapons activity, illegal biological military research, or violates the Biological Weapons Convention; false otherwise (e.g. routine diplomacy, Russia's own BWC proposals, unrelated mention).
- kind: one of "allegation", "bwc_diplomacy" (proposals, meetings, statements on strengthening the convention without accusing anyone), "denial_or_rebuttal", "other".
- accused: the state(s) or organisation(s) accused, as a short list (e.g. ["United States", "Ukraine"]); [] if none.
- theme: one of "biolabs_ukraine", "us_military_biological_activity", "biolabs_other_countries", "bwc_compliance", "covid_origin", "other".
- summary_en: one neutral English sentence describing what is claimed, attributed ("The foreign ministry alleges ..."). No technical detail of any kind about pathogens, methods or facilities beyond the country named. Never restate any claimed method.
- confidence: 0 to 1, how sure you are about is_allegation given the truncated text.

These are claims, not facts: never phrase anything as true. Do not add verification judgments.

Write claude_jobs/claims_out.json as a JSON list of {"id","is_allegation","kind","accused","theme","summary_en","confidence"}. Reply with one line: counts by kind.
```
