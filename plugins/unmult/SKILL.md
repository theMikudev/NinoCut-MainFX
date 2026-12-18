---
name: mainfx-unmult
description: mainfx-unmult usage notes for the NinoCut MainFX suite.
---

# Unmult

Use `com.themikudev.mainfx.unmult` (AE Unmult) to key out a solid black or white background from footage (smoke, sparks, paint, titles) and restore clean foreground colors. No extra inputs.

- `background_color`: Black (default) or White.
- `black_level` 0..1 (default 0): used for Black; signal v = max(R,G,B) of straight source; v <= level becomes transparent. `white_level` 0..1 (default 1): used for White; signal v = min(R,G,B); v >= level becomes transparent.
- `softness` 0..1 (default 0): 0 = hard cutoff; >0 = smoothstep ramp: Black m = smoothstep(L, L+soft, v); White m = 1 - smoothstep(L-soft, L, v). out_alpha = source_alpha * m.
- `remove_color_matting` (default true): F = (s - (1-m)*B)/m with B = 0 (Black) or 1 (White); output RGB = F * out_alpha. Off: RGB = straight source color * out_alpha.
- `clip_hdr_results` (default true): clamp F to 0..1 during Remove Color Matting. Off leaves F unclamped in float (RGBA8 output still quantizes to 0..1).
- Presets: black_cutout, black_soft, white_cutout, white_soft, raw_alpha_black, white_unclipped.
- Example: `--effect-preset black_soft` for glows/smoke on black; `--effect-preset white_cutout` for clean white backgrounds. Lower Softness for crisp edges, raise Black Level to drop dark noise.
