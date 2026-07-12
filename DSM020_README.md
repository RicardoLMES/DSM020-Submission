# DSM020 Midterm Project  
## Data Acquisition and Insight: Exploring Market Dynamics, Network Activity, and Sentiment of XRP

This repository contains the Jupyter Notebook and supporting data used for the DSM020 exploratory data analysis project. The analysis combines three related data sources:

1. **XRP market data** collected from the CoinGecko Demo API;
2. **XRP Ledger activity** collected from a public XRPL JSON-RPC endpoint; and
3. **XRP-related news coverage** discovered through Google News RSS and collected from accessible publisher pages.

The notebook is designed as an end-to-end acquisition and analysis pipeline. When run from the beginning, it creates the required folders, requests the source data, validates and transforms the results, calculates analytical features, performs sentiment analysis and hypothesis tests, generates visualisations, and saves the resulting datasets to the local `data/` directory.

Processed data from the completed notebook run is also included in the submission. This allows the submitted analysis and outputs to be inspected without requiring every live web request to be repeated.

---

## 1. Submission contents

The expected submission structure is:

```text
DSM020-submission/
│
├── DSM020_midterm_Apr26_Improved.ipynb
├── README.md
├── requirements.txt
├── .env.example
│
└── data/
    ├── raw/
    │   ├── coingecko/
    │   │   └── xrp_market_chart_365d.json
    │   │
    │   └── xrpl_event_window_20260206_20260207/
    │       └── ledger_<ledger_index>.json
    │
    ├── processed/
    │   ├── xrp_market_365d_clean.csv
    │   ├── xrpl_event_window_20260206_20260207_ledger_locator.csv
    │   ├── xrpl_event_window_transactions.csv
    │   ├── xrpl_event_window_ledger_features.csv
    │   ├── xrpl_event_window_daily_metrics.csv
    │   ├── xrp_event_level_summary.csv
    │   └── hypothesis_test_results.csv
    │
    ├── news_urls_resolved.csv
    ├── scraped_articles_bs.csv
    ├── scraped_articles_raw.csv
    ├── successful_scraped_articles.csv
    │
    └── investigations/
        └── articles_2026-02-06_to_2026-02-07.csv
```

The exact number of raw ledger files and news rows may differ on a new live run because the external sources can change over time.

---

## 2. Two ways to review the project

### 2.1 Full live reproduction

A full run collects the data again from CoinGecko, the XRP Ledger, Google News RSS, and accessible publisher websites. This is the strongest demonstration that the notebook performs its own data acquisition.

A full uncached run may take **approximately 45–90 minutes**. Runtime depends on internet speed, server response times, rate limits, redirects, inaccessible publisher pages, and request timeouts.

### 2.2 Processed-data review

The processed datasets used for the submitted analysis are included in the `data/` directory. They can be inspected directly, or loaded into Python so that later analytical and visualisation sections can be reviewed without repeating the entire live acquisition process.

This fallback is important because web content is not static. An article that was accessible during the submitted run may later be edited, moved, removed, protected by a paywall, blocked, or returned through a different redirect.

The included processed outputs represent the data used for the submitted notebook analysis. A future live run should be treated as a new collection attempt rather than a guarantee of byte-for-byte identical results.

---

## 3. Important security and API-key instructions

The CoinGecko market-data section requires a **CoinGecko Demo API key**.

Before submission:

- remove any notebook cell that writes a real key directly into `.env`;
- remove the real `.env` file from the submission;
- revoke or rotate any key that was previously displayed or embedded in the notebook;
- submit only `.env.example`, which contains a placeholder;
- never print the key in notebook output; and
- never commit `.env` to a public repository.

The submitted notebook should only read the key from the environment:

```python
load_dotenv()
API_KEY = os.getenv("COINGECKO_API_KEY")
```

Create a private `.env` file in the same directory as the notebook:

```text
COINGECKO_API_KEY=your_demo_api_key_here
```

A valid Demo API key must be added before the live CoinGecko cells are run. Without it, the notebook intentionally raises a clear `ValueError`.

A suitable `.gitignore` entry is:

```text
.env
.venv/
__pycache__/
.ipynb_checkpoints/
```

---

## 4. System requirements

The notebook was prepared for:

- **Python 3.13.x**
- **JupyterLab** or **Jupyter Notebook**
- a working internet connection for live collection;
- sufficient local storage for cached JSON and CSV files; and
- a valid CoinGecko Demo API key.

The complete Python dependency list is provided in `requirements.txt`.

The main third-party packages are:

