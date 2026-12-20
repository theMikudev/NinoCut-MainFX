---
name: mainfx-bcc-rgb-edges
description: mainfx-bcc-rgb-edges usage notes for the NinoCut MainFX suite.
---

# BCC RGB Edges

Use `com.themikudev.mainfx.bcc_rgb_edges` to detect edges separately in R, G and B and apply the resulting RGB edge image to the source with a selectable blend.

- `enhance`: Highlight, Shadow, Both (default). `light_direction` (deg, default 135; 0 = top, clockwise) and `light_elevation` (0..100, default 0; 100 = direction-independent gradient magnitude).
- `red_threshold` (0..100, default 10) / `red_intensity` (0..4, default 1) with `lock_threshold` / `lock_intensity` (default true) so Green/Blue follow Red; unlock to use `green_*` / `blue_*` individually. `edge_floor` (0..100%, default 0) cuts weak edges; `invert_rgb` inverts altered edges.
- `pre_blur` (0..16 px, default 0) widens the nearest-sampling step (`1 + pre_blur` px along the light axis; for the 4-neighbour stencil it is the neighbour distance when Light Elevation > 0).
- `post_blur` (0..32 px, default 0) with `lock_post_blur` (default true) and `red/green/blue_post_blur` per channel; `post_blur_quality` selects the 5-tap cross center weight: Pyramid 1/3, Pyramid Smoother 0.28, Gaussian Low 0.36, Gaussian Medium (default) 0.44, Gaussian High 0.52, Gaussian Higher 0.6, Gaussian Highest 0.68. Axial taps at ±round(radius) px share the remainder; radius <= 0.5 px early-outs to the plain center value.
- `make_alpha_from_edges` (default false): edge alpha = `clamp(r+g+b,0,1)` composited over source alpha.
- `reduce_flicker`: Off (default), 1-2-1, 2-3-2, 1-1-1 vertical deflicker before compositing.
- `apply_mode`: Normal (default), Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference; `apply_mix` (default 100; 0 = Normal); `mix_with_original` (0 = full effect, 100 = original).
- Presets: `classic_rgb_edges`, `neon_highlights`, `shadow_etch`, `solarized_edges`, `flat_elevation`, `soft_diffused`, `split_channels`, `alpha_from_edges`, `flicker_fix`, `half_mix`.
- Fuel: one pass + shader, nearest taps only. Default (directional 2-point path, no post blur, no flicker): 6 source fetches in the edge pass + 3 shader pass reads = 9 nearest fetches per pixel. Light Elevation > 0 uses a 4-neighbour stencil (12 source fetches). Post Blur adds 4 cross taps per active RGB channel (12 extra pass reads); Reduce Flicker adds 2 vertical pass reads per channel (6 extra). Worst case (elevation + post blur + flicker): 12 + 21 = 33 nearest reads. Verified OK at 64x64 (default); default exceeds the SDK 1.8.0 budget `min(2B, 200M + px*1024)` at 512x288 and 1920x1080, so validate/apply presets at 64x64 or small node-effect regions (post-blur/flicker presets are heavier still).
- Output: premultiplied RGBA8 at source dimensions; source alpha preserved unless `make_alpha_from_edges` is on. Clean-room approximation, not pixel-identical to Continuum.
