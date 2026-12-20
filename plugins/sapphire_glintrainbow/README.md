# GlintRainbow

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_glintrainbow` (vendor Boris FX Sapphire 2027, category Glints & Glares, plug-in identifier `S_GlintRainbow`). Clean-room remake implemented only from public documentation and paraphrased research notes (`research/parts/third_sapphire.md`, Boris FX Sapphire AE documentation for GlintRainbow). No Boris FX source code, binaries, presets or assets were copied or used.

## Behavior

Creates star-shaped, rainbow-colored glints wherever the Source clip is brighter than the threshold. Documented controls: Brightness, Hue Shift, Scale Colors, Brightness X/Y/Diag1/Diag2, Threshold, Threshold Add Color, Threshold Blur, Size, Size X/Y/Diag1/Diag2, Shift Out, Shift Red, Shift Blue, Blur Glint, Affect Alpha, Glint From Alpha, Glint Under Source, Source Opacity, Bg Brightness, Invert Matte, Matte Type, Expand Borders, Opacity, Swap Diagonals and Show Size. The effect looks best on dark images containing a few bright spots.

## Clean-room math and approximations

The official documentation lists the controls, defaults and modes but not the internal shader. The following math is exact for this plugin and chosen clean-room (the gather kernel is shared with the clean-room MainFX Glint family, extended with rainbow channel-shifted ray sampling):

1. **Thresholded highlights** (`grb_prep`): source straight RGB (per Opacity: Normal unpremultiplies, As Premult/All Opaque use channels directly; All Opaque alpha = 1) is weighted by `w = clamp((maxChannel - te + 0.15*tb) / max(1 - te + 0.3*tb, 0.001), 0, 1)` smoothed toward smoothstep by `tb = Threshold Blur`, where `te = Threshold + max(0, dot(rgb, Threshold Add Color))`. Optional Matte input (when present and non-zero) scales source colors per Matte Type (Luma luminance, Color RGB, Alpha alpha) and Invert Matte. Glint From Alpha mixes RGB highlights toward alpha highlights `wa * matte`.
2. **Blur** (`grb_soft`): 5-tap cross (0.36 center, 0.16 per horizontal/vertical tap) at radius `clamp(0.5 + 9*Threshold Blur + 14*Blur Glint, 0.5, 32)` px, bilinear.
3. **Rainbow star gather** (`grb_gather`): soft core = 0.6 center + 0.1 at four diagonal offsets of `max(1.5, 0.004*min(w,h))` px per channel. Rays: 4 axes (horizontal, diag1 TL->BR, vertical, diag2 TR->BL), both directions, axis length `L = min(w,h) * 0.045 * Size * axis_size`, tap weights 0.45/0.275 scaled by axis brightness `w = Brightness_axis * 0.5`. Radial tap distances are `near = max(L*(0.45 + 0.5*Shift Out), 0)` and `far = max(L*(1.0 + 0.5*Shift Out), 0)`. Per channel the distance is multiplied by `m_c = clamp(1 + 0.45*shift_c, 0.05, 4)` with `shift_r = Shift Red`, `shift_b = Shift Blue`, `shift_g = (shift_r + shift_b)/2`; each channel samples its own radial distance, so red/green/blue rays separate into a rainbow fan (red outermost at default Shift Red 0.3, blue innermost at Shift Blue -0.3, green between).
4. **Grade and composite** (shader): Scale Colors -> YIQ hue rotation by `2*pi*Hue Shift` -> Brightness. Source layer (scaled by Source Opacity) is composited over the optional Background (brightened by Bg Brightness) as base, glints are added over the base, or placed under the source when Glint Under Source is 1; output alpha = base alpha combined with `max(glint RGB) * Affect Alpha` (alpha 1 for All Opaque). RGB is clamped to [0, alpha] as in the Glint family.
5. **Parity notes**: Expand Borders cannot change output dimensions (manifest dimensions = same), so it is a no-op. The source table describes Brightness Diag1 as "top right to bottom left" while Size Diag1 and Brightness Diag2/Size Diag2 use the opposite pairing; this implementation pairs diag1 = TL->BR and diag2 = TR->BL consistently (Swap Diagonals swaps both sizes and brightnesses).

## Parameters

See `marketplace.json` for types, defaults, bounds, labels, groups and descriptions. Groups: Glint, Color, Ray Brightness, Source, Size, Rainbow, Composite, Matte, Widgets.

## Inputs and output

- Optional `background` (role background, `--effect-input background=<png>`) and `matte` (role matte, `--effect-input matte=<png>`).
- Output: single `rgba8`, dimensions `same`, premultiplied RGBA.

## Presets

`documented_defaults`, `wide_rainbow`, `compact_prism`, `crimson_blue_fan`, `ghost_gap`, `anamorphic_rainbow`, `soft_glints`, `alpha_rainbow`.

## Performance and fuel

Three rgba32f passes. `grb_prep` samples one source pixel, one optional matte pixel and constant params. `grb_soft` does 12 bilinear scalar taps. `grb_gather` does up to 63 bilinear scalar taps (15 core + 48 rays) when Brightness > 0 plus trig for axes; the shader reads one gathered pixel and 0-1 background pixels. No noise, no state, no per-pixel loops. Built with SDK 1.8.0; not render-verified in this authoring pass.
