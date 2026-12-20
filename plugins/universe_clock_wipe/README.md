# Clock Wipe (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_clock_wipe`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Clock Wipe** (catalog `fx-rg-universe-clock-wipe`; vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_clock-wipe.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in `research/parts/redgiant_u06.md`; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B.

## Behavior

- **Mix (0..100%, default 0):** animatable transition progress. `Mix <= 0` is an exact passthrough of the source (early-out); `Mix >= 100` is an exact passthrough of `to` (early-out). In between, the wipe emerges from the Start Angle line as clock hands sweeping around the frame center.
- **Clock angle:** `angle = mod(atan2(x - cx, -(y - cy)), 2*pi)`, i.e. 0 at 12 o'clock and increasing clockwise (90 = 3 o'clock, 180 = 6 o'clock, 270 = 9 o'clock). **Start Angle** (default 90 degrees, documented) is subtracted; the angular distance in the sweep direction is `da = mod(dir * (angle - start), 2*pi)` with `dir = +1` clockwise and `-1` for **Counter Clockwise**. A pixel is revealed when `da <= Mix * 2*pi`. The pivot pixel at the exact center (radius < 0.75 px) is revealed for any `Mix > 0`.
- **Edge Softness (0..100%, default 0):** angular feather half-width = `softness/100 * 0.25 * 2*pi` radians (up to 45 degrees alongside each hand at 100%). The edge is measured in arc pixels (`delta_angle * max(radius, 0.75)`) with a symmetric smoothstep, giving a 1-px anti-aliased radial edge at 0. Documented example values are 0 and 40.
- **Mirror (default off) + Mirror Type:** evaluates the same wipe at a second angle `a2` and takes the maximum mask. **Vertical** uses `a2 = mod(pi - a, 2*pi)` (duplicate mirrored across the vertical center axis); **Flipped** uses `a2 = mod(a + pi, 2*pi)` (duplicate rotated 180 degrees about the center). The second wipe is an exact mirror/rotation of the first, so its perceived sweep direction reflects accordingly.
- **Animation (default Linear):** eases Mix internally before computing the sweep: Linear `t`, Ease In `t^2`, Ease Out `1-(1-t)^2`, Ease In Out `t^2(3-2t)`. Easing never changes the Mix 0 / Mix 100 early-outs.
- **Output:** premultiplied RGBA8 at source dimensions, clamped 0..1.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Transition | Transition progress; keyframe 0..100. |
| animation | enum | Linear | Linear, Ease In, Ease Out, Ease In Out | Transition | Internal sweep easing. |
| start_angle | float | 90 | -360..360 degrees | Wipe | Clock angle where the wipe emerges (0 = 12 o'clock, clockwise). |
| edge_softness | float | 0 | 0..100 % | Wipe | Angular feathering of the radial edges. |
| mirror | bool | false | bool | Wipe | Enable the opposing duplicate wipe. |
| mirror_type | enum | Vertical | Vertical, Flipped | Wipe | Vertical axis mirror or 180-degree rotated duplicate. |
| counter_clockwise | bool | false | bool | Wipe | Sweep counter-clockwise. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip B revealed by the clock sweep (`--effect-input to=<image>`). |

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| quarter_clockwise | Quarter-turn clockwise sweep from 3 o'clock. | mix=25, start_angle=90, edge_softness=0 |
| half_soft_vertical | Soft half-turn with vertical-axis mirror. | mix=50, start_angle=90, edge_softness=40, mirror=true, mirror_type="Vertical" |
| flipped_ccw_soft | Eased counter-clockwise sweep from 12 o'clock with flipped duplicate. | mix=60, animation="Ease In Out", start_angle=0, edge_softness=25, mirror=true, mirror_type="Flipped", counter_clockwise=true |
| ease_out_sweep | Ease-Out sweep from 6 o'clock. | mix=35, animation="Ease Out", start_angle=180, edge_softness=5 |
| full | Fully on the incoming image. | mix=100 |

## Defaults, clean-room approximations and fuel

The vendor page documents only the qualitative sweep, examples for Start Angle (default 90 degrees) and Edge Softness (0 and 40), the Mirror / Mirror Type / Counter Clockwise controls, and an unspecified "Animation" preset list. Clean-room choices made here:

- Defaults: Mix 0, Animation Linear, Start Angle 90, Edge Softness 0, Mirror off, Mirror Type Vertical, Counter Clockwise off. The four-value Animation list (Linear, Ease In, Ease Out, Ease In Out) is a clean-room substitution for the unpublished timing presets; it eases Mix itself.
- Ranges: Start Angle -360..360 degrees, Edge Softness 0..100% mapped to an angular feather half-width of up to 45 degrees.
- Mirror Vertical is modeled as a reflection across the vertical center axis of the frame; Mirror Type Flipped as a 180-degree rotation about the frame center. The vendor's exact duplicate-wipe construction is unpublished.
- The clock hands are treated as infinite radial lines through the center (no outer radius cutoff), matching a wedge that grows until the full frame is covered.
- **Fuel:** single closed-form shader, no loops, passes, buffers or extra taps beyond sampling `to`. 1 bilinear tap of `to` per pixel in the transition region and 1 nearest tap at the Mix 100 early-out; Mix 0 reads nothing extra. Constant fuel independent of parameter values.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.universe_clock_wipe `
  --effect-input to=./shot_b.png --effect-preset half_soft_vertical `
  --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' `
  --session-id <ID> --json
```
