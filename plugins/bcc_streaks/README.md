# BCC+ Streaks

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_streaks` (catalog slug `bcc_streaks`, type effect). Clean-room remake of BCC+ Streaks (Boris FX Continuum 2027, BCC Lights category, catalog slug `bcc_streaks`).

## Clean-room note

Public Boris FX documentation (BCC+ Streaks page and Continuum 2027 effects list, as recorded in `third_continuum.md`) was consulted only for the documented controls (View Output/Matte, Blend Add/Screen, Brightness, Horizontal Streaks, Vertical Streaks, Color, Matte Position/Range/Blur, GPU Rendering) and their intent. Internal math, kernel shapes, defaults and ranges are undocumented; every formula, weight, bound, default and preset here is a clean-room choice.

## Behavior and formulas

- **Pass `streak_matte` (rgba32f)**: unpremultiplies the source and gates straight RGB with a highlight matte. With `p = Matte Position/100` and `h = Matte Range/200`, `lo = max(p - h, 0)`, `hi = min(p + h, 1)`, gate = `smoothstep(lo, hi, L)` for Rec.709 luma `L` (hard step at `lo` when `Range = 0`). Transparent pixels have gate 0. Stores `R*gate, G*gate, B*gate` with the gate in alpha. Optional matte input scales the gate by its bilinear alpha.
- **Pass `streak_base` (rgba32f)**: when `Matte Blur > 0`, softens the matte with one 5-tap cross blur (center weight 0.36, four axis neighbours weight 0.16 at radius `Matte Blur * 0.5` px, bilinear clamped); at `Matte Blur = 0` it copies the matte with zero extra taps.
- **Streak kernel**: five normalized Gaussian weights `exp(-0.5*(2t)^2)` at `t = -1, -0.5, 0, 0.5, 1` (0.0545, 0.2442, 0.4026, 0.2442, 0.0545). Horizontal Streaks `H` samples `streak_base` at x offsets `t * H` (full streak span `2H` px); Vertical Streaks `V` samples at y offsets `t * V` px. `H < 0.5` px or `V < 0.5` px disables that axis.
- **Normalization**: accumulated streak light is divided by the sum of used weights (for both axes active this is the average of the horizontal and vertical streak profiles), so brightness does not double when both axes are on.
- **Composite**: `light_c = streak_c * Brightness * Color_c`; `Add` gives `src + light`, `Screen` gives `src + light - src*light`, clamped to `[0, 1]`. Source alpha is preserved.
- **View = Matte**: outputs the highlight gate (after Matte Blur) as premultiplied gray; **View = Output**: the blended image.
- **Early-outs**: transparent pixels return the source; in Output view, `Brightness = 0` or both streak lengths `< 0.5` px return the source unchanged; `Matte Blur = 0` skips the blur taps.
- **GPU Rendering**: documented compatibility enum only; all options use the same deterministic f32 RGBA8 path.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | `"Output"` | Output, Matte | Effect Controls | Output = final image with streaks; Matte = the highlight gate used to generate the streaks (premultiplied gray). |
| blend | enum | `"Screen"` | Add, Screen | The Streaks Group | How the streaks are combined with the image: Add sums them directly; Screen retains highlights (src + streaks - src*streaks). |
| brightness | float | `1` | 0..4 (x) | The Streaks Group | Intensity of the streaks. 0 is a neutral early-out in Output view. |
| horizontal_streaks | float | `80` | 0..400 (pixels) | The Streaks Group | Half-length in pixels of the horizontal streaks (full Gaussian profile spans from -H to +H around each highlight). Values below 0.5 disable horizontal streaks. |
| vertical_streaks | float | `40` | 0..400 (pixels) | The Streaks Group | Half-length in pixels of the vertical streaks. Values below 0.5 disable vertical streaks. |
| color | color | `#ffffff` | color | The Streaks Group | Tint color of the streaks (default white). Multiplies the accumulated highlight light. |
| matte_position | float | `70` | 0..100 (%) | The Matte Group | Luminance at the center of the highlight matte transition (0 = black, 100 = white). Pixels above Position + Range/2 pass fully into the matte. |
| matte_range | float | `40` | 0..100 (%) | The Matte Group | Width of the soft highlight matte transition around Position: gate rises smoothly from Position - Range/2 to Position + Range/2. |
| matte_blur | float | `10` | 0..100 (%) | The Matte Group | Softens the highlight matte with one 5-tap cross blur at radius Blur * 0.5 pixels. 0 skips the blur taps. |
| gpu_rendering | enum | `"Default"` | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| anamorphic_blue | Wide blue horizontal anamorphic streak with a short vertical component. | `{"blend":"Screen","brightness":1.4,"horizontal_streaks":160,"vertical_streaks":20,"color":"#7fb8ff","matte_position":65,"matte_range":45,"matte_blur":12}` |
| star_filter | Cross-shaped white star filter streaks on bright points. | `{"blend":"Screen","brightness":1.2,"horizontal_streaks":90,"vertical_streaks":90,"color":"#ffffff","matte_position":70,"matte_range":35,"matte_blur":8}` |
| soft_window_streak | Warm, soft horizontal streak from a wide highlight matte. | `{"blend":"Screen","brightness":0.9,"horizontal_streaks":140,"vertical_streaks":0,"color":"#fff0d0","matte_position":75,"matte_range":30,"matte_blur":20}` |
| vertical_flare | Cool vertical streak with no horizontal component. | `{"blend":"Screen","brightness":1.5,"horizontal_streaks":0,"vertical_streaks":150,"color":"#cfe8ff","matte_position":60,"matte_range":50,"matte_blur":10}` |
| hard_add_streaks | Bright additive streaks with a crisp, unblurred matte. | `{"blend":"Add","brightness":1.8,"horizontal_streaks":100,"vertical_streaks":60,"color":"#ffffff","matte_position":75,"matte_range":25,"matte_blur":0}` |
| matte_preview | Shows the highlight gate matte. | `{"view":"Matte","matte_position":70,"matte_range":40,"matte_blur":15}` |

