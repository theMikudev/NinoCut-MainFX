---
name: mainfx-bcc-f-stop
description: mainfx-bcc-f-stop usage notes for the NinoCut MainFX suite.
---

# BCC+ F-Stop

Photographic f-stop channel exposure with Master and tonal Channel Groups.

- Key params: `view` (`Output`, `Shadows`, `Midtones`, `Highlights`); `input_is_linear` (default false); Master `master_red_exposure` / `master_green_exposure` / `master_blue_exposure` (-8..8 stops, default 0) + `master_gang`; Channel Groups `channel_position` (`Shadows` / `Midtones` / `Highlights`, default `Midtones`), `channel_range` (0..100%, default 50), `channel_red_exposure` / `channel_green_exposure` / `channel_blue_exposure` (-8..8 stops, default 0) + `channel_gang`; `mix_with_original` (0..100%, default 0); `gpu_rendering` compatibility enum.
- Formula: decode gamma if `input_is_linear` is off (`w = srgb^2.2`); total stops `g_c = master_c + w_band * channel_c`; `w_c' = clamp(w_c * 2^g_c, 0, 1)`, then encode with `1/2.2` when gamma mode is on. `w_band = 1 - smoothstep(0, max(range/200, 0.0001), |Y - center|)` using Rec.709 display luma `Y`; centers are 0 / 0.5 / 1.0.
- Gang: when `master_gang` or `channel_gang` is true, the three sliders of that group are replaced by their arithmetic mean for all channels. `gpu_rendering` is compatibility-only.
- Diagnostic `Shadows` / `Midtones` / `Highlights` views output the band weight as greyscale premultiplied by source alpha.
- Presets: `neutral`, `plus_one_stop`, `minus_one_stop`, `warm_bias`, `cool_bias`, `shadow_lift`, `highlight_rolloff`, `midtone_red_pop`, `linear_bloom`, `shadows_view`.
- Example: `--effect-preset plus_one_stop` or `--effect-params '{"master_gang":true,"master_red_exposure":0.5,"channel_position":"Highlights","channel_gang":true,"channel_red_exposure":-0.7}'`.
- Zero texture taps, no loops/buffers/inputs, constant fuel per pixel. Early-outs: Output view with all six exposures zero or Mix with Original 100 passes the source through unchanged. Alpha is preserved and RGB is re-premultiplied.
