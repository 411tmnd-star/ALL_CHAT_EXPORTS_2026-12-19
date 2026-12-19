# X Local Capture (Minimal MV3 Chrome Extension)

One-click toolbar extension that uses your existing Windows Chrome X login, runs deterministic DOM harvesting in an isolated world (immune to X's CSP), and `POST`s directly from the service worker to `http://127.0.0.1:8000/ingest/x` (bypasses X's CORS).

## Install in Windows Chrome
1. Open `chrome://extensions`
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked**.
4. Select either:
   - Directly from WSL2: `\\wsl.localhost\Ubuntu-24.04\home\burtidev\.gemini\antigravity\scratch\harpa_x_pipeline\chrome_extension`
   - *(Or copy the `chrome_extension` folder to Windows, e.g. `C:\Users\411dev\tools\x_local_capture`, and load that copy if Chrome prefers local NTFS paths.)*
5. Pin **X Local Capture** to the Chrome toolbar.

## Use
1. Start the local server in WSL2:
   ```bash
   cd /home/burtidev/.gemini/antigravity/scratch/harpa_x_pipeline
   .venv/bin/python ingest_server.py
   ```
2. Open any `https://x.com/...` page in Windows Chrome where posts are visible.
3. Click the **X Local Capture** toolbar icon.
   - `...` (amber): scrolling & harvesting DOM
   - `POST` (blue): sending JSON batch to `127.0.0.1:8000/ingest/x`
   - `<N>` (green): saved `<N>` unique posts (hover icon for missing text & stalled scroll details)
   - `ERR` (red): hover icon or check `chrome://extensions` → **Inspect views: service worker**
4. Audit in WSL2:
   ```bash
   .venv/bin/python audit.py
   ```

## Files
- `manifest.json` — MV3 least-privilege manifest (`activeTab`, `scripting`, `host_permissions` for `http://127.0.0.1:8000/*`)
- `background.js` — Service worker (`chrome.action.onClicked` → `executeScript` → `fetch`)
- `capture.js` — Self-contained async IIFE with the 2026 X DOM selectors (mirrors `../harpa_x_adapter.js`)
- `icons/` — Minimal 16/48/128 toolbar icons
