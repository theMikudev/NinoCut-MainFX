# Bevel Edges

NinoCut MainFX effect `com.themikudev.mainfx.bevel_edges` (After Effects 27.0.1 Perspective, catalog `fx-native-bevel-edges`).

Bevel Edges adds a chiseled, lighted 3D treatment whose **edges are always rectangular**. Edge locations are derived from the source alpha channel: a first pass finds the alpha bounding box (pixels with alpha > 0.004), and the final shader bevels the rectangle formed by that bounding box with equal thickness on all four sides. Non-rectangular alpha shapes therefore receive a rectangular bounding-box bevel rather than a contour bevel (as Adobe documents, use Bevel Alpha for non-rectangular alpha). Output is `rgba8` at source dimensions; alpha is preserved.

Adobe's effect page describes the behavior (rectangular edges located from alpha, uniform thickness, Best-quality interpolation of edge thickness) but does not document individual controls. The controls below are the NinoCut definition modeled on the classic Bevel Edges control set.

## Formula (explicit NinoCut definition)

1. **Alpha bounding box pass.** Pass `be_bounds` scans every source pixel; pixels with `alpha > 0.004` update `buffer be_bbox[4]` holding `[left, right, top, bottom]` pixel-center bounds. Pixels outside the resulting rectangle pass through unchanged.
2. **Continuous distance-to-border ramp.** The rectangle border lies half a pixel outside the outer pixel centers. For a pixel inside the bounds, distances to the four borders are
   `dl = x - (left - 0.5)`, `dr = (right + 0.5) - x`, `dt = y - (top - 0.5)`, `db = (bottom + 0.5) - y`,
   with nearest distance `d = min(dl, dr, dt, db)`. The bevel height profile ramps linearly from 0 at the border to `Bevel Height` at distance `Edge Thickness`; because distances are continuous in pixel coordinates the edge thickness is smoothly interpolated (the documented Best-quality behavior).
3. **Surface normal.** When `Edge Thickness > 0`, `Bevel Height > 0` and `d < Edge Thickness`, the slope is `s = Bevel Height / Edge Thickness` and the gradient components are the sum of the nearest-border ramp directions: `+s` toward the interior from the left/top borders, `-s` from the right/bottom borders (corner pixels sum both axes, forming a diagonal corner bevel). The outward surface normal is `N = normalize(-g_x, -g_y, 1)`.
4. **Lighting.** Identical to Bevel Alpha: with Light Angle `a` (0 = right, 90 = top), `lam = (N_x cos a - N_y sin a + 0.6) / (|N| * 0.6)` (1 on the flat plateau) and `gain_c = clamp(Ambient + Light Intensity * lam * LightColor_c, 0, 4)`.
5. **Composite.** Straight RGB (unpremultiplied) is multiplied by the per-channel gain, clamped, re-premultiplied by the original alpha, and blended with the original source using `k = Blend With Original / 100`: `out = mix(effect, source, k)`. Alpha is never changed.

## Defaults and NinoCut choices

NinoCut defaults: Light Angle 135 (upper-left), Light Color `#ffffff`, Light Intensity 1, Ambient 0, Edge Thickness 4 px, Bevel Height 2 px, Blend With Original 0%. Ranges: angle -360..360, intensity 0..5, ambient 0..2, thickness 0..40 px, height 0..20 px, blend 0..100%.

## Parameters

${paramsTable(params)}

## Limits and edge cases

- Two stages (bounds pass + shader), zero loops in the shader; constant cost per pixel and negligible fuel use.
- Fully transparent frames leave the bounds unset and pass the source through. Alpha bounds are found on pixel centers, so anti-aliased half-transparent fringes (alpha > 0.004) widen the rectangle by up to one pixel.
- If Edge Thickness or Bevel Height is zero, the gain is flat and equals `Ambient + Intensity * Light Color` (source unchanged at the defaults except for the chosen light color/intensity).
- The bounds pass assumes the pass buffer is evaluated sequentially in pixel order, as NinoCut's WASM pass executor does.

## Presets

${presets.map(p => '- **' + p.name + '**: ' + p.description).join('\n')}

## Build

`Build.exe --dir plugins\bevel_edges --check --json` then `Build.exe --dir plugins\bevel_edges --json`.
License MIT. Original NinoCut DSL v3 implementation.
