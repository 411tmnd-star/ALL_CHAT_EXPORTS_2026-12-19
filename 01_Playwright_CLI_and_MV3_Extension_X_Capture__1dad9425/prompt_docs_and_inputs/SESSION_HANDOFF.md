# Session Handoff — X/Twitter Python-Only Local Capture Pipeline

**Snapshot date:** `2026-12-19`
**Project directory:** `/home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline/`
**Live server state at snapshot:** `http://127.0.0.1:8000/health` → `{"status":"ok","stored_posts":25}` (started manually in user's WSL terminal, PID `3931` at startup)

---

## 1. Environment & Installed Tools

- **OS:** Ubuntu 24.04 LTS (Noble Numbat) on WSL2 (`5.10.16.3-microsoft-standard-WSL2 x86_64`)
- **Node.js (installed via `nvm` v0.40.1 in `~/.nvm`):**
  - `node`: `v26.15.1`
  - `npm` / `npx`: `11.21.3`
  - **WSL2 gotcha:** `npm`/`npx` hit `ENETUNREACH` against `registry.npmjs.org` because of IPv6. Always prefix with:
    ```bash
    export NVM_DIR="$HOME/.nvm" && . "$NVM_DIR/nvm.sh"
    NODE_OPTIONS="--dns-result-order=ipv4first"
    ```
- **Firecrawl CLI:**
  - Ran `npx -y firecrawl-cli@latest setup build --browser`
  - Authenticated: `✓ Authenticated (Team: Personal)`
  - Skills installed to `~/.agents/skills/` (copied for Codex, Antigravity, Gemini CLI):
    - `firecrawl-build`, `firecrawl-build-interact`, `firecrawl-build-onboarding`, `firecrawl-build-scrape`, `firecrawl-build-search`
- **Playwright Agent CLI (`@playwright/cli`):**
  - Installed globally via `npm install -g @playwright/cli@latest` → version `0.1.27`
  - Global skill installed via `playwright-cli install --skills=agents --global` → `/home/burtidev/.agents/skills/playwright-cli`
  - Browser installed via `playwright-cli install-browser chromium` → Chrome for Testing + Headless Shell `160.0.8195.19` (`chromium-1259`) in `/home/burtidev/.cache/ms-playwright/`
  - Linux shared library deps installed by user via `sudo`: `playwright-cli install-browser chromium --with-deps`
  - **WSL2 gotcha:** Always pass `--browser=chromium` (without it, `playwright-cli` looks for `/opt/google/chrome/chrome` which is not installed).
  - **Profile gotcha:** WSL2 Chromium does **not** share Windows Chrome cookies/logins; use `--persistent` to keep a separate Linux login profile.
- **Colab CLI (pre-existing):** `/home/burtidev/.local/bin/colab` (config in `~/.config/colab-cli`, no active sessions).
- **Python venv:** `/home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline/.venv/`
  - `fastapi==0.168.3`, `uvicorn==0.58.0`, `pydantic==2.14.4`, `duckdb==2.0.1` (+ transitive deps).

---

## 2. Files Created & Current Project Layout

### Inside `/home/burtidev/.gemini/antigravity/scratch/`
- `Harpa_AI_Browser_Features_-_Google_Search.md` — `77,429` bytes (1,067 lines), converted from uploaded MHTML (`media_1797680485839_3d7c437b.mhtml`, Google AI Mode thread "Harpa AI Browser Features") via `mhtml_to_md.py`.

### Inside `/home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline/`
| File | Size | Purpose |
|---|---:|---|
| `harpa_x_adapter.js` | 2,479 B | Layer 1 JS adapter — **updated with 2026 live X DOM selectors** |
| `ingest_server.py` | 3,332 B | Layer 2 FastAPI + Pydantic + DuckDB server (`GET /health`, `POST /ingest/x`) |
| `audit.py` | 1,757 B | Layer 3 Python-only DuckDB audit script — **patched for DuckDB 2.0.1** |
| `requirements.txt` | 55 B | `fastapi>=0.115`, `uvicorn>=0.30`, `pydantic>=2.7`, `duckdb>=1.1` |
| `README.md` | 1,249 B | Setup & HARPA instructions |
| `x_audit.duckdb` (+ `.wal`) | 12 KB + 16 KB | Persisted DuckDB database containing 25 `@GoogleDeepMind` posts |
| `x_posts.parquet` | 7,546 B | Exported Parquet table read by `audit.py` |
| `SESSION_HANDOFF.md` | — | Persistent copy of this summary |

### External input file
- Windows path: `C:\Users\411dev\Desktop\x_raw (1).json`
- WSL2 path: `/mnt/c/Users/411dev/Desktop/x_raw (1).json`

### Temporary scratch script (this conversation's artifact dir)
- `/home/burtidev/.gemini/antigravity/brain/2cac82f6-9ecb-4d19-b97f-01b272fcd7ee/scratch/mhtml_to_md.py` — stdlib Python MHTML→Markdown converter (fixes void tags so `skip_depth` doesn't get stuck; strips UI chrome).

---

## 3. Ran vs. Not Ran Matrix

| Item | Status | Outcome |
|---|---|---|
| `npx -y firecrawl-cli@latest setup build --browser` | **RAN** (after nvm + IPv4 flag) | Succeeded, 5 skills installed, authenticated `Team: Personal` |
| Firecrawl scrape `cloudsigma.com/blog/extracting-twitter-data-using-python` | **RAN** | 2018 Twitter v1.1 + `oauth2` tutorial (obsolete for today's X API v2) |
| Firecrawl scrape `harpa.ai/blog/how-to-get-an-openai-api-key` | **RAN** | Confirmed API key only needed for HARPA MCP/unattended privacy, NOT for zero-LLM scraping |
| `mhtml_to_md.py` on `Harpa_AI_Browser_Features_-_Google_Search.mhtml` | **RAN** | Converted to 77 KB clean Markdown (1,067 lines) |
| `python3 -m venv .venv && pip install -r requirements.txt` | **RAN** | Installed FastAPI `0.168.3`, Uvicorn `0.58.0`, Pydantic `2.14.4`, DuckDB `2.0.1` |
| `python ingest_server.py` | **RAN** (still live) | Listening on `http://127.0.0.1:8000` |
| `curl http://127.0.0.1:8000/health` | **RAN** | `{"status":"ok","stored_posts":0}` → now `{"status":"ok","stored_posts":25}` |
| `playwright-cli` install + skills + Chromium + `--with-deps` | **RAN** | Version `0.1.27`, Chromium `1259` installed |
| `playwright-cli -s=smoke` & `-s=dev` (`open https://example.com --browser=chromium` → `snapshot` → `close`) | **RAN** | Passed (exit code 0) in both agent and user terminals |
| HARPA `/x-ingest` (`Run JS` → `Request`) on `x.com/GoogleDeepMind` | **RAN — BLOCKED** | X's CSP blocked HARPA `Run JS`: `Evaluating a string as JavaScript violates...` |
| DevTools Console script v1 (`article[data-testid="tweet"]`, `copy()`) | **RAN — FAILED** | `ReferenceError: copy is not defined` inside async callback |
| DevTools Console script v2 (`article[data-testid="tweet"]`, Blob download) | **RAN — 0 RECORDS** | Downloaded JSON with `dom_visible: 0` at `scroll_y: 60191→114198` |
| DevTools DOM diagnostic 1 (`articles`, `tweetTestId`, `statusLinks`, `sampleTestIds`) | **RAN — KEY FINDING** | `articles: 21`, `statusLinks: 45`, `tweetTestId: 0`, `sampleTestIds: []`, `<div role="article">` |
| DevTools DOM diagnostic 2 (single article inspector) | **RAN — KEY FINDING** | `div[role="article"]`, `div[lang]`, `10` aria-label buttons, `time: null` |
| DevTools Console script v3 (2026 selectors + `scrollBy` + Blob download) | **RAN — SUCCEEDED** | Downloaded `x_raw (1).json` with **25 unique `@GoogleDeepMind` posts** |
| `POST /ingest/x` with `/mnt/c/Users/411dev/Desktop/x_raw (1).json` | **RAN — SUCCEEDED** | `unique_received: 25`, `missing_text_count: 1`, `stalled_scrolls: [1,4]` |
| `python audit.py` (first run) | **RAN — FAILED** | DuckDB 2.0.1 error: `Relations no longer have fetchone()` |
| `python audit.py` (patched to `.fetchall()[0]`) | **RAN — SUCCEEDED** | Full audit summary & top 5 posts printed cleanly |
| `curl` with `@/mnt/c/Users/*/Downloads/x_raw.json` | **RAN — FAILED** | File was actually saved to `Desktop/x_raw (1).json`, not `Downloads` |
| `POST /ingest/raw` endpoint in `ingest_server.py` | **PROPOSED — NOT RUN** | Optional catch-all endpoint for HARPA native `Extract` |
| HARPA native `Scroll` + `Extract` + `Request` (no `Run JS`) | **PROPOSED — NOT RUN** | Alternative CSP-safe HARPA flow |
| Importing/stripping HARPA library `Twitter Thread Extraction` | **PROPOSED — NOT RUN** | Alternative library command workflow |
| Repeatable capture via `@playwright/cli` (`--persistent`) wrapper | **PROPOSED — NOT RUN** | **Primary next step** |
| Repeatable capture via minimal MV3 Chrome extension | **PROPOSED — NOT RUN** | **Alternative next step** |
| Using R (`audit.R`, `plumber`, `arrow`) | **SKIPPED BY USER** | User explicitly chose **Python-only, locally** |
| Using `colab` CLI for analysis | **SKIPPED BY USER** | User explicitly chose **local** |
| Layer 4 LLM synthesis step (outliers + summary → LLM) | **PROPOSED — NOT RUN** | Export compact summary + top outliers for LLM reasoning |
| Inspecting the 1 `missing_text_count` post & `bookmark`/views fields | **PROPOSED — NOT RUN** | Quick follow-up refinement |
| Tuning `scrollBy` from `0.85 * innerHeight` to `1.5 * innerHeight` | **PROPOSED — NOT RUN** | Reduces `stalled_scrolls: [1, 4]` |

---

## 4. Bugs Hit & Root Causes Discovered

1. **WSL2 IPv6 `ENETUNREACH`:** `npm`/`npx` failed reaching `registry.npmjs.org` while `curl` returned `HTTP/2 200`. Fixed with `NODE_OPTIONS="--dns-result-order=ipv4first"`.
2. **MHTML converter void tags:** `<input>`, `<meta>`, `<link>` incremented `skip_depth` without closing tags, truncating output from 77 KB to 13 KB. Fixed by separating `VOID_TAGS` from `SKIP_TAGS`.
3. **Bugs in the saved AI Mode session snippets:**
   - Missing `/` in ``url: `https://x.com{author}/status/${post_id}` `` → fixed to ``https://x.com/${author}/status/${post_id}` ``.
   - Truncated endpoint `http://127.0.0` → fixed to `http://127.0.0.1:8000/ingest/x`.
4. **HARPA `Run JS` blocked by X CSP:** `x.com` blocks `unsafe-eval`, so HARPA's `Run JS` string evaluation fails before running.
5. **HARPA editor setup issues (from screenshot):** Had literal `RUN JS` typed in `Arguments, optional` and starter `GPT` step still above `Run JS`. Both must be removed for 0-LLM execution.
6. **DevTools `copy()` inside `async`:** Throws `ReferenceError: copy is not defined` after `await`. Fixed by triggering a `Blob` download (`a.download = "x_raw.json"`).
7. **X removed `data-testid` attributes in 2026:** Live DOM returned `tweetTestId: 0` and `sampleTestIds: []`, while `articles: 21` and `statusLinks: 45` were present. Real selectors: `div[role="article"]`, `div[lang]`, keyword `button[aria-label]` matching, status-link text fallback for `created_at_dom` (`time` is `null`).
8. **Virtualized jump scrolling:** `window.scrollTo(0, document.body.scrollHeight)` jumped 12,000+ px per step (`60191 → 114198`). Switched to `window.scrollBy(0, Math.round(window.innerHeight * 0.85))`.
9. **DuckDB 2.0.1 breaking change:** `duckdb.sql(...).fetchone()` raises `AttributeError: Relations no longer have fetchone()`. Fixed with `.fetchall()[0]`.
10. **`playwright-cli` default channel & missing OS libs:** Defaults to `/opt/google/chrome/chrome` (pass `--browser=chromium`); needed `playwright-cli install-browser chromium --with-deps` for `libnspr4.so` and friends.

---

## 5. Verified Code Currently On Disk

### A. `/home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline/harpa_x_adapter.js`
```js
// Layer 1: Deterministic X (Twitter) DOM acquisition adapter (2026 selector update)
// Zero LLM calls. Accumulates posts into a Map keyed by post_id to avoid virtualization loss.
// Uses role="article", div[lang], and button aria-labels (works even when data-testid is removed).

const targetScrolls = 5;
const waitMs = 1500;
const seen = new Map();
const scrollLog = [];

const findAria = (el, pattern) => {
  const btns = el.querySelectorAll('button[aria-label], [role="button"][aria-label]');
  for (const b of btns) {
    const label = (b.getAttribute("aria-label") || "").trim();
    if (pattern.test(label)) return label;
  }
  return null;
};

const harvest = (step) => {
  const articles = document.querySelectorAll('article, div[role="article"]');
  let added = 0;

  for (const el of articles) {
    const statusLink = el.querySelector('a[href*="/status/"]');
    const href = statusLink ? statusLink.getAttribute("href") : null;
    const match = href ? href.match(/^\/([^/]+)\/status\/(\d+)/) : null;
    if (!match) continue;

    const [, author, post_id] = match;
    const timeEl = el.querySelector("time");
    const langEls = el.querySelectorAll('div[lang], [dir="auto"][lang]');
    const text = langEls.length
      ? Array.from(langEls).map((d) => d.innerText.trim()).filter(Boolean).join("\n")
      : "";

    const record = {
      post_id,
      author,
      url: `https://x.com/${author}/status/${post_id}`,
      created_at_dom: timeEl
        ? timeEl.getAttribute("datetime")
        : (statusLink.textContent || "").trim() || null,
      text,
      engagement_raw: {
        reply: findAria(el, /\brepl(?:y|ies)\b/i),
        retweet: findAria(el, /\b(?:repost|retweet)s?\b/i),
        like: findAria(el, /\blikes?\b/i),
        bookmark: findAria(el, /\bbookmarks?\b/i),
      },
      captured_at_step: step,
    };

    if (!seen.has(post_id)) added += 1;
    seen.set(post_id, record);
  }

  scrollLog.push({
    step,
    dom_visible: articles.length,
    unique_total: seen.size,
    newly_added: added,
    scroll_y: Math.round(window.scrollY),
  });
};

