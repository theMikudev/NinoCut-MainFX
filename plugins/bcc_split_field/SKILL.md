---
name: mainfx-bcc-split-field
description: mainfx-bcc-split-field usage notes for the NinoCut MainFX suite.
---

# BCC Split Field

Clean-room BCC+ Split Field (BCC Optical Diffusion). Plugin id: `com.themikudev.mainfx.bcc_split_field`. Single input `source`; output `rgba8` at source dimensions, alpha preserved. No extra inputs.

## Parameters
- **Effect controls:** `view` Output|Split (default Output; Split = diagnostic split gradient, white = blurred side); `mix_with_original` 0..100 (default 0; 100 = exact source early-out); `gpu_rendering` Default|16 Bit Float|32 Bit Float|Disabled (no-op).
- **Split Group:** `blur_x` 0..100 (default 30); `blur_y` 0..100 (default 30); `blur_gang` bool (default true -> Blur Y follows Blur X); `position` vec2 [0.5,0.5]; `rotation` -180..180 deg (default 0 = vertical line, blurred side right); `split_blur` 0..100 (default 15; edge softness, 0 = crisp).

## Presets
`soft_half`, `diagonal_dream`, `tight_portrait`, `horizon_focus`, `heavy_defocus`, `split_matte` (Split view), `subtle_tilt`.

## Clean-room notes
- Official docs give no defaults/formulas; kernel radius = `0.09 * min(W,H) * value/100` px on a 3x3 binomial bilinear kernel; split edge half-width = `0.5 + 0.08 * min(W,H) * split_blur/100` px.
- Rotate to taste: 0 = vertical split, 90 = horizontal split. Animate `position.x` 0 -> 1 to sweep the focus line; uncap `blur_gang` and lower `blur_y` for streaky horizontal defocus.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_split_field --effect-preset diagonal_dream --effect-params '{"position":[0.4,0.5],"split_blur":25}'`.

## Fuel notes
Single pass, no buffers. Sharp side: 1 implicit sample. Blurred side: at most 9 bilinear taps (3x3 loop) only when mask > 0 and radius > 0; `view=Split` and `mix_with_original=100` skip taps. Inside the 200M base + 1024/source-pixel host budget.

See README.md for parameter table, approximations and build commands.
