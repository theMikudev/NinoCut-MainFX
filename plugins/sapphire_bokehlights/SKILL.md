---
name: mainfx-sapphire-bokehlights
description: mainfx-sapphire-bokehlights usage notes for the NinoCut MainFX suite.
---

# BokehLights

Use `com.themikudev.mainfx.sapphire_bokehlights` (catalog `fx-sapphire-bokehlights`) for procedural out-of-focus bokeh lights that drift, flicker and change size over time (Sapphire 2027 BokehLights clean-room remake).

- Defaults: Brightness 0.5, Color [1, 1, 0.3], Vary Hue 0, Vary Saturation 0, Vary Brightness 1, Size 0.3, Rel Height 1, Vary Size 0.2, Softness 0.01, Lights 30, Drift Speed 0.2, Drift Distance 0.5, Drift Size Speed 0.1, Drift Size Distance 0.3, Drift Smoothness 0.65, Shift Speed [0,0], Shift Start [0,0], Use Source Color 0.25, Smooth Source Color 0.4, Shape "7 sides", Roundness 0.3, Rotate 0, Bokeh 0.5, Lens Noise 0.5, Noise Freq 20, Noise Freq Rel X 1, Chroma Distort 0.05, Color Fringing 0, Flicker Amp 0.2, Flicker Speed 0.5, Flicker Randomness 0.7, Seed 0.123, Combine Screen, Affect Alpha 1, Blur Matte 0, Invert Matte off, Matte Type Luma, Opacity Normal.
- Lights: deterministic per-index hash1 from Seed (split into sub-values with fract(h*c+k)); base radius = Size * 0.15 * min(width, height); positions across frame with 20% overscan in minDim-normalised coordinates; drift = DriftDistance * 0.5 * mix(per-step jitter, triangle wave, DriftSmoothness); size drift factor = max(0.05, 1 + 0.5*DriftSizeDistance*triangle wave); Shift Start + Shift Speed * time translates all lights.
- Iris: Shape Circle or 3..10 sides polygon (default 7 sides); Roundness 0..1 -> polygon to circle, <0 star (`r_poly^(1-2*Roundness)`), >1 flower (`r_poly^(1/Roundness)`); Rotate in degrees; Rel Height squashes vertically; Lens Noise perturbs boundary with noise2; Bokeh sets edge softness (negative = dark-centre ring); Softness widens edge and halo; Chroma Distort and Color Fringing scale per-channel radii.
- Colour: Color rotated/tinted by Vary Hue/Saturation/Brightness per light; Flicker modulates brightness (Flicker Randomness mixes smooth triangle wave vs thresholded noise spikes). Use Source Color scales lights by a smoothed source (5-tap separable blur, sigma = Smooth Source Color * 0.125 * minDim).
- Matte: add `--effect-input matte=<png>` (5-tap separable Blur Matte, sigma = Blur Matte * 0.25 * minDim); sampled at each light centre, scaled per Matte Type (Luma/Color/Alpha), optional Invert Matte.
- Composite: Screen / Add / Lights Only; Affect Alpha combines max light brightness * Affect Alpha with source alpha; Opacity All Opaque / Normal / As Premult.
- Presets: `classic_bokeh`, `warm_festive`, `cool_night`, `anamorphic_cinema`, `star_ring`, `dusty_lens`, `lights_only_overlay`, `matte_obscured` (needs matte input), `source_tinted`.
- Output: premultiplied RGBA8, same dimensions. Cost: fixed per-pixel loop over Lights (cap 128) with bounding-box culling; expensive shading only for covering lights; reduce Lights/Size if fuel is tight on large frames.
- Verified fuel (NinoCut 1.8.0): all default + 9 presets pass at 64x64; default also at 80x80; default exhausts fuel at 96x96 and warm_festive/matte_obscured at 128x128 (budget 200M + 1024/px). Clean-room waveforms/iris formulas.