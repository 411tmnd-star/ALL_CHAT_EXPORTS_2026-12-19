# Ringer tee pilot: process log and final parameters

Companion to `RINGER_TEE_PILOT.md` (result and audit). This file records how it got there, so nothing has to be rediscovered. Intermediate previews are in `assets/ringer_tee_pilot/process/`, the dead-end tests in `tools/ringer_tee_pilot/debug_probes/`. Run it again with one command: `python tools/ringer_tee_pilot/run_pilot.py --work <dir> --out <prefix>` (verified from an empty folder on 2026-11-02; same geometry stats as the original run).

## Chronological log

| **Step** | **What was tried** | **Result** | **Decision** |
| --- | --- | --- | --- |
| 1 | Used the engine's old 1,574-vertex torso and gave it better materials (`assets/render_poc/`) | Black fabric rendered grey, floor smudge; shape is a tube | Measured the grey: Specular IOR Level was the dominant cause (not sheen, world light, base colour). Geometry is the real limit. |
| 2 | Checked a second reviewer's "corrected" script on Blender 5.2.3 | Three API calls fail (`feature_set`, `material.cycles.displacement_method`, `object.cycles.use_adaptive_subdivision`) | Do not use that script as written (`RENDER_ROUTE.md` section 6). |
| 3 | Found the full-body mannequin in the repo; measured arm angles | Arms about 40 degrees from vertical already | Lowered to 28 (upper) and 46.6 (forearm) with the rig, baked a static collider. Measured torso table (chest half-width 0.163 m, waist 0.133 m, hips 0.18 m). |
| 4 | Wrote the sewing pattern (`pattern.py`), triangulated with the `triangle` library using the Y flag so boundary vertices stay exactly where seams need them | Seam counts must match exactly; collar edge needed 58 points (29 front + 29 back) | Counts forced equal in code; asserts catch any mismatch. |
| 5 | Wrapped panels around the body with an exact-length ring per height; sleeves wrapped around the arm axes | OK | Kept. |
| 6 | First cloth run | Exploded (cloth reached 5 m high) | Cause: cloth started 6 mm from the body, at the collision margin. More clearance. |
| 7 | Second run | Cloth did not fall at all, even with collision off | Long debugging chase (`debug_probes/`). Plain grid fell fine, so Blender was fine. Cause: my clearance fix snapped vertices onto the nearest body vertex and collapsed thousands together (4,445 zero-area triangles, 2,432 coincident vertices). Blender silently skips a cloth it cannot initialise. |
| 8 | Replaced the snap with a push along a smoothed body normal, spread over neighbouring vertices | Stable: 0 vertices inside the body | Kept. Mesh check now prints zero-area triangles and coincident vertices. |
| 9 | Seams stayed open at sewing force 6 | Mean gap 28 mm | Raised to 25: mean gap 1.5 mm. |
| 10 | Looked at the drape (`process/prev_*`) | Collar flap at one shoulder; collar stood up like a turtleneck | Started the collar as a closed ring around the neck, narrower band, softer rib bending, lowered the tee 2 cm, softer heavier fabric. |
| 11 | Post-process: orient panels outward, weld, polish stack | Thin spikes near the shoulders | Measured edge lengths after each modifier: Solidify's even-offset option made a 14.6 cm edge. Turned off. |
| 12 | Seam holes | 14 sewn pairs more than 6 mm apart | Snap every sewn pair to its midpoint before welding (weld distance 2 mm): 1 of 329 left. |
| 13 | Ink rendered grey | Fabric sheen also lit the ink | Sheen weight multiplied by (1 - ink alpha). |
| 14 | Extra smoothing on the rib bands | Factor 1.0 x 40 flattened the collar to a line | Softened to factor 0.35 x 5 with boundary pinned. |
| 15 | Final render | 1200 x 1500, front, 45 degree, collar close-up | Collar still ragged: logged as the main defect. |
| 16 | Asked for the on-mannequin view as a command | Added `--on-mannequin` (post\_render shows the body with a matte finish, rig scaled x2.4, front and 45 degree) | Kept; test at 700 x 875 looks right, needs a full-size re-render. |

## Final parameters

Pattern (metres): panel width 0.52, length 0.68, hem at z 0.80; neck half-width 0.088, front neck depth 0.095, back 0.030; shoulder end x 0.215 with 0.085 drop; armpit 0.42 up from the hem; sleeve underarm length 0.135, underarm half-width 0.200, hem half-width 0.172; collar band 0.028 wide, length 0.95 x the neckline loop; cuff bands 0.045 wide, 0.94 x the sleeve hem. Target edge length 0.0125.


Initial placement: clearance 16 mm from the body; ring offset solved per height so each panel starts at its exact flat width.


Cloth (Blender 5.2): quality 10; mass 0.3; tension 14, compression 14, shear 6, bending 0.3; damping 6 / 6 / 6 / 0.5; air damping 1.5; sewing springs on, max force 25; rib group (collar and cuffs): bending up to 2.5; collision distance 0.003; self collision off; 70 frames, stepped one at a time (about 50 s on CPU). Collider: thickness outer 0.003, inner 0.001, friction 8, damping 0.1.


Polish: snap sewn pairs to midpoint; weld 2 mm; CorrectiveSmooth factor 0.6 x 12 (smooth only); rib-only pass 0.35 x 5; Solidify 2 mm, offset -1 (inward), fixed mode, even offset OFF, rim on; Subsurf Catmull-Clark level 2.


Materials: Specular IOR Level 0.18; roughness 0.9; fabric sheen 0.15 (zero under ink); procedural knit bump (UVMap\_Fabric, strength 0.9, distance 3.5 mm, wave scale 150 on the body and 260 on the ribs); rib albedo 0.011; white albedo 0.78.


Render: Cycles CPU, 128 samples, OpenImageDenoise, 105 mm lens, sensor 36 mm, camera at 1.3 x the garment height, transparent film, AgX high contrast, world strength 0.06, four area lights (key 260 W, fill 70 W, rim 320 W, top 150 W) parented to the camera pivot so the 45 degree view is lit the same way.

## Known limits

Self collision is off, so cloth layers can pass through each other (not visible in these views). One body, one size, one pose. Procedural weave, not a scanned fabric. Collar geometry needs a better construction. Back view and other colourways not rendered.

