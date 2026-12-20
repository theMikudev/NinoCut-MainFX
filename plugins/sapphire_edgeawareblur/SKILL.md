---
name: mainfx-sapphire-edgeawareblur
description: mainfx-sapphire-edgeawareblur usage notes for the NinoCut MainFX suite.
---

# EdgeAwareBlur

Use `com.themikudev.mainfx.sapphire_edgeawareblur` (EdgeAwareBlur) to blur areas of similar color while preserving edges between different colors.

- Blur: `blur_amount` (default 0.4, fraction of frame dimension; tap radius = 0.5*amount*rel*size), `blur_rel` vec2 [1,1], `filter` = Box | Triangle | Gauss (default) | Smooth (broader Gaussian), `subpixel` (Sharp Edges only: bilinear on, nearest rounded off).
- Edges: `edge_threshold` (default 0.1; RGB range tolerance and half-value edge-map floor), `use_alpha_edges` (adds alpha gradient). `edge_smooth` is parity-only.
- `blur_type` = Sharp Edges (default; tight range gate + edge-map rejection) | Soft Edges (bilateral falloff) | Softer Edges (wide tolerance, half edge-map rejection).
- Optional inputs: `edge_source` (`--effect-input edge_source=<image>`, defaults to source) and `matte` (`--effect-input matte=<image>`, blur only in bright matte areas; `matte_use` Luma/Alpha, `invert_matte`).
- `opacity` = Normal (default) | All Opaque | As Premult. `show_blur_amount` is a UI-only parity toggle.
- Presets: default_sharp_edges, watercolor_cartoon, soft_natural, softer_softfocus, triangle_median_look, smooth_antialias, horizontal_streak, premult_matte_alpha.
- Fuel/limits: 2 passes (edge map + final shader), 9 fixed taps, nearest sampling except Sharp Edges + Subpixel. Clean-room approximations: 9-tap bilateral quadrature, 1-px central-difference edge map, Smooth as broader Gaussian, Edge Smooth parity-only.
