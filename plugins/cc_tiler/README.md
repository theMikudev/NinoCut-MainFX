# CC Tiler

NinoCut MainFX effect `com.themikudev.mainfx.cc_tiler` (After Effects 27.0.1 Distort, Cycore CC Tiler, catalog `fx-native-cc-tiler`).

CC Tiler scales down the source layer around a Center anchor and repeats (tiles) it to fill the frame, with an optional Blend w. Original mix back toward the untouched source. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Formula (explicit NinoCut definition)

Let `s = Scale / 100` (bounded 1..1000%, so `s` is 0.01..10), and `C = (Center.x * W, Center.y * H)` in source pixels. For each output pixel `p = (x, y)`:

```
q = C + (p - C) / s
tiled(p) = source sampled bilinearly at q with repeat wrapping
out(p) = mix(tiled(p), source(p), Blend w. Original / 100)
```

- At Scale 100 the sample coordinate equals `p` (identity, regardless of Center).
- At Scale 50 the source is scaled to half size around Center and repeats with period `0.5 * W` horizontally and `0.5 * H` vertically; the tile grid is anchored at Center (the source center stays at Center), so partial tiles wrap naturally across the frame edges.
- Repeat wrapping uses the source's native layer period. Alpha is tiled and blended together with premultiplied RGB.
- Blend w. Original follows the documented direction: 0% = tiled result only, 50% = even blend, 100% = untouched original source layer only.

## Defaults and NinoCut choices

Adobe does not document numeric defaults for Scale, Center or Blend w. Original. NinoCut defaults: Scale 50% (visible tiling out of the box; 100% is identity), Center [0.5, 0.5] (normalized; AE uses layer pixels), Blend w. Original 0%. Ranges: Scale 1..1000%, Center any finite vec2, Blend 0..100%.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| scale | float | 50 | 1..1000 (percent) | Scales the layer content; 100 retains the original layer size, smaller values shrink the source and tile it to fill the frame, larger values magnify it. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Anchor point from which the source is scaled, in normalized layer coordinates (0..1). Default [0.5, 0.5] is the layer center. |
| blend_with_original | float | 0 | 0..100 (percent) | Blends the tiled result with the untouched source layer: 0 = tiled result only, 50 = even blend, 100 = original source layer only. |

## Limits and edge cases

- Bilinear repeat sampling only; no mip-mapping or prefiltering, so very small Scale values (large tile counts) alias in the usual way.
- Fixed output frame; no expansion beyond the layer bounds.
- Per pixel cost is one bilinear wrapped source lookup (closed form, no loops).

## Presets

- **identity**: Scale 100 and no blend: matches the original layer.
- **tile_2x2**: Half-size tiles anchored at the layer center.
- **tile_3x3**: One-third-size tiles anchored at the layer center.
- **tile_4x4**: Quarter-size tiles anchored at the layer center.
- **off_center**: Half-size tiles anchored at the upper-left quarter.
- **half_blend**: Half-size tiles mixed evenly with the original source.
- **original_only**: Half-size tiles fully blended back to the original (Blend w. Original 100%).
