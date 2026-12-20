---
name: mainfx-bcc-dual-gradient
description: mainfx-bcc-dual-gradient usage notes for the NinoCut MainFX suite.
---

# BCC+ Dual Gradient

Use `com.themikudev.mainfx.bcc_dual_gradient` to blend two photographic colour filters across a gradient (for example warm skies fading into cool ground, teal/orange splits, colour strips or duotones).

- Two filters: Color 1 uses `color_1_preset` (`Custom`, `Warming`, `Cooling`, `Tobacco`, `Sky`, `Sepia`), `color_1` picker and `color_1_opacity` 0..100% (default 80); Color 2 mirrors these as `color_2_preset`, `color_2`, `color_2_opacity`. Non-Custom presets override the picker colour.
- Highlights: `preserve_highlights` 0..100% (default 20) keeps whites clean; `exposure_compensation` 0..100% (default 25) adds back luma lost to the filters (gain capped at 4x).
- Grad group: `type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `size` 0..100% (default 50; 0 = Color 2 everywhere), `angle` -180..180 degrees, corner pin vec2s `upper_left`/`upper_right`/`lower_right`/`lower_left`, `mix_with_original` 0..100%.
- Filter math: straight RGB is multiplied by `(1 - o + o*color)` per filter, where `o = opacity/100 * hp` and `hp = 1 - preserve_highlights/100 * smoothstep(0.5, 1.0, luma)`; results are blended by `gm = 1 - smoothstep(0, size/100, coord)` (Color 1 where gm = 1, Color 2 where gm = 0).
- `view` = `"Grad"` (or preset `grad_preview`) shows the dual-colour gradient layer for positioning. `gpu_rendering` is a compatibility enum with no visual effect.
- Presets: `sky_warmup`, `teal_orange`, `tobacco_sepia`, `cool_steel`, `strip_duotone`, `soft_nd_warm`, `grad_preview`.
- Animate opacities, `preserve_highlights`, `exposure_compensation`, `size`, `angle`, corners and `mix_with_original`; `view`, presets, `type` and `gpu_rendering` are static mode enums. No extra inputs.
- Alpha is preserved; RGB is processed in straight colour and re-premultiplied. Max 3 corner-pin Newton iterations per pixel, skipped for identity corners; single pass, no texture taps.
- Clean-room note: public docs mark defaults, ranges and formulas as not documented; filter colours, preset colours, highlight band and compensation formula are approximations (see README.md).
- Performance/fuel: single tap-free pass; early-out on neutral Output settings; well within the `min(2e9, 2e8 + width*height*1024)` instruction budget at any supported resolution.
