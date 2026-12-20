---
name: mainfx-universe-vhs-transition
description: mainfx-universe-vhs-transition usage notes for the NinoCut MainFX suite.
---

# VHS Transition

Clean-room remake of Universe — VHS Transition (Transitions effect). Effect id `com.themikudev.mainfx.universe_vhs_transition`.

## Key parameters
- Getting Started: `mix` 0..100 % (default 0; 0 and 100 exact passthroughs). Required image input `to` = clip B (`--effect-input to=img`).
- Modify the Transition: `transition_type` (Slide Down/Slide Up/Wipe/Cut, default Slide Down), `tape_noise_type` (None/Color Noise/Bad Tracking/Very Bad Tracking/Degauss), `tape_noise` 0..200 (default 60), `tape_distortion` -500..500, `random_noise` 0..100.
- Stroke: `stroke_enable`, `stroke_width` 0..100 px, `stroke_color`.
- Wrinkle: `wrinkle_distortion` (default on), `wrinkle_size` 0..20 %.
- Color Controls: `red_offset`/`green_offset`/`blue_offset` -200..200 px (defaults -50/0/50), `red_blur`/`green_blur`/`blue_blur` 0..100, `black_level` -100..100 (default 10), `saturation` -200..200, `luminance_blur` 0..20, `chroma_blur` 0..100, `chroma_offset_x`/`chroma_offset_y` -100..100.
- Frame: `frame_jitter` 0..100, `skew` -100..100, `monochrome`, `frame_style` (Original/4:3).

## Presets
`slide_down_classic`, `slide_up_wrinkle`, `bad_tracking_wipe`, `very_bad_degauss`, `degauss_cut`, `mono_clean_vhs`.

## Notes
- Clean-room from the public help-page description only. Documented facts used: Transition Type list and Slide Down default, Tape Noise Type list, Tape Noise comparison 25/175, Tape Distortion -500..500, Random Noise max 100, Stroke toggles/Width/Color, Wrinkle Size max 20%, Red Offset default -50 with Green/Red/Blue offset comparisons, Black Level default 10 and -100..100, Saturation down to -200, Luminance Blur max 20, Wrinkle/Stroke/Monochrome/Frame Style options. Undocumented items are clean-room choices: numeric defaults for tape noise (60), distortion (0), offsets (green 0, blue 50), blur ranges, stroke color (dark blue hex #1a2a6c), wrinkle on by default with 8% size, Tape Noise range 0..200, no Tape Noise Type default claim, and the exact geometric/noise formulas.
- Approximations: single clip is sampled per pixel (Wipe/Cut edges are hard, normally hidden by the optional stroke); luminance/chroma blur are folded into per-channel horizontal 3-tap blurs instead of selectively blurring only bright areas; Degauss is an additive rainbow ring pattern; 4:3 bars are opaque black.
- Fuel: up to 9 RGB taps (3 per channel when blurred; 3 taps total when unblurred) + 1 alpha tap + hashes per pixel. Heavy blur presets at HD frames approach the default fuel budget; lowering blur or using 540p stays cheaper.
