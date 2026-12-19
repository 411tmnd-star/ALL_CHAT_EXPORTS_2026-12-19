Your two core recovery collections are live and intact on Google Drive—**7,332 code/3D files (2,865.0 MB)** inside My Drive/411\_ALL\_BUILD\_CODE\_RECOVERY and **2,165 visual files (2,976.9 MB)** inside My Drive/411\_ALL\_BUILD\_VISUAL\_OUTPUTS—with **7,240 exact duplicate images (\~2.0 GB)** cleared to Drive Trash. Because Phase 4 was stopped partway through Pass 1, My Drive/411\_FORENSIC\_RECOVERY\_AUDITS exists as an empty folder right now (no audit CSVs were uploaded yet), and zero files were modified during this read-only dive.

## **1\. Code Deep Dive: Arrangement Inside 411\_ALL\_BUILD\_CODE\_RECOVERY**

Inspecting the live folder tree revealed one important structural quirk before you open anything: **every top-level project bucket is double-nested one level deep** (for example, MAXIMUS\_CANON\_KEEP/MAXIMUS\_CANON\_KEEP/... and UNKNOWN/UNKNOWN/...), because the surgical move pass prepended the project group name onto paths that already carried that prefix. All original relative subfolder trees sit cleanly inside that second level.  
Your **7,332 recovered files** (5,856 source/config files, 910 specs/manifests, 449 native .blend/.npz/3D meshes, 101 notebooks, and 16 build .zip packets) are arranged across **21 top-level buckets**, which collapse naturally into **6 functional clusters**:

| Code Cluster | Folders Inside 411\_ALL\_BUILD\_CODE\_RECOVERY | Key Source Roots & Contents Inside | Role in Your Stack |
| :---- | :---- | :---- | :---- |
| **1\. Mannequin Lineage (Gen 0 → V2 Canon)** | MANNEQUIN\_GEN0\_MPFB\_HUMAN\_BUILD, MANNEQUIN\_CANON\_EARLY, MAXIMUS\_STAGE3\_ENGINEERING, MAXIMUS\_CANON\_KEEP | human\_build (93 files; MPFB 2.0.18 origin, mpfb\_male\_base.blend), 411theCANON, stage3\_engineering (385 files; Stage 3/M01B .blend & walk rigs), 01\_MAXIMUS\_CANON\_KEEP (MAXIMUS\_CLOUD\_HANDOFF) | **Body Authority Lineage → Frozen V2 Canon** (traceable progression to your 13,380-vert / 152-bone frozen Maximus V2 body) |
| **2\. Maximus Factory & GPU Engines** | MAXIMUS\_FACTORY\_GPU, MAXIMUS\_RELATED, MAXIMUS\_GPU\_RUNS\_AND\_PROOFS, UNKNOWN *(core engine folders)* | MAXIMUS\_FACTORY\_GPU (165 files; factory\_gpu.py, canary configs), MAXIMUS\_FACTORY (429) & maximus\_v2 (233) inside MAXIMUS\_RELATED, 03\_GPU\_RUNS\_AND\_PROOFS (M5/M6 proof packets), plus 03\_ENGINE (479), COLAB\_HEAVY (295), and out\_fbl\_008 (52) inside UNKNOWN | **Downstream Simulation, Physics & GPU Execution Spine** (Newton/Warp cloth runners, Blender workers, M5/M6 & Wave 1 job packets) |
| **3\. Garment Catalog, Blocks & Decoration** | BETTER\_STYLE\_RELATED, BETTER\_STYLE\_CATALOG, BETTER\_STYLE\_COLAB\_MANNEQUIN\_CATALOGUE, BETTER\_STYLE\_RINGER\_EARLY, MERCH\_BETTERSTYLE\_SWC, 1\_MINE\_FORGE\_AND\_ROBOTICS, UNKNOWN *(SKU & store folders)* | better\_style\_execution\_workspace (3,043 files — largest single root), 02\_BETTER\_STYLE\_CATALOG (286), COLAB\_RESULTS (99-render PASS manifests), BS-RINGER-001, merch, 1\_MINE/10\_FORGE\_better\_style (663; geometry prototypes, P3\_pose\_swing\_twist), plus appearance\_variants (339), rhinestone\_lab (254), and storefront inside UNKNOWN | **Brand Adapter, Legacy Masters & Downstream Storefront/Decoration** (Better Style catalog assets, GEIL/registry copies, rhinestone placement, web storefront) |
| **4\. Governance, Specs & Audits** | MAXIMUS\_GOVERNANCE, MAXIMUS\_SPECS\_AND\_AUDITS | 00\_GOVERNANCE\_AND\_INDEX, 04\_SPECS\_AND\_AUDITS (225 files; architecture specs, preflight/audit logs) | **Historical Audit & Contract Ledger** |
| **5\. Colab Execution & Utilities** | COLAB\_NOTEBOOKS, COLAB\_CAPABILITY, HISTORICAL\_OUTPUTS | Colab Notebooks (75 moved notebooks; Untitled28.ipynb & recovery notebooks left protected in place), colab\_capability, outputs | **Run History & Cloud Helpers** |
| **6\. Adjacent Media & Film Engines (Non-GPI)** | 4041\_MECHMIX\_BURTI\_OPTIX, 411\_MOTION\_STUDY\_LAUNCH\_FILM, UNKNOWN *(client/tech folders)* | 4041\_MechMix (demucs, ben2\_base, wan22, seedvr2, optix\_product\_pack), 411\_motion\_study (launch film specs/scripts), plus burst01\_client\_bundle, Lasttech, 3d merch tech inside UNKNOWN | **Downstream Media / Commercial Presentation Consumers** (keep decoupled from GPI core) |

