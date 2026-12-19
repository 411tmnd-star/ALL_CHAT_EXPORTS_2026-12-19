# BUrticrazy / MAXIMUS / GPI — Master Forensic Round-Up & New-Session Handoff

> **Generated:** 2026-12-19  
> **Purpose:** Complete, self-contained baseline preserved outside the compacted conversation so you can safely delete the old chat and launch a clean new session starting at **Step A (A1 → A2 → A3 → A4) → Human Review Gate → Local-First SQLite Research → Finalize & Prove Full GPI on `BS-RINGER-001` → `BS-POLO-001` (`69_polo`)**.  
> **Persistent Local Cache:** All `45 MB` of downloaded forensic artifacts from the previous session have been preserved at `/home/burtidev/.gemini/antigravity/scratch/burticrazy_forensic_baseline/` alongside `/home/burtidev/.gemini/antigravity/scratch/arrange_BS_RINGER_001/`.

---

## 1. Where the SQLite Databases Come In (Clearing Up the Confusion)

There are **two completely different SQLite databases** in this project. Keeping their roles separate makes the workflow clean, fast, and deterministic:

| Database | Location & Size | What It Contains | When It Is Used |
| :--- | :--- | :--- | :--- |
| **`phase0b_partial_base.sqlite`** *(File & Code Inventory)* | Local: `/home/burtidev/.gemini/antigravity/scratch/burticrazy_forensic_baseline/phase0b_local/phase0b_partial_base.sqlite` (`17.6 MB`) | `23` GitHub repos (`40,318` branch-blobs), `1,123` `BUrticrazy` visuals, `23` human-pruned rows (paired with `phase0b_checkpoint_state.json` for Drive Zones `1–28`). | **During Step A (Assembly & Audit)** — to verify file hashes, deduplicate Drive vs. GitHub, and locate exact Drive file IDs without re-crawling. |
| **`unified_knowledge.db`** *(Local Research & Decision Memory)* | Google Drive ID: `1ghkJ5cdnAU2u3q3Z595yyMZR5uJnq841` (`452.1 MB`, 0-byte `-wal`) | Your local LLM Takeout & research corpus: **`2,341` conversations**, **`34,681` unique messages** (`messages_fts`), and **`145,166` `research_cards`** (`research_fts`). | **Right AFTER Human Review (Research Phase)** — queried **first** before any web search! |

### Exact Placement of `unified_knowledge.db` in the New-Session Workflow

```text
Step A1–A4: Assemble Plane B Authority + Vendor All Ringer Text Files + Close Visual/Audit Gates + Stamp Two-State Ledger
      │
      ▼
[ HUMAN REVIEW GATE ]
  You review the complete AS_BUILT_FROZEN_TRUTH vs. DELTA_TO_GPI_CANON for BS-RINGER-001
  and approve the exact list of open math/geometry/code questions to solve.
      │
      ▼
[ LOCAL-FIRST RESEARCH — unified_knowledge.db (SQLite) + Local/Drive Specs ]
  1. Python runs targeted FTS5 SQL queries (e.g., BS_RINGER_001_TAKEOUT_FINGERPRINT.sql)
     against messages_fts (filtered to occurrences.branch='main' & conversations.excluded=0)
     and research_fts (145,166 research_cards).
  2. LLM reads only the retrieved high-signal conversation threads & research cards
     to extract past math, geometry formulas, failed experiments, and design decisions.
  3. Wide web search is SKIPPED unless a specific engineering question is genuinely absent
     from unified_knowledge.db + local Drive/GitHub specs.
      │
      ▼
[ FINALIZE & PROVE FULL GPI END-TO-END ON BS-RINGER-001 ]
  Fix all errors (code, math, 2D pattern geometry, closed-ring rib knit bands replacing
  tri_mats sawtooth, frozen Maximus V2 drape, dual-UV proof) until full GPI is proven on Ringer.
      │
      ▼
[ STEP B: BS-POLO-001 (69_polo__dressedon3dmodel) ]
  Repeat the proven GPI pipeline on Polo (2D Cutouts → Baseline 1 + Deterministic Texture →
  Baseline 2 Dual-Mannequin → Poses / 360° Spin / Motion Reels).
```

> **Key Principle:** You are **not** dumping Takeouts into a vault or browsing SQLite blindly. Python handles deterministic retrieval (`messages_fts` + `research_fts`), and the LLM sits on top to read conversation flow and synthesize the exact engineering truth you already researched in past sessions.

