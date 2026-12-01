# SeedRank - Automated Keyword Research Pipeline

A Python pipeline that takes one seed keyword, collects related keywords from Google, Bing and YouTube autosuggest plus Gemini, scores them with a heuristic, clusters them, and saves the results to CSV. A separate n8n workflow (run locally) can upload the latest CSV to Google Sheets and send an email.

---

## What it does

**Input:** one seed keyword (e.g. `data science course`)

**Output:** a CSV of related keywords with these columns:

| Column | Meaning |
|---|---|
| `keyword` | The keyword text |
| `source` | `google`, `bing`, `youtube` or `gemini` |
| `seed` | The seed keyword it came from |
| `word_count` | Number of words in the cleaned keyword |
| `score` | Heuristic score, 0–100 (see "How scoring works") |
| `cluster` | K-means cluster id, 0–4 |

A keyword returned by several sources appears as several rows, one per source.

### Example run

Seed `data science course` (April 2026): 42 rows, 36 unique keywords. Rows by source: Bing 12, Google 10, YouTube 10, Gemini 10. Scores range from 59.66 to 90.00 (mean 82.74).

Highest-scoring rows (sorted by `score`):

| keyword | source | score |
|---|---|---|
| data science courses online | bing | 90.00 |
| data science course details | youtube | 90.00 |
| data science course duration | google | 89.89 |
| data science course playlist | youtube | 89.89 |
| data science course online | google | 89.89 |
| data science courses free | bing | 89.77 |

Lowest-scoring: `data science course fees`, which all three search engines returned (59.66). See "How scoring works" for why.

---

## Pipeline

```
1. Collect    Google / Bing / YouTube autosuggest endpoints
2. Enrich     Gemini generates 10 long-tail keyword ideas
3. Merge      Combine sources, drop exact duplicate rows
4. Score      Weighted 5-factor heuristic
5. Cluster    TF-IDF vectors + K-means (k=5)
6. Save       CSV files under data/
```

---

## How scoring works

`score` is a weighted sum of five heuristics. **It is not based on search volume, CPC or real keyword difficulty, and no such data is collected.** Treat it as a rough ranking aid.

| Factor | Weight | What the code actually computes |
|---|---|---|
| "Competition" | 40% | How few sources returned the keyword (fewer sources = higher) |
| Word count | 25% | 3–4 words = 100, 2 words = 70, 1 word = 30, 5 words = 95, 6+ = 80 |
| Source diversity | 15% | How many sources returned the keyword (more = higher) |
| "Trend" | 12% | 100 if from Google/Bing/YouTube, 60 if from Gemini |
| "Uniqueness" | 8% | How close the keyword's character length is to the median length |

The factor names are labels, not measurements. The weights are hand-picked and not validated against ranking or traffic data.

**Known side effect:** the 40% "competition" factor rewards keywords found in *fewer* sources, so keywords returned by all three engines (usually the most-searched ones) get the lowest scores. In the example run, `data science course fees` (all three sources) ranks last.

---

## Tech stack

| Component | Technology |
|---|---|
| Keyword sources | Google, Bing, YouTube autosuggest (unofficial endpoints) |
| LLM | Google Gemini via `google-generativeai` (model set by `GEMINI_MODEL`, default `gemini-3.8-flash`) |
| Vectorization and clustering | scikit-learn (TF-IDF, K-means) |
| Data handling | pandas, NumPy |
| Config | python-dotenv |
| Optional automation | n8n (self-hosted / local) |
| Language | Python 3.10+ |

---

## Installation

```bash
git clone https://github.com/ashmisharma93/Automated-Keyword-Research-System.git
cd Automated-Keyword-Research-System

python -m venv venv
source venv/bin/activate          # Linux/Mac
# venv\Scripts\activate           # Windows

pip install -r requirements.txt
cp .env.example .env              # then add your key
```

`.env` needs `GEMINI_KEY`. `GEMINI_MODEL` is optional (default `gemini-3.8-flash`):

```
GEMINI_KEY=your_api_key_here
GEMINI_MODEL=gemini-3.8-flash
```

Google retires and restricts Gemini models over time. For example, `gemini-2.5-flash` now returns a 404 for some keys. If enrichment fails, run `python scripts/check_gemini_models.py` and set `GEMINI_MODEL` to a model your key can use.

Get a Gemini API key at https://ai.google.dev/ (check current free-tier limits). Never commit `.env`.

---

## Usage

Run all commands from the project root, because output paths are relative.

```bash
# Single run: edit the `seed` variable in main.py first
python scripts/main.py

# Interactive mode: enter seeds in a loop
python scripts/interactive_test.py

# List Gemini models available to your API key
python scripts/check_gemini_models.py
```

