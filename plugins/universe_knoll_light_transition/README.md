# Knoll Light Transition (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_knoll_light_transition`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Knoll Light Transition** (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_knoll-light-transition.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B (supply with `--effect-input to=shot2.png`).

## Behavior

Moves from source A to the incoming input 'to' under an animated lens flare that travels along a Path Angle trajectory or a manual Start/End path. The underlying transition is a Linear Wipe (rotated by Path Angle, feathered by Wipe Feather) or a straight Dissolve. A single-pass procedural flare (bright core, bloom, halo ring, aperture streak, starburst spikes, ghost discs) follows the path, scaled by interpolated Scale Min/Max, brightened by Brightness Min/Max and Brightness Ramp, colour-graded by Saturation and Color and composited with Blend Mode. Wireframe Preview draws the path and markers. Mix 0 and Mix 100 are exact passthroughs.

- **Progress early-outs:** `mix <= 0` returns the exact source pixels; `mix >= 100` returns the exact `to` input (both are direct nearest-copy branches). Intermediate values run the transition.

- **Underlying transition:** **Transition** `Dissolve` mixes A->B linearly by progress. `Linear Wipe` projects pixel coordinates onto **Path Angle** `dir=(cos a, sin a)`, normalizes the projection to 0..1 across the frame corners and reveals `to` where `coord <= progress`, with a smoothstep half-width `max(Wipe Feather/100 * 0.25 * span, 0.5 px)`. At feather 0 the boundary is a crisp anti-aliased edge.
- **Flare path:** without **Manual In/Out Points**, the flare travels linearly from normalized `(0.5 - 0.45*dir)` to `(0.5 + 0.45*dir)` (Path Angle 0 = left to right; -35 = down-right diagonal). With **Manual In/Out Points** on, normalized **Start Point** and **End Point** (0..1) supply the trajectory.
- **Scale and brightness:** **Scale** = `mix(Scale Min, Scale Max, progress)` in 0..5. **Brightness** = `mix(Brightness Min, Brightness Max, progress)`; the rendered amount is `(brightness/100) * sin(pi*progress) * (1 - Brightness Ramp/100) * 2.2`. Brightness 0 (or Scale 0) skips the flare entirely; the ramp makes values closer to 100% dimmer as documented.
- **Lens style and colour:** Lens Style sets a clean-room palette, spike count, ghost weight, ring weight and core weight: Botany Bay (cool blue, 6 spikes), Quantum5 (blue, 8), Atria (warm, 5), Cinematic Warm (6), Natural Sun (12, fewer ghosts), Sci-Fi Blue (strong ring, 6). Chromatic **Color** overrides the style palette in proportion to its chroma; neutral white/gray/black adds no tint and never darkens. **Saturation** scales chroma around Rec.709 luma.
- **Procedural flare:** local radius `F = 0.07 * hypot(width, height) * Scale`. Elements: bright core `exp(-3*(d/F)^2)`, broad bloom `0.55*exp(-0.95*d/F)`, halo ring at `1.35F` with width `0.18F*PathWidthFactor`, aperture streak along Path Angle (spread and length scaled by **Path Width** 0.25..2.0x), starburst `|cos(theta*spikes/2 + angle/2 + progress*2)|^14` with radial falloff, and two soft ghost discs at 1.2x and 1.7x the vector from flare to frame center. Core/bloom mix 55% toward white; ring/streak/stars and ghosts use the tinted colour.
- **Blend Mode:** **Blend Mode** (Normal, Screen, Add, Lighten, Overlay, Hard Light, Soft Light, Difference) blends the flare over the straight base colour and premultiplies by base alpha, with flare alpha = max flare channel. **Wireframe Preview** overlays an amber path segment plus start, end and current-flare circle markers (preview only).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Getting Started | Transition progress from the outgoing source (0%) to the incoming input 'to' (100%). Keyframe Mix 0..100; 0 and 100 are exact passthroughs. |
| lens_style | enum | "Botany Bay" | Botany Bay, Quantum5, Atria, Cinematic Warm, Natural Sun, Sci-Fi Blue | Modify the Transition | Lens flare archetype (colour palette, spike count, halo/ghost weights). The vendor offers 31 unique presets including Botany Bay, Quantum5 and Atria; that full list is unpublished, so these six clean-room flare styles approximate documented examples. |
| scale_min | float | 1 | 0..5 | Modify the Transition | Minimum overall flare element scale (documented default 1, slider range 0..5). Scale is linearly interpolated from Scale Min at Mix 0 to Scale Max at Mix 100 without changing flare position. |
| scale_max | float | 1 | 0..5 | Modify the Transition | Maximum overall flare element scale (documented default 1, slider range 0..5). Higher values enlarge flare elements like zooming a lens. |
| brightness_min | float | 0 | 0..200 | Modify the Transition | Minimum flare brightness (linearly interpolated toward Brightness Max as Mix rises). A brightness of 0 is the documented special case that does not render. |
| brightness_max | float | 100 | 0..200 | Modify the Transition | Maximum flare brightness. Clean-room controls push the flare centre toward white and bloom as brightness increases; 0 does not render. |
| brightness_ramp | float | 35 | 0..100 % | Modify the Transition | Shapes how much of the brightness range renders over the transition: gain = (1 - Ramp/100) * 2.2. Closer to 100% gives less brightness; keyframe lower values near the brightest point (research example keyframes 100% entry, 25% midpoint, 50% exit). |
| saturation | float | 100 | 0..300 % | Modify the Transition | Colour intensity of the glow interior: 100 is neutral, lower values desaturate the flare, higher values intensify it. |
| color | color | "#ffffff" | color | Modify the Transition | Light source colour; affects hue/saturation only. Neutral colours (white/gray/black) do not darken the flare and leave the lens style palette in charge; chromatic colours override the style palette in proportion to their chroma. |
| path_angle | float | 0 | -360..360 degrees | Path and Wipe | Angle of the transition path and linear wipe in degrees (Left to Right preset uses 0, research also shows -35). |
| path_width | float | 50 | 0..100 | Path and Wipe | Approximates aperture weight: widens the flare streak and ring along the transition edge (clean-room spread factor 0.25..2.0x from Path Width 0..100). |
| wipe_feather | float | 10 | 0..100 % | Path and Wipe | Feathering of the Linear Wipe boundary: 0% = crisp anti-aliased edge, 100% = soft feathery edge (half-width = Wipe Feather/100 * 0.25 of the wipe span, minimum 1 px). Ignored by Dissolve. |
| transition | enum | "Linear Wipe" | Linear Wipe, Dissolve | Path and Wipe | Type of transition under the flare: Linear Wipe along Path Angle with Wipe Feather, or a straight Dissolve. |
| manual_path | bool | false | bool | Manual Path | Overrides the automatic lens-preset path with the explicit Start Point and End Point positions. |
| start_point | vec2 | [0.1,0.5] | [x, y] 0..1 | Manual Path | Manual flare path start in normalized frame coordinates [x, y] (0..1); used when Manual In/Out Points is on. |
| end_point | vec2 | [0.9,0.5] | [x, y] 0..1 | Manual Path | Manual flare path end in normalized frame coordinates [x, y] (0..1); used when Manual In/Out Points is on. |
| blend_mode | enum | "Screen" | Normal, Screen, Add, Lighten, Overlay, Hard Light, Soft Light, Difference | Modify the Transition | Blend mode used to composite the lens flare and preview wireframe over the transitioning footage (vendor list not documented; eight common modes as clean-room choices). |
| wireframe_preview | bool | false | bool | Preview | When on, overlays a yellow wireframe of the flare path with start, end and current flare markers while 0 < Mix < 100. Preview aid only; leave off for final renders. |

