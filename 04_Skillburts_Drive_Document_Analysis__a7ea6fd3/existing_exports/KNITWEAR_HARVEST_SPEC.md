# Capability Harvest Spec — Deterministic Heavy-Pile Knitwear & Rib SDF Pipeline

- **Disposition:** `CAPABILITY_HARVEST_R&D` (explicitly **NOT** `Triesthatfailed`)
- **Source File:** [rebake_ringer_knitted_glb.py](file:///home/burtidev/.gemini/antigravity/scratch/arrange_BS_RINGER_001/06_CODE_AND_CONFIGS/gen3_knitted_glb_bake/rebake_ringer_knitted_glb.py) (`sha256: a10769b220eff97c42a28380527ad5613629782cd1338cd94ba61334484fc18c`)
- **Extracted Pure-Procedural Module:** [heavy_pile_knitwear_shader_pipeline.py](file:///home/burtidev/.gemini/antigravity/scratch/00_CAPABILITY_HARVEST_LAB/knitwear_and_yarn_displacement/heavy_pile_knitwear_shader_pipeline.py) (`sha256: 020715b8854955b878f5788a8d7ef65f547c7ba12d836fc45e913508f8cbdbba`, zero `bpy.ops` calls)
- **Visual Reference:** [06_nov22_knitted_cycles_verify.png](file:///home/burtidev/.gemini/antigravity/scratch/burticrazy_forensic_baseline/bsringer_visuals/06_nov22_knitted_cycles_verify.png)
- **Related Editorial Prop Recipe:** [ringer_yarn_hero.json](file:///home/burtidev/.gemini/antigravity/scratch/arrange_BS_RINGER_001/03_RESEARCH_AND_SPECS/ringer_yarn_hero.json) (`1,476` chenille yarn strands, `526` fine threads, `4` branches, `24` twigs)

## Deterministic Pipeline Summary

1. **Anti-Aliased Material Boundary Field (`compute_smoothed_rib_sdf`):**
   - Computes per-vertex rib fraction from `tri_mats > 0`.
   - Identifies seam vertices (shared by body + rib triangles) and pins open collar/cuff rim edges to `1.0`.
   - Dilates smoothing band 2 hops from the seam and runs `12` iterations of 1-ring Laplacian averaging (`0.5 * self + 0.5 * mean(nbrs)`).
   - Drives a `ShaderNodeMapRange(SMOOTHSTEP, 0.44 -> 0.56)` transition (`rib_fac`) plus a coverstitch groove centered at `_RIB_SDF == 0.50` (half-width `0.045`, height `-0.35`).
   - **Important GPI Distinction:** `_RIB_SDF` smooths painted seam transitions visually, but does **not** replace real closed-ring 3D rib collar/cuff geometry required by GPI canon.

2. **Dual-Gauge Procedural Heavy-Pile Weave (`build_procedural_ringer_material`):**
   - Uses `UVMap_Fabric` (`ShaderNodeUVMap` → `ShaderNodeMapping`).
   - Body jersey knit gauge `scale = 115.0`; collar/cuff rib gauge `scale = 175.0`.
   - Each weave combines X-band (`scale * 0.85`, distortion `0.09`, detail `1.5`) × Y-band (`scale * 0.65`, distortion `0.09`) + `0.34 * Noise(scale * 1.85, detail 1.6)`.
   - Macro wool mottling: `Noise(scale = 6.5, detail = 2.0)` scaled `0.975..1.020`, multiplied over weave contrast `0.88..1.01`.
   - Matte fabric BSDF: `Roughness = 0.90`, `Specular IOR Level = 0.10`.
   - Default colourway: `body_hex="#E6E1D9"`, `rib_hex="#181716"`.

3. **Front-Only Non-Rib Ink Masking & Relief:**
   - Uses `UVMap_Art_Front` (`extension = CLIP`, `interpolation = Cubic`).
   - Strict normal mask: `Normal.Y` smooth-mapped `[-0.15 -> 0.0, -0.35 -> 1.0]` (Maximus faces `-Y` in Blender Z-up), multiplied by `(1.0 - rib_fac)` so ink never bleeds onto the back or collar rib.
   - Ink relief: `weave * (1 - 0.75 * ink_alpha) + 2.0 * ink_height + coverstitch_groove` → `Bump(Strength=0.50, Distance=0.00045)`.

4. **Deterministic PBR Bake & GLB Packaging (in full source script):**
   - Unwrap: 2-panel Front/Back tailor-seamed `UVMap_Bake` on un-wrinkled `V_orig` (`margin = 6 px`).
   - Maps:
     - `ringer_albedo.png`: `2048x2048`, `DIFFUSE` (`pass_filter={"COLOR"}`), `samples=2`, `sRGB`.
     - `ringer_normal.png`: `768x768`, `NORMAL` (`TANGENT`), `Non-Color`.
     - `ringer_ao.png`: `512x512`, `AO` with bump strength forced to `0.0` (`samples=16`), remapped softly into `[0.88, 1.0]`.
     - `ringer_orm.png`: `R = ao_soft`, `G = 0.88` (roughness), `B = 0.0` (metalness).
   - GLB budget: `<= 1.2 MB` via `@gltf-transform/cli@4.4.2` `meshopt` (`high`, `--sparse true`), WebP quality ladder `(74, 68, 62, 56)`, `TEXCOORD_0 = UVMap_Bake`, `TEXCOORD_1 = UVMap_Fabric`, `COLOR_0 = (_TENSION, collar_mask, 0, 1)`, 7 coupled morph targets (`5` anthro + `size_XL` + `size_XXL`).

## Known Integration Caveats Before Plane B Promotion
1. **Vertex count mismatch to reconcile:** `rebake_ringer_knitted_glb.py` asserts `9,268` welded verts / `17,960` tris from Burst 1A `maximus_v2_dressed_ringer_lod1.glb`, whereas later `hero_ringer_shell.npz` notes reference `9,752` verts. Reconcile provenance during Step A3 / Local Research.
2. **`bpy.ops` wrapper calls:** The outer bake/export wrapper uses `bpy.ops.wm.read_factory_settings`, `import_scene.gltf`, `bpy.ops.uv.unwrap`, `bpy.ops.object.bake`, and `export_scene.gltf`. Keep those out of `00_PLANE_B_ENGINE_AUTHORITY/` or route through `io_ops_gateway.py` when promoting.
3. **Sheen negative constraint:** Gen 1 pilot proved sheen must be attenuated by `(1 - ink_alpha)` to prevent grey-looking black ink. Verify this if sheen is re-enabled on dark ink.
