---
name: mainfx-danarchy-simple-gradient
description: Simple Gradient (danarchy_simple_gradient) usage notes for the NinoCut MainFX suite.
---

# Simple Gradient

Use `com.themikudev.mainfx.danarchy_simple_gradient` for a fast two-color linear or circular gradient/mask generator with no input taps.

## Quick use

- Presets: `linear_horizontal`, `linear_vertical`, `radial_mask`, `spotlight_radial`, `warm_sunset`, `diag_teal_orange`.
- Params: `color_a` (#000000), `color_b` (#ffffff), `center` ([0.5,0.5]), `width` (1..200%, default 100), `direction` (-180..180°, default 0), `circular` (bool, default false).
- Inputs: implicit `source` only (not sampled); no extra inputs. Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- `span = max(width, height) * width/100`. Linear: `dx = (x+0.5) - center_x*width`, `dy = (y+0.5) - center_y*height`, `p = dx*cos(radians(direction)) + dy*sin(radians(direction))`, `t = clamp(p/span + 0.5, 0, 1)`. Color A is at `-span/2`, Color B at `+span/2`; direction 0 = A left/B right, 90 = A top/B bottom (image y down, clockwise positive).
- Circular: `t = clamp(hypot(dx,dy) / (span*0.5), 0, 1)`: Color A at Center Point, Color B at radius Width/2; Direction is ignored.
- Colors are clamped and premultiplied by alpha before interpolation: `out = mix(A_premul, B_premul, t)`, alpha = `mix(A_a, B_a, t)`. Opaque colors give an opaque full-frame gradient; the source image is replaced.
- Clean-room approximation: the product page names two colors, center/Position, Width dial, Direction dial and circular switch, without formulas, units, defaults or ranges. This port's symmetric ±span/2 projection, radius = span/2, 1..200% width clamp, -180..180° angles and all defaults/presets are original. Circular ignores Direction.
- Fuel: zero input taps, zero loops; per pixel one projection/radial distance and a premultiplied 4-channel mix, with early-outs for identical endpoints and clamped t=0/t=1. Deterministic RGBA8, SDK 1.8.0.
