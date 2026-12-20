---
name: mainfx-sapphire-swishpan
description: mainfx-sapphire-swishpan usage notes for the NinoCut MainFX suite.
---

# SwishPan

Use `com.themikudev.mainfx.sapphire_swishpan` for a fast directional pan between two clips. Required image input: `--effect-input to=<image>` (source = outgoing foreground, `to` = incoming background).

- `progress` 0..1 (Swish Percent, NOT 0..100); exact early-outs: effective 0 returns source, effective 1 returns `to`. `transition_dir` "Wipe Off to Bg" (default) or "Wipe On from Bg" reverses; `auto_trans=true` ramps by `frame/(duration*fps-1)`. `slow_in` / `slow_out` 0..1 (defaults 0.5/0.5) ease the pan via Hermite shaping.
- `direction`: Left (default, right-to-left), Right, Up, Down. `blur_amount` 0..64 (default 2) drives a 3-tap nearest directional blur (1 tap at 0); `overlap` -4..8 frame widths/heights (default 0) overlaps clips mid-pan and screens them together (negative opens a gap).
- `opacity`: Normal (default; straight-screen then premultiply), All Opaque (alpha 1, gaps black), As Premult (stored premult RGB screened and clamped to alpha).
- Presets: start, quarter_left, half_left, half_right, half_up, half_down, half_overlap, heavy_blur_half, linear_half, reverse_half, full.
- Clean-room limits/fuel: single pass, nearest sampling, no buffers/state, max 24 nearest input reads per pixel (3 taps x 8 reads), no loops beyond the bounded 3-tap blur loop. Host fuel = min(2,000,000,000, 200,000,000 + width*height*1024) in SDK 1.8.0; no manifest override. Example: `--effect-plugin com.themikudev.mainfx.sapphire_swishpan --effect-preset half_left --effect-input to=shot2.png`.
