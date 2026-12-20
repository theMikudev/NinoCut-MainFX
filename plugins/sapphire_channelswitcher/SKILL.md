---
name: mainfx-sapphire-channelswitcher
description: mainfx-sapphire-channelswitcher usage notes for the NinoCut MainFX suite.
---

# ChannelSwitcher

Use `com.themikudev.mainfx.sapphire_channelswitcher` (clean-room Sapphire 2027 S_ChannelSwitcher remake) to remap RGBA channels. Each output channel (`red_from`, `green_from`, `blue_from`, `alpha_from`) picks `Red` | `Green` | `Blue` | `Alpha` | `Luma` | `1` | `0` from the straight source; defaults Red/Green/Blue/Alpha reproduce the source exactly.

- Per output channel: `v = clamp(pick * scale_lights_<c>, 0, 1)` (scale default 1, 0..8), then `v = clamp(v + offset_darks_<c> * (1 - v), 0, 1)` (offset default 0, -8..2).
- `output_premult` (default false): extra `RGB *= output alpha` before NinoCut's premultiplied RGBA8 storage. `mix_with_source` (0..1, default 0) blends result (0) with original source (1). Output RGB is clamped to `<= alpha`.
- Optional mask input: pass `--effect-input mask=<image>` AND set `use_mask` true (default false = Mask None). White = result, black = source. `mask_use` Luma (default) or Alpha; `invert_mask` flips; `blur_mask` = Gaussian sigma px (default 0.05, 5-tap separable, capped 100).
- Presets: `swap_red_blue`, `luma_mono`, `matte_to_red`, `warm_cool_shift`, `premult_darken`, `masked_channel_swap` (needs mask input), `constant_white`, `alpha_to_blue`.
- Same dimensions, rgba8 premultiplied output. No OCIO/Mocha/motion blur; see README for caps and clean-room notes.
