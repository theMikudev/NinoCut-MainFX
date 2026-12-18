---
name: mainfx-bcc-tritone
description: mainfx-bcc-tritone usage notes for the NinoCut MainFX suite.
---

# BCC Tritone

Clean-room **BCC Tritone** effect for tonal color mapping. Use `com.themikudev.mainfx.bcc_tritone` to remap an image through Black Color -> Midpoint Color -> White Color (tritone) or Black -> White (tint).

- Channel: `input_channel` = Luma (Rec.709, default), Red, Green, Blue or their Inverse variants.
- Colors: `black_color`, `midpoint_color` (default #3b78c3), `white_color`; `use_midpoint_color` off gives a two-color tint; `midpoint` (0..1, default 0.5) sets where the middle color lands.
- Repeats: `repeats` 10 = one normal pass, <10 fades toward black, >10 loops (up to 50). `repeat_mode` Back and Forth (default, black-white-black) or Jump (sawtooth).
- Output: `output_channels` = RGB (default), Red, Green, Blue, Red and Green, Red and Blue, Green and Blue, Difference, or Alpha.
- Alpha is preserved and premultiplied; `mix_with_original` (0..100%) blends back to source.
- Presets: classic_blue, sepia_archive, teal_noir, gold_duotone, solar_jump, backforth_solar, red_inverse_ember.
- Example: `--effect-preset sepia_archive` or `--effect-params {\"repeats\":35,\"repeat_mode\":\"Jump\"}`.
