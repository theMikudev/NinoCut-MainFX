---
name: mainfx-bcc-infrared
description: mainfx-bcc-infrared usage notes for the NinoCut MainFX suite.
---

# BCC Infrared

Use `com.themikudev.mainfx.bcc_infrared` for a monochrome infrared-film look with glowing highlights (Continuum BCC+ Infrared, BCC Art Looks). Four stages: prep, horizontal blur, vertical blur, final shader.

## Key parameters
- `view` Output | Matte (default Output); `black_and_white` Normal | Red | Green | Blue | Yellow | Orange (default Normal).
- Mist Group: `mist_blend` Add | Screen (default Screen), `mist_brightness` 0..100 (default 55; gain = value/50), `blur` 0..100 px (default 10; separable 5-tap binomial spacing blur/2, shared by glow and matte, 0 = early-out).
- Color Correct Group: `brightness`, `contrast` (default 12), `gamma` each -100..100 (default 0; gamma exponent 2^(-gamma/100), positive lightens).
- Matte Group: `position` 0..1 (default 0.5), `range` 0..1 (default 1 = full matte), `mix_with_original` 0..100 % (default 0).
- Output: grayscale RGB premultiplied by preserved source alpha; rgba8, source dimensions.

## Presets
`ir_classic`, `red_glow`, `orange_add`, `blue_soft`, `matte_band`, `green_crisp`, `bright_airy`.

## Notes
- No extra inputs, loops or buffers. Blur passes fetch only highlight (G) and matte (B): 10 fetches per active pass, 2 when blur=0; final shader 3 pass fetches.
- Clean-room approximations: B&W filter weights, highlight threshold 0.5, matte soft half-width 0.08, brightness/gamma scaling, and shared glow/matte blur passes are documented in README.md. Omitted shared controls: GPU Rendering, PixelChooser/Mocha, Compare Mode.
