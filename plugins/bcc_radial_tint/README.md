# BCC+ Radial Tint

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_radial_tint` (catalog `fx-bcc-bcc-grads-and-tints-bcc-radial-tint`).

Clean-room 1:1 remake from the public Boris FX Continuum 2027 documentation page for BCC+ Radial Tint (BCC Grads and Tints). The public page documents the controls and their modes but not the internal formulas, numeric ranges or defaults; every formula, range and default below is an explicit clean-room choice, not copied source code.

## Behavior and formulas
1. **Radial geometry**: normalized pixel offset from Position (`(width-1)`, `(height-1)` layer mapping) is rotated by Rotation, divided horizontally by Aspect, and normalized by the radial radius `R0 = 0.5 * hypot(width, height) * Size / 100` (half-diagonal reference, so 100% centered reaches the corners at d = 1). `d = r / R0`.
2. **Radial falloff**: `f(d) = 1 - smoothstep(0, 1, d)`: 1 at the gradient center, smoothly falling to 0 at d >= 1.
3. **Quadrant colors**: Color 1..4 map to Top Left, Top Right, Bottom Right and Bottom Left in the rotated/aspect-scaled gradient frame. Angular weights use a smooth bilinear partition of unity of the unit direction `(ux, uy)`: `wxL = (1-ux)/2`, `wxR = (1+ux)/2`, `wyT = (1-uy)/2`, `wyB = (1+uy)/2`; `q1 = wxL*wyT`, `q2 = wxR*wyT`, `q3 = wxR*wyB`, `q4 = wxL*wyB` (sum = 1, no hard quadrant seams). With opacities `o_i = Opacity_i / 100`: `ksum = sum(q_i * o_i)`, gradient color `C = sum(q_i * o_i * Color_i) / ksum`, gradient coverage `ksum`. Gradient matte = `f(d) * ksum`.
4. **Spot mask**: normalized aspect-scaled distance `ds` from Spot Position over half the image diagonal. Inner edge `r_in = Radius - (Falloff/100) * FalloffRadius`, outer edge `r_out = Radius + (1 - Falloff/100) * FalloffRadius` (both as fractions of half-diagonal). `Spot = 1 - smoothstep(r_in, r_out, ds)` (a hard step when the edges coincide); Invert replaces Spot with `1 - Spot`. Default Spot Radius is 150%, which covers the whole frame (no masking).
5. **Coverage**: `cov = gradient_matte * Spot`. With Preserve Highlights enabled, `cov *= 1 - smoothstep(0.75, 1.0, luma(source))` using Rec.709 luma `0.2126 R + 0.7152 G + 0.0722 B` on straight (unpremultiplied) source RGB.
6. **Tint modes** (each blends from source `S` to the blended color by `cov`):
   - **Normal**: `S * C` (color multiply; keeps brightness structure and relative highlight brightness).
   - **Tint**: SetLum(C, Luma(S)) = `C + (Luma(S) - Luma(C))` clipped to 0..1 with the standard SetLum/ClipColor rescale (replaces hue and saturation, keeps source luminance).
   - **Hue**: SetLum(SetSat(C, Sat(S)), Luma(S)) via the standard saturation/luminance/clip rescale (takes hue from the gradient color, keeps source saturation and luminance).
   - **Lighten**: `max(S, C)` per channel (replaces pixels darker than the color).
   - **Darken**: `min(S, C)` per channel (replaces pixels lighter than the color).
7. **Exposure Compensation**: linear gain `ExposureCompensation / 100` on the tinted color (100 = neutral, 200 = 2x), then **Mix with Original** blends source and filtered result: `out = mix(S, filtered, Mix/100)`.
8. **View modes**: Output shows the filtered image. Gradient shows the gradient layer over black opaque: RGB = `C * gradient_matte`, A = 1. Spot shows the spot matte as opaque grayscale RGB = Spot. Diagnostic views bypass Tint Mode, Highlights, Exposure Compensation and Mix with Original.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Gradient, Spot | Diagnostic viewer: Output renders the filtered image; Gradient shows the radial color gradient over black; Spot shows the spot matte as grayscale. |
| tint_mode | enum | "Normal" | Normal, Tint, Hue, Lighten, Darken | Normal multiplies toward the gradient color while retaining highlights; Tint replaces hue and saturation; Hue replaces hue only; Lighten replaces pixels darker than the color; Darken replaces pixels lighter than the color. |
| color_1 | color | "#ff6b4a" | color | Quadrant tint color (Top Left Quadrant). |
| opacity_1 | float | 100 | 0..100 (percent) | Opacity of Color 1 (0..100%). |
| color_2 | color | "#ffd166" | color | Quadrant tint color (Top Right Quadrant). |
| opacity_2 | float | 100 | 0..100 (percent) | Opacity of Color 2 (0..100%). |
| color_3 | color | "#2ec4b6" | color | Quadrant tint color (Bottom Right Quadrant). |
| opacity_3 | float | 100 | 0..100 (percent) | Opacity of Color 3 (0..100%). |
| color_4 | color | "#3a86ff" | color | Quadrant tint color (Bottom Left Quadrant). |
| opacity_4 | float | 100 | 0..100 (percent) | Opacity of Color 4 (0..100%). |
| radial_position | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Radial gradient center in normalized layer coordinates (0..1). |
| radial_size | float | 100 | 1..400 (percent) | Radius of the radial gradient as a percentage of half the image diagonal (100% reaches the corners from the center). |
| radial_rotation | float | 0 | -360..360 (degrees) | Rotation of the radial gradient and its quadrant colors in degrees (positive rotates clockwise on screen). |
| radial_aspect | float | 1 | 0.1..4 (ratio) | Horizontal stretch of the radial gradient (1 = circular; greater than 1 widens horizontally). |
| preserve_highlights | bool | false | bool | Protects near-white source pixels (Rec.709 luma above 0.75, fully protected at 1.0) from tinting. |
| exposure_compensation | float | 100 | 0..200 (percent) | Linear gain applied to the tinted result to add back brightness lost due to filtering (100 = neutral, 200 = 2x). |
| spot_position | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the radial spot mask in normalized layer coordinates (0..1). |
| spot_aspect | float | 1 | 0.1..4 (ratio) | Horizontal stretch of the spot mask (1 = circular; greater than 1 widens horizontally). |
| spot_radius | float | 150 | 0..300 (percent) | Unblurred spot radius as a percentage of half the image diagonal. Default 150 covers the full frame. |
| spot_falloff_radius | float | 0 | 0..200 (percent) | Width of the blurred spot edge, in percent of half the image diagonal. |
| spot_falloff | float | 50 | 0..100 (percent) | Moves the blurred edge toward the center: 0 = edge spans [radius, radius + falloff radius]; 100 = edge spans [radius - falloff radius, radius]. |
| spot_invert | bool | false | bool | Inverts the spot mask so color is added outside the spot instead of inside. |
| mix_with_original | float | 100 | 0..100 (percent) | Blends the source (0) and tinted output (100). |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility control: selects the documented BCC+ GPU precision mode. NinoCut always evaluates the shader in f32, so this does not change the rendered pixels. |

## Defaults
Clean-room defaults: View Output, Tint Mode Normal, Mix with Original 100%, Color 1 `#ff6b4a` (top left), Color 2 `#ffd166` (top right), Color 3 `#2ec4b6` (bottom right), Color 4 `#3a86ff` (bottom left), all opacities 100%, Radial Position [0.5, 0.5], Size 100%, Rotation 0 degrees, Aspect 1, Preserve Highlights off, Exposure Compensation 100%, Spot Position [0.5, 0.5], Aspect 1, Radius 150%, Falloff Radius 0%, Falloff 50%, Invert off, GPU Rendering Default.

