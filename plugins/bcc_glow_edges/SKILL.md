---
name: mainfx-bcc-glow-edges
description: mainfx-bcc-glow-edges usage notes for the NinoCut MainFX suite.
---

# BCC Glow Edges

Use `com.themikudev.mainfx.bcc_ice_halos` for clean-room BCC Glow Edges: detect lines and contours and bloom only those edges with colored Add/Screen light, for neon outlines, titles, logos and stylized footage.

## Controls and defaults

- `view`: Output (final composite) or Edge (raw edge matte after Edge Group Blur, grayscale premultiplied by source alpha).
- Edge Group: `edge_brightness` 0..500% (default 150; higher catches weaker/finer edges), `edge_blur` 0..100 px (default 2; softness of the edge matte, sigma = value/2, 0 = crisp).
- Glow Group: `brightness` 0..500% (default 150), `blur_x` / `blur_y` 0..200 px (default 24; sigma = value/2), `blur_gang` (default on: vertical uses Blur X), `color` (#ffffff, alpha scales opacity), `blend_mode` Add or Screen (default).
- Alpha Group: `glow_from_alpha` 0..100% (0 = edge/source RGB, 100 = grayscale from source alpha), `glow_under_source` 0..100% (0 = glow in front, 100 = behind source, visible only through transparent/low-alpha areas), `mix_with_original` 0..100% (0 = full effect, 100 = original).
- `gpu_rendering` is parity-only.

## Presets

`neon_contours`, `hot_add`, `soft_screen`, `under_source`, `wide_bloom`, `razor_lines`, `mono_pencil`, `edge_view`.

## Tips

- For text/logo cut-outs, render on a transparent background: transparent pixels use a white emission fallback tinted by `color`, so the halo still spreads outside the glyphs. Set `glow_under_source=100` to put it behind the glyphs, or 0 to add it on top.
- Use `view=Edge` to tune `edge_brightness` and `edge_blur` before dialing the glow look.
- For a clean colored neon line, raise `edge_brightness` (180-260), pick a saturated `color`, and lower `edge_blur` to 0-2 px.
- Fuel: 5 rgba32f passes (edge matte, scalar edge blur H/V, horizontal glow+emission, RGBA vertical glow), all nearest 3-tap kernels with zero-offset copy early-outs when sigma <= 0.25 px; no loops or extra inputs. Edge/blur/composite formulas are clean-room approximations, not pixel-identical to Continuum.
