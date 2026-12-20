---
name: mainfx-bcc-borders
description: mainfx-bcc-borders usage notes for the NinoCut MainFX suite.
---

# BCC+ Borders

Use `com.themikudev.mainfx.bcc_borders` (clean-room BCC+ Borders) to add an analytic frame/border in a single direct-math pass.

- `type`: Custom (default; rectangular border using `size` and `color`) or one of 11 clean-room premade styles: Black Matte, White Matte, Soft Vignette, Rounded Corners, Double Line, Film Frame, Polaroid, Postage Stamp, Torn Edge, Inset Line, Grunge Edge.
- `size` (0..50 % of short side, default 8) and `color` (default #000000) apply only to Custom; premade styles have their own base thickness (5-24% of short side) and colour.
- `orientation`: "0 degrees" (default), "90 degrees", "180 degrees", "270 degrees"; `rotate` (-180..180 deg, default 0) adds free clockwise rotation. Asymmetric styles (Polaroid, Film Frame) carry their thicker bottom side clockwise with 90-degree steps.
- `invert` (default false): inverts border RGB only.
- `roughness` (0..100, default 0): two-octave deterministic value noise displaces the inner edge (+/-8% short side at 100). `randomize` (bool) re-seeds the noise per frame.
- `softness` (0..100, default 0): feather width 0.12 * short side * scale * softness/100 (smoothstep coverage); 0 = crisp edge. Soft Vignette adds an intrinsic 9% feather.
- `scale` (0..300 %, default 100): scales thickness, noise displacement and feather widths.
- `mix_with_original` (0..100 %, default 0): 0 = bordered, 100 = original source (early-out).
- `gpu_rendering`: host-only no-op.
- Cost: direct math only, no extra passes; 4 nearest source reads only where coverage > 0; +2 noise2 calls when roughness > 0 or for Torn Edge/Grunge Edge.
- Presets: black_matte, white_matte, custom_red_frame, custom_gold_soft, soft_vignette_dark, rounded_frame, film_frame, polaroid_rotated, postage_stamp_grunge, torn_paper, grunge_heavy, double_line, inset_line.
- Clean-room note: the vendor's 11 premade border names/patterns and the exact formulas are undocumented; the styles here are direct-math interpretations.
