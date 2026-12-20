---
name: mainfx-bcc-polar-warp
description: mainfx-bcc-polar-warp usage notes for the NinoCut MainFX suite.
---

# BCC+ Polar Warp

Use `com.themikudev.mainfx.bcc_polar_warp` (clean-room BCC+ Polar Warp) to wrap a source into a circular polar field with animatable rotation and radius offsets using a single nearest-neighbour lookup per pixel.

- `view` (`Output` | `Matte`, default `Output`): Output = warped image; Matte = opaque coverage mask (white inside, black where Wrap `No` would be transparent).
- `angle_rotation` (-360..360 deg, default 0), `angle_repeats` (0..16, default 1), `angle_speed` (-360..360 deg/s, default 0): rotation, number of angular copies and auto-spin rate.
- `center` (vec2, default [0.5, 0.5]), `stretch_x` / `stretch_y` (10..400 %, default 100).
- `inner_radius` (-100..300 %, default 0), `outer_radius` (-95..300 %, default 0): radial boundaries relative to half the short side (`ri = value/100`, `ro = 1 + value/100`).
- `radius_offset` (-400..400 %, default 0), `radius_offset_speed` (-10..10, default 0): radial shift; positive pushes content outward, negative drains inward.
- `wrap_x` / `wrap_y` (`No` | `Tile` | `Reflect`; defaults `Tile` / `Reflect`): No = transparent outside, Tile = fract, Reflect = mirror.
- `swirling_angle` (-720..720 deg, default 0), `swirling_radius` (1..400 %, default 100): edge swirl growing with radius via smoothstep. Keep `swirling_angle` at 0 to skip the extra trig.
- Sampling: nearest neighbour (`filter = 0`, clamp wrap) — one RGBA lookup per visible pixel, zero lookups for transparent early-outs. No multiple taps; HD stays within the 1.8.0 fuel budget (default 1024 fuel/pixel).
- Presets: classic_polar, twin_wrap, spin, drain, swirl_ring, matte_preview.
- Example: `--effect-preset drain` or `--effect-params '{"angle_repeats":2,"swirling_angle":90,"wrap_y":"Tile","view":"Output"}'`.