## Inputs and output

Implicit `source` plus optional `matte` (`role: matte`, `required: false`, bilinear alpha, clamp-wrapped, scaled to its own dimensions). `rgba8`, `dimensions: same`, premultiplied RGBA. Source alpha is preserved unchanged.

## Caps, approximations, and fuel

- **Streak kernel**: the vendor's streak shape is undocumented. This clean-room remake convolves the highlight matte with a compact 5-tap normalized Gaussian profile per axis; with long streak lengths, very small point highlights can appear slightly beaded between the 5 bilinear taps. Increase Matte Blur or use wider highlights for smoother lines.
- **Matte interpretation**: Position marks the middle of a one-sided `smoothstep` luminance ramp of width Range (`Position - Range/2` .. `Position + Range/2`); the documented wording ("pinpoints the color values", "increases or decreases the range") does not specify the mapping.
- **Matte Blur**: approximated by a single 5-tap cross blur (radius `Blur * 0.5` px) rather than a wide multi-pass quality blur.
- **Color**: white default; the color tints accumulated streak light, and the highlight's own hue is carried by the gated straight RGB before tinting.
- **Optional matte**: practical clean-room extension; BCC matte masking is normally handled by host/Pixel Chooser controls.
- **GPU Rendering**: compatibility enum only; every option uses the same deterministic f32 RGBA8 path.
- **Fuel**: 2 rgba32f passes + final shader. `streak_matte`: 0 extra taps. `streak_base`: 0 taps when Matte Blur = 0, else 5 pass taps (4 channels). Final shader: up to 5 horizontal + 5 vertical bilinear pass reads (RGB), 0 when both lengths are below 0.5 px or Brightness = 0. No source taps in the final shader; bounded constant work per pixel.