**Critical Plane Distinction (Drive vs. Local WSL):** Your Drive code recovery holds **Maximus Factory, Better Style, Mannequin Lineage, GPU Packets, and Legacy Builders**—it does **not** hold the authoritative copy of your sealed **GPI v1.0.0** runtime. Per your verified checkpoints, the live authoritative GPI stack (phase2d\_deliverable3\_v1 sealed schemas \+ verify\_gpi\_v1.py, GKP-SHIRT-001 v1.1.0, shirt\_base\_measurements\_v1\_2.json, and Baseline 1 v1.1) and your canonical repo (MAXIMUS\_CANON\_KEEP) live on your **Local PC / Ubuntu WSL (\~/systems/gpi\_v1/ and C:\\Users\\USER\\Documents\\MAXIMUS\_CANON\_KEEP)**. Treat Drive's 411\_ALL\_BUILD\_CODE\_RECOVERY as the **historical & cloud-execution archive** that feeds reference code and binary assets into that canonical spine—never as a competing fork of MAXIMUS\_CANON\_KEEP.

## **2\. Visual Output Deep Dive: Inside 411\_ALL\_BUILD\_VISUAL\_OUTPUTS**

All **2,165 visual files (2,976.9 MB)** sit strictly flat in one chronological sequence (000001\_\_YYYY-MM-DD\_\_\<name\>\_\_\<id8\>.ext) spanning 2026-10-25 through 2026-12-17.

### **A. Verified Engineering Visual Signal (1,331 High-Signal Artifacts)**

> * **3D Garment Mockups (425):** Standalone floating tees, rugby polos, camp shirts, collar/placket close-ups, UV/mesh checks, and proof sheets (better\_style\_execution\_workspace, 02\_BETTER\_STYLE\_CATALOG, BS-RINGER-001, Mybuildthatareburst).  
> * **Dressed Mannequin Outputs (350):** Full catalog Cycles GPU renders (COLAB\_RESULTS — 99 passing renders across BS-POLO-001, BS-CAMP-001, BS-CAMP-002, BS-RINGER-001 on M1–M3), Wave 1 tank/trouser hero plates, M5/M6 ringer 6-angle proof sheets, and MAXIMUS\_FACTORY\_GPU canary deliverables.  
> * **Mannequin Generation History (233 dedicated \+ 537 tagged across dressing/exports \= 770 total lineage artifacts):**  
  * **Gen 0 (Earliest MPFB):** human\_build (2026-10-27 onward) — origin of the 13,380-vertex male base.  
  * **Gen 1 (V1 / M01B / Stage 3):** 411theCANON, stage3\_engineering (2026-11-07 to 11-08) — morphed, rigged, and walking mannequin tests.  
  * **Gen 2 (Maximus V2 Grades):** maximus\_v2, maximus, 02\_BETTER\_STYLE\_CATALOG (2026-11-15 to 12-14) — dual M1/M2 proofs, M3 bust renders, Fashion and Athletic frozen-mannequin 6-angle sheets, and 360° bare spin/split reels.  
> * **3D Deliverable Exports (232 .glb/.gltf):** Exported mannequins, walk cycles, garments, and collar surfaces ready for visual inspection.  
> * **Technical Presentation PDFs & Engineering Videos (59 PDFs \+ 32 videos):** Includes genuine lookbooks/tech packs (such as Betterstyle\_White\_Tank\_and\_Denim\_Shorts\_Set.pdf), 3D Fashion Catalog Engine Architecture.pdf, turntable reels (ringer\_swag01, maximus\_bare\_spin\_360), and client proof clips (burst01\_client\_bundle).

