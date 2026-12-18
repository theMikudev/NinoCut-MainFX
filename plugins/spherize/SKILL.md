---
name: mainfx-spherize
description: mainfx-spherize usage notes for the NinoCut MainFX suite.
---

# Spherize

Use `com.themikudev.mainfx.spherize` to wrap a circular region of a layer onto a sphere (center magnified, rim compressed).

## Parameters
- `radius` (pixels, 1..4000, default 50): radius of the sphere; pixels at or beyond this distance from Center are unchanged. For a whole-layer globe, set radius >= distance from Center to the farthest layer corner.
- `center` (normalized vec2, default [0.5, 0.5]): sphere center, multiplied by layer width/height.
- `quality` (`Best` default, `Draft`): Best = Catmull-Rom bicubic subpixel sampling; Draft = nearest whole pixel (pixelated, faster), mirroring After Effects Best/Draft layer quality.

## Presets
- `globe` - 50 px centered sphere, Best.
- `small_lens` - 20 px lens, Best.
- `draft_preview` - 32 px sphere, Draft nearest-neighbor.
- `offcenter_globe` - 24 px sphere at [0.35, 0.4], Best.
- `wide_sphere` - 36 px sphere, Best.

## Formula and behavior
- For `d = hypot(p - c) < radius`, `u = d / radius`, source radial fraction `s = (2/pi) * asin(u)`, and the sample position is `q = c + (p - c) * s / u` (ratio = `2/pi` at the exact center).
- Bilinear/bicubic sampling of premultiplied RGBA with clamped addressing; alpha is warped with RGB. No transparency is created by the displacement because `s <= u`; output dimensions stay the same.
- Animate `radius` and `center` for moving or pulsing lenses. `quality` is static.
- Output `rgba8`, dimensions same, single pass, closed-form per pixel.
