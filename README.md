# NeuroTrade — AI & ML Indian IPO Research, Intelligence & Prediction Platform

NeuroTrade is an institutional-grade, self-contained IPO research terminal built for the Indian Stock Market (NSE & BSE, Mainboard & SME IPOs). It runs 100% locally on your Windows environment backed by **PostgreSQL 19**, **FastAPI**, **Next.js (TypeScript)**, **PyMuPDF + pdfplumber + RapidOCR**, **SentenceTransformers / Local Hybrid RAG**, and **leakage-controlled Scikit-learn / XGBoost / LightGBM / CatBoost + SHAP ML pipelines** — with **zero dependency on external cloud LLMs (no ChatGPT, Claude, or Gemini API keys required)**.

---

## Key Capabilities
1. **Live & Historical IPO Tracking**: Automated adapters for NSE, BSE, SEBI filings, Registrar directory, and unofficial GMP with timestamped snapshot diffing (`ipo_snapshots`) and stale-data alerts.
2. **Groww Trading API Integration (Read-Only)**: Uses official `growwapi` Python SDK for token lifecycle management, instrument master caching, live quotes, batch LTP/OHLC, and historical candle data. Order placement & automated IPO submission are **strictly disabled**.
3. **Deterministic Financial Engine**: Computes Revenue/EBITDA/PAT/EPS CAGRs, margins, ROE/ROCE, Debt/Equity, net debt, interest coverage, current ratio, OCF/PAT cash conversion, P/E, P/B, EV/EBITDA, Fresh vs OFS structure, and peer valuation comparisons with explicit edge-case flags (`LAKH`/`CRORE` normalization, negative earnings, zero denominators).
4. **8-Dimension Explainable Scoring Framework (A–H)**: Transparent weighted scores separating Fundamental Quality, Financial Health, Valuation, Governance, Issue Structure, Subscription Demand, Unofficial Sentiment, and Risk Exposure — with data coverage percentage and positive/negative citations.
5. **Self-Contained DRHP/RHP Document Intelligence & RAG**: SHA-256 deduplicated PDF ingestion (`PyMuPDF` + `pdfplumber` tables + `RapidOCR` scanned-page fallback), section classification, severity-tagged findings (`CRITICAL` to `INFO`) with exact page numbers and verbatim source passages, and hybrid PostgreSQL `tsvector` + dense cosine RAG Q&A.
6. **AI Research Analyst**: Parameterized read-only SQL query routing (`SET TRANSACTION READ ONLY`) + hybrid document RAG + 30-minute query cache (`ai_query_cache`). Optionally supports a local OpenAI-compatible server (`LOCAL_LLM_BASE_URL`, e.g., Ollama).
7. **Leakage-Controlled ML Prediction Lab (Models A–H)**: Three strict temporal cutoffs (`PRE_OPEN`, `SUBSCRIPTION`, `POST_CLOSE_PRE_LISTING`), chronological & walk-forward validation, probability calibration, SHAP explanations, uncertainty intervals, and insufficient-data guardrails (`MIN_TRAINING_SAMPLES=25`).
8. **24-Page Apple-Inspired Dark/Light Frontend**: Built with Next.js App Router, Tailwind CSS, Framer Motion (honoring `prefers-reduced-motion`), Recharts, and NeuroTrade dark/light brand assets.

---

## Prerequisites & Local Setup (Windows)

### 1. Database (Existing PostgreSQL 19 + pgAdmin 4)
1. Ensure PostgreSQL 19 service is running on `127.0.0.1:5432`.
2. Create an isolated database (never modifying `postgres`, `template0`, `template1`):
   ```sql
   CREATE DATABASE neurotrade;
   ```
3. Enable extensions inside `neurotrade`:
   ```sql
   CREATE EXTENSION IF NOT EXISTS pg_trgm;
   CREATE EXTENSION IF NOT EXISTS pgcrypto;
   CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
   CREATE EXTENSION IF NOT EXISTS btree_gin;
   ```
4. Copy `.env.example` to `.env` and fill in your PostgreSQL password, `SECRET_KEY`, `ADMIN_PASSWORD`, and optional Groww API credentials (`GROWW_API_KEY`, `GROWW_API_SECRET`, or `GROWW_TOTP_SECRET`). **Never commit `.env`.**

### 2. Python Backend Setup
```powershell
cd D:\Antigravity_Workspace\NeuroTrade
python -m venv .venv
.\.venv\Scripts\pip.exe install torch --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\pip.exe install -r backend\requirements.txt
.\.venv\Scripts\python.exe scripts\verify_postgres.py
.\.venv\Scripts\alembic.exe -c backend\alembic.ini upgrade head
```

### 3. Frontend Setup (Next.js)
Node.js v22 LTS is provisioned cleanly inside `.tools\nodejs` (or use system Node.js v20+):
```powershell
cd D:\Antigravity_Workspace\NeuroTrade\frontend
..\.tools\nodejs\npm.cmd install
..\.tools\nodejs\npm.cmd run build
```

### 4. Development Demo Seed (Optional, Strictly Labelled `is_demo=True`)
To populate clearly-marked demo historical & upcoming IPOs for testing charts, screener, and ML Lab:
```powershell
.\.venv\Scripts\python.exe database\seeds\seed_dev_data.py
```

### 5. Launch NeuroTrade
Run `start_neurotrade.bat` or launch separately:
- Backend: `.\.venv\Scripts\uvicorn.exe backend.app.main:app --host 127.0.0.1 --port 8000 --reload`
- Frontend: `cd frontend && ..\.tools\nodejs\npm.cmd run dev`
- Open `http://127.0.0.1:3000` (API docs at `http://127.0.0.1:8000/docs`).

---

## Running Automated Tests
```powershell
# Backend + Database + AI + ML suite
.\.venv\Scripts\pytest.exe -v backend\tests\

# Frontend TypeScript & Unit tests
cd frontend
..\.tools\nodejs\npm.cmd run typecheck
..\.tools\nodejs\npm.cmd test
```

## Database Backups
```powershell
powershell -ExecutionPolicy Bypass -File scripts\backup_db.ps1
```

## Persistent Project Intelligence
See [project_brain/PROJECT_BRAIN.md](./project_brain/PROJECT_BRAIN.md) for architecture, schema, API integrations, ML anti-leakage rules, bug resolutions, and session changelog.
