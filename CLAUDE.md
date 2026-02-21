# CLAUDE.md — Newsfeed / Stonks Project

This file documents the codebase for AI assistants working in this repository.

---

## Project Overview

**Newsfeed** (UI name: **Stonks**) is a Python-based financial data platform that:

1. Collects historical market data from multiple sources (Yahoo Finance, Stooq, World Bank)
2. Stores it locally as Parquet files for efficient querying
3. Exposes it through a Streamlit web dashboard

It is an early-stage, single-developer data project with a notebook-first workflow.

---

## Repository Layout

```
newsfeed/
├── CLAUDE.md                  # This file
├── README.md                  # Minimal notes; links to World Bank data source
├── requirements.txt           # Conda lock file (linux-64, Python 3.8.5)
├── fullrun.pipeline           # IBM Elyra / Kubeflow pipeline definition
├── .gitignore                 # Excludes data/ directories from version control
│
├── scripts/
│   └── app.py                 # Streamlit web application ("Stonks")
│
├── notebooks/
│   ├── CollectData.ipynb      # Main data ingestion and ETL notebook
│   └── Untitled.ipynb         # Exploratory analysis / charting notebook
│
└── data/                      # NOT committed to git (see .gitignore)
    ├── raw/
    │   ├── portfolio.csv      # User's personal portfolio (ticker list)
    │   └── data/daily/world/  # Raw Stooq TXT files by instrument category
    ├── processed/
    │   └── stooq/             # Parquet files, one per instrument + index file
    └── output/                # Ad-hoc output artifacts
```

The `data/` tree is excluded from git entirely. You must run the collection
notebook to populate it before the app or analysis notebooks will work.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.8.5 |
| Environment | Conda (linux-64 lock file) |
| Web app | Streamlit |
| Notebooks | JupyterLab 2.2.6 + Papermill |
| Data wrangling | pandas 1.1.3, numpy 1.19.1 |
| Visualization | Altair, Bokeh 2.2.1 |
| Market data | yfinance, pandas-datareader 0.9.0 |
| Macro data | World Bank API (pandas.wb) |
| Storage format | CSV (input), Parquet (processed), TXT (raw Stooq) |
| Parallel compute | Dask 2.30.0 / Distributed |
| Object storage | MinIO (S3-compatible), Google Cloud Storage |
| Pipeline | Kubeflow Pipelines (kfp 1.0.0) via Elyra 1.2.1 |
| Code quality | Black 20.8b1, Pylint 2.6.0, Flake8 3.8.4, Mypy |
| Testing | pytest, coverage, tox 3.20.0 |

---

## Development Environment

### Setup

```bash
# Create the conda environment from the lock file
conda create --name newsfeed --file requirements.txt

# Activate
conda activate newsfeed
```

The `requirements.txt` is a conda-format lock file (not a pip requirements
file). Do not pass it to `pip install -r`.

### Running the Streamlit App

```bash
streamlit run scripts/app.py
# Accessible at http://localhost:8501
```

The app reads `data/raw/portfolio.csv` on startup. The file must exist and
contain at minimum a `Ticker` column.

### Running Notebooks

```bash
# Interactive
jupyter lab notebooks/

# Headless / scripted (via Papermill)
papermill notebooks/CollectData.ipynb output_notebook.ipynb
```

---

## Data Pipeline

### 1. Raw Data Sources

| Source | Access Method | Data |
|---|---|---|
| Yahoo Finance | `yfinance` / `pandas_datareader` | OHLCV, fundamentals |
| Stooq | HTTP download of bulk ZIP | 3,000+ global instruments |
| World Bank | `pandas.wb` API | Macroeconomic indicators |

### 2. Stooq Bulk Download

`CollectData.ipynb` downloads `https://static.stooq.com/db/h/d_world_txt.zip`
and unpacks it under `data/raw/data/daily/world/`. Categories covered:

- `lme/` — London Metal Exchange futures
- `commodities/`
- `currencies/`
- `stocks/`
- `indices/`
- `bonds/`
- `cryptocurrencies/`
- `money_market/`

