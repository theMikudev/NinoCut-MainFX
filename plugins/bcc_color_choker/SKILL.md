---
name: mainfx-bcc-color-choker
description: mainfx-bcc-color-choker usage notes for the NinoCut MainFX suite.
---

# BCC Color Choker

Use `com.themikudev.mainfx.bcc_color_choker` to posterize and blur source colors per channel with optional monochrome conversion, levels, remaps, channel views and locking.

- Effect Controls: `monochrome`, `color_remapping`, `remap_mixing` (Multiply default, Screen, Replace), `view` (Composite default, Red, Green, Blue), `lock_levels_to_red` / `lock_chokes_to_red` (both default true), red gain/level/choke/blur controls, `mix_with_original` (0 = effect, 100 = source).
- Red group: `red_intensity` (0..200%, default 100), `remap_red_to`, `input_black` (0..1), `input_white` (0.01..4), `red_choke_1` / `red_choke_2` (0..32), `red_choke_mode` (Choke 1 default, Mix, Difference, Subtract Difference, Choke 2, Off), `red_post_blur` (0..32 px).
- Green Group / Blue Group repeat the same controls with `green_*` / `blue_*` names and remap target colors; they are ignored while the matching lock is on.
- Choke formula: combined `c` > 0.5 quantizes to `N = max(1, round(32/c))` steps (`floor(v*N + 0.5)/N`); c < 0.5 is identity. Choke amounts: Choke 1 = c1, Mix = avg, Difference = |c1-c2|, Subtract Difference = clamp(c1-c2), Choke 2 = c2, Off = 0.
- Post Blur is a 5-tap cross (center 0.4 + 4 axial taps 0.15 at round(radius) px); radius <= 0.5 px early-outs.
- Presets: `classic_color_choker`, `mono_posterize`, `split_choke`, `difference_choke`, `neon_remap`, `soft_mono_choke`, `red_view_levels`.
- Fuel: one base pass + shader, nearest taps. Default: no blur neighbors (1 center read per RGB channel). Each active channel post blur adds 4 reads (5 taps). No loops over radius. No CLI render fuel benchmark was run in this wave; test at your target size.
- Output: premultiplied RGBA8 at source dimensions, source alpha preserved. Clean-room approximation, not pixel-identical to Continuum.