### Output files

| File | Written by |
|---|---|
| `data/raw/all_keywords_suggestion.csv` | `main.py` (autosuggest results) |
| `data/enriched/enriched_gemini_keywords.csv` | `main.py` (Gemini results) |
| `data/processed/scored_keywords.csv` | `main.py` (sorted by score) |
| `data/processed/clustered_keywords.csv` | `main.py`, and `interactive_test.py` when you answer `y` (overwritten each run) |
| `data/processed/<seed>_<timestamp>_results.csv` | `interactive_test.py` (one file per run, never overwritten) |

**Known issue:** the clustered files and the per-run result files are sorted by `cluster`, not by `score`. Use `scored_keywords.csv`, or sort by `score` yourself, to see a ranking.

### Interactive mode

For each seed you are asked `Update Google Sheets? (y/n/h)`. This does **not** call the Google Sheets API. Answering `y` writes `data/processed/clustered_keywords.csv` and prints manual copy-paste instructions. The n8n workflow below can upload that file.

---

## Code structure

```
scripts/
├── main.py                 # Batch run for one hard-coded seed
├── interactive_test.py     # Interactive CLI
├── keyword_sources.py      # Google, Bing, YouTube autosuggest
├── gemini_enrichment.py    # Gemini prompt + output cleanup
├── keyword_metrics.py      # Scoring
├── keyword_clustering.py   # TF-IDF + K-means
├── check_gemini_models.py  # Lists available Gemini models
└── my_utils.py             # save_df, print_top

data/
├── raw/
├── enriched/
└── processed/

n8n/
├── upload_keywords_to_sheets.n8n.json
└── screenshots/
    ├── workflow_ss.png
    └── n8n_email_output.png
```

---

## Optional: n8n workflow (local)

![n8n workflow](n8n/screenshots/workflow_ss.png)

```
Schedule Trigger → Wait → Read/Write Files from Disk → Extract from File
→ Append row in sheet → Limit → Send email
```

Example email output:

![n8n email output](n8n/screenshots/n8n_email_output.png)

What it does: on a schedule, reads `data/processed/clustered_keywords.csv` from disk, parses it, appends every row to the `Keyword_Clusters` Google Sheet, and sends one email (the `Limit` node reduces the rows to a single item so only one email goes out).

**What it does not do:**

- **It does not run the Python pipeline.** There is no Execute Command node. It uploads whatever `clustered_keywords.csv` already exists, so you must run `main.py` or `interactive_test.py` first.
- **It does not clear or de-duplicate the sheet.** If the schedule fires without a fresh CSV, the same rows are appended again.

**Setup:**

1. Run n8n locally. It needs access to your project folder, so n8n Cloud will not work. The schedule only fires while your local n8n instance is running and the workflow is activated.
2. Import `n8n/upload_keywords_to_sheets.n8n.json`.
3. Set the CSV path in the file node to your own absolute path to `data/processed/clustered_keywords.csv`.
4. Connect your Google Sheets credentials and set your own sheet and tab (`Keyword_Clusters`).
5. Configure the email node, then activate the workflow.

---

## Limitations

- **No real SEO data.** No search volume, CPC, or keyword difficulty. The score is a heuristic over source overlap, word count and text length.
- **Score direction.** Keywords confirmed by more sources are ranked lower (see "How scoring works").
- **Autosuggest endpoints are unofficial and undocumented.** They can change, rate-limit or block requests, and there are no timeouts or retries in the code.
- **Clustering is weak.** TF-IDF on short strings groups keywords by shared words, and every keyword shares the seed's words. In the example runs, one cluster held 29 of 42 rows (`data science course`) and 27 of 42 (`machine learning course`), while others held 1–2 rows. `k` is fixed at 5, and the run fails if fewer than 5 keywords are returned.
- **The seed comes back as a keyword.** Autosuggest often returns the seed itself, and it is not filtered out.
- **Gemini failures are non-fatal.** If the call fails (retired model, quota, bad key), the pipeline continues with zero Gemini keywords and writes an empty `enriched_gemini_keywords.csv`. Check the console for `Gemini Error`.
- **Gemini output is not validated** against real search demand.
- **English-oriented.** The Gemini prompt, the TF-IDF English stop-word list and the whitespace word counting assume English text.
- **Duplicates.** Keywords are de-duplicated per (keyword, source), not per keyword, and matching is case-sensitive.
- **Single seed per run.** There is no batch mode.

---

## Contact

**Ashmita Sharma**

- GitHub: https://github.com/ashmisharma93
- LinkedIn: https://linkedin.com/in/ashmitasharma93034

