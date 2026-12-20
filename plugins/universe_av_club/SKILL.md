---
name: mainfx-universe-av-club
description: mainfx-universe-av-club usage notes for the NinoCut MainFX suite.
---

# AV Club

Clean-room remake of Universe AV Club (`com.themikudev.mainfx.universe_av_club`, catalog `fx-rg-universe-av-club`): gives text and alpha footage the degraded look of an old commercial or badly-keyed clip. Output `rgba8`, same dimensions, premultiplied.

## Controls and defaults

- **Source**: `source_fuzzy` 0..100 (20) feather blur; `source_block` 0..100 (5) pixel blocks (1 + floor(v*0.3) px); `unmult` (off) removes black by using max(RGB) as alpha.
- **Tint**: `tint` color (#ff9a4d), `tint_strength` 0..100 (30); tint flickers with the blink wave.
- **Edge**: `edge_freakout` 0..100 (25), `edge_color` (#ff4fd0), `edge_hue_noise` 0..100 (15), `edge_luma_noise` 0..100 (15).
- **Color**: `quantize_color` 0..100 (85) where 0 = full reduction (1 level) and 100 = no reduction (bypass); `sharpen` 0..100 (20) luma unsharp.
- **Distortion**: `separation` 0..64 px (4) shifts source right relative to edges; `post_noise` 0..100 (12); `jitter` 0..100 (10) per-cell per-frame nearest displacement.
- **Shadow**: `shadow_enable` (off), `shadow_wiggle` 0..100 (25), `shadow_offset` 0..100 px (12) locked at 45 degrees, `shadow_color` (#000000).
- **Blink & Blend**: `blink_speed` 0..30 (2, 0 = off); `color_blink` (off) desaturates only color instead of gating alpha; `blend_original` 0..100 (15) mixes the original source on top.

## Presets

- `vhs_commercial` - default retro commercial look.
- `bad_chroma_key` - lime edge fringe, heavy freakout, blocky source.
- `late_night_infomercial` - hard 45-degree shadow, aggressive blink, noise.
- `ghost_broadcast` - pale feathered halo with color-only blink.
- `color_blink_arcade` - chunky blocks, cyan/magenta edges, fast color blink.
- `subtle_fringe` - light feather/fringe with high Blend Original.

## Tips

- Animate `blink_speed`, `jitter` and `edge_freakout` for unstable retro motion; `seed` does not exist, motion is deterministic from `frame`/`time`.
- For text on black, enable `unmult` or start from a transparent PNG; Alpha Outline-style edges come from alpha and luma gradients.
- Clean-room approximations: edge detection is a 1px luma/alpha gradient; freakout is color mixing + alpha halo rather than spatial edge blur; sharpen is luma-only; all sampling is nearest.
- Fuel: single pass, 4 base source reads + 16 fuzzy taps only when fuzzy > 0 + 8 edge-neighbour reads; heavy stages early-out when zero. Color Blink desaturates rather than hiding color.
