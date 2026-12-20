---
name: mainfx-bcc-lens-distortion
description: mainfx-bcc-lens-distortion usage notes for the NinoCut MainFX suite.
---

# BCC+ Lens Distortion

Use `com.themikudev.mainfx.bcc_lens_distortion` to correct barrel/pincushion distortion or shape lens looks with one nearest inverse remap per pixel. It is a clean-room BCC+ Lens Distortion (BCC Lens) effect; identity settings leave the source untouched with zero taps.

## Key parameters
- `distortion` -100..100% (default 0): negative pulls corners outward (samples closer to centre, corrects barrel); positive pulls corners inward (samples outward, corrects pincushion). `f = max(1 + distortion*0.005*r^2, 0.12)`.
- `anamorphic_squeeze` -100..100% (default 0): horizontal desqueeze factor `a = max(1 + value/100, 0.25)`; positive widens horizontally and makes the radial field elliptical.
- `curvature_x`, `curvature_y` -100..100% (default 0): odd-quadratic bends `k*u*|u|` / `k*v*|v|`, `k = value*0.004`.
- `center` vec2 [0.5,0.5]: normalized distortion centre.
- `edge_mode` enum (default "Repeat"): Transparent (alpha 0 outside), Repeat (clamp edges), Reflect (mirror), Wrap (tile).
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`wide_barrel_fix`, `strong_barrel_fix`, `fisheye_barrel_fix`, `pincushion_fix`, `anamorphic_desqueeze_2x`, `anamorphic_desqueeze_133`, `asymmetric_curvature`, `offcenter_barrel_fix`, `creative_barrel_wrap`, `transparent_pincushion_fix`.

## Notes
- Single pass, one nearest RGBA tap (4 scalar fetches), no loops/passes/extra inputs. Out-of-frame Transparent pixels skip sampling.
- Clean-room approximation: single-term polynomial radial law, squeeze as horizontal desqueeze + elliptical field, curvature as odd-quadratic axis bends; nearest filtering can stair-step on fine lines. Ranges/presets are clean-room, not vendor values.
- Output is source-sized RGBA8; alpha comes from the single lookup (or 0 in Transparent mode).
