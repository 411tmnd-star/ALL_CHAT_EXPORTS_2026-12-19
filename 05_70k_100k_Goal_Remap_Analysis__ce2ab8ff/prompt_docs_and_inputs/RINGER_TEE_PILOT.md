# Ringer tee pilot: sewing panels, cloth simulation on the real mannequin, Cycles render

Run 2026-11-02 in the cloud session with `bpy` 5.2.3 (Cycles, CPU). Result: a genuinely draped 3D tee, **pilot quality, not retail quality**. Scripts in `tools/ringer_tee_pilot/`, renders in `assets/ringer_tee_pilot/renders/`.

## The four constraints, and what was actually done

| **Constraint** | **Result** |
| --- | --- |
| Real human collider, arms in a natural A-pose, hide/delete the body before rendering | Used the repo's full-body mannequin (`03_full_rigged.blend`, 13,380 vertices, 1.73 m). Its arms were already about 40 degrees from vertical; lowered with the rig to **28 degrees (upper arm) and 46.6 degrees (forearm)**. The forearm target was 40; it settled at 46.6 because the chain moves with the upper arm. The pose was baked to a static collision mesh. Body deleted from the scene before rendering. |
| Separate geometry and material slots | Seven sewing panels (front, back, two sleeves, collar band, two cuff bands), triangulated with a constrained mesher at about 1.25 cm edges (9,017 vertices, 17,198 faces). Four material slots: `Main_Body`, `Collar_Rib`, `Left_Cuff_Rib`, `Right_Cuff_Rib` (left = the rig's +x side). 329 sewing edges joined the panels (side seams, shoulders, armholes, sleeve underarm seams, collar and cuffs). |
| Post-sim polish | CorrectiveSmooth, Solidify (2 mm, inward), Subsurf level 2, all baked: 8,666 welded vertices became 415,487 vertices. See deviations below. |
| UV and render | The flat pattern coordinates are the UVs: `UVMap_Fabric` (real scale, 1 unit = 30 cm) and `UVMap_Artwork` (front panel only). Traced script and rider emblem (`assets/artwork_traces/`) applied as a print. Cycles: Specular IOR Level 0.18, 105 mm, transparent background, AgX high contrast, no floor. Front and 45 degree views rendered, plus a collar close-up. |

## Deviations from the brief (all deliberate)

- An extra CorrectiveSmooth pass limited to the rib bands (factor 0.35, 5 iterations). A stronger first try (factor 1.0, 40 iterations) flattened the collar to a thin line and was reverted.
- Solidify with even-offset OFF. With it on, Solidify produced a 14.6 cm edge (spikes at the shoulders); off, the longest edge is 1.8 cm.
- The fabric sheen is switched off where there is ink, otherwise the ink rendered grey.
- Pattern length and neckline were adjusted twice to fit this body's neck (see `pattern.py`).

## Honest audit of the result

Good:


- Real silhouette and volume: gravity folds at the hem, sleeves that hang over the arms, fabric thickness visible at the cuffs and collar lip.
- Cuff bands read correctly as separate ribbed bands with a visible inner lip.
- Ink is black and sits in the fabric; the knit weave is visible in the close-up.
- 1,200 x 1,500 px, transparent, floating, no floor smudge.


Not good enough yet:


- **The collar band is the weak point.** Its edge is ragged, with a notch where the band closes, and the band is uneven in width.
- The torso is fairly smooth. Wrinkles at the armpits and across the chest are minimal; the fabric looks a little stiff.
- The weave is only visible close up; at full-garment scale the fabric looks like plain white.
- The fit is boxy and the proportions are mine, not measured from your real tee.
- Resolution is 1,200 x 1,500, below the 2,400 px target (CPU render time: about 2.5 minutes per view at 128 samples).
- Front print only: no back view was rendered, and the back design is unknown.
- Only the white/black-trim colourway was rendered.

## What was learned (debugging record)

1. My first "clearance fix" snapped cloth vertices onto the nearest body vertex, which collapsed thousands of vertices together (4,445 zero-area triangles). Blender silently skipped the simulation: the cloth did not fall at all. Fix: push along a smoothed body normal and spread the push over neighbours.
1. Cloth must be stepped frame by frame; jumping frames returns the undeformed mesh.
1. Seams need a strong sewing force (25); at 6 the gaps stayed open.
1. A file named `bisect.py` in the working folder shadowed Python's standard library.
1. Sewn pairs are snapped to their midpoint before welding, which removed the seam holes.

## Reproduce

```
python make_collider.py      # pose arms, bake collider, torso table
python setup_tee.py          # panels, wrap, sewing edges, UVs, materials, cloth settings
python sim_tee.py -- 70 v3   # cloth simulation (about 50 s)
python post_render.py -- v3 <out_prefix> 128 1200 1500 white-black
```
### [smart-chip]On-mannequin display mode (added same day)

The same simulated tee can be shown worn, on the repo's mannequin, for the catalog's mannequin mode:


```
python run_pilot.py --work <dir> --out <prefix> --on-mannequin
\# or, on an existing sim:  python post_render.py -- v3 <out_prefix> 128 1200 1500 white-black mannequin
```
[smart-chip]

It writes `<prefix>_mannequin_front.png` and `<prefix>_mannequin_angle45.png` (renders in `assets/ringer_tee_pilot/renders/ringer_white_black_mannequin_*`). The body is hidden for the floating renders and shown only for these two. Limits: the mannequin is a flat matte colour (roughness 0.85), not the engine's M1-M3 finishes; the garment-only renders still use the full-size rig, the mannequin views use a rig scaled for the full body; the test images were rendered at 700 x 875 px, 48 samples (about 9 s each), so re-render at full size before use. `preview_state.py` is only a rough diagnostic, not part of this route.


Needs `pip install bpy==5.2.3 triangle scipy numpy` and the body files from the engine repo (`human_build/human_engine/mannequin_modes/03_full_rigged/out/03_full_rigged.blend`).

## Next, in order of value

1. Fix the collar (better rib geometry: fold the band as a double layer, smaller triangles on the bands, or model it as a tube).
1. Add a back view and a back print slot; render the red and black colourways (swap material colours and the art colour).
1. Real fabric textures (a scanned knit normal map) instead of the procedural weave.
1. Render at 2,400 px on a GPU worker.
1. Measure a real tee to replace my pattern proportions.