### **B. Known Noise Still Mixed Into the Flat Folder (Read-Only Observation)**

Sampling the live folder revealed why OTHER\_ENGINEERING\_VISUAL reached 834 files:

> * **WhatsApp & Phone Reference Photos:** Files like WhatsApp\_Image\_2026-11-28...jpeg, IMG-20261115-WA...jpg, and IMG\_3390.JPG (which sat inside merch or Mybuildthatareburst) passed the filter because only whatsapp video—not whatsapp image—was excluded.  
> * **AI Concept Images & Research PDFs:** Files like Gemini\_Generated\_Image\_...jpg and large paper PDFs (arXiv-2409.08189\_Gaussian-Garments.pdf, 30.4 MB; document\_3\_1.pdf, 49.0 MB) were pulled in because they sat inside confirmed build folders or matched garment/3d PDF tokens.  
> * **Zero Impact on Baseline Integrity:** None of those harm your recovered builds—just treat 000001–002165 as **\~1,330 core 3D/mannequin/garment builds \+ \~830 mixed reference/concept/WhatsApp plates** when browsing.

## **3\. Unified Baseline Map: Connecting Every Project Into One GPI → Maximus Spine**

The architectural conclusion from your notebook and this Drive audit is identical: **do not build a new factory, and do not scatter new work across Drive folders.** Every recovered asset maps cleanly onto one single-track spine starting upstream at **GPI** and flowing downward into **Maximus Factory** and **Commercial/Media Delivery**:  
\[PLANE A: UPSTREAM GPI CORE — Local WSL \~/systems/gpi\_v1/ (Authoritative)\]  
  1\. Acquire & Source Registry  (19 audited sources; MIT FreeSewing \+ CC-BY UArk)  
  2\. Understand & Reconcile     (6 sealed Layer A schemas \+ verify\_gpi\_v1.py Layer B)  
  3\. Garment Knowledge (GKP)    (GKP-SHIRT-001 v1.1.0 \+ Size L measurements v1.2)  
  4\. Baseline 1: Standalone 3D  (Dual-route 2D Pattern IR \-\> repeatable 3D CPU mesh)  
                 │  
                 │  ◄── ACTIVE FRONTIER (Baseline 2 Bridge: welded \<=22mm mesh \+  
                 │      V\_rest\_0 \-\> V\_fit pre-conditioner \+ 180gsm\_poplin N/m)  
                 ▼  
\[PLANE B: DOWNSTREAM MAXIMUS FACTORY — MAXIMUS\_CANON\_KEEP (Local/GitHub) \+ Drive Archive\]  
  5\. Body Authority             (MANNEQUIN\_GEN0..V2 \-\> maximus\_anthro\_basis.npz \+ frozen NPZs)  
  6\. Garment & Fabric Authority (411.garment\_block/1 \+ 7 fabric JSONs \+ \_resolver\_v1.json)  
  7\. GPU Physics & Render       (MAXIMUS\_FACTORY\_GPU \+ newton\_cloth\_template.py \+ Cycles AgX)  
  8\. QA & Gate Verdicts         (411.qa\_verdict/2 \+ G7 clearance/stretch gates)  
                 │  
                 ▼  
\[PLANE C: BRAND ADAPTERS, VISUAL PROOF BANK & MEDIA CONSUMERS — Drive Recovery\]  
  9\. Brand Adapters & Deco      (Better Style catalog, GEIL/registry, rhinestone\_lab, storefront)  
 10\. Visual Regression Bank     (411\_ALL\_BUILD\_VISUAL\_OUTPUTS: 1,330+ prior 3D/dressing proofs)  
 11\. Downstream Media Engines   (4041\_MechMix, 411\_motion\_study, burst01\_client\_bundle)

### **Master Disposition Table (Keep vs. Adapt vs. Reference vs. Quarantine)**

