---
name: mainfx-sapphire-glownoise
description: mainfx-sapphire-glownoise usage notes for the NinoCut MainFX suite.
---

# GlowNoise

Use `com.themikudev.mainfx.sapphire_glownoise` (catalog `fx-sapphire-glownoise`) for a clean-room Sapphire 2027 GlowNoise (S_GlowNoise) effect.

- Defaults: Brightness 2, Color #ffffff, Threshold 0.5, Threshold Add Color #000000, Glow Width 0.4, Width X/Y 1, Width Red 1, Width Green 1.2, Width Blue 1.4, Subpixel on, Noise Amplitude 1, Noise Frequency 40, Noise Freq Rel Y 1, Noise Octaves 1, Noise Seed 0.123, Noise Shift [0,0], Spread Speed [0.1,0], Jitter Frames 1, Show Result, Combine Screen, Edge Mode Reflect, Affect Alpha 1, Glow From Alpha 0, Glow Under Source 0, Light Background 0, Source Opacity 1, Bg Brightness 1, Invert Matte off, Opacity Normal, Show Glow Width on (inert UI toggle).
- Emission (gn_prep): weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1), te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)); emission = mix(sourceRGB * matte * e_rgb, matteLuma * e_alpha, Glow From Alpha).
- Spread (gn_h, gn_v): per-channel 5-tap Gaussian, tap spacing = 0.25 * Glow Width * Width X/Y * Width R/G/B * max(w,h) px; Subpixel off rounds offsets; Edge Mode Transparent skips out-of-range taps, Reflect mirrors them.
- Noise: skipped when Noise Amplitude <= 0.0001. u = x/width * Noise Frequency, v = y/height * Noise Frequency * Noise Freq Rel Y; 1..8 normalized noise2 octaves (freq x2, amp x0.5 per octave). Jitter Frames > 0: seed = Noise Seed*3.17 + 0.5 + floor(frame / Jitter Frames)*19.19 (Shift/Spread ignored). Jitter Frames = 0: average of two textures (second seed +53.1) at (u + shift.x +/- spread.x*time, v + shift.y +/- spread.y*time) with second texture offset (+17.3, +9.1). Factor = clamp(1 - 0.5 * Noise Amplitude * (1 - n), 0, 1).
- Shader: glow = blurredEmission * Brightness * Color * factor; composite identical to the shared house composite (Combine, Light Background, Glow Under Source, Affect Alpha, Source Opacity, Bg Brightness, Opacity).
- Optional inputs: background / matte via --effect-input background=<png> / matte=<png>.
- Presets: documented_defaults, fine_fizz, coarse_grain, static_slide, anamorphic_static, neon_pulse, transparent_edges, under_noise.
- Output premultiplied RGBA8, same dimensions. Cost: prep + two 5-tap anisotropic blur passes (<= 15 taps each) + shader with <= 8 noise2 calls (Jitter > 0) or <= 16 (Jitter = 0); zero noise calls at Amplitude 0. Clean-room approximations; fuel not render-verified in this authoring pass.
