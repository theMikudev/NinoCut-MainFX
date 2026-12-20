# DropShadow

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_dropshadow` (catalog `fx-sapphire-dropshadow`, vendor Boris FX Sapphire 2027, category Other Lighting, plug-in id S_DropShadow, Lighting menu). Built from the public Boris FX documentation summary, documented inputs and documented control table; internal formulas are clean-room definitions below.

## Behaviour

DropShadow uses the Foreground's alpha channel (implicit source), or the optional `matte` input, to generate a shadow, draws that shadow onto the optional `background` input (transparent when omitted), and composites the Foreground over the result.

### 1. Shadow matte (`ds_matte`)

- Shadow source = optional `matte` input when supplied, else the Foreground source.
- **Opacity** mode: `All Opaque` assumes the source is opaque (RGB treated as straight, alpha = 1); `Normal` / `As Premult` use the source alpha and unpremultiply RGB for Luma.
- **Matte Use Alpha** (default): matte = alpha. **Matte Use Luma**: matte = Rec.709 luminance of straight RGB.
- **Invert Matte**: `matte = 1 - matte`.
- The matte is stored as a single scalar channel.

### 2. Shift and blur (`ds_blur_h`, `ds_blur_v`)

- **Shift**: `dx = Shift.x * width`, `dy = -Shift.y * height` pixels (Shift Y is up-positive, so the default [0.042, -0.042] places the shadow right and slightly below the Foreground). The shadow samples the matte at `(x - dx, y - dy)`.
- **Shadow Blur**: Gaussian sigma `s = 0.175 * ShadowBlur * min(width, height)` pixels. Horizontal then vertical fixed 9-tap separable Gaussian: taps at offsets `k*s` (k = -4..4) with weights `exp(-0.5*k^2)`, bilinear sampling, weights normalised over the participating taps. When `s < 0.001` the matte is only shifted (single tap).
- **Expand Borders**: when on (default), taps whose sampled coordinate lies outside `[0, width-1] x [0, height-1]` are skipped (transparent borders), so the shadow fades out past the frame edge. When off, taps clamp to the frame edge, retaining an edge at the borders. Because 9 taps cover only ±4s and s scales with frame size, large blur values on very large frames show bounded discrete support instead of an unbounded kernel.

### 3. Composite (final shader, premultiplied)

- **Shadow layer**: `S_a = clamp(clamp(blurred matte) * ShadowOpacity, 0, 1)`; premultiplied shadow RGB = `ShadowColor * S_a`. ShadowOpacity can exceed 1 but the alpha saturates at 1.
- **Background layer**: optional `background` input sampled at the pixel; absent input = transparent black (alpha 0). In `All Opaque` mode a supplied background has alpha 1; otherwise its stored premultiplied RGBA is used.
- **Shadow over Background**: `U = Shadow + BG*(1 - S_a)`.
- **Foreground over U**: **Comp Premult** on (default) treats stored Foreground RGB as premultiplied, so premultiplied color = stored RGB; off treats stored RGB as straight color and multiplies it by the Foreground alpha. **Fg Opacity** scales both Foreground color contribution and alpha: `fa = fg_alpha * FgOpacity`; `out = fg_premult * FgOpacity + U * (1 - fa)`; alpha `fa + U_a*(1 - fa)`.
- **Opacity modes**: `All Opaque` forces Foreground/Background alpha to 1 and output alpha 1; `Normal` and `As Premult` output the computed alpha. Output RGB is clamped to `[0, alpha]` (premultiplied RGBA8).
- **Show Shift** is a documented AE/Premiere on-screen widget toggle; it is kept as an inert parameter for parity.

**Practical note**: a fully opaque Foreground covers the whole frame, so the shadow is hidden behind it (as in Sapphire). The shadow is visible around transparent Foreground areas or lowered Fg Opacity, typically on node layers with transparent padding.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shadow_color | color | [0,0,0] | color | Color of the shadow. Documented default rgb [0, 0, 0]. |
| shadow_opacity | float | 1 | 0..4 | Opacity of the shadow; near 0 gives subtle transparent shadows, near 1 stronger shadows. Default 1. Documented range 0 or greater; clean-room caps at 4 and clamps the resulting shadow alpha to 0..1. |
| shadow_blur | float | 0.1 | 0..2 | Softness of the shadow. Clean-room: Gaussian sigma = 0.175 * Shadow Blur * min(width, height) pixels, implemented as a fixed 9-tap separable Gaussian at offsets k*sigma (k=-4..4, weights exp(-0.5*k^2)). Default 0.1, documented range 0 or greater; clean-room caps at 2. |
| shift | vec2 | [0.042,-0.042] | vec2 | Horizontal and vertical offset of the shadow as a fraction of frame width/height. Shift Y is up-positive, so the default [0.042, -0.042] moves the shadow right and down (dx = Shift.x * width, dy = -Shift.y * height pixels). Bilinear continuous subpixel sampling. |
| fg_opacity | float | 1 | 0..1 | Scales the opacity of the Foreground when it is composited over the shadowed result, without affecting the shadow. 0 leaves only shadow over background. Default 1. |
| comp_premult | bool | true | bool | On (default): Foreground RGB is treated as already premultiplied by its alpha/matte. Off: stored Foreground RGB is treated as un-premultiplied straight color and multiplied by the Foreground alpha when composited (use with a separate Matte input whose values were not premultiplied into the Foreground). |
| matte_use | enum | "Alpha" | Alpha, Luma | Which channel of the shadow source makes the shadow matte: Alpha uses only alpha; Luma uses Rec.709 luminance of straight RGB. Applies to the Foreground and to a supplied Matte input. Default Alpha. |
| invert_matte | bool | false | bool | Invert the black and white of the shadow matte before blurring/offsetting. Default off. |
| expand_borders | bool | true | bool | On (default): samples outside the frame count as transparent, so the blurred shadow fades past the frame borders as if transparent borders were added. Off: samples clamp to the frame edge, so the shadow retains a hard edge at the borders. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | How input opacity is processed: All Opaque treats Foreground/Background as fully opaque (alpha 1, output alpha 1); Normal processes alpha normally; As Premult uses stored premultiplied RGB. Default Normal. |
| show_shift | bool | true | bool | Documented host on-screen widget toggle (AE/Premiere only). Kept for parameter parity; it has no visual effect in NinoCut. |

Animatable: `shadow_color`, `shadow_opacity`, `shadow_blur`, `shift` (vec2), `fg_opacity`.

## Inputs

- **background** (optional, `--effect-input background=<png>`): clip the shadow is drawn onto.
- **matte** (optional, `--effect-input matte=<png>`): shadow matte source replacing the Foreground alpha.

## Presets

- `classic_drop`: Documented Sapphire defaults: black shadow, opacity 1, blur 0.1, shift [0.042, -0.042], Fg Opacity 1.
- `soft_contact`: Tight, soft contact shadow with reduced opacity.
- `long_float`: Long, soft, slightly blue floating shadow.
- `colored_glow`: Wide cyan-blue colored shadow used as a halo.
- `crisp_offset`: Hard-edged offset shadow with no blur.
- `matte_inverted`: Inverted matte shadow driven by the optional matte input (supply --effect-input matte=...).
- `background_tint`: Semi-transparent foreground over the optional background input with a soft colored shadow (supply --effect-input background=...; lower fg_opacity to reveal the shadow on opaque footage).

`matte_inverted` expects `--effect-input matte=<png>`; `background_tint` expects `--effect-input background=<png>`.

## Cost, fuel and limits

- 3 rgba32f passes + final shader: matte prep (1 source/matte read set), horizontal 9-tap scalar blur, vertical 9-tap scalar blur (at most 9 scalar taps each; 1 tap when sigma < 0.001), plus the final shader reading 1 pass channel, source RGBA and optional background RGBA. Very cheap, well inside the fuel budget at HD.
- **Verified fuel limits (NinoCut 1.8.0: 200M + 1024 fuel/pixel)**: all 8 renders (default + 7 presets) pass at 64x64 (fuel budget 204,194,304); default additionally verified at 160x90 (budget 214,745,600) and 128x72, and measured fuel exhaustion at 256x144 (budget 237,748,736).
- Clean-room approximations: the blur sigma relation (0.175 * ShadowBlur * min dimension), Shift unit convention (fraction of frame size, Y up-positive), Comp Premult interpretation for premultiplied RGBA8 inputs, and the matte/blur kernel are explicit clean-room definitions, not Boris FX internals. Mocha/tracking, host widgets and preset browser are not implemented.
