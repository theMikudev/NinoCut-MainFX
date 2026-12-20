---
name: mainfx-universe-flicker-cut
description: mainfx-universe-flicker-cut usage notes for the NinoCut MainFX suite.
---

# Flicker Cut (Universe)

Use `com.themikudev.mainfx.universe_flicker_cut` as a two-input strobe/cut transition. Source is outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is incoming clip B. Keyframe `mix` 0..100% (0 = pure A, 100 = pure `to` B, both exact early-outs). In between, Mix selects one of `cycles * patternLength` strobe steps.

Key controls:
- `pattern_select`: A/B, C/A, A/C/B, C/B, C/A/C/B (default), A/B/A/B, C/B/C/A/C/B, A/C/A/B/C/B, where A = source, B = `to`, C = `color`. `cycles` 1..32 repeats the pattern.
- `color` + `color_opacity` 0..100% composite C over the underlying A/B blend.
- `hold_ab_frames` (default on) forces the first step to A and the last step to B. `end_behavior`: None, Solid Color, Fade Color, Fade White, applied over the final strobe step only (Mix 100 is always exact B).
- Effects: `fade_clips` + `fade_exposure` 0..400% (per-cycle flash settling to 1x; 200 = double-bright flash), `invert_a_clip` / `invert_b_clip` (solarize), `contrast` 0..400%, `noise` 0..100% deterministic per-frame/per-step grain.

Presets: `classic_strobe`, `color_a_inv_color_b`, `color_to_a_flash`, `fade_white_ending`, `solarized_noise`, `soft_color_blend`.

Approximations: pattern list, Mix-driven step timing, End Behavior on the final step, Fade Exposure decay, Color background and ranges are clean-room choices. Single closed-form shader, no loops, constant fuel.
