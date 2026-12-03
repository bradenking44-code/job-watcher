# Job Watcher

A daily job-market tracker for finance students looking for finance and accounting jobs in the Tulsa, Oklahoma and Northwest Arkansas job markets. It collects public applicant-tracking-system feeds, rebuilds a posting history, reports daily changes, and publishes a small site with GitHub Pages.

**Published site:** [bradenking44-code.github.io/job-watcher](https://bradenking44-code.github.io/job-watcher/)

[![Tests](https://github.com/bradenking44-code/job-watcher/actions/workflows/tests.yml/badge.svg)](https://github.com/bradenking44-code/job-watcher/actions/workflows/tests.yml)

## Target roles and locations

The active watchlist covers 25 public JSON job-board feeds across 24 employers. It includes employers whose own finance teams hire locally, banks with local finance and banking roles, Cherokee Nation Businesses’ corporate and enterprise career boards, and five additional public JSON feeds from Zeeco, Casino Cash Trac, Tenstreet, Kepler Group, and Wachter. The additions broaden coverage in Tulsa and Northwest Arkansas and diversify the collectors beyond Workday. BOK Financial is excluded from the live watchlist because its feed is not supported by the JSON collector; previously collected postings remain in the archived history. Historical raw snapshots and successful run dates remain in place when sources are added.

The title rule is intentionally broad and flags roles with finance, financial, FP&A, accounting, accounts payable or receivable, treasury, tax, audit, controller, credit, underwriting, investment, portfolio, wealth, banking, loan, budget, billing, payroll, or revenue-accounting language. It is a title-based screen, so flagged postings should be reviewed before applying.

Target markets:

- **Tulsa area:** Tulsa, Broken Arrow, Owasso, Jenks, Bixby, Sand Springs, Sapulpa, Catoosa, Claremore, and Bartlesville as an outer-area extension.
- **Northwest Arkansas:** Bentonville, Fayetteville, Springdale, Tontitown, Rogers, Lowell, Siloam Springs, Bella Vista, Centerton, Cave Springs, and nearby communities.

The pipeline keeps every listing returned by each active board, as the assignment requires, and marks whether its location matches either target market. Browse opens with Tulsa and Northwest Arkansas selected, with a separate preview for other or unclassified locations so regional roles stay prominent while broader openings remain visible. Its market filter can show either region, every location, or postings outside the target markets. Remote roles are local only when the posting says candidates may work remotely from Oklahoma or Arkansas.

## Employer watchlist

The source registry contains the public endpoint and career-site URL for each active board. Workday, Oracle Candidate Experience, Greenhouse, Lever, and Arvest's Infor CloudSuite endpoints return JSON. Greenhouse and Lever provide public GET endpoints for published job data. BOK Financial's public SuccessFactors feed returns RSS/XML and is not collected by the JSON-only pipeline; its original snapshots remain under `data/archive/raw/`, and its historical postings are rebuilt to `data/archive/history.csv`. The retired University of Arkansas board's snapshots and postings are also preserved separately in the archive. The required `data/history.csv` contains active-source rows with only open or removed statuses. Arvest's anonymous access flow does not require an account; the collector follows its cookie-backed assertion and paginates the JSON results. Cherokee Nation Businesses and ONE Gas use Oracle Candidate Experience; Cherokee Nation Businesses has separate corporate and enterprise career sites. Job counts change, so the pipeline paginates and records the result of each run. Workday page and location-detail requests are serialized to reduce request bursts. HTTP 429 responses honor `Retry-After` when supplied, or use a longer backoff before retrying. A source still returns an error when the server asks for a delay longer than five minutes, so a later scheduled run can retry it without keeping the workflow waiting. Workday boards can change while offset pages are being read; after a repeat scan, the collector keeps the distinct union when it meets the latest reported total and records a warning, instead of failing the whole board for a small count drift.

| Market | Employer | Applicant tracking system | Local coverage |
| --- | --- | --- | --- |
| Tulsa | [ONEOK](https://oneok.wd1.myworkdayjobs.com/en-US/ONEOK) | Workday JSON | Tulsa |
| Tulsa | [Williams](https://williams.wd5.myworkdayjobs.com/en-US/External) | Workday JSON | Tulsa |
| Tulsa | [Helmerich & Payne](https://hpinc.wd5.myworkdayjobs.com/en-US/HPINC) | Workday JSON | Tulsa |
| Tulsa | [AAON](https://aaon.wd108.myworkdayjobs.com/en-US/AAON) | Workday JSON | Tulsa |
| Tulsa | [TD Williamson](https://tdwilliamson.wd1.myworkdayjobs.com/en-US/TDWCareers) | Workday JSON | Tulsa |
| Tulsa and Northwest Arkansas | [Simmons Bank](https://simmonsbank.wd5.myworkdayjobs.com/en-US/SimmonsCareers) | Workday JSON | Tulsa and regional Arkansas openings |
| Tulsa | [Airgas](https://airliquidehr.wd3.myworkdayjobs.com/en-US/AirgasExternalCareer) | Workday JSON | Tulsa-area openings |
| Tulsa outer area | [ConocoPhillips](https://conocophillips.wd1.myworkdayjobs.com/en-US/External) | Workday JSON | Bartlesville |
| Tulsa | [UMB Bank](https://umb.wd1.myworkdayjobs.com/en-US/UMBExternal) | Workday JSON | Tulsa-area openings |
| Tulsa | [Regent Bank](https://job-boards.greenhouse.io/regentbank) | Greenhouse Job Board API JSON | Tulsa banking, credit, loan, and finance roles |
| Tulsa | [Zeeco](https://jobs.lever.co/zeeco) | Lever Postings API JSON | Tulsa accounting and tax roles |
| Tulsa | [Casino Cash Trac](https://jobs.lever.co/casino-cash-trac) | Lever Postings API JSON | Tulsa accounting, audit, and financial systems roles |
| Tulsa and Northwest Arkansas | [Tenstreet](https://job-boards.greenhouse.io/tenstreet) | Greenhouse Job Board API JSON | Tulsa and Bentonville openings |
| Northwest Arkansas | [Kepler Group](https://job-boards.greenhouse.io/keplergroup) | Greenhouse Job Board API JSON | Bentonville retail analytics and business openings |
| Northwest Arkansas | [Wachter](https://jobs.lever.co/wachter) | Lever Postings API JSON | Lowell, Bentonville, Springdale, and Fayetteville openings |
| Tulsa and Northwest Arkansas | [Arvest Bank](https://www.arvest.com/careers) | Infor CloudSuite JSON | Oklahoma and Northwest Arkansas openings |
| Northwest Arkansas | [Walmart](https://walmart.wd504.myworkdayjobs.com/en-US/WalmartExternal) | Workday JSON | Bentonville and nearby offices |
| Northwest Arkansas | [Tyson Foods](https://tysonfoods.wd5.myworkdayjobs.com/en-US/TSN1) | Workday JSON | Springdale and nearby offices |
| Northwest Arkansas | [J.B. Hunt](https://jbhunt.wd501.myworkdayjobs.com/en-US/Careers) | Workday JSON | Lowell and nearby offices |
| Tulsa | [Saint Francis Health System](https://saintfrancis.wd115.myworkdayjobs.com/en-US/External) | Workday JSON | Tulsa and northeastern Oklahoma |
| Northwest Arkansas | [George's Inc.](https://georgesinc.wd5.myworkdayjobs.com/en-US/JoinGeorges) | Workday JSON | Springdale |
| Tulsa | [Ingredion](https://ingredion.wd1.myworkdayjobs.com/en-US/IngredionCareers) | Workday JSON | Tulsa-area openings |
| Tulsa | [ONE Gas](https://ibedqy.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/ONEGas-Careers/jobs) | Oracle Candidate Experience JSON | Tulsa |
| Tulsa and northeastern Oklahoma | [Cherokee Nation Businesses — corporate careers](https://ejvp.fa.us2.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/jobs) | Oracle Candidate Experience JSON | Tulsa, Owasso, Tahlequah |
| Tulsa and northeastern Oklahoma | [Cherokee Nation Businesses — enterprise careers](https://ejvp.fa.us2.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_4001/jobs) | Oracle Candidate Experience JSON | Catoosa, Claremore, Tahlequah, and other business locations |

The job boards can also return jobs outside the target cities. Raw snapshots preserve each successful board response, and the canonical history keeps every posting with its complete location field. The `in_market` and `market` columns identify postings with a target-market location, including a Tulsa or Northwest Arkansas city within a multi-location listing. The site opens on the two target markets while still allowing every collected posting to be browsed. This rule applies across every source, rather than assuming every job from a listed employer is local.

BOK Financial is no longer shown in the live watchlist or collected. Its historical records are labeled **Archived source** because its public feed is RSS/XML and is not supported by the JSON-only pipeline.

## Data and rebuild command

The daily collector saves each successful active-source response in a compressed JSON snapshot under `data/raw/<Central date>/<source>.json.gz`. Snapshots retain the board's full response, and the published `data/history.csv` contains every posting returned by active JSON sources, including out-of-market roles and postings outside the finance title rule. The `in_market` and `market` columns support the site's Tulsa and Northwest Arkansas focus without dropping postings from the canonical history. A failed fetch writes no new snapshot; if an earlier attempt for that Central date succeeded, its snapshot remains until replaced by a later success. The history build only uses successful active-source snapshots, so a failed source does not mark its postings removed. Retired-source snapshots stay under `data/archive/raw/` and rebuild separately to `data/archive/history.csv`; they do not change the required open/removed history or open-job counts. A dated GitHub issue is opened every day, including days with no changes; it lists every new and removed posting with a link, and any reopened listings are shown in their own section. Large daily reports continue in issue comments so no postings are truncated; reruns update the date's issue and its report comments, and the next day's run closes it. Reopened postings keep their original `first_seen` date and are not counted in `new_today`.

Run the collector manually:

```bash
python -m job_watcher.pipeline
```

Rebuild the history from the saved raw files without making network requests:

```bash
python -m job_watcher.pipeline --build-only
```

The GitHub Actions workflow checks at 12:17, 18:17, and 23:17 UTC (6:17 a.m., 12:17 p.m., and 5:17 p.m. Central Standard Time; one hour later during daylight time). It retries the collection until all active boards succeed for the Central calendar date, then skips later checks. Each successful run commits raw snapshots, history, status, and the daily change report, then dispatches the Pages workflow to publish the updated data. Run timestamps remain UTC; snapshot dates use the Central calendar date, history rows are sorted by `posting_id`, and a date counts once even if the workflow is retried.

## Development

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
pytest
```

## Repository files

| Path | Purpose |
| --- | --- |
| `.gitignore` | Excludes local environments, caches, and build output. |
| `.github/workflows/daily-pipeline.yml` | Daily collection, daily issue creation/update, previous-issue close, data commit, and Pages deployment dispatch. |
| `.github/workflows/pages.yml` | Builds and publishes the static site with GitHub Pages when dispatched or when site/data/config files change. |
| `.github/workflows/tests.yml` | Runs pytest on pushes and pull requests. |
| `pyproject.toml` | Python project metadata and pytest configuration. |
| `README.md` | Project setup, target role and market, and operating instructions. |
| `SUBMISSION.txt` | Four-line course submission with the student name, ID, repository, and live site. |
| `config/sources.json` | Active employer endpoints, retired source IDs, target markets, and title terms. |
| `src/job_watcher/__init__.py` | Marks the Python package. |
| `src/job_watcher/sources.py` | Anonymous Workday, Greenhouse, Lever, Oracle, and Infor JSON source adapters and field conversion. |
| `src/job_watcher/history.py` | Title/location matching, local-market filtering, and deterministic history rebuild from raw snapshots. |
| `src/job_watcher/pipeline.py` | Daily collection, raw snapshot saving, status, change report, and history build. |
| `tests/test_sources.py` | Adapter conversion, pagination, posting dates, and source registry checks. |
| `tests/test_history.py` | Title rule and first-seen, last-seen, removal, reappearance, and reproducibility checks. |
| `tests/test_pipeline.py` | Source failure handling, required status fields, and same-day rerun replacement. |
| `data/raw/` | Compressed JSON snapshots for successful active-source responses, organized by Central date. |
| `data/archive/raw/` | Original compressed snapshots for retired sources, including BOK Financial and the University of Arkansas. |
| `data/history.csv` | Canonical history of all postings returned by active JSON sources, with finance-role and target-market flags. |
| `data/archive/history.csv` | Retired-source postings, separate from the required open/removed history. |
| `data/status.json` | Latest run summary and per-source results. |
| `data/daily_changes.md` | The current dated report used for the daily GitHub issue body and continuation comments. |
| `data/raw/.gitkeep`, `site/.gitkeep`, `tests/.gitkeep`, `src/job_watcher/.gitkeep`, `.github/workflows/.gitkeep` | Keep required folders visible in Git when they contain no generated files. |
| `site/index.html` | Today page with run counts, latest changes, source status, and employer links. |
| `site/browse.html` | Searchable job list with role, employer, location, age, and status filters plus saved stars. |
| `site/market.html` | Local market summary and six history-based charts. |
| `site/assets/app.js` | Browser-side data loading, filters, shortlist storage, and report calculations; archived postings load separately from canonical history. |
| `site/assets/site.css` | Shared site colors, fonts, layout, and responsive styles. |
| `site/sw.js` | Cache-first fallback for offline pages and last-loaded data. |
| `site/manifest.webmanifest` | Installable web-app metadata. |
| `site/icon.svg` | App icon used by the site and installable web app. |
| `site/icon.svg` | App and site icon. |

## Project requirements

- Fetch active employer feeds anonymously as JSON, without parsing job-board HTML. Retired-source snapshots and historical postings remain archived separately from active history; BOK Financial is not collected because its feed is RSS/XML.
- Save successful responses, continue after a source failure, and record every board's success, count, and error in the status file.
- Keep every posting returned by active sources and rebuild all posting rows and dates deterministically from raw data, including first-seen, last-seen, and removed dates.
- Run daily with GitHub Actions, create/update a dated issue each day, close the previous day's issue, and commit raw, history, status, and change-report files.
- Publish Today, Browse, and Markets pages with the required filters, a local-first Browse view, saved shortlist, six history charts based on all tracked postings, web-app manifest, and service worker.
- Run pytest on each push and pull request; the badge above links to the workflow.
- The course rubric also requires at least seven distinct run dates by the due date. That condition depends on elapsed days and cannot be supplied by a code change.

## Data fields

`data/history.csv` is sorted by `posting_id`. The assignment's required fields are listed below; `in_market` and `market` are additional regional fields used to keep the Tulsa and Northwest Arkansas view focused while retaining every posting.

| Field | Meaning |
| --- | --- |
| `posting_id` | Unique key combining the source ID and the employer board's posting ID. |
| `source` | Applicant tracking system used by the posting's source. |
| `source_id` | Posting ID assigned by that employer's board. |
| `employer` | Employer name. |
| `title` | Posting title. |
| `location` | Full location value returned by the source. |
| `department` | Department when provided by the source; otherwise empty. |
| `posted_date` | Board's posting date when available; otherwise empty. |
| `url` | Direct job posting or application URL. |
| `in_role` | `true` when the title matches the finance and accounting title rule. |
| `in_market` | `true` when the location matches Tulsa or Northwest Arkansas. |
| `market` | Matching market IDs (`tulsa_ok`, `northwest_ar`), separated by semicolons if both match. |
| `first_run` | `true` when the posting appeared in the source's first successful snapshot. |
| `first_seen` | First Central date this source listed the posting. |
| `last_seen` | Most recent Central date this source listed the posting. |
| `status` | `open` or `removed`. |
| `removed_date` | Central date the posting was absent from a successful source snapshot; empty while open. |

`data/status.json` records `run_time` (UTC), `first_run_date`, `days_with_success` (distinct Central dates with at least one successful source), `open`, `new_today`, `removed_today`, and one `sources` entry per active board. Each source entry includes `name`, `ok`, and `count`, plus diagnostic fields. `new_today` excludes first-run baseline postings and reopened listings; reopened postings are reported separately in the daily issue.
