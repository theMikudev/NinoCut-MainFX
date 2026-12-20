---
name: mainfx-bcc-color-shadow
description: mainfx-bcc-color-shadow usage notes for the NinoCut MainFX suite.
---

# BCC Color Shadow

Use `com.themikudev.mainfx.bcc_color_shadow` for a high-contrast silhouette over or under a custom two-color gradient (Continuum BCC+ Color Shadow, BCC Art Looks).

## Key parameters
- `view` Output | Grad (default Output); `threshold` 0..100 (default 50; 0 = pure gradient, 100 = full detail); `invert` bool (default false).
- `background_color` (default #0b0b12), `color_1` (top/t=0, default #ff4f3a), `color_2` (bottom/t=1, default #2a1c7a).
- `type` Top-to-bottom | Bottom-to-top | Left-to-right | Right-to-left | Horizontal Strip | Vertical Strip; `size` 0.1..0.4..4 (default 1); `angle` -180..180 deg.
- Quad corners `upper_left`, `upper_right`, `lower_right`, `lower_left` (vec2, default unit square); non-default corners use 3 Newton iterations of inverse bilinear mapping.
- `mix_with_original` 0..100 (default 0). Output rgba8, source dimensions, source alpha preserved.

## Presets
`sunset_shadow`, `inverted_neon`, `left_right_duotone`, `horizontal_band`, `angled_quad`, `gradient_preview`, `ink_poster`.

## Notes
- Zero texture taps, closed-form per-pixel math; non-default quad corners add 3 fixed Newton iterations.
- Clean-room approximations: detail mask `smoothstep(1 - threshold/100 - 0.06, 1 - threshold/100 + 0.06, luma)`; strip types are ping-pong gradients; gradient colors, invert direction and quad solver are documented in README.md. GPU Rendering, PixelChooser/Mocha and Compare Mode are omitted.
