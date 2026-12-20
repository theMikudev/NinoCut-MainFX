---
name: mainfx-bcc-polarizer
description: mainfx-bcc-polarizer usage notes for the NinoCut MainFX suite.
---

# BCC+ Polarizer

Hue-selective digital polarizer for deepening blue skies with optional warming/cooling and graduated ND limiter.

- Views: `Output`, `Matte` (blurred sky hue matte), `Grad` (gradient limiter; white = full grad, white when Grad is off), `Sky` (effective matte * grad). Diagnostics are greyscale premultiplied by alpha.
- Sky matte: HSL hue distance of straight RGB to `matte_hue` (default `#3a7bd5`); circular hue half-width `radius = max(matte_range/100 * 0.25, 0.0001)` with soft falloff from 40% of radius; HSL saturation gate `smoothstep(0.04, 0.30, S)` keeps neutrals out. `matte_blur` (pixels) applies a 5-point cross kernel (0.4 centre + 0.15 at +/-blur in x/y). Effective sky weight `w = matte * grad`.
- Sky Group (applied only inside `w`): `sky_hue` (-180..180 deg rotation matrix), `sky_saturation` (-100..100%, luma chroma scale), `sky_brightness` (-100..100, additive /100), `sky_contrast` (gain 1 + c/100 around 0.5), `sky_gamma` (exponent 2^(-g/100)), `sky_temperature` (positive cools/bluer, negative warms/redder), `sky_red`/`sky_green`/`sky_blue` (offset /400). Defaults: saturation +25, brightness -8, contrast +10.
- Temperature Group (whole image): `warm_color` luma-normalized filter (default `#ffd8a8`) at `warm_opacity` (default 0 = off), optional `preserve_highlights` over luma 0.65..1.0, and `exposure_compensation` in stops (multiplier 2^EV).
- Grad Group: `grad_enable` (default false), `nd_brightness` 0..4 stops darkening inside the grad via `2^(-ND * grad)`, `grad_type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `grad_size` 0..100%, `grad_angle` -180..180 deg, corner pin `upper_left`/`upper_right`/`lower_right`/`lower_left` (inverse bilinear 3-iteration solve). With grad enabled, sky correction is limited to `grad` and color outside the grad remains untouched except global warming.
- `mix_with_original` 0..100% blends Output back to source (default 0). `gpu_rendering` is compatibility-only.
- Presets: `deep_blue_sky`, `polarizer_landscape`, `warm_afternoon`, `crisp_cool`, `teal_sky`, `soft_sky`, `matte_view`, `grad_view`, `sky_view`.
- Example: `--effect-preset polarizer_landscape` or `--effect-params '{"matte_hue":"#2f86d9","matte_range":42,"sky_saturation":35,"grad_enable":true,"grad_size":60,"nd_brightness":0.4}'`.
- Fuel: one matte prep pass (no taps) + final shader (0 or 5 pass taps for matte blur, 0 taps otherwise), constant low cost. Early-out: Output view with neutral Sky Group, warm_opacity 0, no active ND, or Mix with Original 100 passes the source straight through. Alpha is preserved; RGB is straight during processing and re-premultiplied.
