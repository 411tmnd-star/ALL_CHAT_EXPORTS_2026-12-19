# Offer C — Systems & B2B Fixed-Price Engineering Packages

- **Pricing:** `$6,000–$15,000 USD` fixed-price per package (scoped by complexity & integration target)
- **Payment Terms:** `50%` upfront deposit via US ACH / Contra; `50%` on acceptance & repo handoff
- **Turnaround:** `2–4 weeks` per package with automated test suite & runbook
- **Live Proof URL:** https://411dev.vercel.app

---

## Package 1 — Headless Blender 5.2 `bpy` Factory (`$8,000–$15,000 USD`)
- **Problem Solved:** Manual 3D asset prep, inconsistent lighting/materials, and slow multi-SKU renders bottlenecking product launches.
- **Deliverables:**
  - Deterministic headless Blender `5.2` Python (`bpy`) pipeline with zero UI-thread dependencies (`test_no_bpy_ops` compliant).
  - Automated asset ingestion, canonical scaling/orientation, PBR/AgX lookdev rig, dual-LOD `GLB` export, and AOV/turntable QA sheets.
  - CLI runner + manifest-driven batch execution + automated regression tests.

## Package 2 — Playwright / CDP Data & Intelligence Pipeline (`$6,000–$10,000 USD`)
- **Problem Solved:** Fragile scraping scripts blocked by anti-bot heuristics, dynamic SPAs, or missing structured enrichment.
- **Deliverables:**
  - Resilient Playwright / Chrome DevTools Protocol (CDP) extraction & enrichment pipeline with proxy routing (`socks5h`), rate-limiting, and checkpointed state.
  - Normalized JSON/CSV/SQLite schema output ready for CRM, outbound qualification, or pricing intelligence.
  - Dockerized or `.venv`-isolated runner with retry logic, structured logging, and smoke tests.

## Package 3 — Custom Three.js / R3F Interactive Configurator (`$7,500–$14,000 USD`)
- **Problem Solved:** Static product pages fail to convert high-ticket or configurable SKUs where buyers need real-time 3D inspection.
- **Deliverables:**
  - `60 FPS` WebGL2 / React Three Fiber (`R3F`) interactive viewer embedded in Next.js or Shopify headless storefronts.
  - Real-time material/colorway switching, camera presets, hotspot annotations, and mobile-optimized compressed `GLB`/`SOG` asset loading.
  - Clean TypeScript component API + Vercel-ready production build.

---

## Acceptance & Handoff
- Full source code ownership transferred upon final milestone payment.
- Includes `14-day` post-handoff bugfix warranty and optional monthly maintenance retainer (`$1,000–$2,000/mo`).