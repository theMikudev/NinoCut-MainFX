---
name: mainfx-iris-wipe
description: mainfx-iris-wipe usage notes for the NinoCut MainFX suite.
---

# Iris Wipe

Use `com.themikudev.mainfx.iris_wipe` for polygonal two-input iris transitions. Required image input `to`; `points` 6..32, `use_inner_radius` + `inner_radius`/`outer_radius` in pixels (0..4000), `center` normalized vec2. Drive the transition by animating `outer_radius` (and `inner_radius`). Presets: small_iris, ring, full.
