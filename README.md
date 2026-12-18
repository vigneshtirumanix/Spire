# Spire Insight

Cited career insight, sentiment and communication style from diplomatic oral histories.
CS5130 project for Spire Training Group · Sathvik Reddy Cheruku and Vignesh Tirumani · Prof. Ryan Bockmon

Upload an ADST oral history PDF and get back:

- the career timeline from the table of contents, with each answer mapped to the posting it discusses
- sentiment for every passage, every role and the whole interview (transformer model, with VADER as the baseline)
- a 0 to 100 Role Interest Score per posting, labeled High, Moderate or Low, with the top quotes behind it
- a communication style profile (confidence, warmth, assertiveness, openness), rated 1 to 5 with evidence quotes
- values and challenges, each with a quote that is checked against its cited page
- an interactive dashboard, a six-section PDF report and CSV exports

```
spire-insight/
  backend/            FastAPI + the analysis pipeline (Python)
    spire/            parsing, models, scoring, citations, report
    app/              REST API and database
    scripts/          batch run, evaluation, demo transcript, model download
    tests/            pytest (pipeline, models, API)
    config.yaml       models, weights and LLM settings (no code changes needed)
  frontend/           React + Vite + Recharts dashboard
  docker-compose.yml  PostgreSQL + backend + frontend (+ optional Ollama)
  demo_transcript.pdf fictional ADST-style interview, safe to share
```

---

## Step-by-step: run it on your laptop

You need **Python 3.11+** and **Node.js 20+**. Commands are for macOS/Linux; Windows notes are in brackets.

### 1. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate                 # [Windows: .venv\Scripts\activate]
pip install -r requirements.txt
pytest -q                                 # should say 29 passed
uvicorn app.main:app --reload --port 8000
```

Open http://localhost:8000/docs to see the API. Leave this terminal running.

At this point the app works with **fallback models** (VADER and word lists). That is enough to try everything.
Step 3 adds the real models.

### 2. Frontend (new terminal)

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173, drop `demo_transcript.pdf` on the upload page, and the dashboard appears in a few seconds.

### 3. Turn on the real models (sentiment, emotion, traits)

In the backend terminal (stop the server with Ctrl+C first):

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements-models.txt
python scripts/download_models.py         # about 2.5 GB, one time
uvicorn app.main:app --reload --port 8000
```

Upload the demo again. Under **About this analysis** at the bottom of the dashboard, the models should now read
`cardiffnlp/...`, `j-hartmann/...` and `facebook/bart-large-mnli` instead of "fallback".

### 4. Turn on the LLM for values and challenges

Without an LLM, values and challenges come from simple phrase rules (the dashboard says so). For real extraction:

**Local, nothing leaves your laptop (use this unless Spire approves an external API):**

1. Install Ollama from https://ollama.com, then run `ollama pull llama3.1:8b` (about 5 GB).
2. In `backend/config.yaml` set `llm: provider: ollama`.
3. Restart the backend.

**External API, only if Spire confirms the NDA allows it:** set `provider: anthropic` (or `openai`) and `model:`
to a current model name from that provider, then `export ANTHROPIC_API_KEY=...` before starting the backend.

Every quote the LLM returns is checked against its cited page; anything that does not match is dropped
and counted in the "quotes verified" line on the dashboard.

### 5. Run the full archive (team only)

Put the 500 PDFs in `backend/data/raw/` (that folder is git-ignored; never commit transcripts).

```bash
cd backend
# test on 20 first, then drop --limit
python scripts/run_batch.py --input data/raw --output data/processed --analyze --store --limit 20
python scripts/run_batch.py --input data/raw --output data/processed --analyze --store
```

`--store` saves each result into the app database, so they show under History and feed the
"archive average" on the dashboard. Failures are logged in `data/processed/batch.log` and skipped.

The Milestone 1 tools still work for a quick parse-only run:
`run_batch.py` without `--analyze`, then `spot_check.py` and `baseline_report.py`.

### 6. Evaluate (SRS section 3)

```bash
python scripts/make_label_sheet.py --analyses data/processed/analyses --out data/eval
```

Then, in `data/eval/`:

1. `sentiment_labels.csv`: each of you labels every passage on your own (`positive`, `neutral` or `negative`)
   in `annotator_a` / `annotator_b`. Where you disagree, agree on `final`.
2. `ratings.csv`: rate each role High/Moderate/Low and each trait 1 to 5 in `team_rating`
   (hide the `model_rating` column while you rate).
