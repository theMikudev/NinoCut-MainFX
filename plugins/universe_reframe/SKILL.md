---
name: mainfx-universe-reframe
description: mainfx-universe-reframe usage notes for the NinoCut MainFX suite.
---

# Reframe

Clean-room remake of Universe Reframe (`com.themikudev.mainfx.universe_reframe`, catalog `fx-rg-universe-reframe`): frames and animates a transformed copy of the source over an optional background, with border, crop, feather and offsets.

## Inputs

- Optional `background` image input (`--effect-input background=base.png`), stretched over the full base frame. Omitted: original source is the full-frame base.

## Controls and defaults

- Superimposed picture: `position` [0.5,0.5], `scale_x` 100%, `scale_proportional` on, `scale_y` 100%, `rotate_x`/`rotate_y` 0 (-85..85 deg), `rotate_z` 0 (-180..180 deg).
- Animation: `animation_timing` Manual (default) / Automatic, `completion` 1 (0 = full screen, 1 = placed), `intro_animation` off, `outro_animation` off, `intro_start` 0 s, `outro_start` 5 s, `animation_duration` 1 s, `animation_tween` Ease In Out (Linear, Ease In, Ease Out, Ease In Out, Overshoot, Bounce).
- Border: `border_width` 0 px (0..500), `border_color_type` Solid / Gradient, `border_color_1` #ffffff, `border_color_2` #000000, `gradient_adjust` 50%, `border_opacity` 100%.
- Crop and Feather: `crop_x` / `crop_y` 100% (visible source fraction; 0 -> 100 grows a dot into full image), `feather_direction` Vertical (left/right edges) / Horizontal (top/bottom edges), `feather` 0 (-100..100; positive fades right/bottom, negative left/top), `falloff` 50%, `offset_x` / `offset_y` 0 (-100..100%, clamp-edge streaks), `rotate_x`/`rotate_y`/`rotate_z`.

## Presets

- `intro_upper_right`, `intro_lower_left`, `intro_outro_lower_left` - Automatic timed placements.
- `manual_upper_left`, `split_reveal`, `soft_feather_card`, `full_width_banner` - Manual layouts.
- `identity` - Neutral full-size centered frame, no border.

## Tips

- For the classic shrink-to-corner: set `animation_timing = Automatic`, `intro_animation = true`, `intro_start = 0`, `animation_duration = 1.5`, position/scale to the corner size. Add `outro_animation` + `outro_start` to return to full screen.
- Keep outro_start at least intro_start + duration apart, or outro overrides intro as soon as it starts.
- Animate `completion` manually for scrub-driven reveals (e.g. 0 -> 1 grows the frame and scales it into place).
- Clean-room notes: 3D tilt uses approximate inverse-Euler projection with 1200 px perspective; border ring lies outside the frame; gradient is diagonal weighted by gradient_adjust; feathered overlay multiplies both color and alpha.
- Fuel: single direct shader, no passes/loops; one background bilinear tap when provided, up to 4 source bilinear taps only inside the frame, analytic border otherwise.
