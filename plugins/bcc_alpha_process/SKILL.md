---
name: mainfx-bcc-alpha-process
description: mainfx-bcc-alpha-process usage notes for the NinoCut MainFX suite.
---

# BCC Alpha Process

Use `com.themikudev.mainfx.bcc_alpha_process` (clean-room BCC Alpha Process) to pre-blur alpha, remap it with levels/gamma, combine it with the original alpha, and optionally post-blur and soften the edges. No extra inputs; RGB is re-premultiplied from straight source color.

- `horizontal_blur`, `vertical_blur` (0..50 px, default 0): alpha pre-blur sigmas. `lock_blurriness` (default false) makes vertical follow horizontal.
- `black_level` (0..1, default 0), `white_level` (0..1, default 1), `gamma` (1..400, default 100): levels map [B,W] to 0..1 then `pow(t, 100/gamma)`.
- `apply_mode` (Normal default; Add, Subtract, Multiply, Screen, Darken, Lighten, Difference, Overlay, Soft Light, Hard Light) combines processed alpha (top) with original alpha (backdrop); Normal outputs processed alpha. `apply_mix` 0..100 blends selected mode with Normal (no effect for Normal).
- `post_blur` (0..50 px, default 0): alpha blur after processing.
- `blur_quality` (Pyramid default; Pyramid Smoother; Gaussian Low/Medium/High/Higher/Highest): 3, 5 or 7 variance-matched taps, max 7 taps/pass.
- `view_matte` (default false): opaque grayscale matte output, bypasses Mix with Original.
- `mix_with_original` (0..100, default 0): 0 = filtered, 100 = source RGBA.
- Presets: `soft_edges`, `choke_core`, `expand_soft`, `post_soften`, `view_matte`, `horizontal_streak`, `multiply_core`, `half_mix`.
- Fuel: four alpha-only passes, <= 7 bilinear taps each (3+3+3+3 at defaults), early-out at zero sigma, plus closed-form shader. Output RGBA8, same dimensions.
