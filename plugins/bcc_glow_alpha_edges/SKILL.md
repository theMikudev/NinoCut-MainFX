---
name: mainfx-bcc-glow-alpha-edges
description: mainfx-bcc-glow-alpha-edges usage notes for the NinoCut MainFX suite.
---

# BCC Glow Alpha Edges

Use `com.themikudev.mainfx.bcc_glow_alpha_edges` for a glow that hugs the contours of an alpha channel or mask (titles, logos, mattes). Supplied images need real alpha; fully opaque frames produce no glow.

- `width` (px, 0..100, default 8): contour glow band width; the alpha matte is blurred with radius `R = width/2 + smoothness/2` px (two separable 3-tap nearest passes) and the contour `4*A*(1-A)` peaks on the alpha=0.5 boundary.
- `softness` (%, 0..100, default 50): power shaping `band^(1/(1+3*softness/100))`; higher = broader, softer glow edges.
- `smoothness` (px, 0..32, default 0): folded post-blur approximation — adds `smoothness/2` px to the alpha-blur radius and `smoothness/16` to the softness exponent (expo = `1/(1 + 3*softness/100 + smoothness/16)`), widening and softening the glow without extra passes.
- `apply_mode`: `None` (glow only), `Under` (default; glow behind the source), `Over` (glow over the source).
- `color` (default #ffffff; color alpha scales glow opacity). `mix_with_original` (0 = full glow effect, 100 = original source).
- Presets: `soft_white_glow`, `neon_cyan`, `halo_under`, `glow_only`, `tight_edge`, `wide_soft_wash`, `half_mix`, `red_thin_over`.
- Fuel: nearest taps only. Two separable 3-tap alpha-blur passes (3 source taps in `edge_h` + 3 pass taps in `edge_v`) + 1 shader pass read = 7 nearest fetches per pixel when radius >= 0.5 px; 3 fetches when width and smoothness give radius < 0.5 px. Verified OK at 64x64 and 512x288; fails the 2B fuel cap at 1920x1080 (~2,500-3,300 fuel/px). See README for details.
- Output: premultiplied RGBA8 at source dimensions. Clean-room approximation, not pixel-identical to Continuum.