- `pandas` and `numpy` for data preparation and feature engineering;
- `matplotlib` and `wordcloud` for visualisation;
- `requests` for API and web requests;
- `beautifulsoup4` and `lxml` for RSS/XML and HTML parsing;
- `python-dotenv` for private credential loading;
- `googlenewsdecoder` for resolving Google News wrapper URLs;
- `vaderSentiment` for sentiment scoring;
- `scipy` for formal statistical testing; and
- `tqdm` for progress indicators.

---

## 5. Environment setup

### 5.1 Windows PowerShell

```powershell
py -3.13 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
jupyter lab
```

Open `.env` in a text editor and replace the placeholder with a valid CoinGecko Demo API key.

If PowerShell blocks virtual-environment activation, the following command can be used for the current terminal session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### 5.2 macOS or Linux

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
jupyter lab
```

Open `.env` and replace the placeholder with a valid CoinGecko Demo API key.

---

## 6. Running the notebook

1. Keep the notebook, `requirements.txt`, `.env.example`, private `.env`, and `data/` directory inside the same project folder.
2. Activate the virtual environment.
3. Start JupyterLab:

   ```bash
   jupyter lab
   ```

4. Open `DSM020_midterm_Apr26_Improved.ipynb`.
5. Select the Python environment created above as the notebook kernel.
6. Confirm that the credential-check cell reports that `COINGECKO_API_KEY` was found.
7. Use **Run All Cells** for a full live reproduction.
8. Allow the network-collection cells to complete without interrupting the kernel.
9. Confirm that the final submission manifest reports the core output files as present.

The notebook uses relative paths, so it should be launched from the project directory rather than from an unrelated working directory.

A headless execution can also be attempted:

```bash
jupyter nbconvert \
  --to notebook \
  --execute DSM020_midterm_Apr26_Improved.ipynb \
  --output DSM020_midterm_Apr26_Improved_executed.ipynb \
  --ExecutePreprocessor.timeout=7200
