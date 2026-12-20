---
name: mainfx-bcc-lens-flare-round
description: mainfx-bcc-lens-flare-round usage notes for the NinoCut MainFX suite.
---

# BCC Lens Flare Round

Clean-room remake of BCC Lens Flare Round (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_lens_flare_round`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming/reveal clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **completion** - Transition Completion 0..100% (default 0); animate it from 0 to 100 to run the transition.
- **Disks Group:** `discs_color` #ffe6b8 (color); `discs_intensity` 55 (0..300 percent); `discs_scale` 1 (0.1..4 x); `discs_count` 5 (0..12)
- **Hollows Group:** `hollows_color` #9fd8ff (color); `hollows_intensity` 45 (0..300 percent); `hollows_scale` 1 (0.1..4 x); `hollows_count` 4 (0..12)
- **Color Group:** `brightness_peak` 110 (0..200 percent); `contrast_peak` 110 (0..200 percent); `saturation_peak` 105 (0..200 percent)
- **The Animation Tuning Group:** `flash_ease_in` 0 (0..100 percent); `flash_ease_mid` 0 (0..100 percent); `flash_ease_out` 0 (0..100 percent); `dissolve_duration` 100 (0..100 percent)

## Presets

Six presets (`soft_orbits`, `golden_discs`, `hollow_rings`, `subtle_flash`, `rebound_flash`, `full`) cover balanced, dense warm discs, cool hollow rings, subtle low-intensity, punchy rebound and exact 100%.

## Clean-room notes

- Official documentation lists 16 controls in 4 groups (Disks, Hollows, Color, Animation Tuning) with no defaults, ranges, formulas, placement controls or presets. This clean-room plugin implements the 15 renderable controls and omits the HUD-only `View Ease Curve`.
- No center, element position, orbit speed or seed controls are documented for this simplified transition, so the frame-centered counter-rotating golden-angle spirals, deterministic per-index hash variation, soft-disc/ring shapes and central glow are original clean-room approximations. Discs/Hollows Color are literal single colors; there is no per-element color variance control.
- The flash is additive only (no documented blend or Mix With Original controls), and Brightness/Contrast/Saturation Peak are gain/contrast/saturation factors relative to 100 rather than absolute maxima. Defaults/ranges are clean-room choices.

## Fuel notes

Single pass, no render buffers, no texture taps beyond the implicit source pixel and one nearest `to` tap. Work is constant plus at most two bounded loops: Discs (`discs_count` clamped 0..12) and Hollows (`hollows_count` clamped 0..12) -> at most 24 element evaluations per active pixel; a loop is skipped when its count is 0 or intensity is 0. Each element uses a few hash1 calls and hypot/exp/trig. No FBM or pass buffers. Endpoints skip all work.

See README.md for the full behavior formulas, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_lens_flare_round --effect-preset soft_orbits --effect-params '{"completion":50}' --effect-input to=shot2.png`.