## Presets
- `warm_cool`: default coral/amber/teal/blue Normal-mode tint.
- `golden_hour`: warm wash centered slightly above middle, highlights preserved, 90% mix, exposure 115%.
- `cyber_duotone`: magenta-to-cyan Tint-mode colorization with highlights preserved.
- `hue_wash`: Hue-only rainbow wash rotated 30 degrees, 70% opacities, 80% mix.
- `spotlight`: warm soft-edged central spot mask (radius 45%, falloff radius 35%, falloff 40%).
- `vignette_tint`: inverted blue spot mask with Normal mode for tinted frame edges.
- `gradient_preview`: diagnostic Gradient view, rotated 15 degrees, size 110%.

## Alpha and color
Input is premultiplied RGBA8. Output view unpremultiplies the source, clamps straight RGB to 0..1, computes the tint in that straight space, and writes premultiplied RGB with the source alpha unchanged. Diagnostic Gradient/Spot views output opaque alpha 1. All math is f32 in the shader; no extra inputs are used.

## Caps, approximations and omissions
- Capacity: O(1) per pixel, no loops or texture fetches beyond the source pixel (well under the 200M fuel budget).
- Documented defaults, ranges and exact falloff shapes are not published by Boris FX; ranges and clean-room formulas above are chosen for this remake.
- Preserve Highlights uses a fixed luma ramp 0.75..1.0 (no threshold control is documented).
- GPU Rendering is accepted for host/manifest compatibility but has no visual effect because NinoCut always evaluates in f32 WASM.
- Mocha masks, Pixel Chooser, Compare Mode, Beat Reactor, FX Editor preset management and host-side on-screen controls from the Continuum product are not part of this plugin; use `--effect-input` mattes in the host pipeline if masking is needed.