```

The two-hour execution timeout allows for slow publisher responses and temporary rate limits.

---

## 7. Pipeline execution order

The notebook should be run in its existing top-to-bottom order because later sections depend on variables and files created earlier.

### Stage 1 — Shared setup

- imports the required libraries;
- creates `data/raw/` and `data/processed/`;
- loads the CoinGecko key from `.env`; and
- defines shared file and request helpers.

### Stage 2 — CoinGecko market-data collection

- validates the CoinGecko XRP asset identifier;
- requests 365 days of daily XRP data;
- saves the raw API response as JSON;
- converts the nested response into a tidy daily table;
- checks dates, missing values, duplicates, prices, market capitalisation, and volume; and
- calculates returns, moving averages, volatility, and volume-spike indicators.

### Stage 3 — Market-event identification

- calculates the 98th percentile of `volume_spike_ratio`;
- identifies the highest-volume event days;
- uses these dates to define news-search windows; and
- uses 6–7 February 2026 as the focused XRP Ledger event window.

### Stage 4 — XRP Ledger collection

- creates one sampling anchor every four hours;
- locates the validated ledger nearest to each target time;
- constructs a 25-ledger block around each anchor;
- deduplicates the requested ledger indices;
- requests expanded transaction data;
- caches each ledger response as a JSON file;
- flattens transactions into a row-level table; and
- creates ledger-level and sampled daily metrics.

The submitted run used **12 sampling anchors**, requested **300 unique ledgers**, and retained **288 ledgers inside the exact event window**, representing **32,002 transaction rows**.

### Stage 5 — News discovery

For every high-volume event day, the notebook creates a window extending two days before and two days after the event. It searches six topics:

- `XRP`
- `Ripple XRP`
- `XRP SEC`
- `Ripple SEC`
- `crypto regulation XRP`
- `US crypto policy XRP`

Google News RSS is used for discovery only. The submitted run collected **468 deduplicated candidate RSS links**.

### Stage 6 — URL resolution

Google News RSS usually returns a Google wrapper URL rather than the publisher URL. Each wrapper is decoded individually and recorded alongside:

- the original Google News link;
- the resolved publisher link;
- the publisher domain;
- the resolution status; and
- a Boolean usability check.

This creates an auditable path from search result to scrape target.

### Stage 7 — Article scraping

Each usable publisher URL is requested separately. The scraper:

- follows normal HTTP redirects;
- records the final URL and status;
- extracts a page title;
- checks several metadata formats for a publication date;
- removes scripts, navigation, headers, footers, and sidebars;
- joins meaningful paragraph text;
- calculates a word count; and
- retains pages with at least 50 extracted words as successful scrapes.

Failed and successful attempts are both retained in the raw audit output. Only successful pages are used for sentiment analysis.

### Stage 8 — Sentiment analysis

The notebook combines the RSS title, page title, and extracted article body. It then applies VADER with a small exploratory crypto/finance lexicon adjustment.

Each article receives:

- negative, neutral, and positive proportional scores;
- a compound score from `-1` to `+1`;
- a Positive, Neutral, or Negative label; and
- a timing label indicating whether it appeared before, during, or after the associated market event.

### Stage 9 — Integrated feature engineering

The notebook combines:

- market-event indicators;
- sampled XRP Ledger activity; and
- article sentiment summaries.

The resulting event-level table supports cross-source interpretation.

### Stage 10 — Statistical analysis and visualisation

The notebook performs:

- a Mann–Whitney U test comparing absolute returns on high-volume and non-event days;
- a Spearman rank correlation between volume spikes and absolute returns; and
- a chi-square test of article timing against sentiment category.

It also creates market, ledger, scraping-quality, publication-timing, publisher-concentration, sentiment, and word-frequency visualisations.

---

## 8. Why a full run can take up to 90 minutes

The long runtime is mainly a consequence of responsible, sequential network collection rather than computationally expensive numerical analysis.

| Stage | Why it takes time | Indicative uncached duration |
|---|---|---:|
| CoinGecko | API authentication, network transfer, possible rate-limit retries, and raw JSON writing | 1–5 minutes |
| XRPL anchor location | Each of 12 target times is mapped to a ledger through repeated JSON-RPC metadata calls and a binary search | 2–10 minutes |
| Expanded XRPL collection | Up to 300 ledgers are requested individually, each with expanded transaction content, written to JSON, and separated by a deliberate delay | 5–20 minutes |
| Google News RSS discovery | Multiple event windows are searched across six topics, with a pause between searches | 1–3 minutes |
| Google News URL decoding | The submitted run decoded 468 wrapper links individually. The decoder uses an interval and the notebook also pauses after each result | 15–30 minutes |
| Publisher-page scraping | Up to 468 publisher pages are requested one by one, with a one-second pause after every request | 15–45+ minutes |
| Sentiment, aggregation, tests, and charts | Local processing of successful articles and creation of final outputs | 2–10 minutes |

### Specific causes of delay

**API pagination and repeated requests:**  
Although the CoinGecko request itself is compact, the XRP Ledger and news workflows require many separate network operations. The ledger API returns data by ledger index, while Google News produces one wrapper URL per result.

**XRPL ledger traversal:**  
XRPL ledgers are indexed numerically rather than requested directly by calendar date. The notebook therefore estimates the relevant index and performs a binary search to locate the ledger nearest each target timestamp.

**Expanded ledger payloads:**  
The notebook requests transaction details with `transactions=True` and `expand=True`. These responses are larger than ledger metadata calls and are written individually to disk.

**Deliberate request delays:**  
The notebook pauses between requests to reduce request bursts:

- `0.20` seconds between uncached expanded XRPL requests;
- `1` second between Google News searches;
- a decoder interval plus a further `1` second between URL-resolution attempts; and
- `1` second between publisher-page requests.

These delays make the process slower but more responsible and less likely to overload public services.

**Redirect resolution:**  
A Google News result cannot normally be scraped directly. Each link must first be decoded into a publisher URL, and the publisher request may then redirect again before reaching the final page.

**Inaccessible publisher pages:**  
Some publishers return `403`, `404`, `429`, or other HTTP errors. Other pages may time out, require JavaScript, contain insufficient paragraph text, or provide consent/paywall pages rather than the article.

**Retries and timeouts:**  
The CoinGecko and XRPL helpers use retry logic with increasing delays for transient errors. Article requests allow up to 20 seconds before timing out. A small number of slow pages can therefore add several minutes.

**Article-by-article extraction:**  
Every successful page is parsed separately. Publication metadata is checked across multiple HTML and JSON-LD patterns before paragraph text is cleaned and counted.

The 45–90 minute estimate is therefore not a guaranteed duration. A cached rerun can be substantially faster, while a run affected by multiple timeouts or rate limits may take longer.

---

## 9. Caching, checkpoints, and restarting

### CoinGecko

The raw market response is saved to:

```text
data/raw/coingecko/xrp_market_chart_365d.json
```

The current live acquisition cell still requests CoinGecko when run. To review existing results without another request, use the included CSV or load the saved JSON manually.

### XRP Ledger

XRPL collection is checkpointed:

- the date-to-ledger lookup is cached in  
  `data/processed/xrpl_event_window_20260206_20260207_ledger_locator.csv`;
- every expanded ledger is cached as  
  `data/raw/xrpl_event_window_20260206_20260207/ledger_<ledger_index>.json`.

When these files already exist, the notebook loads them instead of requesting the same ledgers again.

### News collection

The principal checkpoints are:

```text
data/news_urls_resolved.csv
data/scraped_articles_raw.csv
data/successful_scraped_articles.csv
```

A normal top-to-bottom run performs the live news workflow again. For a processed-data review, skip the live news acquisition cells and load the supplied CSV outputs.

### Minimal processed-data loading example

```python
from pathlib import Path
import pandas as pd

