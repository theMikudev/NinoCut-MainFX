---
name: mainfx-universe-carousel
description: mainfx-universe-carousel usage notes for the NinoCut MainFX suite.
---

# Carousel

Clean-room remake of Universe Carousel (`com.themikudev.mainfx.universe_carousel`, catalog `fx-rg-universe-carousel`): vintage cross-processing, faded film, vignette, aspect frames and flickering light leaks. Output `rgba8`, same dimensions, premultiplied.

## Controls and defaults

- **Frame & Vignette**: `frame_style` = 16x9, Square, 16x9 Soft (default), Square Soft, None (outside the gate is transparent black, soft = 8% feather); `image_offset` -100..100% (0, positive moves picture right); `vignette_amount` 0..100% (40).
- **Color**: `color_process` (#f2a65a, neutral gray = identity), `red`/`green`/`blue` 0..100% (50 = neutral channel load), `fading` 0..100% (35, compresses to 0.11..0.89), `contrast` -100..100 (0, factor 2^(v/100)).
- **Light Leaks**: `light_style` = None, Diagonal Left, Diagonal Right (default), Top, Bottom, Corner; `light_opacity` 0..100% (35); `flicker_strength` 0..100% (25); `flicker_speed` 0..20 Hz (3); `color` (#ff8a3c); `flip_light_leak` (false, mirrors u/v).

## Presets

- `vintage_cross_process`, `faded_70s_film`, `soft_square_slide`, `hard_16x9_cinema`, `golden_leak`, `cool_cyan_fade`, `red_corner_burn`, `noir_vignette`.

## Tips

- Animate `flicker_strength` / `flicker_speed` for projector-style light leaks; animate `fading` (0 -> 80) for a memory/bleach transition.
- Set `frame_style` = None for full-frame grading; use 16x9 or Square hard gates for matte bars.
- Clean-room: Color Process is a gain+lift approximation; leaks are procedural Gaussians; every default/range is an original choice.
- Fuel: single pass, one nearest source read per non-empty pixel; leak math early-outs at None/opacity 0.
