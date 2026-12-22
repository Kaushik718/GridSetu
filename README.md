# GridSetu

AI decision layer for Odisha DISCOMs, built for the Odisha Energy Innovation Hackathon 2027.
One module per problem: **P1 Forecast** (feeder demand), **P3 LossLens** (AT&C loss and inspections),
**P6 Seva** (complaint triage). Team GridSetu: Kaushik (lead), Siddhart (ML engineer), IIT Bombay.

## Data rules (read first)

From the T&C (clause 8) and the NDA:
- Keep the data only on our own password-protected machines. **Never** put the data, or any extract or
  sample of it, in this repository (or its history), a public notebook or any AI tool.
- `.gitignore` already blocks data, models, `config.yaml` and `reports/`. Do not force-add them.
- Share outside the team only aggregate figures you would put on a slide: counts, shares, quantiles.
  No IDs, no rows. The check reports are built that way; read them before sharing anyway.
- Delete the data and anything trained on it when asked, by 31 Jan 2027 at the latest.

## For reviewers: install, run and reproduce

| | |
|---|---|
| Language | Python 3.10 or later (results produced with Python 3.14 on Windows; also tested on Linux) |
| Packages | `requirements.txt` (minimum versions); `requirements-lock.txt` (exact versions that produced the results) |
| GPU | none: everything runs on a laptop CPU |
| Memory | DuckDB capped at 4 GB (`--memory 4GB`); laptop details in `ENVIRONMENT.md` |
| Data | the challenge data is **not** in this repository (code only). Place the portal downloads under `data/S1`, `data/S3`, `data/S6` and copy `config.example.yaml` to `config.yaml` |

```bash
python -m venv .venv
.venv\Scripts\activate                     # Linux/macOS: source .venv/bin/activate
pip install -r requirements-lock.txt        # or requirements.txt for the latest compatible versions
copy config.example.yaml config.yaml        # Linux/macOS: cp
python -m pytest -q                         # 52 tests on synthetic data, no challenge data needed
python scripts/reproduce_results.py         # reproduces the results in the technical note (all three problems)
```

`reproduce_results.py` runs P1 (`run_p1.py --quick`), P3 (`run_p3.py`) and P6 (`run_p6.py`) in turn, about 10 to 30
minutes on a laptop, writes `reports/p1_results.md`, `p3_results.md`, `p6_results.md` (aggregate figures only) and the
Data Guide prediction files in `outputs/`, then prints the headline figures of the note for a line-by-line check.
Reruns repeat exactly on the same machine: LightGBM runs in deterministic mode, every query that feeds a model returns
rows in a fixed order, and aggregated features are rounded to 6 significant digits (DuckDB's parallel sums vary in the
last digits). `tests/test_reproducible.py` checks this on shuffled data; `scripts/compare_reports.py` compares two runs.

| Problem folder | Model code | Run alone | Method in detail |
|---|---|---|---|
| [`P1_Forecast/`](P1_Forecast) Energy demand forecasting | `src/gridsetu/p1_forecast` | `python P1_Forecast/run.py` | `docs/P1_technical_note.md` |
| [`P3_LossLens/`](P3_LossLens) AT&C loss and theft detection (main problem) | `src/gridsetu/p3_losslens` | `python P3_LossLens/run.py` | `docs/P3_technical_note.md` |
| [`P6_Seva/`](P6_Seva) Consumer grievance intelligence | `src/gridsetu/p6_seva` | `python P6_Seva/run.py` | `docs/P6_technical_note.md` |

The app: `python scripts/make_demo_data.py`, `python scripts/build_app_data.py`, `streamlit run app/gridsetu_app.py`
(details below).

## Publishing to the private GitHub repository (team)

Commit code only: never the challenge data, or any sample or extract of it, not even briefly. Create the repository on
github.com as **Private** first (no README, no .gitignore: this folder has both). Then, in this folder:

```bash
python scripts/freeze_environment.py        # once: writes requirements-lock.txt and ENVIRONMENT.md
git init                                    # skip if `git status` already works here
git add .
python scripts/check_repo_clean.py          # must print "OK: code only" before any commit
git commit -m "GridSetu Stage 2 submission: P1, P3, P6"
git branch -M main
git remote add origin https://github.com/<account>/gridsetu.git
git push -u origin main
git tag stage2-submission && git push origin stage2-submission
```

