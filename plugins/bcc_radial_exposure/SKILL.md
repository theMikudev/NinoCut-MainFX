---
name: mainfx-bcc-radial-exposure
description: mainfx-bcc-radial-exposure usage notes for the NinoCut MainFX suite.
---

# BCC+ Radial Exposure

Use `com.themikudev.mainfx.bcc_radial_exposure` to brighten/darken the centre and/or edges of an image for vignette correction or subject emphasis. It is a clean-room BCC+ Radial Exposure (BCC Lens) effect with **zero source taps**: it scales the working RGBA8 channels directly.

## Key parameters
- `view` (default "Output"): Output (combined), Spot (grayscale gradient `w`, alpha 1), Edges (only edges light applied), Center (only center light applied). Mix With Original is ignored in the three inspection views.
- `center_light` -4..4 stops (default 0): centre exposure, gain `2^(center_light * w)`.
- `edges_light` -4..4 stops (default 0): edges exposure, gain `2^(edges_light * (1 - w))`; positive brightens edges (vignette correction).
- `center` vec2 [0.5,0.5]: normalized spot centre.
- `size` 1..200% (default 50): inner radius as % of frame half-diagonal. `falloff` 0..100% (default 50): fade width beyond Size as % of half-diagonal.
- `aspect` 0.05..20 (default 1) and `rotation` -180..180 deg (default 0): elliptical spot shape/orientation.
- `mix_with_original` 0..100% (default 100): blend adjusted Output with source.
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`vignette_correct`, `vignette_correct_strong`, `edge_darken`, `center_spotlight`, `center_glow`, `soft_ellipse_light`, `matte_spot_view`, `edges_only_brighten`.

## Notes
- Spot weight `w = 1 - smoothstep(r0, r0 + falloff*H, d)` with `H = hypot(width,height)/2`; total gain `2^(cl*w + el*(1-w))`; premultiplied channels are clamped to 0..1, alpha untouched (Spot forces alpha 1).
- Clean-room approximation: only View is documented by Boris FX; the light controls, ranges, linear-multiply exposure model and presets are clean-room. No linearization/tint/roll-off.
- No loops/passes/extra inputs; Output identity (both lights 0 or mix 0) leaves channels untouched.
