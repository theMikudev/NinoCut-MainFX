---
name: mainfx-exposure
description: mainfx-exposure usage notes for the NinoCut MainFX suite.
---

# Exposure

Use `com.themikudev.mainfx.exposure` for camera-style exposure in stops. Master group `master_exposure` (-10..10 stops), `master_offset` (-1..1), `master_gamma` (0.1..4); individual `red_`, `green_`, `blue_` controls add to/multiply the master values. `bypass_linear_light` skips sRGB<->linear conversion. Defaults are neutral.
