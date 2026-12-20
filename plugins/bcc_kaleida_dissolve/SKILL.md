---
name: mainfx-bcc-kaleida-dissolve
description: mainfx-bcc-kaleida-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Kaleida Dissolve

Clean-room remake of BCC Kaleida Dissolve (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_kaleida_dissolve`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming/reveal clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **completion** - Transition Completion 0..100% (default 0); animate it from 0 to 100 to run the transition.
- **Tile Group:** `center` [0.5, 0.5] (XY vector); `tile_size` 0.35 (0.05..1.5 x); `style` Wheel (Unfold / Wheel / Fishead / Can Meas / Flip Flop / Flower / Web / Dia Cross / Flipper / Starlish / 5 Point Star / 6 Point Star / 7 Point Star / 9 Point Star / 10 Point Star / Variable Star); `star_count` 8 (3..24); `rotation` 0 (-360..360 degrees); `floating_center` true (true / false); `undistort` 0 (0..200 percent); `mix_with_original` 0 (0..100 percent); `flip_source` None (None / Horizontal / Vertical / Both); `apply_kaleida_to` Dissolve (Dissolve / Source Layer / Reveal Layer / Source and Reveal)
- **Region Animation Group:** `animation_type` None (None / Out / In / Out & In / In & Out); `region_type` Circle (Circle / Line); `direction` 0 (-360..360 degrees); `softness` 25 (0..100 percent); `center_point` [0.5, 0.5] (XY vector)
- **Color Group:** `brightness_peak` 110 (0..200 percent); `contrast_peak` 110 (0..200 percent)
- **The Animation Tuning Group:** `ease_in` 0 (0..100 percent); `ease_mid` 0 (0..100 percent); `ease_out` 0 (0..100 percent); `dissolve_duration` 100 (0..100 percent)

## Presets

Six presets (`unfold_center`, `wheel_spin`, `variable_star`, `flip_grid`, `line_reveal`, `full`) cover Unfold, eased circular Wheel, 9-point Variable Star rebound, mirrored Flip Flop, eased Line Flower and the exact 100% endpoint.

## Clean-room notes

- Boris documents the 16 style names and controls but publishes no formulas, ranges or defaults. The sector counts, grid-folding formulas, petal tilt, bell-hump weight, region normalization and all defaults/ranges are original clean-room choices; this is not a pixel-identical clone of the Continuum tile mapping.
- In a single pass the `Dissolve` and `Source and Reveal` Apply options share the same mapped sampling; only `Source Layer` and `Reveal Layer` differ by leaving one clip unmapped.
- `Mix With Original` blends toward the plain underlying dissolve, not toward the raw outgoing clip.

## Fuel notes

Single pass, no render buffers and no loops. Each active pixel performs a constant amount of trigonometry/coordinates plus nearest samples of source and `to` (at most 3 mapped/unmapped positions x 4 channels). Endpoints return after the 0/1 check. The prism/region math is skipped entirely when only endpoints are requested, and there are no taps, FBM calls or dynamic loops.

See README.md for the full behavior formulas, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_kaleida_dissolve --effect-preset unfold_center --effect-params '{"completion":50}' --effect-input to=shot2.png`.
