# BCC+ Day For Night

NinoCut MainFX effect `com.themikudev.mainfx.bcc_day_for_night` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Day For Night** (category BCC Film Style), implemented only from public documentation and repository research notes. No Boris FX code, binaries, LUTs or presets were used.

## Behavior

Day for night simulates filming exteriors in daylight so they read as night: typically two to two-and-a-half stops darker with a blue/lavender "moonlight" tint. The implementation is 3 render passes plus the final shader:

1. **Diffusion (`blur`, `diffusion_opacity`)** — passes `dfn_blur_h` and `dfn_blur_v` run a 3-tap separable Gaussian (weights 0.25, 0.50, 0.25) over premultiplied RGBA with offset `o = 24 * b * (0.3 + 0.7b)` px for `b = blur/100` (0 at Blur 0, up to 24 px). The final shader unpremultiplies the blurred result and mixes it with the source by `diffusion_opacity/100`.
2. **Moonlight Group**
   - `moonlight_color` (default `#5f7dff`), `moonlight_opacity`: `rgb = mix(rgb, rgb * color, opacity/100)`. The blue multiply is what darkens and cools the daylight image.
   - `preserve_highlights`: luminance `Y = 0.2126R + 0.7152G + 0.0722B`; highlight mask `smoothstep(0.50, 1.0, Y) * preserve/100` blends the pre-moonlight pixels back into highlights so whites stay white.
   - `exposure_compensation` (stops, -3..3): multiplies RGB by `2^stops` to restore brightness lost to the color multiply.
3. **Color Correct Group**
   - `hue` / `saturation`: RGB → YIQ (Y = 0.299R + 0.587G + 0.114B; I = 0.596R - 0.274G - 0.322B; Q = 0.211R - 0.523G + 0.312B), rotate (I,Q) by the hue angle, scale by `1 + saturation/100`, and convert back (R = Y + 0.956I + 0.621Q; G = Y - 0.272I - 0.647Q; B = Y - 1.106I + 1.703Q).
   - `brightness` adds `(brightness/100) * 0.35`; `contrast` uses gain `1 + c` for `c >= 0` or `1 / (1 - 0.8c)` for `c < 0` around 0.5; `gamma` raises channels to exponent `2^(-1.5 * gamma/100)` (positive lightens, negative darkens).
   - `temperature`: positive cools (R × (1 - 0.18t), G × (1 - 0.04t), B × (1 + 0.18t)); negative warms.
   - `cyan_magenta`: adds `+0.12m` to R and B and `-0.12m` to G (m = cyan_magenta/100); `red`, `green`, `blue` add `(value/100) * 0.25` to their channel.
4. **Mix with Original**: `out = mix(graded, source, mix/100)`; then premultiply by the original alpha and clamp to RGBA8.

`mix_with_original = 100` is a neutral early-out returning the source unchanged. `gpu_rendering` is accepted for control parity and is a no-op in NinoCut WASM. Mocha/Pixel Chooser masks, Compare Mode and Beat Reactor are host-level features and are not implemented.

## Parameters

| Name | Label | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- | --- |
| blur | Blur | float | 25 | 0..100 % | Diffusion Group |
| diffusion_opacity | Opacity | float | 30 | 0..100 % | Diffusion Group |
| moonlight_color | Color | color | #5f7dff | RGB color | Moonlight Group |
| moonlight_opacity | Opacity | float | 85 | 0..100 % | Moonlight Group |
| preserve_highlights | Preserve Highlights | float | 40 | 0..100 % | Moonlight Group |
| exposure_compensation | Exposure Compensation | float | 0 | -3..3 stops | Moonlight Group |
| hue | Hue | float | 0 | -180..180 degrees | Color Correct Group |
| saturation | Saturation | float | 0 | -100..100 % | Color Correct Group |
| brightness | Brightness | float | 0 | -100..100 % | Color Correct Group |
| contrast | Contrast | float | 0 | -100..100 % | Color Correct Group |
| gamma | Gamma | float | 0 | -100..100 % | Color Correct Group |
| temperature | Temperature | float | 0 | -100..100 % | Color Correct Group |
| cyan_magenta | Cyan/Magenta | float | 0 | -100..100 % | Color Correct Group |
| red | Red | float | 0 | -100..100 % | Color Correct Group |
| green | Green | float | 0 | -100..100 % | Color Correct Group |
| blue | Blue | float | 0 | -100..100 % | Color Correct Group |
| mix_with_original | Mix with Original | float | 0 | 0..100 % | Color Correct Group |
| gpu_rendering | GPU Rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Color Correct Group |

## Presets

| Preset | Description |
| --- | --- |
| classic_moonlight | Default blue-moon day-for-night with diffusion and restored highlight whites. |
| moonlit_noir | Desaturated high-contrast night with cool silver-blue moon and deeper exposure. |
| twilight_lavender | Softer lavender twilight with stronger diffusion and magenta highs. |
| teal_thriller | Harder teal-cyan thriller grade. |
| soft_dream_night | Wide dreamy diffusion, lifted mids and low contrast. |
| blue_hour | Subtle early blue-hour look with less tint and more preserved highlights. |

## Fidelity notes

The official documentation lists 18 controls in 3 groups (Diffusion, Moonlight, Color Correct) but publishes no numeric defaults, ranges or formulas. Defaults, ranges and formulas above are clean-room approximations. Diffusion uses a compact 3-tap separable Gaussian rather than Continuum's internal blur, and color controls use YIQ and simple channel formulas rather than a proprietary color engine. Preserve Highlights uses a smoothstep luma mask.

## Output and performance

Four total GPU passes (2 diffusion + final), no extra inputs, source-sized `rgba8`, premultiplied alpha preserved, deterministic per frame. Mix 100 early-outs after the diffusion passes.
