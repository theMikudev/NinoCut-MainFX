# BCC+ Rack Focus

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rack_focus` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Rack Focus** (category BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

Part of BCC Optical Diffusion, BCC+ Rack Focus recreates camera defocus by introducing lens bokeh effects: in defocused areas, each point of light becomes a shape - either a circle or a polygon - and the shape grows with the amount of defocusing.

### Clean-room model and formulas

1. **Unpremultiply** the RGBA source; alpha is preserved in the output.
2. **Defocus passes** (2 passes, 5 taps each, nearest samples): `rf_h` = horizontal 5-tap Gaussian on premultiplied RGBA with taps at `k*BlurX` px and weights `exp(-0.5k^2)`; `rf_v` = vertical 5-tap Gaussian with `BlurY` (or `BlurX` when Blur Gang is on). Copy early-outs when a sigma <= 0.25 px or both axes are 0. The vertical pass gives the defocused base image (straight color recovered by un-premultiplying with its alpha).
3. **Matte band** (Matte Group): `m = 1 - smoothstep(Range/100, Range/100 + 0.06, |Y - Position/100|)` with `Y` = Rec.709 luma of the source. 100 Range includes the whole frame; lower ranges restrict bokeh to a luminance band near Position.
4. **Aperture bokeh gather** (5 nearest source taps: center + 4 outline taps): aperture radius `R = 0.5*(BlurX + BlurY)` px. With `F = Facets` (3..12), `c = Curvature/100` and `a = Angle`, the four outline directions are `theta_j = a + j*90 deg`. Along each direction the regular F-gon boundary radius is `r_poly(theta) = cos(pi/F) / cos(mod(theta, 2pi/F) - pi/F)`; the tap offset is `R * mix(r_poly(theta_j), 1, c)`. Curvature 100 puts all taps on a circle of radius R; Curvature 0 places them on the rotated polygon boundary. Each tap samples the source nearest, extracts bright highlights with `hl = smoothstep(0.55, 0.95, Y)` and emits straight color * hl. Center weight `wc = mix(0.20, 0.55, c)`; each outline tap weight `(1 - wc)/4`. With `R <= 0.25` or Brightness = 0 only the center tap is used.
5. **Bokeh softness** (Blur): the gather is mixed with a soft highlight glow from the defocused layer, `glow = defocusedRGB * smoothstep(0.55, 0.95, Y_defocused)`, by `0.85 * Blur/100`.
6. **Bokeh color, brightness and matte**: `K = bokeh * Brightness/100 * Color * m`.
7. **Blend**: Add: `base + K`; Screen: `base + K - base*K` over the defocused base; clamped to 0..1.
8. **View = Matte**: grayscale matte `m * alpha`, `A = alpha`. **View = Aperture**: centered diagnostic kernel shape (regular F-gon to circle blend, radius `max(2R, 0.16*min(W,H))`, edge softness `0.06 + 0.55*Blur/100`) as grayscale `k * alpha`, `A = alpha`.
9. **Mix with Original**: `final = mix(composited, source, Mix/100)`; 100 = original source.
10. **Early-outs**: identity in Output view when both blur axes <= 0.25 px or Mix = 100; the bokeh loop and softness math are skipped when `R <= 0.25` or Brightness = 0.
11. **Premultiply** by preserved source alpha and clamp to RGBA8.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha / Pixel Chooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte, Aperture | Output = final composite; Matte = bokeh-limiting matte; Aperture = diagnostic kernel shape. |
| blur_x | float | 25 | 0..100 px | Horizontal defocus spread (Gaussian sigma) and aperture radius driver. |
| blur_y | float | 25 | 0..100 px | Vertical defocus spread (linked to Blur X when Blur Gang is on). |
| blur_gang | bool | true | bool | Links Blur Y to Blur X. |
| blend | enum | "Screen" | Add, Screen | Blend mode for adding bokeh highlights. |
| bokeh_brightness | float | 100 | 0..400 percent | Bokeh highlight intensity (0 disables the bokeh gather). |
| bokeh_facets | float | 6 | 3..12 | Number of polygon facets of the bokeh aperture. |
| bokeh_curvature | float | 100 | 0..100 percent | 100 = completely round, 0 = polygonal with Facets sides. |
| bokeh_angle | float | 0 | -180..180 degrees | Rotates the bokeh aperture. |
| bokeh_color | color | "#ffffff" | color | Bokeh tint color. |
| bokeh_blur | float | 20 | 0..100 percent | Softness of the bokeh highlights. |
| matte_position | float | 50 | 0..100 percent | Center luminance of the bokeh-limiting matte band. |
| matte_range | float | 100 | 0..100 percent | Half-width of the matte band (100 = whole frame). |
| mix_with_original | float | 0 | 0..100 percent | 0 = full effect, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC preference; no output difference in NinoCut WASM. |

No extra inputs are declared. Note: the documentation spells the third view "Aperature"; NinoCut uses the conventional spelling "Aperture".

## Presets

`classic_bokeh`, `hexagonal_bokeh`, `round_dream`, `octagonal_bokeh`, `anamorphic_streak`, `highlight_bokeh_only`, `aperture_pentagon`, `matte_view`.

## Defaults, fidelity notes, limits and fuel

The official documentation lists the controls and groups (Effect controls, Aperature Group, Matte Group) and the qualitative behavior (circle to polygon via Curvature 100..0, Facets, Angle, Blur softness, Add/Screen bokeh blend) but publishes no numeric defaults, ranges or internal math. A true lens bokeh needs dozens to hundreds of taps; NinoCut keeps the kernel compact at 5 nearest source taps in the final shader (center + 4 outline taps on the shaped boundary) plus a 5-tap separable Gaussian defocus. Consequently the polygon shape is a sparse 4-tap boundary approximation, highlight extraction uses a fixed `smoothstep(0.55, 0.95, Y)` threshold, and the bokeh gather runs in the final shader after two defocus passes. These are documented clean-room approximations.

Performance: 2 passes of 5 nearest source taps (copy early-outs) plus a final shader reading the vertical pass once, the source center once, and at most 4 additional nearest outline taps (skipped when R <= 0.25 or Brightness = 0). Fuel stays well inside the SDK 1.8.0 budget (200,000,000 base + 1024 per source pixel, capped at 2,000,000,000) for all normal frame sizes.
