---
name: mainfx-bcc-nd-gradient
description: mainfx-bcc-nd-gradient usage notes for the NinoCut MainFX suite.
---

# BCC+ ND Gradient

Use `com.themikudev.mainfx.bcc_nd_gradient` for graduated neutral-density looks: balancing bright skies with darker foregrounds or darkening one side/strip with no colour shift.

- Main controls: `exposure` in F-stops (0..4, default 1; 0 = neutral), `preserve_highlights` 0..100%.
- Grad group: `type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `size` 0..100%, `angle` -180..180 degrees, corner pin vec2s `upper_left`/`upper_right`/`lower_right`/`lower_left`, `mix_with_original` 0..100%.
- Formula: straight RGB is multiplied by `2^(-exposure * gm * hp * (1 - mix))`, where `gm` is the smooth graduated mask and `hp` is highlight protection. Because the multiplier is neutral, hue and colour balance do not change.
- Set `view` = `"Grad"` (or use preset `grad_preview`) to see the white-to-dark neutral-density layer while positioning the filter.
- Presets: `one_stop_top`, `sky_balance_two_stops`, `soft_three_stops`, `inverted_ground`, `diagonal_dusk`, `center_strip_nd`, `grad_preview`.
- Animate `exposure`, `size`, `angle`, `preserve_highlights` or `mix_with_original` with keyframes. `view`, `type` and `gpu_rendering` are static mode/compatibility enums; `gpu_rendering` does not affect output.
- Alpha is preserved; RGB is processed in straight colour and re-premultiplied. Max 3 corner-pin Newton iterations per pixel, skipped for identity corners; single pass, no texture taps.
- Clean-room note: the public docs describe the F-Stop Exposure control, Preserve Highlights, Grad controls and Mix but not exact formulas/defaults; see README.md for the documented approximations.
