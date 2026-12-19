# **MAXIMUS — Garment Pattern Intelligence (GPI) Session Memory Checkpoint**

Checkpoint Date: 2026-12-14 \| Status: Phase 1 Frozen \+ Phase 2A/2B Validated Locally \-\> Entering Phase 2C (Independent Cold Review) \| Strategy: HYPOTHESIS\_B (Clean Upstream GPI Spine Extraction & Selective Reuse

| ) |
| :---- |

## **Executive Session Summary**

| Field | Baseline State Record |
| :---- | :---- |
| Checkpoint Date | 2026-12-14 |
| Architecture Status | Phase 2B Locally Validated (ready\_for\_phase2c\_cold\_review: true; Deliverable 3 held local-only until Phase 2D freeze) |
| Architectural Strategy | HYPOTHESIS\_B — Clean Upstream GPI Spine Extraction & Selective Reuse |
| Upstream Focus | Brand-neutral 2D Pattern IR and claim reconciliation upstream of factory authorities |
| Execution Guardrail | NO engine rewrite; NO premature universal compiler promotion |

## **1\. Governing Architecture & Doctrine**

### **Core Objective**

Build a deterministic, brand-neutral, Python-driven Garment Pattern Intelligence (GPI) layer sitting strictly upstream of the existing Maximus downstream factory authorities. GPI acquires heterogeneous garment evidence (2D cutouts, 2D flat truths, visual plates, tech packs, CAD/DXF/SVG, BOMs, measurements, and tailoring methods), extracts attributable claims, reconciles conflicts at the attribute level, represents canonical 2D pattern truth (Pattern IR), compiles deterministically, and verifies independently before handing off to Maximus body, physics, and rendering engines.

### **The 6-Stage Runtime Constant**

The pipeline executes linearly across six invariant lifecycle stages:

1. **Acquire**: Ingest immutable multi-modal inputs, assign identities, compute hashes, preserve lineage.  
2. **Understand**: Parse geometry, extract technical specifications, analyze construction intent, run OCR/VLM feature extraction.  
3. **Establish Truth**: Orthogonal multi-axis claim evaluation, dispute logging, policy-driven deterministic reconciliation.  
4. **Represent**: Compile canonical 2D Pattern IR (seamlines, cutlines, grainlines, marks, ease models, surface targets).  
5. **Compile**: Lower canonical IR into target-specific schemas (Maximus, Blender, Newton/Warp, Optitex/DXF).  
6. **Verify & Learn**: Evaluate semantic build keys, assert tolerance limits, generate provenance audits, log corrections.

### **The 9 Constitutional Principles**

* **Source Independence**: No source format, AI provider, brand, SKU, or local folder defines the universal core.  
* **Evidence Preservation**: Original evidence is immutable; extracted and transformed claims retain complete lineage.  
* **Explicit Truth**: Separate four orthogonal axes:  
  * *Extraction Method*: MEASURED, DECLARED, DERIVED, INFERRED  
  * *Knowledge State*: KNOWN, UNKNOWN  
  * *Reconciliation State*: RESOLVED, DISPUTED  
  * *Governance Decision*: PROPOSED, APPROVED, SUPERSEDED, REJECTED  
* **Deterministic Reconciliation**: Versioned attribute-level authority policies and explicit approvals, never silent guessing.  
* **Canonical Semantic Representation**: Brand-neutral 2D Pattern IR independent of Blender, Newton, or NPZ formats.  
* **Compiler Independence**: Multiple downstream backends consume the same approved GPI truth without becoming its source of truth.  
* **Verifiable Execution**: Four independent guarantees (Determinism, Reproducibility, Correctness, Provenance) plus stage-specific semantic build keys \$K\_i \= H(T\_i, S\_i, C\_i, D\_i, E\_i)\$.  
* **Extensibility Without Fragmentation**: New brands, construction methods, materials, and source formats onboard via adapters and policies.  
* **Controlled Evolution**: Versioned records, rules, and capabilities without erasing prior truth.

### **Three-Tier Determinism Contract**

