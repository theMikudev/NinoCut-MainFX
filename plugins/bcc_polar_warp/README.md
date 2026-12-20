# BCC+ Polar Warp

Clean-room NinoCut remake of the documented **BCC+ Polar Warp** effect (Boris FX Continuum 2027, category BCC Warp). The vendor page describes an auto-animating filter that warps and wraps the source into a circular shape like a flattened sphere, with Angle Rotation/Repeats/Speed, Center X/Y, Stretch X/Y, Inner/Outer Radius, Radius Offset/Speed, Wrap X/Y, a Filter menu, Swirling Angle/Radius and Output/Matte views. All numeric formulas, ranges and defaults are clean-room choices of this plugin; the research notes list controls only (no defaults or formulas).

## Behavior

For each output pixel `(x, y)`:

1. **Center and stretch**: `cx = center.x * width`, `cy = center.y * height`; `dx = (x - cx) / (Stretch X / 100)`, `dy = (y - cy) / (Stretch Y / 100)`.
2. **Polar coordinates**: `r = hypot(dx, dy)`, `rn = r / half` with `half = 0.5 * min(width, height)`; `theta = atan2(dy, dx)`.
3. **Angle rotation and swirl**: `rot = radians(Angle Rotation + Angle Speed * time)`; `sw = smoothstep(0, Swirling Radius / 100, rn)`; `thetaEff = theta - rot + radians(Swirling Angle) * sw`.
4. **Angular coordinate**: `u = thetaEff / (2*pi) * Angle Repeats + 0.5`.
5. **Radial coordinate**: `ri = Inner Radius / 100`, `ro = 1 + Outer Radius / 100`, `off = Radius Offset / 100 + Radius Offset Speed * time`, `v = (rn - off - ri) / (ro - ri)`.
6. **Wrap X / Wrap Y** (source horizontal / vertical axes): `No` marks the pixel out of bounds when u or v is outside 0..1; `Tile` applies `fract`; `Reflect` applies the mirror period 2 (`1 - |mod(t, 2) - 1|`).
7. **Views**: `Output` samples the source at `(u * (width - 1), v * (height - 1))`. Pixels flagged out of bounds by Wrap `No` return transparent black (0,0,0,0). `Matte` returns an opaque grayscale coverage matte (white = inside, black = out of bounds) without sampling.
8. **Sampling**: exactly **one nearest-neighbour lookup** (`filter = 0`, clamp wrap `0`) per visible pixel.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte | Effect controls | Output = final warped image; Matte = clean-room coverage matte (white where the wrapped coordinates fall inside the source, black where Wrap 'No' would return transparent, opaque alpha). |
| angle_rotation | float | 0 | -360..360 (degrees) | Effect controls | Rotation of the polar image in degrees; added to Angle Speed x time and subtracted from the sampling angle so positive values rotate the warped content clockwise. |
| angle_repeats | float | 1 | 0..16 (x) | Effect controls | Number of copies of the image wrapped around the full circle (angular coordinate multiplied by this value before Wrap X). 0 collapses the angular coordinate to 0.5. |
| angle_speed | float | 0 | -360..360 (deg/s) | Effect controls | Auto-animation rate added to Angle Rotation in degrees per second (presets use values such as 45). |
| center | vec2 | [0.5,0.5] | normalized / noise units | Effect controls | Warp center in normalized layer coordinates; pixel center = (center.x * width, center.y * height). |
| stretch_x | float | 100 | 10..400 (percent) | Effect controls | Scales the output sampling horizontally: x offsets from Center are divided by Stretch X / 100, so values above 100 widen the warp along X. |
| stretch_y | float | 100 | 10..400 (percent) | Effect controls | Scales the output sampling vertically: y offsets from Center are divided by Stretch Y / 100. |
| inner_radius | float | 0 | -100..300 (percent) | Effect controls | Inner radial boundary of the warp in percent of half the short side (ri = value / 100, so 100 = half short side). Positive values push the inner edge outward (repeated center); negative values pull the mapping into the center. |
| outer_radius | float | 0 | -95..300 (percent) | Effect controls | Outer radial boundary relative to half the short side (ro = 1 + value / 100). Positive values push the image beyond the short-side radius where the frame clips it; negative values repeat the image inward. |
| radius_offset | float | 0 | -400..400 (percent) | Effect controls | Shifts the radial sample coordinate (v = (r/half - offset - ri) / (ro - ri)); positive values push source pixels outward, negative values drain them toward the center. |
| radius_offset_speed | float | 0 | -10..10 (x/s) | Effect controls | Auto-animation rate added to Radius Offset (in normalized units per second); negative drains inward, positive pushes outward. |
| wrap_x | enum | "Tile" | No, Tile, Reflect | Effect controls | Angular (source X) wrap rule: No = outside 0..1 becomes transparent; Tile = fract(u); Reflect = mirror period 2 (1 - /mod(u, 2) - 1/). |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Effect controls | Radial (source Y) wrap rule: No = outside 0..1 becomes transparent; Tile = fract(v); Reflect = mirror period 2. Default Reflect keeps frame corners opaque. |
| swirling_angle | float | 0 | -720..720 (degrees) | Effect controls | Rotates the image around the frame edge: adds radians(Swirling Angle) * smoothstep(0, Swirling Radius, r / half) to the sampling angle, so swirl grows with distance from Center. |
| swirling_radius | float | 100 | 1..400 (percent) | Effect controls | Radius (percent of half the short side) over which the swirl ramps up to its full Swirling Angle. |

## Output and alpha notes

- Output: `"formats": ["rgba8"], "dimensions": "same"`. Single pass, no extra inputs, no state.
- Premultiplied RGBA8 in/out; source lookups return premultiplied channels directly. Transparent early-out returns premultiplied (0,0,0,0). Matte view always writes alpha 1.

## Caps, approximations and fuel

- **Omitted vendor controls**: the Filter menu (Bilinear/Triangle/Quadratic/Cubic/Catmull-rom/Gaussian/Mitchell/Sinc) is replaced by a single fixed nearest-neighbour lookup (`filter = 0`); GPU Rendering is host-side and not modelled; Preserve Alpha / Mocha / Pixel Chooser shared controls are not part of this clean-room build.
- **Clean-room definitions**: polar mapping, repeat/rotation sign conventions, inner/outer radius percent units, `Wrap` formulas, swirl ramp (`smoothstep(0, radius, rn)`) and the Matte view (coverage matte) are clean-room interpretations of the documented control descriptions.
- **Clamps**: Stretch X/Y >= 1%, Swirling Radius >= 0.01%, radial span guarded against zero, coordinates clamped at sampling.
- **Fuel**: pixels resolved by Wrap `No` to the outside cost **0 lookups**; visible pixels cost **1 nearest RGBA lookup** plus closed-form trig (`atan2`, `hypot`, `sin/cos`, `smoothstep`). No loops, no extra taps, 1920x1080 stays well inside the NinoCut 1.8.0 per-pixel budget (base 200M + 1024 fuel/pixel, cap 2B).

## Presets

- `classic_polar`: Default polar wrap: one repeat, reflected radial rim, opaque corners.
- `twin_wrap`: Two angular copies with tile/tile wrapping and a 60 degree outer swirl.
- `spin`: Auto-spinning polar warp (45 degrees per second, wrapped both axes).
- `drain`: Positive inner radius and radius offset drain the image toward the center with tiled repetition.
- `swirl_ring`: 180 degree edge swirl over 80% radius with horizontally widened sampling.
- `matte_preview`: Diagnostic coverage matte with Wrap Y set to No so unwrapped corners read black.
