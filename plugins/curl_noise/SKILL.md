---
name: mainfx-curl-noise
description: mainfx-curl-noise usage notes for the NinoCut MainFX suite.
---

# Curl Noise

Use `com.themikudev.mainfx.curl_noise` for fluid curl-noise flow patterns. `input_noise` = Internal / This Layer / Other Layer (Other Layer needs `--effect-input other_layer=<image>`). Internal controls: `input_speed`, `direction`, `evolution` (degrees; animate 0->360 with speeds 0 to loop), `turbulence_speed` (default 10), `noise_speed`, `swirl`, `density`, `smoothness`, `vertical_bias` (0 horizontal, 100 vertical). Layer modes: `mirror_at_edge` (This Layer), `source_mapping` Fill/Center (Other Layer), `input_softness`. Flow Options: `sample_count` (3..24 documented, capped 8), `sample_radius` (0..200; step = radius*0.25 px), `flow_softness`, `edge_definition`, `flow_falloff`. Output: `view` (Input Noise / Curl Generation / Final Render), `contrast`, `brightness`, `clip_hdr_results`, `channel` (RGB/Red/Green/Blue/Alpha). Presets: internal_smoke, internal_swirl_loop, internal_ink, this_layer_flow, mirrored_layer_tiles, other_layer_wisps, other_layer_centered, vertical_flow, view_input_noise, view_curl_generation, alpha_flow_matte.
