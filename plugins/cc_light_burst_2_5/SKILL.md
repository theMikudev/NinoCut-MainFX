---
name: mainfx-cc-light-burst-2-5
description: mainfx-cc-light-burst-2-5 usage notes for the NinoCut MainFX suite.
---

# CC Light Burst 2.5

Use `com.themikudev.mainfx.cc_light_burst_2_5` for light bursts, radial zoom streaks, flashes and god-ray style blasts radiating from a point.

Key controls:
- `center` normalized vec2 (default [0.5, 0.5]); `intensity` 0..10 (default 1); `ray_length` 0..100% (default 50) sets the radial span and tap count (2..16 bilinear taps).
- `burst`: `Straight` (constant-strength rays), `Fade` (inner samples fade, rays die off with distance), `Center` (symmetric in/out zoom burst).
- `halo_alpha`: off = source alpha is a light gel; on = rays cast through the alpha silhouette (opaque or fully transparent layers show nothing).
- `replace_colors` + `color`: recolor the rays; `#ffffff` leaves them white/bright.

Presets: `soft_burst`, `fade_streaks`, `center_zoom`, `halo_gold`, `neon_recolor`.

Tips:
- Works best on layers with alpha variation (logos, text, cut-outs); use `halo_alpha` on such cut-outs with `replace_colors` and a bright `color`.
- Animate `ray_length` and `intensity` together for a burst flash; keep `intensity` around 1-2.5 for readable results.
- Output is premultiplied RGBA8 at source dimensions.
