---
name: mainfx-set-channels
description: mainfx-set-channels usage notes for the NinoCut MainFX suite.
---

# Set Channels

Use `com.themikudev.mainfx.set_channels` to build each output channel from a layer and a channel. For each of red/green/blue/alpha: `take_<channel>_from` selects Effect Layer (default), Red/Green/Blue/Alpha Source Layer, or Off; `take_<channel>_channel` selects Red/Green/Blue/Alpha/Luminance (defaults Red/Green/Blue/Alpha). Optional image inputs are `red_source`, `green_source`, `blue_source`, `alpha_source` (`--effect-input red_source=layer.png`). A source layer that is not supplied samples as (0,0,0,0), so that channel outputs 0; defaults are identity. Luminance = clamp(0.2126R+0.7152G+0.0722B, 0, 1) of stored premultiplied RGB. Presets: luma_to_blue, alpha_from_luma, mono_from_red, swap_red_blue.
