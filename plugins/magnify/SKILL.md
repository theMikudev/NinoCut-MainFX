---
name: mainfx-magnify
description: mainfx-magnify usage notes for the NinoCut MainFX suite.
---

# Magnify

Use `com.themikudev.mainfx.magnify` to enlarge (or minify) part or all of a layer like a magnifying glass, with optional feathered edges, blend modes and scatter noise.

## Parameters
- `shape`: `Circle` (default, Euclidean radius) or `Square` (Chebyshev metric, Size = half-side).
- `center` (normalized vec2, default [0.5, 0.5]): lens center, multiplied by layer width/height.
- `magnification` (%, 1..1000, default 200): scale percentage. >100 magnifies, 100 = identity, <100 minifies. Samples use `q = center + (p - center) / (magnification / 100)`.
- `link`: `None` (default; R = Size, F = Feather), `Size To Magnification` (R = M*Size), or `Size & Feather To Magnification` (R = M*Size, F = M*Feather).
- `size` (px, 1..4000, default 24): lens radius/half-side before Link. `feather` (px, 0..2000, default 6): inner fade band; coverage = `1 - smoothstep(max(R-F,0), R, d)`.
- `opacity` (%, 0..100, default 100): opacity of the magnified area relative to the original layer.
- `scaling`: `Soft` (default, Catmull-Rom bicubic), `Standard` (nearest neighbor, sharp/pixelated), `Scatter` (nearest neighbor with deterministic hash jitter of amplitude `1.5 * max(M - 1, 0)` source px).
- `blending_mode`: `None` (output only the lens area, transparent outside), `Normal` (default), `Multiply`, `Screen`, `Overlay`, `Add` (source-over composite of magnified area over original).
- `resize_layer` (bool, default false): AE parity parameter; NinoCut cannot grow layer bounds, so it has no rendering effect (always clipped to the same layer; Link != None disables it per Adobe's rule).

## Presets
- `magnifying_glass` - 2x circle, size 20, feather 5, Soft, Normal.
- `pixel_zoom` - 4x square, size 14, feather 0, Standard.
- `scatter_zoom` - 3x circle, size 18, feather 4, Scatter.
- `soft_focus` - 2.5x circle, size 10, feather 8, opacity 90.
- `link_growth` - 150% with Size & Feather To Magnification.
- `cutout_lens` - Blending Mode None, off-center 1.8x lens with transparent surroundings.

## Usage notes and limits
- Source samples outside `[0, width-1] x [0, height-1]` are transparent premultiplied 0; inside the layer the selected filter samples premultiplied RGBA with clamped edge addressing. Minifying lenses or off-center lenses can therefore pull transparent areas into the lens.
- Do not expect layer growth from `resize_layer`; output dimensions are always identical to the input.
- Animate `magnification`, `center`, `size`, `feather` and `opacity` with keyframes. Link, scaling, shape and blending_mode are static.
- Single pass, one 4-channel sample per pixel (bicubic or nearest), no loops; within the 200M per-frame fuel budget. Output `rgba8`, same dimensions.
