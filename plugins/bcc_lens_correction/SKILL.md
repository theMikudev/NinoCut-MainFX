---
name: mainfx-bcc-lens-correction
description: mainfx-bcc-lens-correction usage notes for the NinoCut MainFX suite.
---

# BCC Lens Correction

Use `com.themikudev.mainfx.bcc_lens_correction` to remove barrel/wide-angle/fisheye distortion (positive Correction) or pincushion distortion (negative Correction), with framing and perspective controls. It is a single nearest-sampled inverse remap around Lens Center; outside-frame regions are transparent and identity settings early-out with no sampling.

## Key parameters
- `correction` -100..100% (default 0): positive corrects barrel/fisheye, negative corrects pincushion. Radial law `r_src = r * (1 - (Correction/100 * 0.85) * r^2)`, factor clamped >= 0.08.
- `lens_center` vec2 [0.5,0.5]: optical center in normalized layer coordinates.
- `scale_master` 10..300% (default 100), `scale_x` / `scale_y` 10..200% (default 100): zoom applied after distortion; raise Scale Master to recover edges exposed by correction.
- `rotation` -180..180 deg (default 0): positive rotates image clockwise on screen.
- `vertical_perspective` / `horizontal_perspective` -100..100% (default 0): projective keystone pinch around frame center.
- `pan` vec2 [0,0]: normalized framing offset; positive moves content right/down.
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`gopro_wide`, `gopro_superview`, `fisheye_strong`, `pincushion_correct`, `keystone_vertical`, `architectural_horizontal`, `rotate_and_reframe`, `off_center_lens`, `subtle_wide`.

## Notes
- Single pass, one nearest RGBA source lookup per active in-frame pixel (4 scalar fetches), zero loops/passes/extra inputs. Identity settings and out-of-frame pixels skip sampling.
- Clean-room approximation: single-term polynomial radial law, single projective denominator instead of a homography, nearest filtering (edges may stair-step under strong remaps), outside frame transparent. GoPro-style presets are starting points, not vendor values.
- Output is source-sized RGBA8; alpha comes from the single lookup.