for (let step = 0; step <= targetScrolls; step++) {
  harvest(step);
  if (step < targetScrolls) {
    window.scrollBy(0, Math.round(window.innerHeight * 0.85));
    await new Promise((r) => setTimeout(r, waitMs));
  }
}

return JSON.stringify({
  source_url: location.href,
  captured_at: new Date().toISOString(),
  scroll_log: scrollLog,
  records: Array.from(seen.values()),
});
```

### B. `/home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline/ingest_server.py`
```python
"""Layer 2: Local FastAPI + Pydantic + DuckDB ingest server for HARPA X adapter."""

from datetime import datetime
from pathlib import Path
import re

import duckdb
from fastapi import FastAPI
from pydantic import BaseModel, Field
import uvicorn

BASE_DIR = Path(__file__).resolve().parent
DB_PATH = BASE_DIR / "x_audit.duckdb"
PARQUET_PATH = BASE_DIR / "x_posts.parquet"

app = FastAPI(title="HARPA X Local Ingest")
DB = duckdb.connect(str(DB_PATH))

DB.execute("""
    CREATE TABLE IF NOT EXISTS x_posts (
        post_id VARCHAR PRIMARY KEY,
        author VARCHAR,
        url VARCHAR,
        created_at_dom VARCHAR,
        text VARCHAR,
        replies BIGINT,
        retweets BIGINT,
        likes BIGINT,
        bookmarks BIGINT,
        captured_at TIMESTAMP
    )
""")


