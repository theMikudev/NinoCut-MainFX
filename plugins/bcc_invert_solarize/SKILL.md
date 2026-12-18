---
name: mainfx-bcc-invert-solarize
description: mainfx-bcc-invert-solarize usage notes for the NinoCut MainFX suite.
---

# BCC Invert Solarize

Use `com.themikudev.mainfx.bcc_invert_solarize` for per-pixel channel inversion (clean-room remake of Boris FX Continuum "BCC Invert Solarize") with an optional solarize stage.

- `channels` (enum, default `RGB`): `RGB`, `RGBA`, `Alpha`, `Red`, `Green`, `Blue`, `Red and Green`, `Red and Blue`, `Green and Blue`, `Luminance`, `Hue`, `Saturation`, `Lightness`. RGB/RGBA and single/pair options invert the named channels (`v -> 1 - v`). `Luminance` maps Rec.601 luma `Y` to `1 - Y` via offset `1 - 2Y` clamped to 0..1. `Hue`/`Saturation`/`Lightness` invert that component in HSL (`Hue`: `H -> mod(1 - H, 1)`).
- `mix_with_original` (0..100, default 0): 0 = fully filtered, 100 = original.
- `solarize_threshold` (0..1, default 0.5) and `solarize_amount` (0..100, default 0 = off): clean-room solarize extension; when amount > 0, stage-1 RGB pixels whose Rec.601 luma exceeds the threshold are blended toward `1 - RGB` by amount. `channels=RGB, solarize_amount=100, solarize_threshold=0.5` gives canonical 50% solarize of the source.
- Alpha: input is premultiplied; math runs on straight RGB and is re-premultiplied by the resulting alpha. `Alpha`/`RGBA` invert alpha; color-only modes keep alpha.
- Presets: `negative`, `solarize`, `soft_negative`, `luminance_invert`, `hue_complement`, `alpha_only`. Animatable: `mix_with_original`, `solarize_threshold`, `solarize_amount`. Single pass, one source tap per pixel, no extra inputs. Output RGBA8, same dimensions.
