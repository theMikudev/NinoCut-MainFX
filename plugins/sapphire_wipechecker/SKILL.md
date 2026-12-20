---
name: mainfx-sapphire_wipechecker
description: mainfx-sapphire_wipechecker usage notes for the NinoCut MainFX suite.
---

# WipeChecker

Use `com.themikudev.mainfx.sapphire_wipechecker` for growing/shrinking grid of checker squares two-input transition wipes. Required input: `--effect-input to=<image>` (source = foreground/first clip, `to` = background/revealed second clip). Output is `rgba8`, same dimensions.

## Key parameters

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). `transition_dir` `"Wipe Off to Bg"` (default; source -> `to`) or `"Wipe On from Bg"` (reverse). `auto_trans=true` ramps by `frame/(duration_frames-1)`.
- `checkers` `"Grow"` (default; squares reveal `to`) or `"Shrink"` (source squares recede). `angle` default 45, `frequency` default 6 (0.1..64), `rel_width` default 1, `rel_wid_pre_rot` default 1, `shift` vec2 `[0,0]`.
- `grad_add` (-10..10, default 0) and `grad_angle` (default 0 = left-to-right) apply `pl = clamp(pe + grad_add*gt*4*pe*(1-pe), 0, 1)`; `edge_softness` 0..1 (default 0) softens pattern edges in frame-width units.
- Border/glow: `border_width` 0..1 (default 0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1, `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: `"All Opaque"` | `"Normal"` | `"As Premult"`.
- Full parameter names: progress, transition_dir, auto_trans, checkers, angle, frequency, rel_width, rel_wid_pre_rot, shift, edge_softness, grad_add, grad_angle, border_width, border_color, border_opacity, border_softness, border_shift, border_glow, glow_width, width_red, width_green, width_blue, glow_color, noise_amp, noise_freq, noise_speed, opacity.

## Presets

- `start`: 0%: source only (Wipe Off to Bg).
- `grow_quarter`: Grow at 25% with small soft-edge squares.
- `grow_half`: Grow at 50%, 45-degree grid, frequency 6.
- `shrink_half`: Shrink at 50%: source squares recede inward.
- `diamond_grid`: Rotated, anisotropic dense checker grid with shifted pattern.
- `gradient_sweep`: Timing gradient sweeps the checker pattern left-to-right at mid-wipe.
- `glowing_edges`: Mid-wipe checker squares with gold border and cyan RGB-fringed noisy glow.
- `full`: 100%: to only (Wipe Off to Bg).

## Limits and approximations

- Single-pass direct shader; exact 0/1 early-outs return raw source/`to`, so borders/glow render only for `0 < pe < 1`.
- Clean-room formulas (not Sapphire internals): see README. One square per rotated cell; square metric normalized to cell edge. Shift/Border/Glow widths are in frame-width fractions; Frequency is cycles per frame width; out-of-range documented values are capped as listed in the manifest.
- Fuel: no spatial sampling loops; at most 4 nearest samples of `to` per pixel and one `noise3` call only when glow and noise are active.
