# AI tools used (T&C clause 9.4)

| Tool | What it was used for |
|---|---|
| Claude (Anthropic) | Concept review, pitch-deck drafting, code (this repo's structure, data checks, metrics, submission writers, the P1, P3 and P6 models and runners, the Streamlit app, tests on synthetic data), Stage 2 decks, technical notes and video scripts, and documentation. |

Rules we followed:
- Claude worked without the dataset. The code was written blind and run by the team on our own machines.
- Otherwise only aggregate figures that could appear on a slide (counts, shares, quantiles; no IDs or rows)
  were shared with it.
- The team reviewed, ran and is responsible for everything submitted.

Two mistakes, declared here for completeness:

| Date | What happened | What was done |
|---|---|---|
| 17 December 2026 | A download link for the Problem 1 data was pasted into the Claude chat | The link was not opened |
| 20 December 2026 | Two small local files made from the Problem 6 response-time rules (`p6_rule_map.csv`, `p6_rules_read.csv`) were uploaded to the Claude chat | They were not opened or used, and no result depends on them |

Update this file if other tools are used.