3. `insights_gold.csv`: with Spire, list the real values and challenges for 15 interviews (type, quote, page).

```bash
python scripts/evaluate.py --analyses data/processed/analyses --eval data/eval
```

This writes `data/eval/eval_report.md` with kappa, macro F1 for the transformer vs VADER, citation accuracy,
values/challenges F1, interest and trait agreement, and timing, each marked against its target.

**Calibrate after the full run.** Trait baselines were measured on 11 real transcripts. Recompute them on the whole
archive and paste the output under `traits:` in `config.yaml`:

```bash
python scripts/calibrate_traits.py --analyses data/processed/analyses
```

Once the real models are on, check the Role Interest thresholds (`interest.high_threshold` / `low_threshold`)
against your team ratings in `ratings.csv`. With the fallback models most roles land in Moderate.

### 7. Demo with Docker (optional)

```bash
cp .env.example .env
docker compose up --build                 # http://localhost:8080
docker compose --profile llm up --build   # also starts Ollama; then: docker compose exec ollama ollama pull llama3.1:8b
```

This runs PostgreSQL, the backend with the models baked in, and the frontend behind nginx. Set `LLM_PROVIDER=ollama`
in `.env` to use the Ollama container. Set `ACCESS_KEY` to require a key (users type it in the header box).

**Hosting and the NDA:** the safest demo is your own laptop. If you host it, use a private deployment you control,
upload only the demo transcript or files Spire has cleared, and remember the models need about 3 GB of RAM
(about 8 GB with Ollama).

---

## Configuration

Everything is in `backend/config.yaml`. Any value can be overridden with an environment variable named
`SPIRE_<SECTION>__<KEY>`, for example `SPIRE_LLM__PROVIDER=ollama` or `SPIRE_MODELS__USE_TRANSFORMERS=false`.

| Setting | What it does |
|---|---|
| `models.*` | Hugging Face model names; swap them without code changes |
| `interest.weights`, thresholds | How the Role Interest Score is combined and where High/Low start |
| `traits.zero_shot_weight` | Balance between the zero-shot model and the linguistic signals |
| `llm.provider`, `llm.max_chunks` | Which LLM, and how many calls per transcript (speed vs. coverage) |
| `citations.min_match` | How closely a quote must match its page to count as verified |
| `app.database_url` | SQLite by default; `postgresql+psycopg://...` for PostgreSQL |

## How the scores work

- **Sentiment**: each passage is split into chunks under the 512-token limit, scored by
  `cardiffnlp/twitter-roberta-base-sentiment-latest`, and combined by length. Score = P(positive) − P(negative).
- **Role Interest Score** = 100 × (0.35 sentiment + 0.25 enthusiasm + 0.15 amount of speech + 0.25 interest language).
  Enthusiasm comes from the emotion model (joy, surprise). Interest language counts phrases like "fascinating" (up),
  "boring" or "paperwork" (down) and treats "frustrating" as mild engagement. High ≥ 65, Low < 40.
- **Traits**: `facebook/bart-large-mnli` scores up to 24 chunks against pairs like "confident" vs "hesitant",
  blended with hedging, certainty, assertive, warm and candid phrasing. Rating 1 to 5; confidence reflects how
  much the signals agree. This describes communication style, not personality.
- **Role mapping**: place names in the answer (strong) or question (weaker), "after X" meaning the interview has moved
  on, years inside a posting's range, and interview order. Users can correct a passage's role on the dashboard.

## What was tested

- **29 automated tests**: parsing, cleaning, speaker split, the TOC layouts found in the real archive, role mapping,
  citation checks (fabricated quotes are dropped), LLM failure fallback, traits, reproducibility, role correction,
  and every API endpoint including bad files and scanned PDFs.
- **11 real ADST transcripts** (13 to 89 pages) run end to end: all parsed, every masked name preserved, every
  extracted quote verified on its page, dashboard loads in under 0.1 s and the full analysis takes 0.2 to 1.6 s per
  file with the fallback models. Fixes from this run: the ■ glyph at each page top, three new TOC layouts, masked
  place names, and trait baselines measured on real speech.
- The transformer models are tested with stand-ins here. **Run step 3 on your laptop** to test the real ones and
  time a median-length file against the 3-minute target.
- Role mapping is heuristic. Spot-check a few transcripts (use `spot_check.py`) and use the role dropdown on the
  dashboard to fix any passage that lands in the wrong posting.