def parse_aria_int(raw: str | None) -> int | None:
    """Parse aria-label counts like '1,234 likes', '2.5K Views', or empty string."""
    if raw is None or raw.strip() == "":
        return 0
    m = re.search(r"([\d,]+(?:\.\d+)?)\s*([KMB])?\b", raw, flags=re.I)
    if not m:
        return None
    val = float(m.group(1).replace(",", ""))
    suffix = (m.group(2) or "").upper()
    mult = {"K": 1_000, "M": 1_000_000, "B": 1_000_000_000}.get(suffix, 1)
    return int(round(val * mult))


class EngagementRaw(BaseModel):
    reply: str | None = None
    retweet: str | None = None
    like: str | None = None
    bookmark: str | None = None


class XRecord(BaseModel):
    post_id: str
    author: str
    url: str
    created_at_dom: str | None = None
    text: str = ""
    engagement_raw: EngagementRaw = Field(default_factory=EngagementRaw)
    captured_at_step: int = 0


class ScrollStep(BaseModel):
    step: int
    dom_visible: int
    unique_total: int
    newly_added: int
    scroll_y: float = 0


class XBatch(BaseModel):
    source_url: str
    captured_at: datetime
    scroll_log: list[ScrollStep] = Field(default_factory=list)
    records: list[XRecord] = Field(default_factory=list)


