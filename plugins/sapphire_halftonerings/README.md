# HalfToneRings

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_halftonerings`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **HalfToneRings** effect (AutoPaint & HalfTone category, plug-in identifier S_HalfToneRings). No vendor code was used; internal formulas are documented clean-room choices.

## Documented Sapphire behavior

- Produces a duotone version of the source with a repeating concentric-ring pattern.
- **Center** (default Black): Black = dark rings on a bright background; White = bright rings on a dark background.
- **Rings Frequency** (default 20, >= 0): pattern frequency; higher gives smaller rings, lower gives larger ones.
- **Rings Angle** (default 30, any): overall pattern rotation in degrees.
- **Rings Rel Width** (default 1, >= 0.01): relative ring/tile width; higher gives wider rings, lower taller ones.
- **Rings Sharpness** (default 2, range -1 or greater): edge sharpness of the rings; negative values soften.
- **Rings Lighten** (default 0, any): lightens the resulting ring pattern.
- **Ring Number** (default 2, >= 1): number of concentric rings in each tile.
- **Ring Phase** (default 0, any): shifts the rings in or out within each tile.
- **Smooth Source** (default 0, >= 0): blurs the source so rings take on a more consistent shape.
- **Color1** (default white), **Color0** (default black): duotone color pair.
- **Rings Shift** (default [0, 0], any): horizontal/vertical translation of the overall ring pattern.
- **Opacity** (default Normal): All Opaque, Normal or As Premult.
- Optional **Mask** (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask).

## NinoCut clean-room math

- **Tile geometry.** Pitch = `max(min(width, height) / max(Frequency, 0.01), 1)` px; tile width = pitch * Rel Width, tile height = pitch. The pattern is rotated by Rings Angle, centred on frame centre shifted by `Rings Shift * (width, height)`, and reduced to tile-local `(fu, fv) in [-0.5, 0.5]` with `fract`. Normalised tile radius `rho = hypot(fu, fv) * 1.41421356` runs from 0 at tile centre to 1 at tile corners (0.707 at edge midpoints).
- **Concentric rings.** `q = rho * Ring Number + Ring Phase`; triangle distance to the nearest ring centre is `tri = abs(fract(q) - 0.5) * 2` (0 at a ring centre, 1 at the midpoint between rings). Each tile therefore contains Ring Number concentric bands.
- **Tone mapping.** Coverage `eff` is the ring band half-width in ring cycles. Black (Center) uses `eff = clamp((1 - L) - Lighten, 0, 1)`; White uses `eff = clamp(L + Lighten, 0, 1)`. Ring mask = `1 - smoothstep(eff - aa, eff + aa, tri)`; `eff <= 0.0005` is 0 and `eff >= 0.9995` is 1. Edge half-width `aa = 0.015 + 0.30 / (1 + 2.5 * max(Sharpness, 0)) + 0.30 * max(-Sharpness, 0)`.
- **Smooth Source.** Bounded 5-point cross Gaussian (centre 0.4, four neighbours at sigma*0.15) with `sigma = clamp(Smooth Source, 0, 100) * 0.5 * min(width, height)` px; disabled at 0 with no extra taps.
- **Colours, alpha and mask.** Black mode = `mix(Color1, Color0, mask)`; White mode = `mix(Color0, Color1, mask)`. Normal preserves source alpha; All Opaque outputs alpha 1; As Premult screens premultiplied RGB and outputs premultiplied RGBA. Final RGB is premultiplied. Optional matte blend = `mix(source, rings, matte)`; Use Mask Input off or missing mask = matte 1; Invert Mask flips the matte. The mask pass uses straight-RGB Rec.709 luma or alpha and a 5-point cross Gaussian with sigma = Blur Mask pixels.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | enum | "Black" | Black, White | Ring polarity / colour model. |
| rings_frequency | float | 20 | 0..500 | Ring tile frequency. |
| rings_angle | float | 30 | -360..360 | Pattern rotation in degrees. |
| rings_rel_width | float | 1 | 0.01..8 | Wider (>1) or taller (<1) tiles/rings. |
| rings_sharpness | float | 2 | -1..100 | Ring edge sharpness (negative softens). |
| rings_lighten | float | 0 | -2..2 | Lightens the pattern. |
| ring_number | int | 2 | 1..32 | Concentric rings per tile. |
| ring_phase | float | 0 | -100..100 | In/out ring phase shift. |
| smooth_source | float | 0 | 0..100 | 5-tap source pre-blur (frame fraction). |
| color1 | color | #ffffff | color | Bright duotone color. |
| color0 | color | #000000 | color | Dark duotone color. |
| rings_shift | vec2 | [0, 0] | frame fractions | Pattern translation. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity handling. |
| use_mask / mask_use / blur_mask / invert_mask | bool/enum/float/bool | off / Luma / 0.05 / off | sigma 0..100 px | Optional mask input controls. |

## Presets

`black_rings_default`, `white_rings_dark`, `fine_target`, `fat_torus`, `soft_vinyl`, `two_tone_pop`.

## Clean-room approximations and fuel

- Sapphire's real ring-tile screening pattern is undocumented. NinoCut uses a single analytic concentric-ring function per pixel inside rotated, aspect-scaled square tiles where luminance modulates the ring band thickness; ring width does not vary per ring within a tile.
- Frequency = tiles across the short side; Ring Phase shifts ring cycles within each tile; Rings Lighten is a signed coverage offset whose sign depends on ring polarity.
- Taps: 1 mask pass (0 taps unless enabled and supplied; 5 mask taps when active) + optional 5-tap Smooth Source. Defaults sample no extra source taps. One ring evaluation per pixel; well within SDK 1.8.0 fuel limits.
- Inputs: implicit `source`; optional `mask` (matte role). Output: premultiplied RGBA8, same dimensions.
