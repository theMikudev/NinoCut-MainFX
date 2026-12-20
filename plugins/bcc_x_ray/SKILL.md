---
name: mainfx-bcc-x-ray
description: mainfx-bcc-x-ray usage notes for the NinoCut MainFX suite.
---

# BCC X-Ray

Clean-room BCC+ X-Ray (BCC Art Looks) art look. Plugin id: `com.themikudev.mainfx.bcc_x_ray`. Single input `source`; output `rgba8` at source dimensions with source alpha preserved. No extra inputs.

## Parameters
- **Black and White Group:** `filter` Normal|Red|Green|Blue|Yellow|Orange (default Normal); `brightness` -100..100 (default 0); `contrast` -100..100 (default 0); `gamma` -100..100 (default 0, positive lightens midtones).
- **Color Group:** `opacity` 0..100 (default 70; 0 = neutral gray, 100 = full tint); `color` default #3399ff (blue); `mix_with_original` 0..100 (default 0; 100 = exact source early-out); `gpu_rendering` Default|16 Bit Float|32 Bit Float|Disabled (no-op).

## Presets
`classic_blue` (default look, contrast 15, opacity 75), `cyan_ghost` (bright airy cyan), `amber_print` (warm duotone, Blue filter), `monochrome_xray` (opacity 0, contrast 35), `red_filter_bone` (Red filter, icy tint), `subtle_mix` (50% mix with original).

## Clean-room notes
- Official docs publish controls only, no formulas/defaults. The radiographic negative (`L = 1 - L`) is applied internally after the B&W filter stage and before brightness/contrast/gamma; this is a clean-room choice because the documented control list has no Invert.
- Filter weights sum to 1 (white-preserving). Tint gain = `0.15 + 1.75 * color` mixed by `opacity`.
- Use `contrast` 20-35 and `opacity` 65-85 for a readable radiograph; animate `mix_with_original` 100 -> 0 for a reveal. `--effect-params '{"filter":"Red","opacity":85}'` or `--effect-preset cyan_ghost`.

## Fuel notes
Single pass, no buffers/loops, zero extra image taps; one optional `pow`. Endpoints skip all work. Well inside the 200M base + 1024/source-pixel host budget.

See README.md for parameter table, approximations and build commands.
