---
name: mainfx-universe-socialize
description: mainfx-universe-socialize usage notes for the NinoCut MainFX suite.
---

# Socialize

Clean-room remake of Universe Socialize (`com.themikudev.mainfx.universe_socialize`, catalog `fx-rg-universe-socialize`): crops footage to a social-media aspect ratio, frames it with an inside stroke and shows a blurred/dimmed/matte background outside the crop.

## Controls and defaults

- `ratio_width`: 0.1..100, default 1; `ratio_height`: 0.1..100, default 1. Only the ratio matters (1:1, 4:5, 9:16, 16:9, 2.39:1, 4:3).
- `horizontal_offset` / `vertical_offset`: -100..100%, default 0. Shift the crop window; beyond the source, sampling mirrors.
- `stroke_overlay` (off), `stroke_color` (#ffffff), `stroke_width` (8 px, 0..200): inside stroke along the crop edge.
- `overlay_color` (#000000), `overlay_opacity` (100%, 0..100): matte covering everything outside the crop.
- `background_opacity` (100%, 0..100), `background_blur` (0, 0..100): blurred original image behind the matte. Background Opacity 0 + Overlay Opacity 0 = transparent outside.
- `stretch_to_fit` (off): on maps the crop-window selection across the crop rectangle; off maps source pixels 1:1.

## Presets

- `instagram_square` - 1:1, black matte 85%, blurred dim background, white 8 px stroke.
- `instagram_portrait` - 4:5, #101014 matte, blurred background, white 8 px stroke.
- `stories_9x16` - 9:16, 100% black matte, transparent background.
- `youtube_16x9` - 16:9, no matte, full background.
- `cinema_2_39` - 2.39:1, black letterbox matte.
- `classic_4x3` - 4:3, near-opaque dark matte.
- `framed_story` - 9:16, transparent matte/background, white 14 px stroke.

## Tips

- No extra inputs: apply directly to the source layer with `--effect-plugin com.themikudev.mainfx.universe_socialize`.
- Animate `ratio_width`/`ratio_height` or offsets for animated reframing; animate `background_blur` for focus pulls in the matte area.
- Clean-room notes: crop is the max-fit target-aspect rectangle centered in the frame plus offsets; background blur is a two-pass 5-tap Gaussian with tap step `background_blur * 0.1` px; sampling uses mirror wrap.
- Fuel: two 5-tap blur passes (early-out identity at blur 0) plus a final shader with at most 4 bilinear source taps per pixel.