| Unified Layer | Authoritative System of Record | Drive Recovery Folders Mapped Here | Disposition & Baseline Rule |
| :---- | :---- | :---- | :---- |
| **L1 — GPI Core & Baseline 1** | Local WSL \~/systems/gpi\_v1/ (phase2d\_deliverable3\_v1, track\_c\_gkp\_shirt\_001, baseline1\_shirt\_3d) | MAXIMUS\_GOVERNANCE, MAXIMUS\_SPECS\_AND\_AUDITS | **KEEP (Sealed Authority).** GPI v1.0.0, GKP-SHIRT-001 v1.1.0, and Baseline 1 v1.1 are already complete and locked—do not reopen. |
| **L2 — Body & Mannequin Authority** | MAXIMUS\_CANON\_KEEP/01\_BODY\_AUTHORITY \+ MANNEQUIN\_CANON\_FROZEN/\*.npz | MAXIMUS\_CANON\_KEEP, MAXIMUS\_RELATED/maximus\_v2, MANNEQUIN\_GEN0\_MPFB\_HUMAN\_BUILD, MANNEQUIN\_CANON\_EARLY, MAXIMUS\_STAGE3\_ENGINEERING | **KEEP V2 / ARCHIVE GEN 0–1.** Use frozen V2 (13,380 verts, 152 bones) in production; keep Gen 0 MPFB & Stage 3/M01B strictly as lineage reference. |
| **L3 — Pattern Compilers & Garment Builders** | MAXIMUS\_CANON\_KEEP/03\_ENGINE\_CORE | BETTER\_STYLE\_RELATED/better\_style\_execution\_workspace, 1\_MINE\_FORGE\_AND\_ROBOTICS, UNKNOWN/03\_ENGINE | **EXTRACT / QUARANTINE.** Extract math primitives from couture\_pattern\_compiler.py and keep athletic\_11panel\_v1 as a benchmark; **quarantine** parametric\_tailor.py (3D envelope slicer, not 2D cutout truth), repair\_all\_8\_skus.py, and legacy .blend masters as regression fixtures only. |
| **L4 — GPU Drape, Cloth Physics & Workers** | MAXIMUS\_CANON\_KEEP/03\_ENGINE\_CORE/gpu\_core (warp 1.19 \+ newton@bb6bf15b) | MAXIMUS\_FACTORY\_GPU, MAXIMUS\_RELATED/MAXIMUS\_FACTORY, UNKNOWN/COLAB\_HEAVY, UNKNOWN/out\_fbl\_008, COLAB\_NOTEBOOKS, COLAB\_CAPABILITY | **CONSOLIDATE TO ONE WORKER.** MAXIMUS\_CANON\_KEEP@main wins 8/9 divergences over MAXIMUS\_FACTORY; use Drive's MAXIMUS\_FACTORY\_GPU and COLAB\_HEAVY strictly to verify runtime configs and prior passing run logs (JOB\_STATUS.json). |
| **L5 — Brand Catalog, Decoration & Visual Proofs** | better-style-catalog-v2 \+ 411\_ALL\_BUILD\_VISUAL\_OUTPUTS | BETTER\_STYLE\_CATALOG, BETTER\_STYLE\_COLAB\_MANNEQUIN\_CATALOGUE, BETTER\_STYLE\_RINGER\_EARLY, MERCH\_BETTERSTYLE\_SWC, MAXIMUS\_GPU\_RUNS\_AND\_PROOFS, UNKNOWN/{appearance\_variants,rhinestone\_lab,storefront}, HISTORICAL\_OUTPUTS | **ADAPT AS PLUGGABLE ADAPTER.** Better Style (and its GEIL/registry, rhinestone lab, and storefront) sits *outside* GPI core as Tenant #1. Use 411\_ALL\_BUILD\_VISUAL\_OUTPUTS as your visual acceptance benchmark so new GPI→Maximus renders match or beat your proven Nov–Dec outputs. |
| **L6 — Adjacent Media & Client Engines** | Standalone project folders | 4041\_MECHMIX\_BURTI\_OPTIX, 411\_MOTION\_STUDY\_LAUNCH\_FILM, UNKNOWN/{burst01\_client\_bundle,Lasttech,3d merch tech} | **KEEP SEPARATE.** Audio/video/launch-film pipelines consume finished renders downstream; keep them completely isolated from GPI and Maximus physics. |

### **Where You Stand Right Now**

With this read-only baseline mapped, every piece of your engineering history now has one clear home:

> 1. **No rebuilding required:** Your historical 3D mockups, mannequin progression, and 99+ dressed catalog proofs are unified in 411\_ALL\_BUILD\_VISUAL\_OUTPUTS, and all supporting legacy/GPU code sits in 411\_ALL\_BUILD\_CODE\_RECOVERY.  
> 2. **One active engineering bottleneck left:** Bridging your already-verified **Baseline 1 (GKP-SHIRT-001 2D→3D shirt)** into **Baseline 2 (Maximus V2 dressing)** inside \~/systems/gpi\_v1/workspace/baseline2\_maximus\_drape/—solving the 4 known handoff interfaces (welded \<= 22 mm manifold mesh, V\_rest\_0 \-\> V\_fit pre-conditioner, unclamped 411.garment\_block/1 invariants, and 180gsm\_poplin Newton parameters).

Would you like to **map out a clean single-table master index document** (locking this GPI → Maximus → Brand/Media baseline permanently into your notebook/Drive), or **jump straight back into closing the Baseline 2 welded pre-sim bridge** in WSL now that your historical baseline is clear?