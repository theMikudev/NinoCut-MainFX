---
name: mainfx-bcc-wide-angle-lens
description: mainfx-bcc-wide-angle-lens usage notes for the NinoCut MainFX suite.
---

# BCC+ Wide Angle Lens

Use `com.themikudev.mainfx.bcc_wide_angle_lens` to mimic a wide-angle lens by pulling the image corners outward, with X/Y shape refinement and selectable edge handling. It is a clean-room BCC+ Wide Angle Lens (BCC Lens) effect: one nearest inverse-mapped RGBA tap per pixel; identity settings leave the source untouched.

## Key parameters
- `distortion` 0..100% (default 0): pulls corners outward by sampling closer to centre. `f = 1 / max(1 + distortion*0.005*r^2, 0.12)`; 0 = none, higher = wider/fisheye-like.
- `x_correction` -100..100% (default 0): horizontal sampling scale `sx = max(1 + value/100, 0.05)`; positive widens horizontally and refines the radial field shape.
- `y_correction` -100..100% (default 0): vertical sampling scale `sy = max(1 + value/100, 0.05)`; positive stretches vertically.
- `edge_mode` enum (default "Repeat"): Transparent (alpha 0 outside), Repeat (clamp edges), Reflect (mirror), Wrap (tile).
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`wide_28mm`, `wide_21mm`, `ultra_wide_16mm`, `fisheye_10mm`, `wide_refined`, `anamorphic_wide_refine`, `wide_transparent_edges`, `wide_reflect_edges`, `wide_wrap_creative`.

## Notes
- Single pass, one nearest RGBA tap (4 scalar fetches), no loops/passes/extra inputs; Transparent out-of-frame pixels skip sampling. Centre is fixed at the frame centre (width/2, height/2).
- Clean-room approximation: single-term reciprocal radial law, X/Y correction as grid scale, nearest filtering (fine lines can stair-step). Ranges/presets are clean-room, not vendor values.
- Output is source-sized RGBA8; alpha comes from the single lookup (or 0 in Transparent mode).