---

## 2. Non-Negotiable Rules & Five Locked Architectural Laws

### Hard Safety Boundaries
1. **Zero mutations** inside `My Drive/ BUrticrazy` (`1QSz7pUSywGVgrOtfjLKGNplCfxRM-DlN` — note the leading space).
2. **No GitHub commits/pushes or Vercel deploys** until verification, secret-scanning, and LFS gates pass (and then only to isolated `recovery/*` branches).
3. **Zero GPU burn** for indexing/forensics (CPU-only; `0` GPU CU/hr). Currently `0` active Colab sessions, `186.97` compute units remaining.
4. **Security Cleanup Still Needed by User:** Empty Google Drive Trash (to permanently purge `BUrticrazy_Phase0B_Global_Index_v2_MOBILE_TEMP_CPU.ipynb`, already trashed via CLI) and revoke the temporary GitHub PAT pasted earlier.

### Five Locked Architectural Laws (Gold-Standard Capsule Contract)
1. **Binary / Text Split (No Phantom Recovery):** Physically vendor **100% of unique text artifacts** (`.py`, `.json`, `.md`, `.yaml`, `.sql`, `.txt`, `.sh`) inside each capsule. Use zero-byte Google Drive shortcuts **only** for heavy binaries (`>1 MB` `.blend`, `.npz`, `.glb`, `.png`, `.mp4`).
2. **Central `00_PLANE_B_ENGINE_AUTHORITY/`:** Keep shared core engines in one canonical registry instead of duplicating `100 KB+` solvers across 15 capsules. Pin the exact `engine_sha256` inside each SKU's `01_BUILD_MANIFEST.json`.
3. **3-Way Disposition Matrix (Never Discard Valuable Shaders):**
   - `CANONICAL_SKU_KEEP` → active garment capsule
   - `CAPABILITY_HARVEST_R&D` → `00_CAPABILITY_HARVEST_LAB/` (e.g., deterministic heavy-pile knitwear shader from `rebake_ringer_knitted_glb.py`)
   - `TRUE_FAILURE_NEGATIVE_CONSTRAINT` → `Triesthatfailed` (explicit banned regressions ledger)
4. **Two-State Ledger per Capsule:** Every capsule tracks:
   - `AS_BUILT_FROZEN_TRUTH` (what historically ran and produced verified outputs)
   - `DELTA_TO_GPI_CANON` (`X_missing` — exact code/math/geometry gaps to reach full GPI)
5. **Local-First Research (`unified_knowledge.db`):** Always query `unified_knowledge.db` + local/Drive specs after Human Review before doing any web search.

---

## 3. Complete Summary of All Completed Inspections

