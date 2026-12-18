---
name: mainfx-cc-jaws
description: mainfx-cc-jaws usage notes for the NinoCut MainFX suite.
---

# CC Jaws

Use `com.themikudev.mainfx.cc_jaws` as a two-input transition: source is the outgoing image and required input `to` is the incoming image (`--effect-input to=shot2.png`). Animate `completion` 0..100 to sweep a tooth-shaped edge; 0 is pure source, 100 is pure to. Controls: `center` (normalized pivot/origin, default [0.5,0.5]), `direction` (degrees, cut-line rotation and travel direction; 0 = left-to-right vertical edge, 90 = top-to-bottom), `height` and `width` (tooth height/period in pixels), `shape` (Spikes, Robo Jaw, Block, Waves), `reverse_transition` (opposite travel). Presets: spikes_quarter, robo_half, block_three_quarter, waves_half, spikes_reverse, off_center_origin, full. Use ease keyframes on completion over 12-30 frames for a snappy bite cut.