### 3. ETL to Parquet

The notebook converts tab-separated Stooq TXT files → Parquet and writes them
to `data/processed/stooq/`. A metadata index `data_dirs.parquet` lists all
~3,068 instruments with their paths.

### 4. Streamlit Dashboard

`scripts/app.py` loads `data/raw/portfolio.csv`, fetches live history via
yfinance for each ticker, and renders charts with Altair.

---

## Key Files in Detail

### `scripts/app.py`

- Streamlit page title: **Stonks**
- `alt.data_transformers.disable_max_rows()` — removes Altair's 5,000-row cap
- `st.beta_set_page_config(layout="wide")` — uses wide layout (Streamlit 0.x API)
- `loadPortfolio()` — iterates portfolio CSV, fetches yfinance data per ticker,
  concatenates into `stock_info` and `stock_history` DataFrames
- Sidebar "load" button triggers portfolio refresh; progress bar tracks tickers
- Layout uses `st.beta_columns` (deprecated Streamlit beta API — keep as-is
  unless upgrading Streamlit)

### `notebooks/CollectData.ipynb`

Primary data collection notebook. Run cells top-to-bottom to:
1. Download Stooq ZIP archive
2. Unpack into `data/raw/`
3. Build instrument index
4. Convert all TXT files to Parquet
5. Fetch World Bank indicators

### `notebooks/Untitled.ipynb`

Exploratory analysis. Loads Parquet files and renders Altair time-series charts.
Example queries include nickel futures. Not required for app functionality.

### `fullrun.pipeline`

IBM Elyra visual pipeline (JSON, v3.0 schema). Contains a single node executing
`test.py` inside `amancevice/pandas:1.1.1` Docker image. Not wired into any
automated CI — used for manual pipeline runs via JupyterLab Elyra extension.

---

## Code Conventions

- **Formatting**: Black (line-length default: 88). Run `black scripts/` before
  committing.
- **Linting**: Flake8 and Pylint. Run `flake8 scripts/` and
  `pylint scripts/` to check.
- **Type checking**: Mypy is available but not enforced by any CI gate.
- **No test suite exists yet** — pytest and tox are installed but no test files
  are present. If adding tests, place them in a `tests/` directory and follow
  standard pytest conventions.

---

## Git Workflow

- **Main branch**: `master`
- **Feature branches**: `claude/<description>-<id>` (e.g.,
  `claude/add-claude-documentation-lRzyH`)
- Commit messages are short and informal (see history). Prefer descriptive
  imperative messages for any new commits.
- The `data/` directory is intentionally excluded from git. Never commit raw or
  processed data files.

### Pushing

```bash
git push -u origin <branch-name>
```

---

## Common Gotchas

1. **`data/` must be populated locally** before running the app or analysis
   notebooks — it is not in the repo.

2. **Streamlit beta APIs**: `app.py` uses `st.beta_set_page_config` and
   `st.beta_columns`. These were promoted to stable in later Streamlit versions.
   Do not change them without also upgrading the Streamlit version in
   `requirements.txt`.

3. **`requirements.txt` is a conda lock file** (not pip). Installing with pip
   will fail. Use `conda create --name newsfeed --file requirements.txt`.

4. **Python 3.8.5**: The lock file pins this exact version. Use the conda
   environment; do not rely on the system Python.

5. **`yf.pdr_override()`** in `app.py` monkey-patches `pandas_datareader` to
   use yfinance as the backend. This must remain before any `pdr.get_data_yahoo`
   call.

6. **`loadPortfolio()` is called twice** in `app.py` (lines 52 and 55 — once
   inside the button handler, once unconditionally). This is a bug; be aware
   of it when modifying the app.

---

## What Does Not Exist Yet

- Automated tests
- CI/CD pipeline (GitHub Actions or equivalent)
- Proper error handling in `app.py` (missing CSV, bad tickers, network errors)
- Database backend (everything is flat files)
- Docker Compose for local development
- Environment variables / secrets management
