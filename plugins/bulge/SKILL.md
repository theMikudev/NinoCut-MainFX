---
name: mainfx-bulge
description: mainfx-bulge usage notes for the NinoCut MainFX suite.
---

# Bulge

Use `com.themikudev.mainfx.bulge` to push or pull a centered elliptical area of a layer toward or away from the viewer.

## Parameters that matter
- `bulge_height` (-100..100, default 25): positive magnifies the center (bulges toward viewer); negative pinches the center away. Effective radial power offset is `clamp(height / 100, -0.9, 2)`.
- `horizontal_radius`, `vertical_radius` (1..4000 px, default 100 each): half-width and half-height of the ellipse centered at the layer midpoint `(width/2, height/2)`. There is no center parameter.
- `taper_radius` (0..2000 px, default 100): 0 gives a steep pronounced bulge; larger values soften the sides inward over `taper_radius / mean_radius` of the ellipse.
- `antialiasing`: `Low` (1 bilinear sample, 4 channel lookups) or `High` (5 sub-taps, ~5x sampling).
- `pin_all_edges` (bool, default false): fades displacement to zero near all four layer borders over `max(1, min(Rx, Ry) / 4)` px.

## Presets
- `subtle_bulge`, `fisheye_globe`, `steep_bubble`, `pinch_away`, `pinned_wide`.

## Usage notes
- Formula: for ellipse radius `r = hypot(u, v) < 1`, `a = 1 + k * w(r)`, `w = 1 - smoothstep(1 - tau, 1, r)`, source coordinate `q = c + (p - c) * r^(a - 1)`; outside `r >= 1` pixels are untouched.
- **`bulge_height: 0` is a zero-sample early-out passthrough** (all sampling/math skipped); passes full-frame 1920x1080 under NinoCut 1.8.0.
- Output format `rgba8`, dimensions same. Single pass, closed-form per pixel.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1920x1080 = 2,000,000,000). Zero-sample passthroughs now pass full-frame 1920x1080.
- **Verified failures with SDK/CLI 1.8.0:** default (Low AA) and `fisheye_globe` (High AA) at 1920x1080 both exhaust the 2B budget — bilinear source sampling costs more than the scaled 1024 fuel/px (MainFX issues #1/#3, upstream NinoCut issue #20).
- **`bulge_height: 0` is a zero-sample early-out passthrough** (all sampling/math skipped); passes full-frame 1920x1080 under 1.8.0.
- `antialiasing`: `Low` = 1 bilinear sample (4 channel lookups), `High` = 5 sub-taps (~5x sampling).
- SDK 1.7.0 verified maximum square layer for non-zero bulge (height 25, radii 100): **Low AA 288x288 ok; 320x320 fails**; **High AA 144x144 ok; 160x160 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0; for large layers/full-frame HD use Low AA with a smaller padded region or approximate with NinoCut built-in effects.
