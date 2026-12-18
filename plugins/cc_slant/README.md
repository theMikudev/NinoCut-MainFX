# CC Slant

NinoCut MainFX effect `com.themikudev.mainfx.cc_slant` (After Effects 27.0.1 Distort, Cycore CC Slant, catalog `fx-native-cc-slant`).

CC Slant tilts a layer horizontally around a baseline (Floor) with independent vertical Height and an optional flat matte color (Set Color). The output keeps the source frame size (`rgba8`, premultiplied RGBA in and out).

## Formula (explicit NinoCut definition)

Let `W = width`, `H = height`, `f = Floor.y * (H - 1)` (pixel baseline; only Floor.y is used), `k = Height / 100`, and `theta = radians(Slant * 0.9)`. A Slant of 100 is a 90-degree tilt (vertical edge), and values beyond +/-100 continue past vertical; this matches the documented flip beyond +/-100 with Stretching off.

For each output pixel `(x, y)`, with `dY = y - f`:

- **Stretching off (default):** the layer's vertical axis rotates by theta without stretching (height scales by cos theta). Source coordinates are
  - `sy = f + dY / (k * cos(theta))`
  - `sx = x - dY * tan(theta)`
- **Stretching on:** the layer keeps full vertical extent and is sheared along the slant:
  - `sy = f + dY / k`
  - `sx = x - dY * tan(theta)`

Equivalently the forward map is `px = sx + (sy - f) * k * s * tan(theta)` and `py = f + (sy - f) * k * s`, where `s = cos(theta)` when Stretching is off and `s = 1` when on.

The source is sampled bilinearly with clamped edges when `0 <= sx <= W - 1` and `0 <= sy <= H - 1` (checked with a 0.0005 px tolerance and clamped to the layer before sampling so boundary rows/columns are not lost to f32 rounding); otherwise the output pixel is transparent `(0, 0, 0, 0)`. Premultiplied RGB and alpha are warped together.

**Set Color:** when on, the warped alpha is kept and RGB is replaced by `Color * alpha` (so the stored premultiplied result represents a flat matte of the chosen color with the warped alpha). **Color** is ignored when Set Color is off.

## Defaults and NinoCut choices

Adobe does not publish numeric defaults for CC Slant controls. NinoCut defaults: Slant 0, Stretching off, Height 100%, Floor [0.5, 1.0] (bottom center baseline; AE uses layer pixel coordinates), Set Color off, Color `#000000`. Slant range is -400..400, Height -400..400, Floor is normalized 0..1 (only Y is used).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| slant | float | 0 | -400..400 | Horizontal slant amount. Positive values lean right, negative lean left. Slant 100 is a 90-degree tilt; values beyond +/-100 continue past vertical and flip around Floor when Stretching is off. |
| stretching | bool | false | bool | When on, the layer is allowed to stretch along the slant and keeps its full vertical extent. When off (default), layer height is scaled by cos(theta) to avoid stretching, which flips the layer as Slant passes +/-100. |
| height | float | 100 | -400..400 (percent) | Vertical scale of the slanted layer in percent. 0 collapses it, 100 keeps the original height, negative values mirror vertically; -100 is the mirrored equivalent of 100. |
| floor | vec2 | [0.5,1] | normalized vec2 (0..1 = layer) | Baseline pivot of the slant in normalized layer coordinates (0..1); only Y is used. Default [0.5, 1.0] is the bottom edge. |
| set_color | bool | false | bool | When on, replaces the warped layer RGB with Color while leaving the warped alpha channel untouched (stored premultiplied as Color * alpha). |
| color | color | "#000000" | color | Flat matte color used when Set Color is on. |

## Limits and edge cases

- Singular tilts: when `|cos(theta)| < 0.0005` (Slant near +/-100, +/-300) or the effective vertical divisor `|k * cos(theta)|` / `|k|` is below 0.0001 (Slant near the singular tilt or Height near 0), output is transparent because the layer has collapsed to a line or inverted beyond the frame.
- The output frame never changes size; content mapped outside the source bounds is clipped to transparency (AE applies the effect inside the layer bounds as well). With the default bottom Floor, Slant beyond +/-100 rotates the layer below (or above) the layer bounds so only the part crossing the floor line stays visible; move Floor toward the center to see the flip inside the frame.
- No anti-aliasing beyond bilinear sampling; one bilinear source lookup per pixel (closed form, no loops).

## Presets

- **identity**: No slant, full height, original colors.
- **lean_right**: Moderate clockwise lean anchored at the bottom.
- **lean_left**: Moderate counterclockwise lean anchored at the bottom.
- **stretched**: Stretching enabled so the layer keeps full height while leaning.
- **flipped**: Slant past 100 with a center floor: layer rotates through vertical and flips around the middle of the frame.
- **matte_shadow**: Slanted solid black matte with the original warped alpha, useful as a shadow.
