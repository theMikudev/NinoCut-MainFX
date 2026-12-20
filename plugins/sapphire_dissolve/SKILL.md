---
name: mainfx-sapphire-dissolve
description: mainfx-sapphire-dissolve usage notes for the NinoCut MainFX suite.
---

# Dissolve

Use `com.themikudev.mainfx.sapphire_dissolve` for a two-input Sapphire-style cross-fade. Required image input: `--effect-input to=<image>` (source is the foreground/outgoing clip, `to` is background/incoming).

- `progress` runs 0..1 (Sapphire Dissolve Percent; NOT 0..100). Animate `progress` 0 -> 1 with ease keyframes for a dissolve. Default `transition_dir` "Dissolve Off to Bg" fades source -> `to`; "Dissolve On from Bg" reverses it (0 = `to`, 1 = source).
- `auto_trans=true` ignores `progress` and ramps by layer frame position. `dissolve_speed` 1..10 compresses the ramp; `slow_in` / `slow_out` 0..1 shape the start/end of the ratio (defaults 0.2/0.2).
- Presets: start, quarter, half, three_quarter, full, linear_half, snappy_half, on_from_bg_quarter.
- Limits: direct single-pass cross-fade; no Mocha/mattes/motion blur. Shared Mocha/OCIO/Load-Save-Preset framework controls are not exposed.
