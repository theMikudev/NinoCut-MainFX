---
name: mainfx-sapphire-glowdarks
description: mainfx-sapphire-glowdarks usage notes for the NinoCut MainFX suite.
---

# GlowDarks

Use `com.themikudev.mainfx.sapphire_glowdarks` (catalog `fx-sapphire-glowdarks`) for a clean-room Sapphire 2027 GlowDarks: smoky dark glow generated from source regions darker than Threshold.

- Defaults: Darkness 0.5, Threshold 0.5, Glow Saturation 1, Glow Width 1, Width X 1, Width Y 1, Subpixel on, Glow From Alpha 0, Glow Under Source 0, Source Opacity 1, Bg Brightness 1, Show Result, Invert Matte off, Atmosphere Amp 0, Freq 1, Detail 0.6, Seed 0.123, Speed 1, Opacity Normal, Show Glow Width on (inert UI toggle).
- Emission: weight e = clamp((Threshold - source luma)/max(Threshold, 0.001), 0, 1); glow color = mix(sourceRGB, sourceAlpha, GlowFromAlpha) * matteRGB; emission rgb = color * e, density = e.
- Blur: fixed 9-tap separable Gaussian, tap spacing = 0.175 * GlowWidth * WidthX/Y * max(width, height) px (weights exp(-0.5k^2)); Subpixel off rounds offsets; zero width/axis copies.
- Composite: glow color = blurredRGB / density, saturated by Glow Saturation; glow alpha ga = clamp(density * Darkness * atmosphereMult, 0, 1); atmosphere mult = max(0, 1 + Amp*(noise-0.5)*1.4) with two drifting noise octaves mixed by Detail.
- Layers: Source (scaled by Source Opacity) over optional `--effect-input background=<png>` (defaults to Source, scaled by Bg Brightness). Glow Under Source 0 = dark glow over base; 1 = Source over glow-over-background; intermediate blends.
- Optional inputs: `background` and `matte` (`--effect-input matte=<png>` scales glow colors before generation; Invert Matte flips 1 - m).
- Show Threshold outputs the unblurred thresholded emission map (opaque). Opacity modes: All Opaque / Normal / As Premult.
- Presets: `classic_smoke`, `deep_shadow`, `red_haze`, `under_source`, `dusty_atmosphere`, `threshold_preview`, `matte_smoke` (needs matte input), `background_smoke` (needs background input), `alpha_glow`.
- Output: premultiplied RGBA8, same dimensions. Cost: two 9-tap 4-channel blur passes + light shader (2 noise2 calls only if Atmosphere > 0); clean-room emission/composite definitions.
- Verified fuel (NinoCut 1.8.0): all default + 9 presets pass at 64x64; default also at 80x80/96x54; default exhausts fuel at 128x72 (budget 200M + 1024/px).