### 3.1 Live Google Drive & Phase 0B Freeze (Frozen Cleanly at Zone 29)
- **`My Drive/ BUrticrazy`** (`1QSz7pUSywGVgrOtfjLKGNplCfxRM-DlN`): **15 human-curated buckets + 27 ungrouped root files = `1,123` files** (`22–23` human-pruned since Stage A's `1,145`).
- **`My Drive/BUrticrazy_FORENSIC_WORK/`** (`1kcqO79yctVI5lctx0Wk7lTauDeOhc5E5`): Holds Stage A (`00`–`04`, `11`, `contact_sheets/`), `PHASE0A_RECON/`, and `PHASE0B_GLOBAL_INDEX/CHECKPOINT/` (`1edozc8X_MB7mvFYQi5qPCxJiLTLuuPTg`).
- **Crawl Frozen at Zone 29 (`411d3v_Docs_411sesh`, 12,046 files):** Stopped before Zone 30 wasted hours on personal ZIPs (`For Rohan.zip`, `For Dr. X.zip`, `html2pdf.zip`, `gemini_takeout_split.zip`). Zones `30–56` are left untouched unless a specific missing `.npz`/`.blend` is needed later.
- **Signal-vs-Noise Deduplication (`zones1to28_dedup_triage.csv`):**
  - `7,028` raw Drive code/3D entries (Zones `1–28`) collapsed to **`4,237` unique blobs** (`2,791` exact duplicates removed) against `40,318` GitHub blobs:
    - `1_ALREADY_IN_GITHUB_SAFE_IGNORE`: `1,194`
    - `2_DRIFTED_VS_GITHUB_HUMAN_REVIEW`: `287`
    - `3_UNIQUE_DRIVE_3D_AND_NOTEBOOKS`: `554` (`.npz`: 246, `.glb`: 110, `.ipynb`: 89, `.blend`: 86, `.bsrs`: 12, `.fbx`: 7, `.obj`: 4)
    - `4_UNIQUE_DRIVE_ONLY_CODE`: `561` (`220` genuine first-party `.py`: `212` `Codeburts`, `7` `corrections`, `1` `411_motion_study`; `284` third-party clones `GS-VTON`/`GaussianWardrobe`/`GaussianVTON`)
    - `5_UNIQUE_DRIVE_ONLY_CONFIG_JSON`: `572`
    - `6_DOCS_TEXT_SVG_LOW_SIGNAL`: `1,069`

### 3.2 Phase 1 Vault Scaffold — Live on Google Drive (`16/16` Folders Created)
- Root: `My Drive/BUrticrazy_INTELLIGENT_VAULT/` (`1EzaMVGWh5C1wqGAFC-Ts8lIQKAsFK_ST`)
- Control: `00_VAULT_CONTROL` (`1TjmDhGwlBMvEvxBSWH0fAHMf60Jk7Y8q`)
- Ringer Capsule: `Bsringer__on3dmodels__plainshirtsbuilds` (`1thfeofMw7s1EIC3FNsPdKaJc5gpyZB_s`)
- Full ID map saved in `/home/burtidev/.gemini/antigravity/scratch/burticrazy_forensic_baseline/vault_ids.json` and `TOPOLOGICAL_BUILD_ORDER.md`.

### 3.3 ChatGPT Direct GitHub Audit (`14` Core Repos / `44` Branches)
- Saved at `burticrazy_forensic_baseline/chatgpt_github_audit_summary.json`.
- **`Zipengine` (`VERIFIED_COMPLETE`):** `MAXIMUS_CANON_KEEP@main:03_ENGINE_CORE/gpu_core/zipper_engine.py` + `m7_zipper_macro.py` + `test_zipper_engine.py` (data API + `io_ops_gateway.py`).
- **`Rhinestoneeng` (`PARTIAL`):** `32` Python files in `MAXIMUS_CANON_KEEP@main:03_ENGINE_CORE/gpu_core/rhinestone_lab/` (`placement_v2.py`, `rhs_format.py` BSRS v1.1/v1.2, `engineering_validation.py`, `verify_independent.py`). Missing downstream `chaton_v1.params.json` and `camp_shirt_master.blend` in `MAXIMUS_FACTORY@cloud/merchandise-render-toolchain-2026-12-03`.
- **`Otherbuilds` / `FBL-008` (`PARTIAL`):** `repair_all_8_skus.py` (`1,037` lines) + `repaired_sku_manifest.json` on `MAXIMUS_CANON_KEEP@main`; `FBL008_REPORT.txt` passing for Camp & Rugby Polo on `better_Style_platform@fix/fbl008-camp-rerender`, but storefront rerender not promoted.
- **`Catalogcurated` (`PARTIAL`):** `maximus.catalog_slots/2` has `14` `bare_placeholder` entries; viewer is Three.js r170 WebGL2 (not r180–r188 WebGPU); production not deployed.
- **`MAXIMUS_FACTORY@cloud/merchandise-render-toolchain-2026-12-03`:** Real compiler/orchestrator (`parametric_tailor.py`, `factory_cpu.py`), but missing `01_BODY_AUTHORITY/`, `04_PACKETS/`, `05_DELIVERABLES/`.
- **Total SKUs in GitHub job/config trees:** `28` unique SKUs (`BS`: 9, `SWC`: 11, `HF`: 8).

### 3.4 Upstream GPI Architecture Deep Ingestion (All 4 Drive Docs Verified)
- Preserved in `burticrazy_forensic_baseline/gpi_docs/` (`Gpi.md`, `MAXIMUS_GPI_CHECKPOINT_2026-12-14.md`, `master_disposition_3plane.md`, `gpi_v1.txt` — `6,067` lines).
- **3-Plane Architecture:**
  - **Plane A (Upstream GPI):** Brand-neutral 2D Pattern Intelligence (`Direction A` cutout parsing + `Direction B` parametric construction + cross-source reconciliation → sealed 2D truth).
  - **Plane B (Downstream Maximus):** Deterministic 3D garment compilation, frozen body authority, physics draping (`SolverVBD`), hardware/deco attachment, and rendering.
  - **Plane C (Brand/Media Adapters):** Storefront slots, lookbooks, marketing renders.
- **Proven Pre-Wipe Milestones Surviving in `gpi_v1.txt`:**
  - `verify_gpi_v1.py` (6 sealed JSON schemas, 8 Layer B verification domains)
  - `GKP-SHIRT-001 v1.1.0` (`layer_a`, `layer_b`, `repeatability`: **PASS**)
  - `CLOSURE3_BASELINE1_V1_1_TRUE_2D_METRIC_3D_SHIRT` (`two_run_cpu_bitwise_repeatability`: **PASS**, `route_b_dxf_svg_adapter.py`)
  - `baseline2_maximus_drape` (`BASELINE_2_PRE_SIM_GATE_PASS` with `emit_garment_block.py` + `uv_to_welded_map`)

### 3.5 `chaton_v1` Live Pure-Python Math Audit
- Preserved in `burticrazy_forensic_baseline/gpi_bridge/` (`chaton_v1.params.json`, `build_chaton.py`, `chaton_geometry.py`, `chaton.js`).
- **Verified Geometry:** `verts=24`, `tris=44`, `edges=66`, `watertight=True`, `consistent_outward_winding=True`, `euler_char=2`, `unique_face_normals=26`.
- **Open Defects:** `crown_angle_deg=48.81°` (too steep vs. Swarovski 2058/2088 `~35°` target); `chaton_v1.params.json` & `.glb` missing from `MAXIMUS_CANON_KEEP@main` (found in `human-engine@feature/imigea-pose-environment` + 16 Drive copies); `build_chaton.py` violates `test_no_bpy_ops.py`.

### 3.6 Triage Card #2 — `DRIFTED_CORE_ENGINES` AST + Unified Diffs (All 7 Engines)
Preserved in `burticrazy_forensic_baseline/drifted_engines/`:

| Engine | Verdict | Proof |
| :--- | :--- | :--- |
| **`run_phase3_c0_sku.py`** | **`DRIVE_WINS_CRITICAL`** | Drive `108,393 B` (`1yqkPfwkVr_UC30dwUJFg8zDY6FjAi8zu`, `2,268` lines, `51` symbols) vs. GitHub `16,216 B` (`+1,938/-25`, `44` new symbols, `0` lost — full N-layer double-wall SolverVBD + rigid hardware followers). |
| **`newton_cloth_template.py`** | **`DRIVE_WINS_CRITICAL`** | Drive `session411` `85,280 B` (`13qSlirMc0PkaUCQq_UD73LcYp8ktONbm`, `1,691` lines, `32` symbols) vs. GitHub `76,509 B` (`+193/-12`, adds `audit_vbd_mesh_conditioning` + `solve_morph_drape_m5m6`, `0` lost). |
| **`parametric_tailor.py`** | **`GITHUB_MAIN_WINS`** | GitHub `63,594 B` vs. Drive `59,879 B` (adds `clearance_validation`). |
| **`render_sku.py`** | **`GITHUB_MAIN_WINS`** | GitHub `36,779 B` vs. Drive `36,394 B` (removes `bpy.ops`, routes through `io_ops_gateway`). |
| **`zipper_engine.py`** | **`GITHUB_MAIN_MATCH`** | `81,404 B` (`22f53699`) matches `MAXIMUS_CANON_KEEP@main` verbatim. |
| **`m7_zipper_macro.py`** | **`GITHUB_MAIN_MATCH`** | `31,149 B` (`dca09396`) matches `MAXIMUS_CANON_KEEP@main` verbatim. |
| **`placement_v2.py`** | **`GITHUB_MAIN_MATCH`** | `46,251 B` (`ad4d1904`) matches `MAXIMUS_CANON_KEEP@main` verbatim. |

### 3.7 `BS-RINGER-001` Deep Visual & 4-Generation Code Audit
- **Visual Inventory:** `150` files (`199.81 MB`) in `Bsringer/on3dmodels/plainshirtsbuilds` (`1j-F1LeYmKq2IJLOhUh-gD1Kk2Fs-dPVG`); `7` milestone renders pixel-inspected (`burticrazy_forensic_baseline/bsringer_visuals/`).
- **Local Staging:** `40/40` GitHub `BS-RINGER-001` files pulled into `/home/burtidev/.gemini/antigravity/scratch/arrange_BS_RINGER_001/` (`arrange_BS_RINGER_001.tar.gz`, `181.4 KB`), plus `visual_outputs_register.csv`, `locked_human_additions_manifest.json`, `BS_RINGER_001_TAKEOUT_FINGERPRINT.sql`, and `populate_bsringer_vault_drive.py`.
- **Pixel-to-Code Root Cause Proven:**
  - **Gen 1 (`tools/ringer_tee_pilot/`, `GF-017_ringer_tee.json`):** True 7-panel 2D sewing (`58=58` neck, `28=28` cuff) + 4 documented negative constraints (`4,445` zero-area snap tris silently skip cloth; `Solidify even_offset=ON` throws `14.6 cm` shoulder spike; `CorrectiveSmooth 1.0×40` flattens collar; `sheen *= 1 - ink_alpha` prevents grey ink).
  - **Gen 3 (`rebake_ringer_knitted_glb.py`, `06_nov22_knitted_cycles_verify.png`):** User loves the deterministic tactile heavy-pile texture ("giving Kanye Donda"). **Reclassified to `CAPABILITY_HARVEST_R&D`** (`00_CAPABILITY_HARVEST_LAB/knitwear_and_yarn_displacement/`), NOT `Triesthatfailed`.
  - **Gen 4 (`repair_all_8_skus.py` L235–238):** Fixed arm/axilla clipping on frozen Maximus V2 (Dec 7 & Dec 16 proofs), **but** collapsed the tee into a single `9,752`-vert welded shell (`hero_ringer_shell.npz`) and painted trim via per-triangle `tri_mats` → caused sawtooth collar/cuff steps and a thin raw neckline rim.
- **Pointer-Only Trap Caught:** The `20` Drive-only Ringer additions were previously stored only as Drive IDs in `locked_human_additions_manifest.json` (`tar.gz` grew only `+2.8 KB`). **Step A2 fixes this** by physically downloading every text file.

---

## 4. Exact New-Session Execution Roadmap

### Step A — Complete `BS-RINGER-001` Forensic Assembly (Zero Edits to Code Yet)
- **A1 — Build `00_PLANE_B_ENGINE_AUTHORITY/`:**
  - Place all **9 canonical engine winners** into `00_PLANE_B_ENGINE_AUTHORITY/`:
    `run_phase3_c0_sku.py` (`108.4 KB`), `newton_cloth_template.py` (`85.3 KB`), `colab_morph_drape_sku.py` (`11.8 KB`), `test_m5m6_vbd_upgrades.py` (`2.4 KB`), `parametric_tailor.py` (`63.6 KB`), `render_sku.py` (`36.8 KB`), `zipper_engine.py` (`81.4 KB`), `m7_zipper_macro.py` (`31.1 KB`), `placement_v2.py` (`46.3 KB`).
  - Write `PLANE_B_CANON_MANIFEST.json` with SHA-256 hashes and pin them inside `arrange_BS_RINGER_001/01_BUILD_MANIFEST.json`.
- **A2 — Physically Vendor All Missing Drive-Only `BS-RINGER-001` Text Files** into `/home/burtidev/.gemini/antigravity/scratch/arrange_BS_RINGER_001/`:
  - `06_CODE_AND_CONFIGS/`: `colab_l4_render_ringer_hero.py` (`10gAJjrqwvRYAgoYtFdB79g2kA0yd6myM`), `dossier_ringer.py` (`1pj4Gx-fASPI5UcDoLi46P23zDEbFWfzZ`), `build_ringer_render_packet.py` (`17cmlyw9UxUPiLeDgm_5oK2wg4qdjkiVN`), `build_hero_proof_packet.py` (`1WNxmSK8sViV-5RumfB4JRpD0lLfP0UKM`), `audit_ringer_preflight.py` (`1xJQ4QTh882zSzbhAOVl7I-BDNOsmwJoF`), `inspect_ringer_blend.py` (`13byFgEMMAYiFi7X-0Sw9xGDJkr2VcEFD`), `inspect_ringer_mats.py` (`1HS4Y2BMwhmuXxcP8zZzEdI8ObGHRaKt3`).
  - `03_RESEARCH_AND_SPECS/` & `08_COLAB_RUNS_AND_LOGS/`: `bs_ringer_001_option2a_audit.md` (`1w7JZolKYr3qMKIqQVReuvtFPdYrXqxMT`), `GARMENT_ENGINE_INVESTIGATION/.../RINGER_TEE_GF-017_BS-RINGER-001/{GARMENT_PROFILE,KNOWN_ISSUES,GEOMETRY_AND_MESH_ANALYSIS}.md`, `BS-RINGER-001_{athletic_proof,fashion_proof,render}_report.json`, all 3 `BS-RINGER-001/{M1,M2,M3}/render_log.json`, `C0_GATE_REPORT.json` (`1vc8XWbiSJx5e840CvrRVcOducFrpJddK`), `SKU_COMPLETE.json` (`1_pghNBaQNLC0MzJ4PHfcXvvJzVT8nynv`), `SKU_ERROR.json` (`16WpH4VdIY-xuUI6Ebujd-O1nZv0qjNUm`, `1D3l1_JIn6-fWV3rXkWOi4zJD7I4vZaJI`), `ringer_armscye.json` (`1DGAu1iJquDdtlDikWSqUckgwa_mzjfTI`), `ringer_rebuild_vs_master.json` (`1zXjQ-W4Jxxo7-JDUJftjxnRfbG1QIQZY`).
- **A3 — Close Visual & Root-Cause Gates + Capability Harvest:**
  - Pixel-inspect Nov 15 high-res batch (`001005`–`001032`), Nov 21 `still_01_front.png`, Dec 16 `still_01_front.jpg`.
  - Inspect `rebake_ringer_knitted_glb.py` (`47.8 KB`) and extract its deterministic procedural texture pipeline into `00_CAPABILITY_HARVEST_LAB/knitwear_and_yarn_displacement/`.
  - Read `bs_ringer_001_option2a_audit.md`, `build_hero_proof_packet.py`, and `SKU_ERROR.json` to document the C0 Canary error, Option 2A pivot, and `hero_ringer_shell.npz` provenance.
- **A4 — Stamp Two-State Ledger & Rebuild `arrange_BS_RINGER_001.tar.gz`:**
  - Write `AS_BUILT_FROZEN_TRUTH` vs. `DELTA_TO_GPI_CANON` (`X_missing`) into `01_BUILD_MANIFEST.json`, rebuild the tarball, and verify zero phantom pointers.

### ⏸️ HUMAN REVIEW GATE (Mandatory Pause After A4)
- Present the complete `BS-RINGER-001` evidence packet, `AS_BUILT_FROZEN_TRUTH` vs. `DELTA_TO_GPI_CANON`, and the exact list of open math/geometry/code questions for your sign-off.

### Local-First Research Phase (SQLite `unified_knowledge.db`)
- Mount/download `unified_knowledge.db` (`1ghkJ5cdnAU2u3q3Z595yyMZR5uJnq841`, `452.1 MB`) and run `BS_RINGER_001_TAKEOUT_FINGERPRINT.sql` + targeted `research_fts` queries against `145,166` `research_cards` and `34,681` messages (`branch='main'`, `excluded=0`).
- Resolve every open math, pattern-construction, seam/rib-band, and shader question **locally first**. Only touch web search if a specific gap is genuinely missing from `unified_knowledge.db` and Drive/GitHub specs.

### Finalize & Prove Full GPI End-to-End on `BS-RINGER-001` First
- Fix all errors (code, math, 2D pattern geometry, closed-ring `260gsm_rib_knit` neck/cuff bands replacing `tri_mats` sawtooth, frozen Maximus V2 drape, dual-UV proof) and pass all GPI Layer A + Layer B + Baseline 1 + Baseline 2 gates on **`BS-RINGER-001` first**.
- Only after Ringer is 100% proven end-to-end, move to **Step B (`BS-POLO-001` / `69_polo__dressedon3dmodel`)**.

---

## 5. Copy-Paste Kickoff Prompt for Your New Session

```text
Read /home/burtidev/.gemini/antigravity/scratch/BURTICRAZY_MASTER_ROUNDUP_AND_HANDOFF.md completely.
All preserved forensic caches are in /home/burtidev/.gemini/antigravity/scratch/burticrazy_forensic_baseline/ and the staged Ringer capsule is in /home/burtidev/.gemini/antigravity/scratch/arrange_BS_RINGER_001/.

Execute Step A (A1, A2, A3, A4) cleanly in order, obeying all 5 locked architectural laws and zero-mutation safety boundaries.
Pause at the HUMAN REVIEW GATE after A4 so I can review the complete AS_BUILT_FROZEN_TRUTH vs. DELTA_TO_GPI_CANON packet.
Do NOT do wide web research—after my Human Review sign-off, we will run local-first research against unified_knowledge.db (Drive ID: 1ghkJ5cdnAU2u3q3Z595yyMZR5uJnq841) and local specs, then fix all code/math/geometry errors to prove full GPI end-to-end on BS-RINGER-001 first before touching BS-POLO-001.
```
