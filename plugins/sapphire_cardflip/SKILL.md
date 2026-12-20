---
name: mainfx-sapphire-cardflip
description: mainfx-sapphire-cardflip usage notes for the NinoCut MainFX suite.
---

# CardFlip

Use `com.themikudev.mainfx.sapphire_cardflip` for a two-input card flip/slide transition. Required image input: `--effect-input to=<image>` (source = outgoing foreground card, `to` = unwarped incoming background and spin back face).

- `progress` 0..1 (Card Percent, NOT 0..100); exact early-outs: effective 0 returns source, effective 1 returns `to`. `transition_dir` "Wipe Off to Bg" (default) / "Wipe On from Bg" reverses; `auto_trans=true` ramps by `frame/(duration*fps-1)`. `slow_in`/`slow_out` 0..1 (defaults 0.5/0.5) shape with a Hermite curve.
- `revolutions` 0..12 (default 1): 0 = pure slide/shuffle in `spin_dir`; 1 = simple flip; 2+ adds extra spins around the midpoint while still ending on the incoming side. `spin_dir` Left (default)/Right = horizontal spin; Up/Down = vertical spin. `perspective` 0.25..4 (default 1) controls 3D foreshortening.
- `shift` 0..8 frame widths (default 0) moves clips apart mid-transition (1 = edge-to-edge separation); `shift_dir` Left/Right/Up/Down.
- Shadow: `shadow_color` (#000000), `shadow_opacity` 0..4 (default 2), `shadow_blur` 0..4 (default 0.088), `shadow_shift` vec2 [0,0] frame widths/heights.
- `opacity` Normal (default), All Opaque, As Premult.
- Presets: start, quarter_left, half_slide, half_shifted, half_spin2, soft_shadow_tilt, vertical_up, shuffle_right, linear_half, reverse_quarter, full.
- Clean-room limits/fuel: single pass, no loops, nearest sampling, max 8 nearest reads/pixel, analytic shadow, no buffers/state. Host fuel = min(2,000,000,000, 200,000,000 + width*height*1024) in SDK 1.8.0; no manifest override. Example: `--effect-plugin com.themikudev.mainfx.sapphire_cardflip --effect-preset soft_shadow_tilt --effect-input to=shot2.png`.
