---
name: mainfx-sapphire-parallaxstrips
description: mainfx-sapphire-parallaxstrips usage notes for the NinoCut MainFX suite.
---

# ParallaxStrips

Use `com.themikudev.mainfx.sapphire_parallaxstrips` for refracting 3D glass strips that slide across the image and shift the picture inside each strip, clean-room Sapphire 2027 ParallaxStrips.

- Evolution: `mode` Automatic|Manual; `manual_amount` (default 1; with Fade:End 1 = strongest, 0 = faded source; Fade:Start reversed); `slow_fade` (0 = linear, default 0.9); `fade` Start|End (default End). Automatic uses clip time and `duration`.
- Strips: `n_strips` (1..1000, default 50; shader evaluates max 24 stratified candidates), `size` (0.35 image widths), `rel_height` (0.3), `size_vary` [0.1,0.1], `angle` (deg), `depth` (2), `full_height`, `seed` (0.123).
- Motion/refraction: `strip_speed` (0.4), `strip_speed_vary`, `shift_amount` (0.6 image widths), `shift_vary`, `all_strips_shift` (vec2), `z_dist` (1; >1 zooms source out).
- Output/source: `show` Result|Strips Over Source|Strips Over Black; `wrap` No|Tile|Reflect (default Reflect); `flip_tiles` (with Tile).
- Optional Mask: pass `--effect-input matte=<image>` (ignored when absent); `mask_use` Luma|Alpha, `blur_mask` (5-tap cross), `invert_mask`. White = strip result, black = source.
- Presets: default_parallax, full_height_slide, manual_mid, manual_fade_in, debug_strips, angled_glass, tile_flip.
- Limits: constant-bounded 24-candidate strip loop; single nearest source sample per pixel; no strip coverage guarantee; N>24 is stratified-sampled. Use Manual mode for deterministic still frames (Automatic depends on clip time/duration).