xrp_market_df = pd.read_csv(
    "data/processed/xrp_market_365d_clean.csv",
    parse_dates=["date"]
)

xrpl_event_tx_clean = pd.read_csv(
    "data/processed/xrpl_event_window_transactions.csv",
    parse_dates=["close_time"]
)

ledger_event_features = pd.read_csv(
    "data/processed/xrpl_event_window_ledger_features.csv",
    parse_dates=["close_time"]
)

xrpl_event_daily_metrics = pd.read_csv(
    "data/processed/xrpl_event_window_daily_metrics.csv",
    parse_dates=["ledger_date"]
)

articles_df = pd.read_csv("data/scraped_articles_raw.csv")
successful_articles_df = pd.read_csv("data/successful_scraped_articles.csv")
sentiment_articles_df = successful_articles_df.copy()

xrp_event_level_summary = pd.read_csv(
    "data/processed/xrp_event_level_summary.csv",
    parse_dates=["event_day"]
)

hypothesis_results_df = pd.read_csv(
    "data/processed/hypothesis_test_results.csv"
)
```

`xrp_market_365d_clean.csv` contains the validated source fields. The market feature-engineering cells must be rerun after loading it if later charts require rolling returns, moving averages, volatility, or `volume_spike_ratio`.

---

## 10. Expected data outputs and data dictionary

## 10.1 Raw CoinGecko response

**File:** `data/raw/coingecko/xrp_market_chart_365d.json`  
**Level:** nested API response  
**Use:** preserves the source response before cleaning.

| Element | Description | Use in analysis |
|---|---|---|
| `prices` | Timestamp and XRP price pairs returned by CoinGecko | Converted into `date` and `price_usd` |
| `market_caps` | Timestamp and market-capitalisation pairs | Converted into `market_cap_usd` |
| `total_volumes` | Timestamp and 24-hour trading-volume pairs | Converted into `volume_usd` and used for volume-spike detection |

---

## 10.2 Clean XRP market dataset

**File:** `data/processed/xrp_market_365d_clean.csv`  
**Level:** one row per UTC calendar date  
**Use:** validated base market table.

| Column | Description | Use in analysis |
|---|---|---|
| `date` | UTC calendar date | Time axis and merge key |
| `price_usd` | Aggregated daily XRP price in US dollars | Price trends, returns, and moving averages |
| `market_cap_usd` | Daily XRP market capitalisation in US dollars | Market-size context |
| `volume_usd` | Daily reported trading volume in US dollars | Liquidity analysis and event detection |

### Engineered market fields created in memory

These fields are added to `xrp_market_df` after the clean CSV is saved and are also carried into the integrated event-level output where applicable.

| Column | Description | Use in analysis |
|---|---|---|
| `daily_return` | Percentage change in price from the previous day | Measures daily price movement |
| `rolling_7d_return` | Percentage price change over seven days | Identifies short-term directional movement |
| `rolling_7d_price` | Seven-day rolling mean price | Smooths short-term noise |
| `rolling_30d_price` | Thirty-day rolling mean price | Shows the medium-term price trend |
| `rolling_7d_volatility` | Seven-day rolling standard deviation of daily returns | Measures short-term instability |
| `rolling_30d_volatility` | Thirty-day rolling standard deviation of daily returns | Measures broader volatility conditions |
| `volume_7d_avg` | Seven-day rolling mean trading volume | Establishes a recent volume baseline |
| `volume_spike_ratio` | Current volume divided by the seven-day mean | Selects unusually active event days |
| `absolute_daily_return` | Absolute value of `daily_return`, created for hypothesis testing | Compares movement magnitude regardless of direction |
| `is_high_volume_event` | Whether the date meets the 98th-percentile volume-spike rule | Separates event and non-event days |

---

## 10.3 XRPL ledger locator

**File:** `data/processed/xrpl_event_window_20260206_20260207_ledger_locator.csv`  
**Level:** one row per four-hour sampling anchor  
**Use:** maps calendar timestamps to validated ledger indices.

| Column | Description | Use in analysis |
|---|---|---|
| `target_datetime` | Requested UTC sampling timestamp | Defines the intended observation point |
| `ledger_index` | Located XRPL ledger number | Used to build the surrounding ledger block |
| `close_time` | Actual UTC close time of the located ledger | Confirms temporal alignment |
| `absolute_delta_seconds` | Absolute difference between target and close time | Measures locator accuracy |

---

## 10.4 Raw XRPL ledger JSON

**Files:** `data/raw/xrpl_event_window_20260206_20260207/ledger_<ledger_index>.json`  
**Level:** one JSON response per requested ledger  
**Use:** cached source records for auditability and reruns.

Important nested elements include ledger identifiers, validation status, close time, and the expanded transaction list. These files are flattened into the transaction-level CSV.

---

## 10.5 XRPL transaction-level dataset

**File:** `data/processed/xrpl_event_window_transactions.csv`  
**Level:** one row per transaction in the sampled ledgers  
**Use:** detailed ledger activity analysis.

| Column | Description | Use in analysis |
|---|---|---|
| `ledger_index` | Numeric identifier of the ledger containing the transaction | Groups transactions by ledger |
| `ledger_hash` | Cryptographic ledger identifier | Audit and integrity reference |
| `validated` | Whether the API reports the ledger as validated | Data-quality check |
| `close_time` | UTC ledger close timestamp | Filters the exact event window |
| `tx_hash` | Unique transaction hash | Duplicate detection and transaction reference |
| `transaction_type` | XRPL transaction category | Transaction-mix analysis |
| `account` | Originating XRPL account | Sender diversity |
| `destination` | Destination account where applicable | Destination diversity |
| `fee_drops` | Transaction fee in drops | Raw fee measurement |
| `sequence` | Account transaction sequence number | Transaction-order metadata |
| `signing_pub_key` | Signing public-key value supplied by the transaction | Transaction metadata |
| `fee_xrp` | `fee_drops / 1,000,000` | Human-readable fee analysis |

---

## 10.6 XRPL ledger-level features

**File:** `data/processed/xrpl_event_window_ledger_features.csv`  
**Level:** one row per sampled ledger  
**Use:** compares activity and fees across ledgers.

| Column | Description | Use in analysis |
|---|---|---|
| `ledger_index` | Ledger number | Unique ledger key |
| `close_time` | UTC close timestamp | Orders the ledger series |
| `tx_count` | Number of transactions in the ledger | Activity level |
| `unique_senders` | Count of distinct originating accounts | Participation breadth |
| `unique_destinations` | Count of distinct destination accounts | Destination diversity |
| `avg_fee_xrp` | Mean transaction fee in XRP | Average fee pressure |
| `median_fee_xrp` | Median transaction fee in XRP | Typical fee less affected by outliers |
| `max_fee_xrp` | Maximum transaction fee in XRP | Identifies fee outliers |
| `<TransactionType>` | Dynamically generated count column for each transaction type present | Compares the transaction mix |
| `tx_count_rolling_10` | Ten-ledger rolling mean transaction count | Smooths short-term activity |
| `avg_fee_rolling_10` | Ten-ledger rolling mean of average fees | Smooths fee variation |
| `ledger_date` | Calendar date derived from `close_time` | Daily aggregation key |

---

## 10.7 Sampled daily XRPL metrics

**File:** `data/processed/xrpl_event_window_daily_metrics.csv`  
**Level:** one row per event-window date  
**Use:** daily merge with market and news data.

| Column | Description | Use in analysis |
|---|---|---|
| `ledger_date` | UTC calendar date | Merge key |
| `sampled_ledgers_observed` | Number of sampled ledgers retained for the date | Coverage indicator |
| `sampled_transactions` | Total transactions across sampled ledgers | Sampled daily activity |
| `avg_transactions_per_ledger` | Mean transaction count per sampled ledger | Normalised activity measure |
| `avg_unique_senders` | Mean distinct sender count per sampled ledger | Account-participation indicator |
| `avg_unique_destinations` | Mean distinct destination count per sampled ledger | Destination-participation indicator |
| `avg_fee_xrp` | Mean of ledger-level average fees | Daily fee indicator |
| `median_fee_xrp` | Median of ledger-level median fees | Typical daily fee indicator |
| `max_fee_xrp` | Maximum observed transaction fee | Daily fee outlier indicator |

These are **sampled daily metrics**, not a complete census of every XRPL ledger in the two-day window.

---

## 10.8 Resolved news URL audit table

**File:** `data/news_urls_resolved.csv`  
**Level:** one row per deduplicated Google News result  
**Use:** transparent link-discovery and resolution audit.

| Column | Description | Use in analysis |
|---|---|---|
| `query` | Search topic that returned the result | Search-coverage audit |
| `title_from_rss` | Article title in Google News RSS | Article identification and sentiment input |
| `google_news_url` | Original Google News wrapper URL | Traceability |
| `source_from_rss` | Publisher name reported by RSS | Source-level summaries |
| `published_from_rss` | Publication timestamp reported by RSS | Fallback article date |
| `rss_url` | Google News RSS search URL | Search audit |
| `event_date` | High-volume market date associated with the search | Links news to a market event |
| `window_start` | Start of the event search window | Search-boundary audit |
| `window_end` | End of the event search window | Search-boundary audit |
| `usable_url` | Decoded publisher URL | Scrape target |
| `usable_domain` | Domain extracted from `usable_url` | Publisher analysis |
| `url_resolve_status` | Outcome of the decoding attempt | Resolution-quality audit |
| `is_usable_article_url` | Whether the resolved URL is a non-Google HTTP/HTTPS page | Controls entry to scraping |

---

## 10.9 Raw article-scrape audit

**Files:**  
`data/scraped_articles_bs.csv` — early intermediate output  
`data/scraped_articles_raw.csv` — final raw audit output

**Level:** one row per unique scrape-ready publisher URL  
**Use:** retains successes and failures rather than silently discarding inaccessible pages.

The raw table contains the resolved-news fields plus:

| Column | Description | Use in analysis |
|---|---|---|
| `scraped_url` | Publisher URL passed to the scraper | Request audit |
| `final_url` | URL after redirects | Identifies the page actually returned |
| `domain` | Domain of the final URL | Publisher concentration analysis |
| `scrape_status` | `success`, `too_little_text`, HTTP error, unusable URL, or exception summary | Scrape-quality assessment |
| `title_from_page` | HTML page title | Article identification and sentiment input |
| `published_from_page` | Publication date extracted from page metadata | Preferred publication date |
| `article_text` | Joined paragraph text extracted from the page | Main qualitative and sentiment input |
| `article_word_count` | Number of words in extracted text | Minimum-text validation and quality summary |
| `published_from_rss_dt` | Parsed RSS timestamp | Date processing |
| `published_from_page_dt` | Parsed page timestamp | Date processing |
| `published_datetime` | Page timestamp where available, otherwise RSS timestamp | Selected article timestamp |
| `published_day` | Calendar date derived from `published_datetime` | Event-timing classification |
| `event_day` | Calendar date derived from the associated market event | Event-timing comparison |
| `event_timing` | `Prior`, `Current`, `After`, or `Unknown` | Initial timing category |

---

## 10.10 Successful articles with sentiment

**File:** `data/successful_scraped_articles.csv`  
**Level:** one row per successfully scraped article  
**Use:** principal news-analysis dataset.

This file contains all relevant resolved-link, page, article-text, publication, and event fields from the raw scrape output. It also contains:

| Column | Description | Use in analysis |
|---|---|---|
| `original_publication_datetime` | Selected publication timestamp converted to UTC | Chronological sorting |
| `original_publication_date` | Calendar date of the selected publication timestamp | Date-based charts and filtering |
| `article_timing` | Standardised `Before`, `During`, `After`, or `Unknown` label | Timing comparisons |
| `article_timing_sort` | Numeric sort order for timing labels | Consistent table ordering |
| `sentiment_text_word_count` | Word count of the combined sentiment input | Scoring-input validation |
| `negative_score` | VADER negative proportion | Sentiment composition |
| `neutral_score` | VADER neutral proportion | Sentiment composition |
| `positive_score` | VADER positive proportion | Sentiment composition |
| `compound_sentiment` | Normalised overall score from `-1` to `+1` | Main continuous sentiment measure |
| `sentiment_label` | Positive if `>= 0.05`, Negative if `<= -0.05`, otherwise Neutral | Categorical comparisons |
| `sentiment_method` | Records whether adjusted VADER or the local fallback was used | Method audit |

Only rows with `scrape_status == "success"` are included. In the submitted run, **376 successfully scraped articles** were used in the formal sentiment-timing test.

---

## 10.11 Investigation dataset

**File:** `data/investigations/articles_2026-02-06_to_2026-02-07.csv`  
**Level:** one row per successful article published in the selected investigation period  
**Use:** close reading and qualitative review of the key XRP shock window.

This output contains the successful-article and sentiment fields, filtered to 6–7 February 2026. It also adds:

| Column | Description | Use in analysis |
|---|---|---|
| `article_preview` | Cleaned text preview truncated to the configured display length | Rapid article inspection before full reading |

The investigation helper can also filter by domain, timing group, or sentiment category.

---

## 10.12 Integrated event-level summary

**File:** `data/processed/xrp_event_level_summary.csv`  
**Level:** one row per high-volume market event day  
**Use:** connects market, sampled-ledger, and news evidence.

### Market fields

| Column | Description |
|---|---|
| `event_day` | High-volume market-event date |
| `price_usd` | XRP price |
| `market_cap_usd` | XRP market capitalisation |
| `volume_usd` | Trading volume |
| `daily_return` | One-day return |
| `rolling_7d_return` | Seven-day return |
| `rolling_7d_volatility` | Seven-day return volatility |
| `rolling_30d_volatility` | Thirty-day return volatility |
| `volume_7d_avg` | Seven-day mean volume |
| `volume_spike_ratio` | Volume relative to the seven-day mean |
| `rolling_7d_price` | Seven-day mean price |
| `rolling_30d_price` | Thirty-day mean price |

### Ledger fields

| Column | Description |
|---|---|
| `sampled_ledgers_observed` | Number of sampled ledgers for the event date |
| `sampled_transactions` | Total sampled transactions |
| `avg_transactions_per_ledger` | Mean transactions per sampled ledger |
| `avg_unique_senders` | Mean unique senders |
| `avg_unique_destinations` | Mean unique destinations |
| `avg_fee_xrp` | Mean fee measure |
| `median_fee_xrp` | Median fee measure |
| `max_fee_xrp` | Maximum observed fee |

Ledger fields are blank for high-volume dates outside the focused 6–7 February 2026 XRPL collection window.

### News and sentiment fields

| Column | Description |
|---|---|
| `article_count` | Number of successful articles associated with the event day |
| `avg_compound_sentiment` | Mean article compound sentiment |
| `positive_articles` | Count of Positive articles |
| `neutral_articles` | Count of Neutral articles |
| `negative_articles` | Count of Negative articles |
| `distinct_publishers` | Number of unique publisher domains |

---

## 10.13 Hypothesis-test results

**File:** `data/processed/hypothesis_test_results.csv`  
**Level:** one row per formal hypothesis  
**Use:** compact statistical-results table.

| Column | Description | Use in analysis |
|---|---|---|
| `hypothesis` | Hypothesis identifier: H1, H2, or H3 | Links the result to the research question |
| `test` | Statistical test used | Method reporting |
| `sample_used` | Human-readable sample-size description | Context for interpretation |
| `test_statistic` | Calculated statistic | Formal test result |
| `p_value` | Probability value under the null hypothesis | Significance assessment |
| `decision_at_5_percent` | Reject or do not reject the null at `alpha = 0.05` | Decision summary |
| `interpretation` | Plain-language purpose of the test | Connects statistics to the analysis |

---

## 11. Ethical collection approach

The acquisition pipeline was designed to collect only the information required for the analysis while reducing unnecessary load on external services.

The notebook:

- restricts news discovery to defined five-day windows around selected market events;
- limits each RSS search to a maximum of 20 results;
- deduplicates Google News links and publisher URLs before later requests;
- inserts deliberate delays between RSS, decoder, XRPL, and publisher requests;
- uses a relatively small XRPL sample rather than downloading every ledger in the period;
- caches raw XRPL responses to avoid repeating the same requests;
- uses public endpoints and publicly reachable article pages;
- does not log in to publisher websites;
- does not bypass authentication, paywalls, consent systems, or technical access controls;
- records failed and inaccessible pages rather than attempting to circumvent the restriction;
- retains article content and metadata only for the stated academic analysis; and
- targets no personal data.

A browser-style user-agent string is supplied for compatibility with ordinary web servers. It is not used to evade authentication or access controls.

Anyone rerunning the notebook remains responsible for checking and complying with the applicable website terms, access rules, and institutional research guidance at the time of collection.

---

## 12. Reproducibility limitations

The code, parameters, output paths, and transformations are reproducible, but the live web environment is not fully deterministic.

### CoinGecko

- The requested 365-day window is relative to the date of execution.
- Historical values may be corrected by the provider.
- API response rules or rate limits may change.
- A different run date will produce a different rolling one-year period.

### XRP Ledger

- Public endpoints can be temporarily unavailable or rate-limited.
- The project samples ledger blocks around four-hour anchors; it does not download every ledger in the event window.
- Metrics must therefore be interpreted as sampled activity rather than complete daily network totals.

### Google News

- Search rankings and available results can change.
- Wrapper-link formats can change.
- The same query may return a different set or order of articles.
- Results can be added or removed after publication.

### Publisher websites

- Articles may be edited, removed, relocated, redirected, or placed behind access controls.
- HTML structure and publication-date metadata can change.
- JavaScript-rendered pages may return little usable text to a basic HTML scraper.
- A previously successful article can later fail, and a previously blocked article can later become accessible.

### Sentiment analysis

- VADER is rule-based and cannot fully understand financial context, sarcasm, mixed narratives, or the difference between a negative market event and a positive long-term outlook.
- The custom crypto/finance weights are exploratory rather than an authoritative financial lexicon.
- Sentiment outputs support interpretation but do not establish causality.

For these reasons, the included processed data should be used to reproduce the submitted findings, while a full live run should be used to demonstrate the acquisition method.

---

## 13. Troubleshooting

### `Missing COINGECKO_API_KEY`

Cause: `.env` is missing, incorrectly named, in the wrong folder, or still contains the placeholder.

Check:

```python
from dotenv import load_dotenv
import os