@app.get("/health")
def health():
    total = DB.execute("SELECT COUNT(*) FROM x_posts").fetchone()[0]
    return {"status": "ok", "stored_posts": total}


@app.post("/ingest/x")
def ingest_x(batch: XBatch):
    missing_text = 0
    for r in batch.records:
        if not r.text.strip():
            missing_text += 1
        eng = r.engagement_raw
        DB.execute(
            """
            INSERT OR REPLACE INTO x_posts
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            [
                r.post_id,
                r.author,
                r.url,
                r.created_at_dom,
                r.text,
                parse_aria_int(eng.reply),
                parse_aria_int(eng.retweet),
                parse_aria_int(eng.like),
                parse_aria_int(eng.bookmark),
                batch.captured_at,
            ],
        )

    DB.execute(f"COPY x_posts TO '{PARQUET_PATH.as_posix()}' (FORMAT PARQUET)")

    stalled = [s.step for s in batch.scroll_log if s.step > 0 and s.newly_added == 0]
    return {
        "status": "ok",
        "unique_received": len(batch.records),
        "missing_text_count": missing_text,
        "stalled_scrolls": stalled,
        "parquet_path": str(PARQUET_PATH),
    }


if __name__ == "__main__":
    uvicorn.run(app, host="127.0.0.1", port=8000)
```

### C. `/home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline/audit.py`
```python
"""Layer 3: Python-only audit script reading x_posts.parquet via DuckDB."""

from pathlib import Path
import sys

import duckdb

PARQUET_PATH = Path(__file__).resolve().parent / "x_posts.parquet"


def main():
    if not PARQUET_PATH.exists():
        print(f"No parquet file found at {PARQUET_PATH}. Run ingest_server.py and send a batch first.")
        sys.exit(1)

    p = PARQUET_PATH.as_posix()
    summary = duckdb.sql(f"""
        SELECT
            COUNT(*) AS n_posts,
            COUNT(DISTINCT author) AS n_authors,
            SUM(CASE WHEN trim(coalesce(text, '')) = '' THEN 1 ELSE 0 END) AS missing_text,
            ROUND(100.0 * AVG(CASE WHEN likes IS NULL THEN 1 ELSE 0 END), 2) AS pct_null_likes,
            MEDIAN(likes) AS median_likes,
            QUANTILE_CONT(likes, 0.95) AS p95_likes,
            MAX(likes) AS max_likes
        FROM read_parquet('{p}')
    """).fetchall()[0]

    labels = [
        "Total posts",
        "Unique authors",
        "Missing text",
        "% NULL likes",
        "Median likes",
        "P95 likes",
        "Max likes",
    ]
    print("=== X Capture Audit Summary ===")
    for label, val in zip(labels, summary):
        print(f"{label:<18}: {val}")

    print("\n=== Top 5 Posts by Likes ===")
    rows = duckdb.sql(f"""
        SELECT author, likes, retweets, replies, left(replace(text, chr(10), ' '), 100) AS preview, url
        FROM read_parquet('{p}')
        ORDER BY likes DESC NULLS LAST
        LIMIT 5
    """).fetchall()
    for i, (author, likes, retweets, replies, preview, url) in enumerate(rows, 1):
        print(f"{i}. @{author} | likes={likes} rt={retweets} rep={replies}")
        print(f"   {preview}")
        print(f"   {url}")


if __name__ == "__main__":
    main()
```

---

## 6. Other Code We Ran (Diagnostics, Commands, DevTools)

### Install & test commands run
```bash
# nvm + Node.js LTS
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
export NVM_DIR="$HOME/.nvm" && . "$NVM_DIR/nvm.sh"
nvm install --lts

# Firecrawl setup & scrapes
NODE_OPTIONS="--dns-result-order=ipv4first" npx -y firecrawl-cli@latest setup build --browser
NODE_OPTIONS="--dns-result-order=ipv4first" npx -y firecrawl-cli@latest scrape "https://www.cloudsigma.com/blog/extracting-twitter-data-using-python" --format markdown
NODE_OPTIONS="--dns-result-order=ipv4first" npx -y firecrawl-cli@latest scrape "https://harpa.ai/blog/how-to-get-an-openai-api-key" --format markdown

# Playwright CLI + skills + Chromium + OS deps (user ran --with-deps with sudo)
NODE_OPTIONS="--dns-result-order=ipv4first" npm install -g @playwright/cli@latest
playwright-cli install --skills=agents --global
NODE_OPTIONS="--dns-result-order=ipv4first" playwright-cli install-browser chromium
playwright-cli install-browser chromium --with-deps

# Smoke tests
playwright-cli -s=smoke open https://example.com --browser=chromium && playwright-cli -s=smoke snapshot && playwright-cli -s=smoke close
playwright-cli -s=dev open https://example.com --browser=chromium && playwright-cli -s=dev snapshot && playwright-cli -s=dev close

# Server & ingest
cd /home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python ingest_server.py
curl -fsS http://127.0.0.1:8000/health
curl -fsS -X POST http://127.0.0.1:8000/ingest/x -H "Content-Type: application/json" --data-binary "@/mnt/c/Users/411dev/Desktop/x_raw (1).json"
python audit.py
```

### Live X DOM diagnostics run in Chrome DevTools Console
```js
// Diagnostic 1 — proved data-testid was removed
({
  scrollY: window.scrollY,
  articles: document.querySelectorAll("article").length,
  tweetTestId: document.querySelectorAll('[data-testid="tweet"]').length,
  statusLinks: document.querySelectorAll('a[href*="/status/"]').length,
  sampleTestIds: [...new Set([...document.querySelectorAll("[data-testid]")].map(e => e.getAttribute("data-testid")))].slice(0, 40),
  firstStatusParent: document.querySelector('a[href*="/status/"]')?.closest("article, [data-testid], div")?.outerHTML.slice(0, 400) || null
})

// Diagnostic 2 — mapped single post structure
(() => {
  const art = [...document.querySelectorAll('article, [role="article"]')]
    .find(el => el.querySelector('a[href*="/status/"]'));
  if (!art) return "no article found";
  return {
    tag: art.tagName,
    role: art.getAttribute("role"),
    statusHref: art.querySelector('a[href*="/status/"]')?.getAttribute("href"),
    time: art.querySelector("time")?.getAttribute("datetime") || null,
    langDivs: [...art.querySelectorAll("div[lang], [dir='auto'][lang]")].map(d => d.innerText.slice(0, 80)),
    ariaButtons: [...art.querySelectorAll("button[aria-label], [role='button'][aria-label]")]
      .map(b => b.getAttribute("aria-label")).filter(Boolean).slice(0, 20),
    innerTextPreview: art.innerText.slice(0, 250)
  };
})()
```

### DevTools working capture script (v3 — generated `x_raw (1).json`)
Same logic as `harpa_x_adapter.js` wrapped in `(async () => { ... })()` with:
```js
const payload = JSON.stringify({ source_url: location.href, captured_at: new Date().toISOString(), scroll_log: scrollLog, records: [...seen.values()] }, null, 2);
const a = document.createElement("a");
a.href = URL.createObjectURL(new Blob([payload], { type: "application/json" }));
a.download = "x_raw.json";
a.click();
console.log(`Downloaded ${seen.size} posts to x_raw.json`);
```

*(Earlier proposed variants — NOT used in final run: `copy(payload)` inside async which errored; `article[data-testid="tweet"]` + `scrollTo(scrollHeight)` which returned 0 records.)*

---

## 7. Verified Results (`x_raw (1).json` → `x_audit.duckdb` → `x_posts.parquet`)

### Ingest response
```json
{"status":"ok","unique_received":25,"missing_text_count":1,"stalled_scrolls":[1,4],"parquet_path":"/home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline/x_posts.parquet"}
```

### `python audit.py`
```text
=== X Capture Audit Summary ===
Total posts       : 25
Unique authors    : 1
Missing text      : 1
% NULL likes      : 0.0
Median likes      : 960.0
P95 likes         : 6303.399999999994
Max likes         : 33687

=== Top 5 Posts by Likes ===
1. @GoogleDeepMind | likes=33687 rt=6995 rep=948
   Step inside Project Genie: our experimental research prototype that lets you create, edit, and explo
   https://x.com/GoogleDeepMind/status/2016919756440240479
2. @GoogleDeepMind | likes=6746 rt=1207 rep=186
   We’re releasing TranslateGemma, a new family of open translation models with support for 55 language
   https://x.com/GoogleDeepMind/status/2011848249850630363
3. @GoogleDeepMind | likes=4533 rt=895 rep=213
   Google DeepMind 🤝 @BostonDynamics  Our new research partnership will bring together our advancements
   https://x.com/GoogleDeepMind/status/2008283100254494916
4. @GoogleDeepMind | likes=3348 rt=855 rep=102
   Our breakthrough AI model AlphaGenome is helping scientists understand our DNA, predict the molecula
   https://x.com/GoogleDeepMind/status/2016542480955535475
5. @GoogleDeepMind | likes=3310 rt=760 rep=350
   Our short film Dear Upstairs Neighbors is previewing at @sundancefest. 🎬  It’s a story about noisy n
   https://x.com/GoogleDeepMind/status/2015847703276577251
```

### `scroll_log`
```text
step 0: dom_visible=42, unique_total=21, newly_added=21, scroll_y=114198
step 1: dom_visible=38, unique_total=21, newly_added=0,  scroll_y=114688
step 2: dom_visible=40, unique_total=22, newly_added=1,  scroll_y=115178
step 3: dom_visible=40, unique_total=24, newly_added=2,  scroll_y=115668
step 4: dom_visible=38, unique_total=24, newly_added=0,  scroll_y=116158
step 5: dom_visible=40, unique_total=25, newly_added=1,  scroll_y=116648
```
*(Note: `dom_visible` ~40 vs `unique_total` 21 on step 0 is caused by nested `article`/`div[role="article"]` matches, automatically deduplicated by `Map` keyed on `post_id`.)*

### Sample `engagement_raw`
```text
2016919756440240479 Jan 29 {'reply': '948 Replies. Reply', 'retweet': '6995 reposts. Repost', 'like': '33687 Likes. Like', 'bookmark': 'Bookmark'}
2016919762924949631 Jan 29 {'reply': '16 Replies. Reply', 'retweet': '183 reposts. Repost', 'like': '1712 Likes. Like', 'bookmark': 'Bookmark'}
2016542480955535475 Jan 28 {'reply': '102 Replies. Reply', 'retweet': '855 reposts. Repost', 'like': '3348 Likes. Like', 'bookmark': 'Bookmark'}
```

---

## 8. Plan for Next Session — Make Capture Repeatable (Zero DevTools Pasting)

**Prompt to paste into your next fresh chat:**
> Read `/home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline/SESSION_HANDOFF.md` and let's implement repeatable X capture (choose `@playwright/cli` wrapper or minimal MV3 Chrome extension).

### Option A — `@playwright/cli` wrapper script (terminal/headless repeatable)
- Uses the already-installed `@playwright/cli` (`0.1.27`) with `--browser=chromium --persistent` (keeps its own Linux X login profile, separate from Windows Chrome).
- One-time interactive login into X in that persistent session (or check if X allows viewing the target public profile without login).
- Tiny shell/Python script runs:
  1. `playwright-cli -s=x open "<url>" --browser=chromium --persistent`
  2. `playwright-cli -s=x eval "<wrapped harpa_x_adapter.js>"` (runs via Playwright CDP — **not blocked by X's CSP**)
  3. `POST`s JSON directly to `http://127.0.0.1:8000/ingest/x`
  4. Runs `python audit.py`
  5. `playwright-cli -s=x close`

### Option B — Minimal MV3 Chrome extension (uses your real Windows Chrome login)
- Tiny unpacked extension (`manifest.json` + `content.js` + `background.js` / toolbar button) loaded via `chrome://extensions` → **Developer mode** → **Load unpacked**.
- Executes `harpa_x_adapter.js` directly as an extension-owned content script via `chrome.scripting.executeScript` (**never uses `eval`, so X's CSP cannot block it**).
- `background.js` `POST`s the JSON straight to `http://127.0.0.1:8000/ingest/x` (bypasses `x.com` CORS).
- One click on the extension icon on any X page → DuckDB + Parquet updated instantly, zero DevTools pasting, zero LLM calls.

### Secondary follow-ups (optional)
1. Increase `scrollBy` from `0.85 * innerHeight` to `1.5 * innerHeight` and tighten selector to avoid matching nested quote-articles (`dom_visible` ≈ `unique_total`).
2. Inspect the 1 `missing_text_count` row in `x_posts.parquet`.
3. Add a gated Layer 4 script exporting `audit.py` summary + top outlier posts for LLM qualitative analysis.
