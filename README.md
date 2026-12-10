# Biothreat monitor: methods and results

This repository publishes the methods, settings and evaluation results of the Synthyra biothreat monitor. It does
not contain the implementation. The manuscript and its supplement, with the formal specification in Supplementary
Appendix S1, are written so that someone can rebuild the index, its uncertainty interval and every evaluation
without our code.

The monitor is defensive. It summarises public reporting and rules on outbreaks, laboratory incidents and
biosecurity policy. It holds no technical information on making, enhancing, acquiring or spreading a pathogen
or toxin.

## Contents

| Path | What it is |
|---|---|
| `paper/manuscript.md` | The manuscript: abstract, introduction, methods, results, discussion, declarations, references |
| `paper/supplement.md` | Supplementary Appendix S1 (formal specification) and Supplementary Tables S1 to S15 |
| `docs/source-registry.md`, `docs/spec/sources.md` | Supplementary Data 1: the sources and how each is read |
| `docs/spec/gazetteer.md` | Supplementary Data 2: the gazetteer |
| `docs/spec/keywords.md` | Supplementary Data 3: pathogen and topic dictionaries and classification patterns |
| `evals/prereg/E13-holdout.md` | Supplementary Data 4: the pre-registered hold-out, unchanged since registration |
| `assessment/*.toml` | Supplementary Data 5: the expert-judgement values, their ranges and rationale |
| `evals/results/`, `evals/numbers.json` | Supplementary Data 6: stored results with provenance, and the numbers the paper cites |
| `evals/claude_jobs/*.prompt.md` | Supplementary Data 7: the language-model prompts, verbatim except for local file paths |

## What a rebuild needs

The sources are public and listed in the registry. We do not redistribute the items we collected, so a rebuild
collects its own and will match our results in method, not to the decimal. The supplement lists what can and
cannot be reproduced exactly.

The pre-registration names files in our implementation. We left it unchanged because it is registered; those
paths refer to code that is not published.

The manuscript is a draft. Bracketed notes mark details the authors have still to add.

## Licence

MIT. See LICENSE.
