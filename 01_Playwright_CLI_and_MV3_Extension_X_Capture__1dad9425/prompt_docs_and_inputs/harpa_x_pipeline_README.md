# HARPA X Pipeline (Python-Only, Local)

A minimal, zero-LLM pipeline that uses HARPA inside Chrome to capture X (Twitter) posts and streams raw JSON into a local FastAPI + DuckDB + Parquet store.

## Files
- `harpa_x_adapter.js` — Layer 1: paste into a HARPA `RUN JS` step (stores output in `x_raw`)
- `ingest_server.py` — Layer 2: local FastAPI server saving to `x_audit.duckdb` and `x_posts.parquet`
- `audit.py` — Layer 3: reads `x_posts.parquet` with DuckDB and prints audit stats + top posts
- `requirements.txt` — Python dependencies

## 1. Install & Start Local Server
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python ingest_server.py
```

Server listens at `http://127.0.0.1:8000` (`GET /health`, `POST /ingest/x`).

## 2. Configure HARPA Command (Zero LLM Steps)
In HARPA (`Alt+A` → type `/` → **Create**), add two steps:
1. **RUN JS**: paste `harpa_x_adapter.js` and save output to parameter `x_raw`.
2. **REQUEST**:
   - Method: `POST`
   - URL: `http://127.0.0.1:8000/ingest/x`
   - Headers: `{"Content-Type": "application/json"}`
   - Body: `{{x_raw}}`
   - Store response in: `response`
3. *(Optional)* **SAY**: `{{response}}`

## 3. Run the Audit
```bash
python audit.py
```
