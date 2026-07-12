# DSM020 Replication Instructions

## 1. Purpose

These instructions reproduce the analysis in:

`DSM020_midterm_Apr26_improved.ipynb`

The notebook collects and analyses three XRP-related data streams:

1. Daily XRP market data from the CoinGecko Demo API.
2. Sampled XRP Ledger activity from a public XRPL JSON-RPC endpoint.
3. Google News RSS results and accessible publisher pages for article text and sentiment analysis.

Run every command from the project root: the folder containing the notebook,
`requirements.txt`, `.env.example`, and the `data/` directory.

## 2. Required software and access

- Python 3.13.x is recommended. The inspected notebook records Python 3.13.11.
- An internet connection is required for the live acquisition sections.
- A free CoinGecko Demo API key is required.
- No private XRPL or Google News credentials are required.

The notebook uses relative paths and creates missing data folders automatically.

## 3. Important notebook corrections before execution

### 3.1 Remove the hard-coded credential cell

The uploaded notebook contains an early cell that writes a CoinGecko API key directly
to `.env` with `env_path.write_text(...)`.

Delete or disable that entire cell before submission and before running the notebook.
The later `.env.example` and `load_dotenv()` cells already provide the correct secure
credential workflow.

Because the credential has appeared in the notebook, revoke or rotate that CoinGecko
key. Never include the real `.env` file in the submitted archive.

### 3.2 Add the missing standard-library import

Add the following line to the main import cell:

```python
import textwrap
```

The reusable `read_article()` helper calls `textwrap.fill()`. `textwrap` is part of
Python's standard library and therefore does not belong in `requirements.txt`.

## 4. Expected project structure

```text
SRN/
├── DSM020_midterm_Apr26_improved.ipynb
├── requirements.txt
├── REPRODUCIBILITY.md
├── .env.example
├── .env                         # private; do not submit
└── data/
    ├── raw/
    ├── processed/
    └── investigations/
```

The notebook also writes several news CSV files directly inside `data/`.

## 5. Create an isolated Python environment

### Windows PowerShell

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

### macOS or Linux

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
cp .env.example .env
```

Open `.env` in a text editor and replace the placeholder:

```text
COINGECKO_API_KEY=your_real_demo_key
```

Do not add quotation marks around the key.

## 6. Run the complete analysis

Start JupyterLab:

```bash
python -m jupyter lab
```

Then:

1. Open `DSM020_midterm_Apr26_improved.ipynb`.
2. Select the Python kernel belonging to `.venv`.
3. Choose **Kernel → Restart Kernel and Run All Cells**.
4. Allow the notebook to complete in its existing top-to-bottom order.
5. Confirm that no cell ends with an uncaught traceback.

Do not run the notebook from inside `data/` or another subfolder. Its relative paths
assume that the current working directory is the project root.

### Optional command-line execution check

After applying the two notebook corrections in Section 3, the notebook can also be
executed non-interactively:

```bash
jupyter nbconvert   --to notebook   --execute DSM020_midterm_Apr26_improved.ipynb   --output DSM020_midterm_Apr26_executed.ipynb   --ExecutePreprocessor.timeout=-1
```

On Windows PowerShell, enter the command on one line or replace each trailing `\`
with PowerShell's backtick continuation character.

## 7. What the notebook does

The required execution order is already encoded in the notebook:

1. **Environment and directories**  
   Loads `COINGECKO_API_KEY` and creates relative `data/raw`,
   `data/processed`, and supporting folders.

2. **CoinGecko acquisition and market preparation**  
   Downloads the rolling 365-day XRP market chart, validates it, creates
   returns, rolling volatility, rolling averages, and volume-spike features.

3. **Market-event selection**  
   Identifies the top 2% of volume-spike days and uses them to construct event
   windows.

4. **XRPL acquisition**  
   Locates ledgers around 6–7 February 2026, downloads sampled validated
   ledgers, caches their JSON responses, and derives transaction and fee
   metrics.

5. **News acquisition**  
   Queries Google News RSS, decodes Google wrapper URLs, scrapes accessible
   publisher pages, records unsuccessful attempts, and keeps success-only
   articles for analysis.

6. **Sentiment and text analysis**  
   Applies VADER with the notebook's finance/crypto lexicon adjustment,
   produces sentiment labels, creates visual summaries, and generates a word
   cloud.

7. **Integrated analysis and hypothesis tests**  
   Joins event-level features and performs the Mann–Whitney U, Spearman rank,
   and chi-square tests.

8. **Investigation output and manifest**  
   Saves the selected 6–7 February 2026 article investigation and displays the
   final output manifest.

## 8. Expected generated files

A successful full run should create or update these principal outputs:

```text
data/raw/coingecko/xrp_market_chart_365d.json
data/processed/xrp_market_365d_clean.csv

data/raw/xrpl_event_window_20260206_20260207/ledger_*.json
data/processed/xrpl_event_window_20260206_20260207_ledger_locator.csv
data/processed/xrpl_event_window_transactions.csv
data/processed/xrpl_event_window_ledger_features.csv
data/processed/xrpl_event_window_daily_metrics.csv

data/news_urls_resolved.csv
data/scraped_articles_raw.csv
data/successful_scraped_articles.csv

data/processed/xrp_event_level_summary.csv
data/processed/hypothesis_test_results.csv
data/investigations/articles_2026-02-06_to_2026-02-07.csv
```

The notebook may also create `data/scraped_articles_bs.csv` as an intermediate or
legacy-compatible scrape output.

## 9. Verification checklist

Before packaging the submission, verify all of the following:

- The notebook runs from a restarted kernel without uncaught errors.
- The final submission manifest reports `True` for each core output.
- `data/processed/xrp_market_365d_clean.csv` is non-empty and contains the
  February 2026 event dates.
- XRPL outputs contain sampled ledger and transaction records.
- `data/scraped_articles_raw.csv` retains both successful and unsuccessful scrape
  attempts for auditability.
- `data/successful_scraped_articles.csv` contains sentiment fields such as
  `compound_sentiment` and `sentiment_label`.
- The two statistical output files exist in `data/processed/`.
- All notebook paths remain relative.
- The complete submitted `data/` sample is below the coursework's 10 MB limit.
- `.env`, `.venv`, notebook checkpoints, and unrelated temporary files are not
  included in the submitted archive.

## 10. Reproducibility limitations

This is a live web-data pipeline. A later run may not produce byte-for-byte identical
outputs because:

- CoinGecko's `days=365` request is a rolling window.
- Market values can be corrected by the provider.
- Public XRPL endpoints can rate-limit or temporarily fail.
- Google News results and URL formats can change.
- Publisher pages can change, block automated requests, introduce paywalls, or remove
  articles.

These differences do not prevent procedural reproducibility. The code, parameters,
relative paths, validation logic, raw audit outputs, retry handling, and sampling rules
remain explicit. Keep a small submitted data sample so the results used in the written
analysis can still be inspected if a live source changes.

Do not remove the notebook's request delays or attempt to bypass paywalls, consent
controls, robots restrictions, or publisher access controls.
