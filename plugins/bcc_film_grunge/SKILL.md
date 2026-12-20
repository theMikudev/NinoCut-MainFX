---
name: mainfx-bcc-film-grunge
description: mainfx-bcc-film-grunge usage notes for the NinoCut MainFX suite.
---

# BCC+ Film Grunge

Use `com.themikudev.mainfx.bcc_film_grunge` to overlay procedural old-film damage on footage: dirt, hair, scratches, stains, splotches, gate weave, flicker, colored vignette and response-masked grain, all in one deterministic shader.

## Key parameters
- Global: `view` (Output, Dirt, Grain, Hair, Scratches, Splotches, Stains, Vignette), `randomize` 0..100 (global procedural seed), `mix_with_original` 0..100 (100 = source early-out in Output view).
- Dirt / Hair / Splotches / Stains: each has `*_opacity`, `*_amount`, `*_size` 0..100 and `*_type` Positive (black marks) / Negative (white marks). Dirt uses a 48-unit cellular grid (re-rolled per frame); splotches a 7-unit lumpy cellular grid; stains a thresholded value-noise cloud; hair up to 3 curved strands.
- Scratches: `scratches_opacity`, `scratches_amount` (up to 4 lines), `scratches_width`, `scratches_length`, `scratches_variance` (side-to-side wobble over time), `scratches_roughness` (erosion gaps), `scratches_type`.
- Motion/texture: `weave_amount` / `weave_speed` (0 = no weave), `flicker_amount` / `flicker_speed` (0 = no flicker).
- Vignette: `vignette_opacity`, `vignette_color` (default #000000), `vignette_size`, `vignette_roundness` (0 square .. 100 circle), `vignette_softness`.
- Grain: `grain_enable`, `grain_monochrome` (uses Red Amount for all channels), `grain_size`, `grain_red_amount` / `grain_green_amount` / `grain_blue_amount`, `grain_softness`, `grain_response_position` / `grain_response_range` / `grain_response_minimum`, `grain_animate`, `grain_random_seed`.
- `gpu_rendering` is a parity-only no-op.

## Presets
`vintage_damage`, `clean_film_grain`, `battered_archive`, `negative_grunge`, `silent_era`, `subtle_matte`.

## Notes
- Single pass, no extra inputs, RGBA8, same dimensions, source alpha preserved (premultiplied); loops are fixed at 3 hair slots and 4 scratch slots.
- Views isolate layers as diagnostic grayscale mattes (Grain view is a field around 0.5) and bypass Mix with Original.
- Documented controls not exposed (vignette rotation/distortion/position, weave XY/edge mode, per-channel grain sizes, etc.) and all clean-room formulas are listed in README.md.
