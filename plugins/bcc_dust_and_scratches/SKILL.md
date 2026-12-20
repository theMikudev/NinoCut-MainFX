---
name: mainfx-bcc-dust-and-scratches
description: mainfx-bcc-dust-and-scratches usage notes for the NinoCut MainFX suite.
---

# BCC Dust and Scratches

Use `com.themikudev.mainfx.bcc_dust_and_scratches` to remove isolated dust specks, hot pixels and thin scratch pixels. It compares each pixel with a four-neighbour trimmed mean at +/-Radius (center + 4 nearest axial taps) and replaces the pixel only when its premultiplied RGB differs by more than Threshold. Alpha is preserved.

## Key parameters
- `radius` 0..8 px (default 2): distance to the four axial neighbours. Below 0.5 collapses onto the center and is an identity early-out. 1 = fine dust, 2 = default, 4..8 = larger specks/scratches.
- `threshold` 0..1 (default 0.06): replace only when the center differs from the trimmed mean by more than this. Lower = more pixels affected; higher = reduced effect; 1 = identity early-out.
- `mix_with_original` 0..100% (default 0): 0 = full filtered result, 100 = original source (identity early-out); 35-50 gives a gentler cleanup.
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`fine_dust` (r1, 0.04), `standard_cleanup` (r2, 0.06), `heavy_scratches` (r4, 0.10), `fine_grain` (r1, 0.02), `wide_cleanup` (r6, 0.08), `subtle_mix` (r2, 0.05, mix 35), `max_radius` (r8, 0.12), `half_mix` (r3, 0.06, mix 50).

## Notes
- Single pass, max 5 taps (center + 4 nearest axial neighbours), 12 scalar RGB fetches per active pixel, no loops/passes/extra inputs. Transparent pixels and neutral settings early-out before sampling.
- Clean-room approximation: trimmed mean of the four axial neighbours instead of a full median over the radius disk; no diagonal taps, nearest sampling, radius capped at 8 px. Threshold uses normalized 0..1 RGB difference.
- Premultiplied RGB is filtered and source alpha is preserved. Output is source-sized RGBA8.
