---
name: mainfx-bcc-spill-remover
description: mainfx-bcc-spill-remover usage notes for the NinoCut MainFX suite.
---

# BCC+ Spill Remover

Use `com.themikudev.mainfx.bcc_spill_remover` for a clean-room BCC+ Spill Remover: removes green, blue, red or custom chroma spill from straight RGB while preserving alpha. Optional input: `--effect-input background=<image>` (used only as Light Wrap image tint). Output rgba8, same dimensions.

## Key parameters
- `amount` 0..100 (100): overall removal blend; 0 with Spill Tone Mix 0 = early-out.
- `spill_replace_mode`: Despill / Channel Limit / Spill Replace / Light Wrap (default Despill).
- `channel_limit` 0..200 (100): ceiling factor `ref * channel_limit/100` in Channel Limit mode (Spill Ratio ignored there).
- `classic_continuum` (false): limit screen channel to `max(other two) * Spill Ratio`.
- `screen_type`: green / blue / red / custom (default green; custom scans the dominant channel of Screen Color). `screen_color` (default #00ff00) supplies the tint.
- `bias` -100..100 (0): adaptive reference between the smaller/larger other channel and Spill Replace weight bias. `bias_fixed_channel`: None / Red / Green / Blue (reference from a fixed channel).
- `spill_ratio` 0..200 (100): screen-channel target as % of reference. 0 = full removal below reference (magenta/yellow tint), 100 = limit to reference, 200 = unchanged.
- `spill_tone_mix` 0..100 (0) + `spill_tone_range` 0..100 (50): re-add Screen Color in low-spill areas (gate `1 - smoothstep(range, range+0.25, spillEstimate)`).
- `gpu_rendering`: parity no-op.

## Presets
`green_screen_standard`, `blue_screen_standard`, `red_screen_standard`, `classic_green`, `green_spill_replace`, `green_light_wrap`, `channel_limit_tight`, `over_suppress_magenta`, `gentle_cleanup`.

## Notes
- One shader pass, no loops; 4 source reads/pixel + 4 background reads only in Light Wrap mode. Bounded fuel.
- Clean-room approximations: mode names, reference/removal/tone formulas, bias-fixed options and all defaults are MainFX choices matching the documented Spill Ratio endpoints; light wrap is a per-pixel tint replacement, not a blurred spatial wrap. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_spill_remover --effect-preset green_light_wrap --effect-input background=bg.png`.
