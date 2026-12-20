---
name: mainfx-universe-long-shadow
description: mainfx-universe-long-shadow usage notes for the NinoCut MainFX suite.
---

# Long Shadow

Clean-room remake of Universe Long Shadow (`com.themikudev.mainfx.universe_long_shadow`, catalog `fx-rg-universe-long-shadow`): extrudes the source alpha matte along a chosen angle to cast a long, optionally tinted, expanded, cropped and masked shadow.

## Controls and defaults

- `angle`: -360..360 degrees, default 45 (0 = right, 90 = down, y-down coordinates). Animatable.
- `length`: 0..480 px, default 160. Capped at 480 px. Animatable.
- `color`: shadow tint, default #000000.
- `shadow_opacity`: 0..100%, default 80. Animatable.
- `expansion`: 0..50 px, default 0; 5-tap cross dilation of the matte. Documented example 5.
- Source Crop group: `source_crop` (off), `crop_left` 0, `crop_right` 1 (normalized horizontal window that may cast the shadow).
- Mask group: `enable_mask` (off), `show_mask` (off), `mask_shape` Rectangle (default) / Ellipse, `mask_position` [0.5, 0.5], `mask_width` / `mask_height` (percent of frame, default 60), `mask_angle` 0, `mask_feather` 20, `invert_mask` off.
- `composite_over_source`: default on; off outputs only the shadow with alpha.

## Presets

- `classic_black` - 45°, 160 px, black, 80%.
- `hard_comic` - 45°, 220 px, 100% opaque, 2 px expansion.
- `sunset_orange` - 30°, 260 px, orange, 65%.
- `soft_float` - 90°, 90 px, blue-gray, 45%, 6 px expansion.
- `upward_cutout` - -135°, 180 px, violet, shadow only.
- `crop_shadow` - Source Crop 0.25..0.75, 150 px.
- `masked_violet` - Ellipse mask 70% x 70%, feather 40, 300 px at 60°.
- `max_length` - 480 px, 35°, 90%.

## Tips

- Apply to keyed text, logos or elements with alpha. Opaque full-frame footage hides the shadow when Composite Over Source is on.
- Animate `angle` or `length` for growing shadow reveals; animate `shadow_opacity` for fade-ins.
- Enable `show_mask` with `enable_mask` to check mask placement; it outputs an opaque grayscale matte.
- Fuel/limits: 7 named passes + final shader (SDK max 8), 32 px propagation chunks, Length capped at 480 px, at most ~32 pass/alpha lookups per pixel. Heavy at 4K; designed for the 1.8.0 fuel budget at HD and below.
