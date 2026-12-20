# Color Mosaic Transition (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_color_mosaic_transition`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Color Mosaic Transition** (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_color-mosaic.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B (supply with `--effect-input to=shot2.png`).

## Behavior

Moves from source A to the incoming input 'to' through an animated mosaic of coloured tiles. Each cell has a hashed reveal threshold, so cells flip from A to B as Mix goes 0..100 while the colour mosaic (three-colour shadow/midtone/highlight ramp, animated per cell and scrolling under Scale, Aspect and Skew) blends over the footage via Color Mix and one of eight blend modes. White tile edges (Edge Mix) and a soft halo (Glow Mix, Glow Radius) shape the look. Mix 0 is exact source and Mix 100 exact 'to'.

- **Progress early-outs:** `mix <= 0` returns the exact source pixels; `mix >= 100` returns the exact `to` input (both are direct nearest-copy branches). Intermediate values run the transition.

- **Palette:** **Color Map** `Custom` uses the Highlights/Midtones/Shadows colour parameters directly. `Chlorophyll`, `Sultry` and `Happy` override them with clean-room palettes (Chlorophyll: #e8ffb0/#55c94a/#0b3d2e; Sultry: #ffd7a8/#e0476f/#3b0a3f; Happy: #fff27a/#ff8a3d/#3a4fd6). A cell's animated value (0..1) is mapped shadows -> midtones -> highlights.
- **Mosaic grid:** cell height = `max(8, 64 * Scale/100)` px, cell width = `cellHeight * Aspect`. Horizontal/Vertical Scroll add `scroll * 0.6 * time` px. Skew shears columns by `Skew * 2 * (y/height - 0.5)` cells. Each cell gets three deterministic hashes from `Seed`: reveal order, colour weighting/phase and evolution phase.
- **Wipe:** each cell reveals `to` over a soft threshold: `reveal = clamp((progress - 0.82*h1) / 0.18, 0, 1)`. Since `h1` lies in [0,1), all cells have finished revealing at Mix 100.
- **Colour overlay:** cell value uses a time-varying sine phase `time * Evolution Speed * 0.04` plus a diagonal intra-cell gradient, mapped through the palette. The overlay weight is `Color Mix/100 * pow(sin(pi*progress), 0.75)`, so the mosaic peaks mid-transition and fades out before Mix 100. Colour is blended over the premultiplied base in straight colour using **Blend Mode**: Normal, Hard Light, Screen, Overlay, Multiply, Add, Soft Light, Difference.
- **Edges and glow:** pixel distance to the nearest (approximate, unsheared) cell border drives a white edge band of width `1.2*Glow Radius + 0.6` px scaled by **Edge Mix**, and a diffuse halo `exp(-edgeDist / (Glow Radius * cell * 0.2)) / (1 + 0.35*Glow Radius)` mixed toward white by **Glow Mix** times the envelope.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Getting Started | Transition progress from the outgoing source (0%) to the incoming input 'to' (100%). Keyframe Mix 0..100; 0 and 100 are exact passthroughs. |
| color_map | enum | "Custom" | Custom, Chlorophyll, Sultry, Happy | Mosaic Color | Named colour map that overrides Highlights/Midtones/Shadows. Custom uses the three colour parameters directly. Chlorophyll, Sultry and Happy are the three documented example palettes, with clean-room colour values. |
| highlights | color | "#fff27a" | color | Mosaic Color | Brightest colour of the mosaic colour ramp (used when Color Map is Custom). |
| midtones | color | "#ff8a3d" | color | Mosaic Color | Midrange colour of the mosaic colour ramp (used when Color Map is Custom). |
| shadows | color | "#2a1b5e" | color | Mosaic Color | Darkest colour of the mosaic colour ramp (used when Color Map is Custom). |
| color_mix | float | 100 | 0..100 % | Mosaic Color | How much the colourised mosaic blends over the footage (default 100, research also compares 10). Weight = Color Mix/100 * sin(pi*progress). 0 disables the mosaic overlay. |
| evolution_speed | float | 100 | 0..300 | Mosaic Color | How fast cell colours change during the transition (periodic phase = time * Evolution Speed * 0.04; research compares 25 and 250). |
| horizontal_scroll | float | 0 | -100..100 | Mosaic Pattern | Scrolls the mosaic pattern horizontally at Horizontal Scroll * 0.6 px/s (research example 30). |
| vertical_scroll | float | 0 | -100..100 | Mosaic Pattern | Scrolls the mosaic pattern vertically at Vertical Scroll * 0.6 px/s. |
| scale | float | 75 | 10..200 % | Mosaic Pattern | Zooms the mosaic pattern: cell height = max(8, 64 * Scale/100) px before Size-independent transforms (research compares 75 and 45). |
| aspect | float | 1 | 0.1..4 | Mosaic Pattern | Width-to-height ratio of the mosaic cells: lower values give thinner, more vertical shapes, higher values give broad shapes. |
| skew | float | 0 | -1..1 | Mosaic Pattern | Skews mosaic columns left/right (negative = left, positive = right; research shows -0.30). |
| glow_mix | float | 25 | 0..100 % | Mosaic Look | How much soft glow/halation overlays the mosaic edges and highlights onto the footage (research compares 10 and 95). |
| glow_radius | float | 1.25 | 0.05..4 | Mosaic Look | Glow diffuseness and edge influence: larger values spread the halo wider and weaker (research mentions 1.50). |
| edge_mix | float | 15 | 0..100 % | Mosaic Look | Visibility of white mosaic tile edges: 0 hides them, 100 makes them very visible (research illustrates 0..100). |
| blend_mode | enum | "Hard Light" | Normal, Hard Light, Screen, Overlay, Multiply, Add, Soft Light, Difference | Mosaic Look | Blending mode used to composite mosaic colours over the transitioning footage (Slanted preset uses Hard Light). |
| seed | int | 7 | 0..99999 | Mosaic Pattern | Seed for the hash equations that generate cell timing, palette values and evolution phases. |

## Inputs and output

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming footage (clip B) revealed by the mosaic wipe; supply with --effect-input to=<image>. |

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| slanted | Slanted mosaic preset: skew -0.30, Scale 75, Hard Light, pink/purple palette, Glow Radius 1.50. | color_map="Custom", highlights="#ffd6e8", midtones="#ff4f9a", shadows="#29104f", color_mix=100, evolution_speed=80, horizontal_scroll=0, vertical_scroll=0 |
| harlequin_small | Small Harlequin-style Happy palette mosaic: Scale 45, Horizontal Scroll 30, fast Evolution Speed 250, Screen blend. | color_map="Happy", highlights="#fff27a", midtones="#ff8a3d", shadows="#3a4fd6", color_mix=90, evolution_speed=250, horizontal_scroll=30, vertical_scroll=0 |
| chlorophyll_soft | Soft botanical Chlorophyll palette with 75% Color Mix, vertical scroll, narrow cells and Soft Light blending. | color_map="Chlorophyll", highlights="#e8ffb0", midtones="#55c94a", shadows="#0b3d2e", color_mix=75, evolution_speed=60, horizontal_scroll=0, vertical_scroll=10 |
| sultry_pulse | Warm Sultry palette with fast evolution, Overlay blend and a diffuse Glow Mix 95 halo. | color_map="Sultry", highlights="#ffd7a8", midtones="#e0476f", shadows="#3b0a3f", color_mix=90, evolution_speed=180, horizontal_scroll=-20, vertical_scroll=15 |
| happy_pop | Bright Happy palette with fast horizontal scroll, wide cells, Normal blending and very visible white edges. | color_map="Happy", highlights="#fff27a", midtones="#ff8a3d", shadows="#3a4fd6", color_mix=100, evolution_speed=120, horizontal_scroll=45, vertical_scroll=-15 |
| full | Fully on the incoming image (Mix 100%). | color_map="Custom", highlights="#fff27a", midtones="#ff8a3d", shadows="#2a1b5e", color_mix=100, evolution_speed=100, horizontal_scroll=0, vertical_scroll=0 |

## Clean-room approximations and fuel

- **Fuel:** single shader pass, no loops, passes, buffers or extra texture taps beyond the incoming clip. Each pixel performs 4 nearest reads of `to` (RGBA), 3 hash lookups, 2 trig/exp evaluations and a handful of arithmetic; source A arrives through the implicit channels. Endpoints cost one nearest copy.

## Build and usage

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_color_mosaic_transition' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_color_mosaic_transition' --out 'D:\fx\ninocut-fx-test\wave20\universe_color_mosaic_transition\plugin.wasm' --no-package --json
ninocut render start project.json --output out.mp4 --frames 0:60 --effect-plugin com.themikudev.mainfx.universe_color_mosaic_transition --effect-input to=./shot_b.png --effect-preset slanted --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' --session-id <ID> --json
```

License MIT.