## Inputs and output

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming footage (clip B) revealed under the flare; supply with --effect-input to=<image>. |

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| botany_bay | Botany Bay-style cool blue lens flare travelling left to right over a lightly feathered Linear Wipe, Screen blended. | lens_style="Botany Bay", scale_min=0.6, scale_max=1.4, brightness_min=0, brightness_max=160, brightness_ramp=25, saturation=120, color="#cfe6ff" |
| quantum5_left_to_right | Quantum5-style Add-blended flare along the documented Left to Right path (Path Angle 0, unfeathered wipe). | lens_style="Quantum5", scale_min=0.8, scale_max=1.8, brightness_min=0, brightness_max=140, brightness_ramp=25, saturation=160, color="#8fb8ff" |
| atria_dissolve | Atria-style warm flare over a straight Dissolve. | lens_style="Atria", scale_min=1, scale_max=1.6, brightness_min=0, brightness_max=120, brightness_ramp=35, saturation=110, color="#ffd9a0" |
| diagonal_feather | Cinematic Warm flare on a -35 degree diagonal Linear Wipe with 35% Wipe Feather. | lens_style="Cinematic Warm", scale_min=0.7, scale_max=1.3, brightness_min=0, brightness_max=150, brightness_ramp=40, saturation=125, color="#ffcf8a" |
| manual_path_natural | Natural Sun flare on a manual diagonal path from [0.1,0.2] to [0.9,0.8] over a Dissolve, Lighten blended. | lens_style="Natural Sun", scale_min=0.6, scale_max=1.5, brightness_min=0, brightness_max=130, brightness_ramp=30, saturation=100, color="#fff0c0" |
| wireframe_guide | Sci-Fi Blue flare with the Wireframe Preview overlay enabled to inspect the automatic path and markers. | lens_style="Sci-Fi Blue", scale_min=0.8, scale_max=1.6, brightness_min=0, brightness_max=120, brightness_ramp=25, saturation=150, color="#7fd4ff" |
| full | Fully on the incoming image (Mix 100%). | lens_style="Botany Bay", scale_min=1, scale_max=1, brightness_min=0, brightness_max=100, brightness_ramp=35, saturation=100, color="#ffffff" |

## Clean-room approximations and fuel

- **Fuel:** single shader pass, no loops, passes, buffers, camera taps or sample kernels. It performs 4 nearest reads of `to` (RGBA) plus one implicit source read, one `sin`, two `hypot`/`atan2` groups, a handful of `exp`/`pow`/smoothstep calls and optional wireframe segment math. Endpoints cost one nearest copy; Scale 0 or brightness 0 skips the flare math.

## Build and usage

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_knoll_light_transition' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_knoll_light_transition' --out 'D:\fx\ninocut-fx-test\wave20\universe_knoll_light_transition\plugin.wasm' --no-package --json
ninocut render start project.json --output out.mp4 --frames 0:60 --effect-plugin com.themikudev.mainfx.universe_knoll_light_transition --effect-input to=./shot_b.png --effect-preset botany_bay --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' --session-id <ID> --json
```

License MIT.
