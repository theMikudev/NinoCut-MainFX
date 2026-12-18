# Dust & Scratches

NinoCut MainFX effect `com.themikudev.mainfx.dust_and_scratches` (After Effects 27.0.1, Noise & Grain, catalog `fx-native-dust-scratches`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Dust & Scratches reduces noise and isolated defects such as dust and scratches by changing dissimilar pixels within a radius to be more like their neighboring pixels. Radius sets how far the effect searches for differences; Threshold sets how different a pixel may be from its neighbors without being changed. Small Radius and high Threshold preserve sharpness; high Radius values make the image blurrier, so use the smallest Radius and highest Threshold that removes the defects.

## Controls (as documented)

After Effects documents exactly two controls for Dust & Scratches: **Radius** and **Threshold**. No Operation, Mode, channel or alpha option is documented for the native effect, so this plugin exposes only those two parameters (the "dust and scratches" operation is the documented neighbor-based defect change defined below).

## Formula (explicit NinoCut definition)

The neighborhood is a fixed 5x5 grid of 25 bilinear premultiplied taps centered on the pixel with spacing `Radius / 2` pixels (offsets `ix * Radius / 2, iy * Radius / 2` for `ix, iy = -2..2`), spanning -Radius..+Radius; edges are clamped. Radius is clamped to 0..10 and Threshold to 0..1. Spatial weight of tap `(ix, iy)` is `w_s = exp(-0.5 * (ix^2 + iy^2))`, which equals a Gaussian with `sigma = Radius / 2` at offset `ix * Radius / 2`. The center tap has straight color `C` and alpha `A_c`; every tap is converted to straight RGB `S = premul / A` (clamped 0..1, 0 when `A <= 1e-5`).

1. Difference of a tap to the center: `d = max(|R - R_c|, |G - G_c|, |B - B_c|, |A - A_c|)` on straight RGB and alpha.
2. Let `Dmax` be the maximum `d` over the 24 non-center taps.
3. **Consistent pixel** (`Dmax <= Threshold + 1e-6`): the pixel agrees with all its neighbors. Output is the normalized spatial Gaussian average of all 25 premultiplied taps: `out = sum(w_s * tap_premul) / sum(w_s)`.
4. **Dissimilar / defective pixel** (`Dmax > Threshold + 1e-6`): at least one neighbor differs by more than Threshold, so the center is replaced by its neighbors:
   - Let the "good" neighbors be the non-center taps with `d <= Threshold + 1e-6`. If at least one good neighbor exists, output is their spatial-weighted average `sum(w_s * tap_premul) / sum(w_s)` (the center tap itself is excluded from the replacement, and dissimilar neighbors are not averaged in, so defects and edge-crossing pixels do not bleed).
   - If no non-center tap is within Threshold (the center is an isolated outlier such as a single-pixel dust speck or scratch on a uniform background), output is the spatial-weighted average of all 24 non-center taps, `sum(w_s * tap_premul) / sum(w_s)`.
5. Alpha is averaged with the same weights as RGB (premultiplied-correct); result is clamped 0..1.

At **Radius 0** all 25 taps collapse onto the center tap, `Dmax = 0` and the output equals the source. With **Threshold 1** every tap is within Threshold (differences are at most 1), so the effect becomes a plain clamped Gaussian blur with sigma = Radius / 2. With **Threshold 0** any non-identical neighbor triggers replacement.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | float | 2 | 0..10 (pixels) | Search radius in pixels (0..10 cap). A fixed 5x5 grid of 25 bilinear taps spans -Radius..+Radius (tap spacing = Radius/2); spatial Gaussian sigma = Radius/2. |
| threshold | float | 0.05 | 0..1 (normalized straight RGBA difference (0..1)) | How different a neighbor may be from the center (max absolute difference over straight R, G, B and alpha) without being treated as a defect. Neighbors within Threshold are used for smoothing and replacement; lower values treat more pixels as defects. |

## Defaults, ranges and NinoCut choices

After Effects does not publish numeric defaults, ranges, the difference metric or the kernel. NinoCut uses: Radius float 0..10 px (cap), default 2; Threshold normalized 0..1 on straight RGBA max-channel difference, default 0.05. The 5x5 capped neighborhood, spatial Gaussian weights, straight-color max-channel difference metric and the two-branch neighbor replacement rule above are explicit NinoCut definitions, not a claimed Adobe kernel.

## Limits

- At most 25 bilinear taps per pixel (fixed 5x5 grid regardless of Radius), single shader pass, no intermediate passes; per-pixel fuel use is constant.
- Radius is capped at 10 px; large radii sample the neighborhood coarsely at Radius/2 spacing.
- Because edge and defect decisions are evaluated once per pixel over the same 25 taps, high Radius values also smooth fine texture in consistent areas (documented Adobe trade-off: high Radius makes the image blurry).
- No median sorting is performed (the DSL has no per-pixel scratch arrays); replacement uses spatial-weighted neighbor averages.
- Edges are clamped; RGB and alpha are compared and averaged together in premultiplied form.
- Threshold is normalized 0..1 (not an 8-bit 0..255 scale): `0.05` equals about 12.75/255.

## Presets

- **default_cleanup**: Radius 2, Threshold 0.05.
- **fine_dust**: Radius 1, Threshold 0.03.
- **dust_and_scratches**: Radius 2, Threshold 0.08.
- **heavy_scratches**: Radius 4, Threshold 0.15.
- **soft_grain**: Radius 1, Threshold 0.02.
- **wide_cleanup**: Radius 8, Threshold 0.10.
- **cap_radius_max**: Radius 10, Threshold 0.20.
- **zero_threshold**: Radius 3, Threshold 0.0.
- **high_threshold_blur**: Radius 6, Threshold 0.60.
