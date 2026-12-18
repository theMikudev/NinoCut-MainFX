# Bilateral Blur

NinoCut MainFX effect `com.themikudev.mainfx.bilateral_blur` (After Effects 27.0.1, Blur & Sharpen, catalog `fx-native-bilateral-blur`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Bilateral Blur selectively blurs a layer so that edges and other details are preserved: high-contrast areas (pixel values that differ strongly from the center) are blurred less than low-contrast areas. Unlike Smart Blur, edges are still blurred a small amount by the smooth Gaussian range weight, giving a softer, dreamier look. With **Colorize** off the effect works on one luminance value per pixel and outputs a monochromatic image; with **Colorize** on it processes each RGB channel individually and outputs a color image.

## Formula (explicit NinoCut definition)

The neighborhood is a fixed 5x5 grid of 25 bilinear premultiplied taps centered on the pixel with spacing `Radius / 2` pixels (offsets `ix * Radius / 2, iy * Radius / 2` for `ix, iy = -2..2`), spanning -Radius..+Radius; edges are clamped. Radius is clamped to 0..10, Threshold to 0..1. Spatial sigma is `sigma_s = max(Radius / 2, 0.0001)` and range sigma is `sigma_r = max(Threshold, 0.002)`. For every tap the stored premultiplied RGB is converted to straight RGB `S = premul / A` (clamped 0..1, 0 when `A <= 1e-5`). Let the center tap have straight color `C` and alpha `A_c`.

Combined spatial/range weight of a tap at offset `(ox, oy)` with straight channel value `v` (or luminance `L`):

`w = exp(-0.5 * (ox^2 + oy^2) / sigma_s^2 - 0.5 * (v - v_c)^2 / sigma_r^2)`.

**Colorize off (luminance mode, monochrome output):**

1. `L = 0.2126*R + 0.7152*G + 0.0722*B` is Rec.709 luminance of straight RGB.
2. Each tap's difference is `d = |L_tap - L_center|`; its weight is `w = exp(-0.5*(ox^2+oy^2)/sigma_s^2 - 0.5*d^2/sigma_r^2)`.
3. Accumulate premultiplied luminance `sum(w * L_tap * A_tap)`, alpha `sum(w * A_tap)` and `sum(w)`.
4. Output: gray premultiplied RGB `G = sum(w * L_tap * A_tap) / sum(w)`, alpha `A_out = sum(w * A_tap) / sum(w)`, clamped 0..1 and gray clamped to `A_out`. R, G and B are all `G` (monochromatic premultiplied gray).

**Colorize on (per-channel color mode):**

1. For each channel c in {R, G, B} independently, `d_c = |S_c_tap - S_c_center|` and `w_c = exp(-0.5*(ox^2+oy^2)/sigma_s^2 - 0.5*d_c^2/sigma_r^2)`.
2. Output premultiplied channel `P_c = sum(w_c * premul_tap_c) / sum(w_c)`, clamped 0..1.
3. Alpha uses the mean color weight `w_m = (w_R + w_G + w_B) / 3`: `A_out = sum(w_m * A_tap) / sum(w_m)`, clamped 0..1. Each output RGB channel is clamped to `A_out` to keep premultiplied RGB <= alpha valid on soft/transparent edges.

**Alpha and premultiplication:** stored RGBA inputs are premultiplied; all accumulators weight premultiplied values, so fully transparent taps contribute zero color and zero alpha. For opaque layers alpha stays exactly 1 and RGB behaves as a straight-color bilateral filter. For soft alpha, alpha is averaged with the bilateral weights (Colorize off) or the mean channel weight (Colorize on).

**Radius 0:** all 25 taps collapse onto the center tap with weight 1. Colorize on returns the source pixel; Colorize off returns its Rec.709 luminance (gray), because that mode is defined as monochromatic.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | float | 3 | 0..10 (pixels) | Blur search radius in pixels (0..10 cap). A fixed 5x5 grid of 25 bilinear taps spans -Radius..+Radius around the pixel (tap spacing = Radius/2); spatial Gaussian sigma = Radius/2. |
| threshold | float | 0.1 | 0..1 (normalized range sigma (0..1)) | Edge-preservation threshold, used as the color-range Gaussian sigma of the bilateral weight: sigma_r = max(Threshold, 0.002). Lower values preserve more fine detail; higher values blur more across edges. |
| colorize | bool | false | bool | Off: operates on one luminance value per pixel (Rec.709 luma of straight RGB) and outputs a monochromatic gray image. On: operates on each R, G and B channel individually (own range weight per channel) and outputs a color image. |

## Defaults, ranges and NinoCut choices

After Effects documents only the roles of Threshold, Radius and Colorize (no numeric defaults, ranges, kernel or alpha rule). NinoCut uses: Radius float 0..10 px (cap), default 3; Threshold normalized range sigma 0..1, default 0.1 with a 0.002 floor so the center tap always contributes; Colorize default off (luminance, monochrome output). The blur is defined as the 25-tap straight-color bilateral filter above, not a specific Adobe kernel. A higher Threshold widens the range Gaussian and therefore blurs more across edges (at Threshold 1 the range weight stays between about 0.6 and 1, approaching a Gaussian blur); a lower Threshold keeps only very similar taps. Because the range weight is Gaussian rather than a hard cut, edges are still softened slightly, matching Adobe's description relative to Smart Blur.

## Limits

- At most 25 bilinear taps per pixel (fixed 5x5 grid regardless of Radius), single shader pass, no intermediate passes; per-pixel fuel use is constant.
- Radius is capped at 10 px; large radii sample the neighborhood coarsely at Radius/2 spacing.
- Tap spacing scales with Radius, so at Radius 0 the grid collapses to the center pixel.
- Edges are clamped; there is no repeat or zero-edge option (not documented for the native effect).
- Colorize on uses three separate range weights per tap (one per channel) and a mean-weight alpha; the per-channel clamped result is a NinoCut choice since Adobe does not document alpha or channel coupling.
- No color-space conversion is performed; Rec.709 luma coefficients are applied to stored (sRGB-encoded) straight values.

## Presets

- **default_soft**: Radius 3, Threshold 0.1, Colorize off (luminance, monochrome).
- **dreamy_color**: Radius 6, Threshold 0.25, Colorize on.
- **edge_preserve**: Radius 5, Threshold 0.04, Colorize off.
- **subtle_color**: Radius 2, Threshold 0.06, Colorize on.
- **strong_smooth**: Radius 10, Threshold 0.3, Colorize off.
- **max_radius_color**: Radius 10, Threshold 0.15, Colorize on.
- **wide_painterly**: Radius 10, Threshold 0.6, Colorize on.
- **threshold_full_blur**: Radius 8, Threshold 1.0, Colorize on (near-flat range weight).
- **hard_edges**: Radius 7, Threshold 0.01, Colorize off.
