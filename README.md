# Biothreat monitor: methods and results

This repository publishes the methods, settings and evaluation results of the Synthyra biothreat monitor. It does
not contain the implementation. METHODOLOGY.md, with its formal specification in Appendix A, is written so that
someone can rebuild the index, its uncertainty interval and every evaluation without our code.

The monitor is defensive. It summarises public reporting and rules on outbreaks, laboratory incidents and
biosecurity policy. It holds no technical information on making, enhancing, acquiring or spreading a pathogen
or toxin.

## Contents

| Path | What it is |
|---|---|
| `METHODOLOGY.md` | The methods: target, data, definitions, aggregation, uncertainty, validation, limitations. Appendix A is the formal specification. |
| `EVALS.md` | The evaluations, each with its measure, 95% interval and sample size |
| `docs/source-registry.md` | Every source, its class and when we first collected from it |
| `docs/spec/` | The long lists the specification refers to: sources, keyword patterns, gazetteer |
| `assessment/*.toml` | The judgment inputs and their ranges, as used for the published reading |
| `evals/results/` | Stored results of every evaluation, with provenance |
| `evals/numbers.json` | The numbers the documents cite, generated from the stored results |
| `evals/prereg/E13-holdout.md` | The pre-registered hold-out, unchanged since registration |
| `evals/claude_jobs/*.prompt.md` | The prompts of the four language-model jobs, verbatim except for local file paths |

## What a rebuild needs

The sources are public and listed in the registry. We do not redistribute the items we collected, so a rebuild
collects its own and will match our results in method, not to the decimal. METHODOLOGY.md section 11 lists what
can and cannot be reproduced exactly.

The pre-registration names files in our implementation. We left it unchanged because it is registered; those
paths refer to code that is not published.

## Licence

MIT. See LICENSE.