| Tier | Determinism Model | Scope & Implementation Boundaries |
| :---- | :---- | :---- |
| Tier 1 | Bitwise Deterministic | Canonical JSON serialization (no volatile timestamps inside content hashes), unit normalization, attribute-level claim reconciliation, and stage semantic build keys. |
| Tier 2 | Tolerance-Bounded Deterministic | 2D curve discretization, ARAP flattening, float64-to-float32 casting (\$E\_{cast} \\le 0.001\\text{ mm} \\ll 0.05\\text{ mm}\$), and GPU parallel cloth simulation (bounded by declared numerical tolerances). |
| Tier 3 | Versioned Non-Deterministic Proposal | AI/CV/VLM extraction from scans, flats, or visual plates — pinned by model ID, parameters, and uncertainty; enters strictly as INFERRED/PROPOSED claims and never self-approves. |

## **2\. Phase 1 Frozen 3-Plane Evidence Baseline**

### **Pinned GitHub Source Commits (Owner: 411tmnd-star)**

| Repository Name | Pinned Ref / Branch | Target Commit SHA | Active Branches |
| :---- | :---- | :---- | :---- |
| MAXIMUS\_CANON\_KEEP | main | 68ceed4d32d7b069a73e3eac6ee3e93074cc1336 | 1 branch |
| MAXIMUS\_FACTORY | main | 89860d1b947c83ac70c259d6bb0d45545d2778f8 | 9 branches |
| better-style-catalog-v2 | main | bd448a29d2c9e90c0148b2eb5185c329ac091d7b | 2 branches |
| better\_Style\_platform | main | a018d1bdde7aed5891126490f3160652caaab994 | 3 branches |
| human-engine | main | acd934a34a3ccb33f05ff744995ff69443f60ad8 | 15 branches |
| maximus-character-rig | main | 3f809613c339dd0ecf196ac9feba41c48d1c028f | 1 branch |
| maximus-garment-physics | main | bb209ec1ead83dc6c6653404d5abf181618946a2 | 1 branch |

Excluded Noise Repositories:

* **pyburticapa**: 11,118 blobs, 1 shared — quarantined out of pattern pipeline.  
* **MAXIMUSCLOUD\_FACTORY**: 0 blobs / 404 response — empty remote stub.

### **Frozen Local Receipt Ledger (13 Receipts Preserved)**

