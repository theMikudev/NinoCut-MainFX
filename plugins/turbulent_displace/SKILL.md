---
name: mainfx-turbulent-displace
description: mainfx-turbulent-displace usage notes for the NinoCut MainFX suite.
---

# Turbulent Displace

Use `com.themikudev.mainfx.turbulent_displace` for procedural fractal-noise distortion (no map input). Controls: `displacement` (Turbulent, Bulge, Twist, Turbulent/Bulge/Twist Smoother, Vertical Displacement, Horizontal Displacement, Cross Displacement), `amount` px, `size` px, `offset_turbulence` vec2 px, `complexity` 1..3 octaves (capped at 3), `evolution` revolutions (circular drift, animatable), `cycle_evolution` + `cycle` for seamless loops, `random_seed`, `pinning` (None/All Edges/Center/Left/Right/Top/Bottom Edge), `resize_layer` (edge-clamp vs transparent outside). Sampling is bilinear clamped at (x + dx*att, y + dy*att). Presets: classic_turbulent, water_flow, funhouse_bulge, smooth_bulge, twist_swirl, flag_vertical, horizontal_wave, cross_ripple.
