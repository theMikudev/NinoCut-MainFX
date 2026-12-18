---
name: mainfx-cc-lens
description: mainfx-cc-lens usage notes for the NinoCut MainFX suite.
---

# CC Lens

Use `com.themikudev.mainfx.cc_lens` to apply a movable fisheye/barrel or pincushion radial lens distortion.

## Parameters
- `center` (normalized vec2, default [0.5, 0.5]): position of the virtual lens, multiplied by layer width/height.
- `size` (%, 1..500, default 100): lens radius as a percentage of half the layer diagonal `0.5 * hypot(width, height)`. 100% reaches the corners for a centered lens; smaller makes a localized lens, larger spreads distortion across the whole layer.
- `convergence` (-100..100, default 50): distortion strength and direction. Positive pushes content outward from the center (fisheye/barrel bulge, center magnified); negative pulls content inward toward the center (pincushion/minify); 0 is identity.

## Presets
- `fisheye` - centered, size 100, convergence 80.
- `subtle_barrel` - centered, size 120, convergence 30.
- `pincushion` - centered, size 100, convergence -50.
- `offcenter_wide` - center [0.35, 0.4], size 80, convergence 100.
- `tight_fisheye` - centered, size 60, convergence 100.

## Formula and behavior
- Lens radius `L = (size/100) * 0.5*hypot(width,height)`. For `d = hypot(p - c) < L`, `u = d/L`, `w = (1 - u^2)^2`, `a = 1 + (convergence/100) * w`, `r_s = u^a`; sample position `q = c + (p - c) * r_s * L / d` (at the exact center q = c). Outside the lens pixels are unchanged.
- Positive convergence gives `r_s < u` (magnified center, compressed rim, samples stay inside the lens); negative convergence gives `r_s > u` (minified center, samples pulled outward).
- Bilinear sampling of premultiplied RGBA, alpha distorted with RGB. Mapped coordinates outside `[0, width-1] x [0, height-1]` produce transparent premultiplied 0 (most likely with negative convergence or off-center lenses).
- Animate `convergence`, `size` and `center` for moving/zooming lens effects. Output `rgba8`, dimensions same, single pass, closed-form per pixel with one bilinear 4-channel sample.
