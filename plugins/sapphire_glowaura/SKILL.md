---
name: mainfx-sapphire-glowaura
description: mainfx-sapphire-glowaura usage notes for the NinoCut MainFX suite.
---

# GlowAura

Use `com.themikudev.mainfx.sapphire_glowaura` (GlowAura) to wrap bright source areas in radial coloured spectral aura lines that follow the source gradient.

- Core look: `brightness` (0.8), `glow_width` (0.4 -> radius R = glow_width * min(width,height) * 0.5 px), `outer_brightness`, `frequency` (8) with per-channel `frequency_red/green/blue`, `phase`, `phase_speed` (flows over time), `phase_red/green/blue` (0.2/0.1/0), `twist` (1 = spiral) and `glow_saturation`.
- Source selection: `threshold` (0 = all non-black areas glow, 0.9 = only brightest), `threshold_add_color` suppresses glows in areas containing a colour, `glow_from_alpha` 1 generates from source alpha only, `color` tints the glow.
- Composite: `combine` Mult/Add/Screen/Difference/Overlay (default Screen), `glow_under_source`, `light_background`, `source_opacity`, `bg_brightness`, `affect_alpha` and `show` = Threshold to inspect the emission map.
- Optional inputs: `--effect-input background=<png>` (otherwise source is the background) and `--effect-input matte=<png>` (RGB scales glow colours before glow generation; `invert_matte` flips it). Omitted inputs sample zero and are treated as absent/identity.
- Presets: `classic_aura`, `neon_spiral`, `soft_halo`, `solar_flare`, `bg_aura`, `alpha_burst`, `backlit_source`, `threshold_view`.
- Output is premultiplied RGBA8 at the same dimensions; alpha includes glow opacity via `affect_alpha` (All Opaque forces alpha 1).