load_dotenv()
print(bool(os.getenv("COINGECKO_API_KEY")))
```

The output should be `True`. Do not print the key itself.

### CoinGecko `401` or `403`

- confirm that a Demo API key was created;
- confirm that the key is copied without quotation marks or trailing spaces;
- confirm that the request uses the `x-cg-demo-api-key` header; and
- rotate the key if it was exposed.

### CoinGecko `404`

Confirm that the asset ID remains:

```python
coin_id = "ripple"
```

The visible ticker is XRP, but the CoinGecko coin ID used by the endpoint is `ripple`.

### CoinGecko or XRPL `429`

The service is rate-limiting requests. The notebook already waits and retries. Repeatedly restarting the same cell can create more requests and extend the rate limit.

### XRPL SSL or connection errors

- check the internet connection;
- retry later if the public endpoint is unavailable;
- preserve any existing cached ledger JSON files; and
- restart from the failed ledger because already downloaded files will be reused.

### Ledger location or API-format error

A public endpoint may change response shape or API-version support. Inspect the returned `result` object and confirm that it contains `ledger_index`, ledger close-time information, and a validated ledger response.

### Google News decoding failure

The wrapper-link format may have changed or the decoder may be temporarily unable to resolve the URL. The failure is retained in `url_resolve_status`. It should not be replaced with an invented publisher URL.

### HTTP `403`, `404`, or `429` from a publisher

This is an expected limitation of web collection:

- `403` usually means access is denied;
- `404` means the page is unavailable;
- `429` means requests are being rate-limited.

Do not bypass the restriction. Retain the failed status in the raw audit dataset.

### `too_little_text`

The page returned fewer than 50 extracted words. Common causes include:

- JavaScript-rendered content;
- cookie or consent pages;
- video-only pages;
- non-standard HTML;
- paywalls; or
- a page that is not the article itself.

The row remains in the raw audit output but is excluded from sentiment analysis.

### Request timeout

A publisher request can take up to 20 seconds before failing. A few slow pages can materially increase total runtime. The failure is recorded and the loop continues.

### Incomplete run or interrupted kernel

Use the saved checkpoints:

- XRPL locator CSV;
- cached raw ledger JSON files;
- resolved news URL CSV;
- raw scrape CSV; and
- successful article CSV.

Do not delete valid cached files before retrying unless they are known to be corrupted.

### Different row counts from the submitted run

This is expected when live sources change. Use the processed data included in the submission to inspect the exact submitted analysis, and document any differences found during a new collection.

---

## 14. Final verification checklist

Before packaging the submission, confirm that:

- [ ] `DSM020_midterm_Apr26_Improved.ipynb` opens correctly;
- [ ] the notebook uses relative paths;
- [ ] `requirements.txt` is included;
- [ ] `.env.example` is included;
- [ ] the private `.env` file is not included;
- [ ] no real API key appears in code, output, markdown, or metadata;
- [ ] any previously exposed CoinGecko key has been revoked or rotated;
- [ ] the processed datasets used by the submitted analysis are included;
- [ ] the final notebook outputs are visible;
- [ ] the core output manifest reports the required files as present;
- [ ] failed scrape attempts remain documented in the raw audit data;
- [ ] the submission archive respects the coursework size and file requirements; and
- [ ] the notebook can be followed in the documented execution order.

---

## 15. Project scope

This project is an exploratory academic analysis. It is not financial advice, does not attempt to predict XRP prices, and does not claim that news sentiment or sampled ledger activity causes market movement. The purpose is to demonstrate transparent data acquisition, preparation, integration, visualisation, and interpretation across multiple data sources.
