---
name: mainfx-sapphire-halation
description: mainfx-sapphire-halation usage notes for the NinoCut MainFX suite.
---

# Halation

Use `com.themikudev.mainfx.sapphire_halation` (catalog `fx-sapphire-halation`) for film-style red/orange highlight bleed around bright areas.

- Defaults: `halo_strength` 3, `halo_width` 0.24, `halo_color_spread` 2, `threshold` 1.7, `inside_softness` 0, `edge_band_width` 0.006, `edge_band_falloff` 0.06, `show` Result, `combine` Screen.
- Controls: 9 typed parameters across groups `Halation`, `Threshold`, `Edges`, `Output`; optional inputs none; output rgba8, same dimensions, premultiplied.
- Presets: `classic_film`, `sdr_warm_halo`, `heavy_night_glow`, `golden_sunset`, `threshold_preview`, `edges_preview`.
- Algorithm (clean-room): Linear light: the source is unpremultiplied by alpha, decoded from sRGB to linear light (`ha_dec`), processed, encoded back to sRGB (`ha_enc`) and re-premultiplied. Linear processing keeps halo colours physically plausible. Threshold: `L = 0.2126 R + 0.7152 G + 0.0722 B` in linear light; `excess = max(L - Threshold, 0)`; `gate = step(Threshold, L)` when Inside Softness is 0, else `smoothstep(Threshold, Threshold + Inside Softness, L)`. The thresholded highlight energy is `linearRGB * (excess / L) * gate`, i.e. the source light reduced by the threshold. Bleed: two separable 5-tap Gaussian passes (`ha_h`, `ha_v`, weights 1 / 0.6065 / 0.1353 normalised) sample the thresholded energy at tap spacing `sigma = Halo Width * 0.22 * min(width, height)` pixels using bilinear taps; Halo Width 0 (or sigma < 0.05 px) bypasses the blur. Halo tint: Halo Color Spread maps to `(1, clamp(0.08 + 0.20*spread, 0, 1), clamp(0.22 - 0.04*spread, 0, 0.22))`: red at low values, orange around 2, yellow from about 4.5 upward. Combine: `halo = blurredEnergy * 0.75 * Halo Strength * haloColor`. Result mode combines in linear light: Screen (`lin + halo - lin*halo`), Add (`lin + halo`) or Halation Only (`halo`). `Show=Threshold` outputs the thresholded image; `Show=Edges` outputs the edge-band image `exp(-0.5*((L - Threshold)/Edge Band Width)^2) * (0.25 + 0.75*gradient) / (1 + 12*Edge Band Falloff)` tinted by the halo colour, where gradient is from four nearest-neighbour luminance taps. Alpha: output alpha copies source alpha and RGB is re-premultiplied; same-size RGBA8 output.
- Cost / fuel: 3 named passes (`ha_prep`, `ha_h`, `ha_v`) plus the final shader (4 pass/shader units, limit 8). `ha_prep` costs 3 sRGB decodes per pixel; each blur pass uses 5 bilinear taps per channel when Halo Width > 0 and 1 tap when 0; the shader costs 3 decodes, 3 encodes and 5 pass taps, plus 12 nearest-neighbour RGB taps only in `Show=Edges`. The compact 5-tap footprint stays far below the 1.8.0 fuel budget at 1080p and 4K.
- Approximations: The vendor's unpublished halation kernel is replaced by a 5-tap separable Gaussian at tap spacing proportional to Halo Width, so the far tail is truncated at +-2 sigma and brightness is normalised; the 0.75 halo gain, 0.22 width constant, halo tint mapping and edge-band formula are clean-room definitions inferred from the documented control descriptions. Threshold is evaluated in linear light, so the documented default 1.7 targets HDR/linear highlights; on 8-bit SDR material lower Threshold to roughly 0.5-0.8 (see the SDR presets). Halo Width is capped at 2, Inside Softness at 4, Edge Band Width at 0.5 and Edge Band Falloff at 4 for numeric stability.
- Usage: pick a preset with `--effect-preset <name>` and override parameters with `--effect-params '{"param": value}'`. The Gaussian bleed is a compact 5-tap separable approximation; thresholds are linear-light, so SDR sources need lower thresholds. Works on premultiplied RGBA and copies source alpha.

## Recommended settings

- For 8-bit SDR footage start from `--effect-preset sdr_warm_halo` (Threshold 0.55) or `heavy_night_glow`; the documented default `classic_film` uses Threshold 1.7 and only triggers on HDR/linear highlights above 1.7.
- `threshold` (linear light) selects which highlights halate; `inside_softness` 0.05-0.15 softens the inner edge.
- `halo_color_spread`: 0-1 red, 2 orange (default), 4.5+ yellow; `halo_width` 0.15-0.45 scales the bleed distance relative to the shorter frame side.
- Use `show: "Threshold"` or `show: "Edges"` (presets `threshold_preview`, `edges_preview`) to tune threshold and edge band, then return to `show: "Result"`.
- `combine`: Screen (default, prevents blowouts), Add (stronger), Halation Only (halo over black for manual compositing).
