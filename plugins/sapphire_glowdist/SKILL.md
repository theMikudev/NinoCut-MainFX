---
name: mainfx-sapphire-glowdist
description: mainfx-sapphire-glowdist usage notes for the NinoCut MainFX suite.
---

# GlowDist

Use `com.themikudev.mainfx.sapphire_glowdist` (catalog `fx-sapphire-glowdist`) for a clean-room Sapphire 2027 GlowDist (S_GlowDist) effect.

- Defaults: Brightness 0.8, Color #ffffff, Threshold 0.5, Threshold Add Color #000000, Glow Width 0.1, Width Red 1, Width Green 1.2, Width Blue 1.4, Show Result, Combine Screen, Affect Alpha 1, Glow From Alpha 0, Glow Under Source 0, Light Background 0, Source Opacity 1, Bg Brightness 1, Invert Matte off, Opacity Normal, Show Glow Width on (inert UI toggle).
- Emission (gd_prep): weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1) with te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)); emission = mix(sourceRGB * matte * e_rgb, matteLuma * e_alpha, Glow From Alpha).
- Spread (gd_h, gd_v): fixed 5-tap separable Gaussian (weights exp(-0.5k^2)/2.4837319), per-channel tap spacing = 0.25 * Glow Width * Width R/G/B * max(width, height) px; spacing < 0.01 px copies centre.
- Shader: glow = blurredEmission * (1 - 0.75 * localWeight) * Brightness * Color (extends into the darker side; zero width still enhances bright areas at 25%). Glow alpha ga = clamp(max(glowRGB) * Affect Alpha, 0, 1).
- Composite: base = Source (Source Opacity) over optional --effect-input background=<png> (Bg Brightness); Combine Mult/Add/Screen/Difference/Overlay; Light Background blends to base + lbg*glow*(0.25 + 0.75*base); Glow Under Source 0 = glow over base, 1 = Source over (glow combined with Background, or glow alone); intermediate blends. Opacity modes All Opaque / Normal / As Premult; All Opaque forces alpha 1.
- Optional matte: --effect-input matte=<png> scales glow colors before generation (Invert Matte flips 1 - m).
- Show Threshold outputs the unblurred emission map (opaque).
- Presets: documented_defaults, cool_halo, warm_edge, neon_add, print_tint, alpha_driven, under_and_background (needs background), threshold_preview.
- Output premultiplied RGBA8, same dimensions. Cost: prep + two 5-tap per-channel blur passes (<= 15 bilinear taps each) + shader; constant fuel, no noise. Clean-room approximations; fuel not render-verified in this authoring pass.