Run `check_repo_clean.py` again before every later commit. Keep the submitted version unchanged until at least
9 January 2027; commits after 23 December 2026 are not accepted. PanIIT asks for collaborator or view-only access
when it needs it: give it promptly then.

## Setup (Python 3.10+)

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp config.example.yaml config.yaml
```

Windows (PowerShell): if activation says "running scripts is disabled", run
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once and activate again. Use `copy` instead of `cp`.
Open each new PowerShell window in the repo folder (`cd "<path>"`, quotes needed if the path has spaces)
and activate before running anything. Python 3.11 or 3.12 is safest for LightGBM builds.

### Download the data

In the portal: **Downloads → dataset → Use this data → Get links → Python tab**, and copy only the
`MANIFEST = "https://..."` link. Then, for each dataset:

```bash
python scripts/download_dataset.py S1     # paste the S1 link when asked (input is hidden)
python scripts/download_dataset.py S3
python scripts/download_dataset.py S6
```

If pasting at the hidden prompt does not work (some Windows terminals), set the link in the window first;
`Read-Host` input is not saved in PowerShell's history, and closing the window wipes it:

```powershell
$env:GRIDSETU_MANIFEST_S1 = Read-Host "Paste the S1 link"
python scripts/download_dataset.py S1
```

Sizes: S1 about 382 MB, S3 3.8 MB, S6 9.7 MB. If it stops or the link expires (7 days), get new links and
run the same command again; it resumes. **The manifest link is a key to the data:** never commit it, never
put it in code, chats or shared documents, and keep it within the team (Data Guide section 2).

The files land in (the portal adds one `statement_N` folder; the checks find it automatically):

```
data/S1/statement_1/   train/ val/ test/ reference/ README.md DATA_DICTIONARY.md samples/
data/S3/statement_3/   train/ val/ test/ (each: enforcement_inspections, feeder_energy_monthly)
data/S6/statement_6/   train/ val/ test/ reference/
```

or point `datasets:` in `config.yaml` at wherever you saved them.

## Day-1 data checks

```bash
python scripts/run_day1_checks.py                 # all checks, about 2-10 minutes on a laptop
python scripts/run_day1_checks.py --only inventory p3_p1_join
python scripts/run_day1_checks.py --memory 6GB    # if the machine is short of RAM
```

Output: `reports/day1_checks.md` (and `.json`). What each section answers:

| Section | Question | Decides |
|---|---|---|
| 0 Inventory | Are all tables there, with the documented rows and dates? | Nothing is missing |
| 1 Join coverage | How many P3 feeders join P1 on the last 6 characters? | P3 target; whether P1 load shape is usable |
| 2 Meter match | Is P1's monthly kWh the same as P3's input energy? Does MF apply? | Data-quality flags; MF question |
| 3 Supply and gaps | How often are feeders at zero? Fixed off-hours? Missing September batch? | P1 supply-state model; horizon |
| 4 Festival and storm | Load on Puja, Diwali and Cyclone Montha days, Oct 2025 | P1 event features |
| 5a Billing | Billing lag, fixed billing share, efficiencies, AT&C, Rs per kWh | P3 grey-box form; P1 Rs/kWh margin |
| 5b Inspections | Class counts, repeat visits, assessment amounts, cases per year | P3 targets; Rs 5,000 and 43k assumptions |
| 6a Complaints | Volume by month, type mix, open share, resolution, breach rate | P6 shift handling; breach assumption |
| 6b Bursts | Share of complaints arriving in busy section-hours | P6 15% repeat assumption |
| 7 Geography | Do P6 circle/division codes match P1's? | Whether P6 can use P1 outages |
| 8 Baselines | Our reproduction of every official baseline on validation | Confirms we read the data right |

Read the report before sharing anything from it. It holds only the kind of aggregate figures
T&C 8.8 allows on slides, but you decide what leaves the team.

If section 8 lands near the published baselines (P1 ≈0.28, P3 ≈0.18 and ≈0.24, P6 ≈0.29 / 0.63 / 0),
the data is being read correctly.

**If a check fails with "Could not find column ..."**: the message lists the real column names.
Copy the right one into `columns:` in `config.yaml` and rerun. Section 0 always runs, so the
inventory shows what is there.

## P1 Forecast (month-ahead feeder load, October 2026)

```bash
python scripts/run_p1.py --quick          # first run: small training sample; catches errors fast
python scripts/run_p1.py                  # full run
python scripts/run_p1.py --memory 6GB     # if the laptop runs short of memory
```

- `reports/p1_results.md`: aggregates only (share this). Honest month-ahead validation: August forecast from 1 Aug,
  September from 1 Sep, models trained on origins Nov 2025-Jul 2026 only. Official baselines, profile baselines,
  the model, segments (horizon, peak hours, weekends, festivals, stale feeders), roll-ups, daily peaks, ranges.
- `outputs/<team>_S1_predictions.parquet`: Data Guide format, keys copied from the test file.
  `outputs/p1_test_forecast.parquet`: forecast with P10-P90 range, chance of supply and load when on (for the app).
  Both hold IDs: **never share or commit them**.
- Predicts on the `Int-kWh-I` scale (no multiplying factor), as the Data Guide asks. Uses the official Odisha holiday
  list (public data) and no weather, so nothing about October is known after 30 Sep.

## P3 LossLens (feeder loss, AT&C, inspections, hotspots)

```bash
python scripts/run_p3.py                  # about 4-8 minutes: validate, then write test files and loss-team lists
python scripts/run_p3.py --only feeders   # or --only inspections; add --no-test to skip the test files
```

- `reports/p3_results.md`: aggregates only (share this). Billed kWh, billed Rs, collected Rs and AT&C on the
  held-out validation feeders vs simple rules; billing vs collection loss; worst-feeder ranking quality;
  robustness (months missing, P1 missing); integrity flags; technical-loss range with its assumptions; recoverable
  gap; inspection type and amount; hotspot ranking checked forward in time; recovery per 100 inspections.
- `outputs/<team>_S3_feeders_predictions.csv`: billed kWh (scored) plus billed Rs, collected Rs and AT&C %
  (extra columns; the Data Guide says other columns are ignored). `outputs/<team>_S3_inspections_predictions.csv`.
- Loss-team files (local): `p3_feeder_ranking_test.csv` (held-out feeders, predicted), `p3_feeder_ranking_actual.csv`
  (feeders with real billing: the operating view), `p3_energy_audit.csv` + `p3_audit_rollup.csv` (monthly audit with
  circle and division views), `p3_area_ranking.csv` (evidence sheet per area), `p3_visit_plan.csv` (top sections
  grouped into one route per sub-division).
- Everything in `outputs/` holds IDs or masked area codes: **never share or commit it**.
- Every model part is kept only if it beats its simple rule on validation; otherwise the rule is used and the
  report says so.

How it works: see `src/gridsetu/p3_losslens/__init__.py`.

## P6 Seva (complaint type, office, resolution time, breach flags, incidents)

```bash
python scripts/run_p6.py --quick          # first run: smaller models; catches errors fast
python scripts/run_p6.py                  # full run (longer; see the runtime line in the report)
python scripts/run_p6.py --only type office     # parts: type office subtype resolution breach incidents
```

- `reports/p6_results.md`: aggregates only (share this). Validation is Dec-Jan, models trained on Apr-Nov;
  every multiplier and threshold is tuned on Oct-Nov, never on validation.
- `outputs/<team>_S6_predictions.csv`: Data Guide format (complaint_id, pred_complaint_type, pred_office,
  pred_resolution_hours). `outputs/p6_test_scored.parquet` and `p6_val_scored.parquet` feed the app.
  All three hold IDs: **never share or commit them**.
- The test-file label is chosen on validation (`--mode auto`, the default): the intake label (what an agent sees at
  registration) or the 30-minute re-triage label with intake Emergency flags kept, whichever scores the higher
  macro-F1. `--mode intake` or `--mode retriage` forces one.
- Reruns repeat: LightGBM runs in deterministic mode, and every query that feeds a model returns its rows in a fixed
  order (DuckDB's own order changes from run to run). Check with `scripts/compare_reports.py` (below).

**Breach flags need the response-time rules mapped to complaint types (once, on the laptop):**

```bash
python scripts/p6_rule_map.py     # writes local/p6_rules_read.csv and local/p6_rule_map.csv
```

Open both in Excel. Fill in hours the script could not read, correct the suggested rule where it is wrong,
write `yes` in `confirmed`, save as CSV, then `python scripts/run_p6.py --only breach`. Until then the report
shows a clearly labelled proxy (resolution over 7 days). `local/` holds rule text and label names from the
dataset: it is git-ignored; never upload it anywhere.

How it works: `src/gridsetu/p6_seva/` (see its `__init__.py`). Features use only what is known at intake or
from earlier complaints: channel, location, tariff, clock, day of month, burst counts against each section's
14-day norm, batch-entry signals, and each area's past type mix frozen at the end of the labelled period.

## Health check (after moving the folder or setting up a new laptop)

```bash
python scripts/check_setup.py   # packages, data folders, the four prediction files, reports; re-runs nothing
python scripts/compare_reports.py reports_run1 reports   # after a rerun: every figure IDENTICAL (timings skipped)
```

## The app (Streamlit)

```bash
python scripts/make_demo_data.py      # synthetic demo world in demo/ (about a minute; no challenge data)
python scripts/build_app_data.py      # aggregates of YOUR real outputs -> app_data/ (areas renamed, groups of 10+)
streamlit run app/gridsetu_app.py
```

What it shows, and where it comes from:

- **Overview, the charts and the KPIs**: real results, but only as aggregates (`app_data/`): metric scores, totals,
  daily and hourly series, shares, area roll-ups. Areas appear as "Circle 1", "Division 3", numbered by size, and any group
  under 10 is dropped. `build_app_data.py` refuses to write a table that holds an identifier column.
- **The one-feeder, one-route and one-complaint screens**: the synthetic demo world (`demo/`), labelled
  *Illustration on SYNTHETIC data* on screen. Use these for the video.
- `GRIDSETU_LOCAL_RECORDS=1` switches those screens to the real output files, for the team's own checks on the laptop.
  A red banner then says *REAL RECORDS: LOCAL ONLY*. **Never record, screenshot, share or demo that mode** (T&C 8.8).

`app_data/` and `demo/` are git-ignored. `app_data/` is still derived from the data: keep it on the laptop and delete it
with the rest by 31 Jan 2027 (T&C 8.9).

## Tests (no challenge data needed)

```bash
python -m pytest -q          # builds a synthetic dataset and runs every check on it
```

## Layout

```
config.example.yaml      paths and column names (copy to config.yaml, git-ignored)
scripts/download_dataset.py    resumable download from a manifest link (prompted, never stored)
scripts/run_day1_checks.py
scripts/run_p1.py              P1 month-ahead validation and the October test file
scripts/run_p3.py              P3 validation scores and test prediction files
scripts/run_p6.py              P6 validation scores, test prediction file, scored files for the app
scripts/p6_rule_map.py         P6 response-time rule map (local only; the team confirms it)
P1_Forecast/ P3_LossLens/ P6_Seva/   one folder per problem: README and run.py
scripts/reproduce_results.py   reproduces the results in the technical note (P1, P3, P6 in turn)
scripts/check_setup.py         health check: packages, data folders, prediction files, reports (no re-runs)
scripts/check_repo_clean.py    run before every commit: no data, extract or derived file in git (history too)
scripts/freeze_environment.py  records exact package versions and the laptop (requirements-lock.txt, ENVIRONMENT.md)
scripts/compare_reports.py     rerun check: compares two sets of reports figure by figure
scripts/make_demo_data.py      synthetic demo world for the app's workflow screens
scripts/build_app_data.py      real outputs -> aggregate tables for the app (IDs refused, small groups dropped)
app/gridsetu_app.py            Streamlit app: Overview, P1, P3, P6, Responsible AI
src/gridsetu/
  config.py data.py      config loading; DuckDB access with column auto-detection
  privacy.py             aggregate-only report writer (refuses IDs, suppresses small groups)
  metrics.py             WAPE, MAE, loss-MAE, AT&C, macro-F1, recall, pinball, coverage
  submission.py          prediction files in the exact Data Guide formats, validated before saving
  checks/                day-1 checks
  models.py              LightGBM / scikit-learn wrapper (same interface)
  p3_losslens/           balance, revenue (Rs, AT&C, ranking), integrity, inspections, areas (hotspots)
  p6_seva/               features, classify, incidents, rules, pipeline (run_p6.py, p6_rule_map.py)
  p1_forecast/           calendar.py (Odisha holidays), pipeline.py (profiles + correction model; run_p1.py)
tests/                   synthetic data generator and tests
AI_TOOLS.md THIRD_PARTY.md            declarations required by T&C 9.3 and 9.4
```

## Stage 2 submission

One submission in the applicant portal: a deck per problem (PDF), one technical note for all three problems
(`docs/GridSetu_technical_note.md` is its source), one merged demo video, and the link to this private, code-only repository.