Storage Root: `C:\Users\USER\AppData\Local\Temp\gpi_baseline\phase1_frozen_evidence\`  
Consolidated Manifest: `PHASE1_CONSOLIDATED_3PLANE_MANIFEST.json`  
Worktree & Newton Receipt: `WORKTREE_AND_NEWTON_DIFF_RECEIPT.json`

| Ledger Artifact Name | File Size (Bytes) | SHA-256 Digest Prefix | Function / Description |
| :---- | :---- | :---- | :---- |
| GPI\_REPO\_PLANE\_CAPABILITY\_CROSSWALK.json | 296,213 | 15daab13a99b | Capability crosswalk matrix |
| REPO\_BASELINE\_MANIFEST.json | 9,639,167 | f26c322a2ad8 | Full remote repo plane manifest |
| REPO\_GPI\_FOCUSED\_PACKET\_FOR\_CHATGPT.json | 214,520 | 1a4c6660ce66 | Extracted upstream pattern logic |
| LOCAL\_DELTA\_PACKET\_FOR\_CHATGPT.json | 155,878 | 38545a6f5563 | Local machine state delta analysis |
| LOCAL\_BASELINE\_MANIFEST.json | 2,349,610 | b63a01396740 | Scanned local drive audit manifest |
| DRIVE\_PARITY\_PACKET\_FOR\_CHATGPT.json | 18,989 | 6d2a3be0f490 | Google Drive binary comparison pack |
| DRIVE\_PARITY\_MANIFEST.json | 33,475 | a82088e2a0f1 | Drive binary manifest list |
| LOCAL\_PYTEST\_BASELINE.json | 9,208 | 7d4149cd20d8 | Initial pytest capture baseline |
| WORKTREE\_AND\_NEWTON\_DIFF\_RECEIPT.json | 195,652 | 270b9d83d2ef | Newton engine forensic diff ledger |
| maximus\_recon\_4defects.json | — | b07046476039 | Defect triage receipt |
| maximus\_phase0\_probe.json | — | 97fda904235c | Discovery probe receipt |
| maximus\_step1\_discovery.json | — | 362d35c2bda2 | Structural discovery receipt |
| maximus\_step2\_deep\_inspect.json | — | 9dbad1fa7144 | Deep inspection receipt |

### **Evidence Status & Baseline Verification**

| Identifier | Subject Scope | Evidence Status | Verification Notes & Technical Disposition |
| :---- | :---- | :---- | :---- |
| GLOBAL-TEST | Whole Suite Test Run | MIXED\_TEST\_RESULT\_NOT\_A\_PASSING\_BASELINE | Python 3.13.16 in-memory PYTHONPATH: 55 passed, 21 failed, 6 errors. |
| CORE-SUITES | 6 Named Suites | VERIFIED\_SUCCESS\_FOR\_NAMED\_SUITES\_ONLY | 34/34 passed: geometry\_kernels (9), no\_bpy\_ops (1), pose\_space (7), zipper (7), m5m6\_vbd (4), headless\_runner (6). |
| DEP-001 | Body & Mannequins | VERIFIED\_PRESENT | 8 local hits \+ Drive exact match for maximus\_v2\_master\_psd.blend (a73c46d1...), fashion (14ba4223...), athletic (b8aa4fdd...). |
| DEP-002 | Kernels & Clearance | VERIFIED\_PRESENT | 7 local hits exact GitHub match; two non-identical canon\_geometry\_kernels.py copies flagged for API consolidation. |
| DEP-003 | Minimus Inputs | PARTIAL | 4 files present in 01\_BODY\_AUTHORITY\_F, missing body\_measurements.yaml sidecar. |
| DEP-004 | Archetype Imports | VERIFIED\_PRESENT | pattern.py and sleeve\_builder.py verified in Nov 8 snapshot matching better\_Style\_platform@main. |
| DEP-005 | Worker Imports | VERIFIED\_PRESENT | geometry\_certification.py, io\_ops\_gateway.py, factory\_blender\_worker(\_v2).py match GitHub verbatim. |
| DEP-006 | Rhinestone Assets | VERIFIED\_PRESENT | chaton\_v1.params.json and camp\_shirt\_master.blend verified in Nov 8 snapshot matching human-engine. |
| DEP-007 | GI\_STAGE2 Records | NOT\_FOUND\_WITHIN\_SCANNED\_SCOPE | 0 hits in local/Drive scan scope; claims remain non-authoritative until recovered and hashed. |
| DEP-008 | GEIL & Garment Reg | VERIFIED\_PRESENT | 54/54 local files match GitHub; GitHub carries 71 unique blobs (46 KEEP, 14 ADAPT, 2 EXTRACT, 9 QUARANTINE). |
| DEP-009 | GPU Runs on Drive | 16 MATCH / 2 DRIFTED | G:\\My Drive: 16 exact local matches, 2 drifted (M5M6\_HERO\_PROOF\_PACKET.zip, BS\_RINGER\_001\_M5M6\_Proof.ipynb). |
| DEP-010 | Pinned Submodules | RUNTIME\_UNAVAILABLE | 0/7 submodules checked out locally/Drive; 0/6 packages installed in Python 3.13.16 environment. |
| DEP-011 | Binary Parity | VERIFIED\_PARITY | 10/10 scanned Drive .blend/.npz/.glb files match local SHA-256 verbatim (0 drifted). |

### **Worktree & Newton Diff Forensic Resolution**

* **Tracked Modification**: Exactly 1 tracked file modified locally in `MAXIMUS_CANON_KEEP`: `03_ENGINE_CORE/gpu_core/newton_cloth_template.py` (+193/-12 lines, mtime 2026-12-07T21:10:22Z, sha256 `6a322267...`). Coherent M5/M6 upgrade (16,384 soft-contact buffer floor, opt-in body SDF, 30-step neighbor crease-escape untangle, `audit_vbd_mesh_conditioning`, `solve_morph_drape_m5m6`) — **PRESERVE, do NOT revert**.  
* **Remediation Failures Isolated**: All 3 failures in `test_technical_remediation.py` (14 passed, 3 failed) trace strictly to an older pre-remediation `dispatch/factory_gpu.py` copy (KeyError `'dag_hashes'`, missing fail-closed `PRE_SIM_AUDIT` error, missing attribute `newton_material_mapping`), **NOT** to `newton_cloth_template.py`.  
* **Pytest Artifact Isolation**: Step 4B pytest run created exactly 11 untracked JSON files at 2026-12-14T21:06:14Z inside `03_ENGINE_CORE/data/packages/BS-ATHLETIC-001/` (5 `.package.json`, 5 `look_config.json`, 1 `scene_state.json`). Zero tracked files were altered by the test run.

### **Verified API & Physics Guardrails**

| Subsystem | Target Version / Baseline | Mandatory Guardrail & Operational Rule |
| :---- | :---- | :---- |
| Headless Execution | Zero-bpy.ops Policy | Enforced by `test_no_bpy_ops.py`. `SurfaceDeformModifier` is strictly banned (requires `bpy.ops.object.surfacedeform_bind`). Implement pure-NumPy barycentric `AttachmentRecord` \+ `stable_face_id`. |
| Material Shading | Blender 5.2.3 LTS | `Material.use_nodes` writes are deprecated no-ops; access `material.node_tree` directly. |
| Shadow Terminator | Cycles Engine | Cycles uses `shadow_terminator_shading_offset` \+ `geometry_offset` (`normal_offset` is EEVEE-only). |
| Mesh Shell Integrity | Solidify Modifier | Use `EXTRUDE` for valid open 2-manifold cloth shells; `NON_MANIFOLD` is reserved for \$\\ge 3\$-face non-manifold edges. |
| Cloth Mechanics | Newton bb6bf15b / Warp 1.19.0 | Shell membrane stiffness declared in N/m (\$k\_{membrane} \= E \\cdot h\$). Waistband/cuff contraction drives structural springs updated on Warp arrays between steps, never bending edges. |
| State Representation | Newton Cloth Physics | Separate \$V\_{rest}\$ from \$V\_{init}\$. Local-centroid float64-to-float32 cast budget enforced at \$E\_{cast} \\le 0.001\\text{ mm}\$. |
| Color Management | AgX Pipeline | Four-way repo conflict (-0.18 EV vs \-0.85 EV vs \-1.06 EV vs \-2.912 EV) quarantined to versioned presentation profiles downstream. |

## **3\. Mandatory Phase 2 Contract Requirements (Deliverable 3\)**

### **Upstream GPI Contract Groups (1 to 5\)**

| Group Index | Contract Domain | Core Schema Entities | Responsibilities & Coverage |
| :---- | :---- | :---- | :---- |
| Group 1 | Source and Evidence | SourceArtifact, SourceRevision, EvidenceLocator | Immutable file ingestion, cryptographic hashing, rights/licensing parameters, crop/page/CAD locators, full extractor provenance. |
| Group 2 | Claims and Reconciliation | ClaimRecord, AuthorityPolicy, AuthorityDecision, ReconciliationRecord | Preserves original vs normalized values/units, uncertainty intervals, competing claims tracking, attribute-level decisions, operation-scoped readiness. |
| Group 3 | Garment Knowledge | DraftingMethodRecord, MethodStep, MethodApplicability, ConstructionMethodRecord, MaterialBehaviorRecord | Tailoring equations, structural assembly rules, ease assertions, seam types, fabric requirements. Preserved separately from evaluated 2D/3D geometry. |
| Group 4 | Pattern Representation (Central IR) | PatternSet, PatternPiece, PatternCurve, SeamRelationship, PatternMark | Canonical 2D truth. Decouples cutlines, stitchlines, seam allowances, grainlines, notches, darts, folds, plus explicit SurfaceDesign / Graphic / BOM anchors. |
| Group 5 | Verification and Compilation | CompilationRecord, VerificationRecord, ArtifactIdentity | Four independent guarantees (Determinism, Reproducibility, Correctness, Provenance), semantic build keys \$K\_i\$, read-only worktree preservation. |

### **Two Mandatory GEIL Contract Prohibitions**

* **Prohibition 1 (GEIL Verification Gate)**: Claims tagged with provenance `VISUAL_INFERRED` or `PROPOSED` must **NEVER** promote to `VERIFIED` merely because a required target schema field is populated. Promotion demands explicit reconciliation against an approved authority policy.  
* **Prohibition 2 (GEIL Packaging Gate)**: No package may be released or staged when required verification checks are in state `NOT_STARTED`. Canonical package identity hashes must remain purely functional and **MUST NOT** depend on volatile `compiled_utc` timestamps.

### **Immediate Active Milestone Roadmap**

* **Phase 2A (Completed)**: Field-level reconciliation crosswalk completed across all 8 factory contracts and 71 GEIL/registry blobs, plus verbatim read-only extraction and SHA-256 verification of common.schema.json (47fe8d91e3f74391d451d9538f26b69f2b69cf7e53ac044fec98ab643a178356), measurements.schema.json (b1d2631255304c97e80ed727d3c9ac67c5a0d94e2de29eea8c31862e3624fd42), and garment\_block.schema.json (ceb42f601b92243ae667ac710b6afb7eb3ba57ee18dc34ab42f74193f85085e7) against pinned GitHub commits.  
* **Phase 2B (Completed & Locally Validated — NOT Uploaded to Drive)**: Packaged and validated Deliverable 3 locally at `C:\Users\USER\AppData\Local\Temp\gpi_baseline\phase2b_deliverable3` (28 manifest-tracked files in SHA256\_MANIFEST.json; receipt VALIDATION\_EXECUTION\_RECEIPT.json; frozen\_or\_uploaded\_to\_drive: false). Applied all 7 static-review fixes (COR-01 through COR-07): required guard on legacy\_geil\_provenance conditional, typed oneOf 2D curve geometry variants (LINE\_SEGMENT, POLYLINE, QUADRATIC\_BEZIER, CUBIC\_BEZIER, CIRCULAR\_ARC), split license\_kind/license\_spdx\_id from usage\_policy, claim\_kind and scope\_kind for non-measurement and garment-wide claims, oneOf separation of MATERIAL\_BEHAVIOR from DRAFTING\_METHOD, explicit legacy vs. extended panel-role and stitch-type enums, and GPI\_CANONICAL\_JSON\_V1 canonical hashing excluding volatile audit\_recorded\_utc and host paths.  
* **Phase 2B Validation Verdicts**: schema\_validity\_verdict \= PASS; contract\_correctness\_verdict \= PASS; ready\_for\_phase2c\_cold\_review \= true across all 8 offline checks (Draft 2020-12 meta-schema, offline \$ref resolution, RFC3339 date-time format, 8 positive fixtures valid, 10 negative claim/release/path/license/geometry fixtures rejected, cross-schema referential integrity, timestamp-excluded canonical hash stability, and 2D contour closure \+ seam parity).  
* **Recorded Schema SHA-256 Prefixes (16-char)**: gpi\_common.v1 (a6c8dac5c6570582), gpi\_source\_evidence.v1 (85788a9adc66a3aa), gpi\_claims\_reconciliation.v1 (5e0630680adb62cb), gpi\_garment\_knowledge.v1 (1205f5a964c458b7), gpi\_pattern\_ir.v1 (1417f316326eeb84), gpi\_verification\_compilation.v1 (fc5cf4acd34d2fd7).  
* **Current Active Stage — Phase 2C (Independent Cold Review)**: Submit the local phase2b\_deliverable3 package for hostile stateless architectural review across multi-brand, multi-family, and conflicting-evidence cases \-\> Phase 2D (Resolve findings, freeze Deliverable 3 v1.0.0, and upload frozen schemas to Drive) \-\> Phase 3 (Minimal deterministic vertical implementation).

