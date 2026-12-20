# Halation

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_halation` (catalog `fx-sapphire-halation`, vendor Boris FX Sapphire 2027, category Other Lighting, plug-in id S_Halation). Built only from the public Boris FX documentation summary, documented inputs and the documented control table in research/parts/third_sapphire.md. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Creates a reddish glow that mimics how bright areas on film softly bleed around dark-area edges. The source is decoded from sRGB to linear light, luminance above Threshold forms the highlight energy, Inside Softness smooths the brightened inner edge, and Edge Band Width/Falloff shape the edge-band image. The energy is bled with a wide 5-tap separable Gaussian scaled by Halo Width, tinted from red through orange to yellow by Halo Color Spread, scaled by Halo Strength and combined with the source (Screen, Add or Halation Only). Show selects Result, Threshold or Edges; same-size premultiplied RGBA8 output.

### Algorithm (clean-room)

- **Linear light**: the source is unpremultiplied by alpha, decoded from sRGB to linear light (`ha_dec`), processed, encoded back to sRGB (`ha_enc`) and re-premultiplied. Linear processing keeps halo colours physically plausible.
- **Threshold**: `L = 0.2126 R + 0.7152 G + 0.0722 B` in linear light; `excess = max(L - Threshold, 0)`; `gate = step(Threshold, L)` when Inside Softness is 0, else `smoothstep(Threshold, Threshold + Inside Softness, L)`. The thresholded highlight energy is `linearRGB * (excess / L) * gate`, i.e. the source light reduced by the threshold.
- **Bleed**: two separable 5-tap Gaussian passes (`ha_h`, `ha_v`, weights 1 / 0.6065 / 0.1353 normalised) sample the thresholded energy at tap spacing `sigma = Halo Width * 0.22 * min(width, height)` pixels using bilinear taps; Halo Width 0 (or sigma < 0.05 px) bypasses the blur.
- **Halo tint**: Halo Color Spread maps to `(1, clamp(0.08 + 0.20*spread, 0, 1), clamp(0.22 - 0.04*spread, 0, 0.22))`: red at low values, orange around 2, yellow from about 4.5 upward.
- **Combine**: `halo = blurredEnergy * 0.75 * Halo Strength * haloColor`. Result mode combines in linear light: Screen (`lin + halo - lin*halo`), Add (`lin + halo`) or Halation Only (`halo`). `Show=Threshold` outputs the thresholded image; `Show=Edges` outputs the edge-band image `exp(-0.5*((L - Threshold)/Edge Band Width)^2) * (0.25 + 0.75*gradient) / (1 + 12*Edge Band Falloff)` tinted by the halo colour, where gradient is from four nearest-neighbour luminance taps.
- **Alpha**: output alpha copies source alpha and RGB is re-premultiplied; same-size RGBA8 output.

### Fuel, limits and approximations

- **Fuel**: 3 named passes (`ha_prep`, `ha_h`, `ha_v`) plus the final shader (4 pass/shader units, limit 8). `ha_prep` costs 3 sRGB decodes per pixel; each blur pass uses 5 bilinear taps per channel when Halo Width > 0 and 1 tap when 0; the shader costs 3 decodes, 3 encodes and 5 pass taps, plus 12 nearest-neighbour RGB taps only in `Show=Edges`. The compact 5-tap footprint stays far below the 1.8.0 fuel budget at 1080p and 4K.
- **Approximations**: The vendor's unpublished halation kernel is replaced by a 5-tap separable Gaussian at tap spacing proportional to Halo Width, so the far tail is truncated at +-2 sigma and brightness is normalised; the 0.75 halo gain, 0.22 width constant, halo tint mapping and edge-band formula are clean-room definitions inferred from the documented control descriptions. Threshold is evaluated in linear light, so the documented default 1.7 targets HDR/linear highlights; on 8-bit SDR material lower Threshold to roughly 0.5-0.8 (see the SDR presets). Halo Width is capped at 2, Inside Softness at 4, Edge Band Width at 0.5 and Edge Band Falloff at 4 for numeric stability.

## Controls

9 typed parameters, 6 presets, optional inputs none, output rgba8 at the same dimensions (premultiplied). Parameter values outside the listed bounds are clamped internally as documented. Enums and toggles are non-animatable; float/int/color/vec2 controls are animatable.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `halo_strength` | Halo Strength | float | 3 | 0..8 | Halation | Brightness of the halation glow added around highlights. Default 3, range 0..8. |
| `halo_width` | Halo Width | float | 0.24 | 0..2 | Halation | Scales the halation bleed distance (Gaussian tap spacing = Halo Width * 0.22 * min(width, height) pixels); 0 disables the bleed. Default 0.24; clean-room capped 0..2. |
| `halo_color_spread` | Halo Color Spread | float | 2 | 0..8 | Halation | Adjusts the halo colour from red at low values through orange to yellow at high values. Default 2, range 0..8. |
| `threshold` | Threshold | float | 1.7 | 0..8 | Threshold | Linear-light luminance above which source areas are halated. Default 1.7 (suited to HDR/linear highlights); lower it toward 0.5-0.8 for SDR 8-bit sources. Range 0..8. |
| `inside_softness` | Inside Softness | float | 0 | 0..4 | Threshold | Smooths the brightened inner edge of the thresholded highlights; 0 gives a hard threshold. Default 0, range 0..4. |
| `edge_band_width` | Edge Band Width | float | 0.006 | 0..0.5 | Edges | Width (in linear luminance) of the edge band shown by Show=Edges; increase for thicker and smoother edges. Default 0.006, range 0..0.5. |
| `edge_band_falloff` | Edge Band Falloff | float | 0.06 | 0..4 | Edges | Dims the brightness of the edge-band image shown by Show=Edges; increase to darken edges. Default 0.06, range 0..4. |
| `show` | Show | enum | Result | Result / Threshold / Edges | Output | Selects the output: Result is the final combined image; Threshold shows the thresholded highlight image used to generate the halation; Edges shows the edge-band image around the threshold contour before halation is applied. Default Result. |
| `combine` | Combine | enum | Screen | Screen / Add / Halation Only | Output | How the halation image is combined with the source in linear light: Screen prevents overly bright results, Add sums them, Halation Only outputs the halo over black. Default Screen. |

## Inputs and output

- No extra inputs; the implicit Source layer is the only input.
- **Output**: formats ["rgba8"], dimensions "same", premultiplied RGBA8.

## Presets

- **`classic_film`**: Documented Sapphire defaults: Halo Strength 3, Halo Width 0.24, Halo Color Spread 2, Threshold 1.7, Inside Softness 0, Edge Band Width 0.006, Edge Band Falloff 0.06, Show Result, Combine Screen. On SDR 8-bit sources use sdr_warm_halo or lower threshold.
- **`sdr_warm_halo`**: SDR-friendly warm orange-red halation for 8-bit footage: Threshold 0.55, softer inner edge and Screen combine.
- **`heavy_night_glow`**: Bold deep-red film halation around neon and practical lights with a wide bleed and Add combine.
- **`golden_sunset`**: Yellow-orange halation for sunsets and tungsten practicals with a soft threshold knee.
- **`threshold_preview`**: Diagnostic view (Show Threshold) of the highlight energy above 0.5 so Threshold and Inside Softness can be tuned.
- **`edges_preview`**: Diagnostic view (Show Edges) of the threshold contour edge band with a wider band and dimmer falloff.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --frames 0:120 `
  --effect-plugin com.themikudev.mainfx.sapphire_halation --effect-preset classic_film `
  --effect-params '{"halo_strength": 3}' --session-id <ID> --json
```

Presets are applied first and `--effect-params` overrides are layered on top; see SKILL.md for recommended ranges.
