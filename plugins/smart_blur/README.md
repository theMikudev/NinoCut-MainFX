# Smart Blur

NinoCut MainFX effect `com.themikudev.mainfx.smart_blur` (After Effects 27.0.1, Blur & Sharpen, catalog `fx-native-smart-blur`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Smart Blur blurs an image while preserving lines and edges. Radius sets how far the filter searches for dissimilar pixels, Threshold sets how different a pixel may be before it is eliminated from the blur, and Mode restricts the output to the whole selection (Normal) or to color-transition edges (Edge Only, Overlay Edge).

## Formula (explicit NinoCut definition)

The neighborhood is a fixed 5x5 grid of 25 bilinear premultiplied taps centered on the pixel with spacing `Radius / 2` pixels (offsets `ix * Radius / 2, iy * Radius / 2` for `ix, iy = -2..2`), spanning -Radius..+Radius; clamped edges. Let the center sample be straight color `C = (Rc, Gc, Bc)` and alpha `Ac` (straight RGB = stored RGB / alpha, 0 when alpha = 0).

1. For every tap j: recover straight RGB `T_j` and alpha `A_j`, and compute the difference `d_j = max(|R_j - Rc|, |G_j - Gc|, |B_j - Bc|, |A_j - Ac|)`.
2. Spatial weight `w_j = exp(-0.5 * ((ox_j / sigma)^2 + (oy_j / sigma)^2))` with `sigma = max(Radius / 2, 0.0001)` (so the 5x5 grid spans -2 sigma..+2 sigma and the center weight is 1).
3. A tap is included when `d_j <= Threshold` (plus a 1e-6 epsilon); taps with larger difference are eliminated from the average. The center tap always has `d = 0` and is included.
4. Blurred result `B = sum(w_j * tap_j) / sum(w_j)` over included taps, using premultiplied RGBA tap values. If only the center is included, B equals the source pixel.
5. Maximum neighborhood difference `Dmax = max_j d_j`; the pixel is an edge when `Dmax > Threshold` (binary edge indicator `e = 1`, else 0).

Modes:

- **Normal**: output is the clamped blurred result B. Smooth areas whose neighbors stay within Threshold are averaged (smoothed); across edges dissimilar taps are excluded, so lines and outline contrast are preserved.
- **Edge Only**: outputs black-and-white edges: premultiplied white `(e * A, e * A, e * A)` with source alpha `A`, i.e. white on detected edges and black elsewhere (transparent-black over transparent source pixels).
- **Overlay Edge**: keeps the source and blends white over edge pixels: premultiplied RGB = `mix(source RGB, white * A, e)`, alpha = source alpha `A`. Where an edge is detected the pixel becomes opaque white; elsewhere the source is unchanged.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | float | 3 | 0..12 (pixels) | Search radius; 5x5 taps span -Radius..+Radius (spacing Radius/2), sigma = Radius/2. |
| threshold | float | 0.1 | 0..1 | Allowed straight RGBA difference before a tap is eliminated and the contrast needed for an edge. |
| mode | enum | "Normal" | Normal, Edge Only, Overlay Edge | Whole-image edge-preserving blur, white edges on black, or white edges overlaid on the source. |

## Defaults, ranges and NinoCut choices

After Effects documents Radius, Threshold and Mode (Normal, Edge Only, Overlay Edge) and states that Edge Only produces black-and-white edges while Overlay Edge applies white, but does not document numeric defaults, ranges, the difference metric or the blur kernel. NinoCut uses: Radius float 0..12 px, default 3; Threshold normalized 0..1, default 0.1; Mode default Normal. The NinoCut definition uses a 5x5 capped neighborhood with Gaussian spatial weights, straight-RGBA max-channel difference for Threshold, and a binary edge indicator for the two edge modes. At Radius 0 all 25 taps collapse onto the center pixel: Normal returns the source, Edge Only becomes black (no contrast found), and Overlay Edge returns the source.

## Limits

- At most 25 bilinear taps per pixel (5x5 grid, fixed cap regardless of Radius), one shader pass, no intermediate passes; fuel is constant per pixel.
- Radius is capped at 12 px; the search never exceeds a 5x5 tap grid, so large radii sample coarsely (spacing Radius/2).
- Edges are detected from the 25-tap neighborhood and the binary edge mask is hard (no anti-aliased edge strength).
- Edges are clamped; RGB and alpha are processed together in premultiplied space and alpha weights in the difference metric.

## Presets

- **soft_smooth**: Normal, Radius 3, Threshold 0.12.
- **strong_smooth**: Normal, Radius 8, Threshold 0.18.
- **tight_poster**: Normal, Radius 5, Threshold 0.06.
- **edge_only**: Edge Only, Radius 3, Threshold 0.1.
- **overlay_edges**: Overlay Edge, Radius 3, Threshold 0.1.
- **wide_edge_only**: Edge Only, Radius 10, Threshold 0.15.
