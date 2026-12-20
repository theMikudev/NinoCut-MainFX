# BCC Drop Shadow

NinoCut MainFX effect `com.themikudev.mainfx.bcc_drop_shadow` (category BCC Stylize, classic/BCC+ clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC Drop Shadow** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The official documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC Drop Shadow adds an animatable drop shadow behind titles or clips. It samples the source alpha, offsets it by Shadow Distance along Shadow Angle, softens it, tints it with Shadow Color and composites the source over the shadow.

## Behavior and formulas (explicit NinoCut definition)

- **Shadow matte extraction:** the shadow is built from the source alpha (`input_a`), shifted so the shadow for output pixel `(x, y)` comes from source alpha at `(x - dx, y - dy)` with `dx = Shadow Distance * cos(Shadow Angle)`, `dy = Shadow Distance * sin(Shadow Angle)` (image coordinates, y down: 0 deg = right, 90 = down, 135 = down-right).
- **Softness / Blur Quality:** Shadow Softness is the blur diameter in pixels; the matte is averaged over a compact single-shader 5-point cross using nearest alpha taps (`sample_a`): the center plus four axial taps at radius `Softness * 0.5` px (offsets rounded to whole pixels by the nearest sampler). No passes and no bilinear taps:
  - **Box**: center weight 1/3, four axial weights 1/6 each (fastest, least smooth).
  - **Pyramid**: center 0.4, axial 0.15 each (quasi-tent average).
  - **Pyramid Smoother**: center 0.28, axial 0.18 each (flatter average).
  - **Gaussian** (default): center 0.5, axial 0.125 each (center-dominant binomial-style cross).
  - When Shadow Softness <= 0.5 px, the shader early-outs to a single nearest alpha tap at the shifted position (hard-edged shadow).
- **Gamma / Intensity / Color:** `matte = clamp(blurred alpha, 0, 1)`; `shadowAlpha = pow(matte, Gamma) * (Shadow Intensity / 100) * colorAlpha`. Shadow Color tints the shadow (black by default).
- **Avoid Clipping:** NinoCut output dimensions are always `same`, so the frame cannot grow. Clean-room emulation: with Avoid Clipping **on** (default) the shadow renders over transparent source pixels anywhere inside the frame (clipped only by the frame edge); with Avoid Clipping **off** the shadow is masked by the un-shifted source alpha, so it is confined to the source footprint and disappears behind opaque source areas.
- **Source Opacity:** scales the premultiplied source RGBA before compositing (`0` = transparent source so only the shadow remains, `1` = normal), without fading the shadow.
- **Composite:** premultiplied source-over-shadow: `out = srcScaled + shadowColor * shadowAlpha * (1 - srcScaledAlpha)`, `outAlpha = srcScaledAlpha + shadowAlpha * (1 - srcScaledAlpha)`, clamped to 0..1 and written as RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `source_opacity` | float | 1 | 0..1 percent | Effect Controls | Opacity of the source layer: 0 = transparent source (only the shadow remains), 1 = fully opaque source. Fades the source without fading the shadow. |
| `avoid_clipping` | bool | true | on / off | Effect Controls | When on (clean-room default), the shadow renders over transparent source pixels anywhere inside the frame. When off, the shadow is clipped to the source alpha footprint (same-dimension output cannot grow layer bounds, so the shadow is masked by the un-shifted source alpha). |
| `shadow_distance` | float | 12 | 0..500 px | Effect Controls | Distance in pixels between the shadow and the source image. 0 places the shadow directly behind the source. |
| `shadow_intensity` | float | 50 | 0..100 percent | Effect Controls | Opacity of the drop shadow as a percentage: 0 = no shadow, 100 = fully opaque shadow matte. |
| `shadow_angle` | float | 135 | -360..360 degrees | Effect Controls | Direction of the drop shadow in image coordinates (y down): 0 = right, 90 = down, 135 = down-right, 180 = left, 270 = up. |
| `shadow_color` | color | #000000 | #000000 | Effect Controls | Color of the drop shadow; the color alpha additionally scales shadow opacity. |
| `shadow_softness` | float | 8 | 0..100 px | Effect Controls | Softness of the shadow edges: radius in pixels of the separable shadow-matte blur. 0 = hard-edged shadow (single alpha tap). |
| `blur_quality` | enum | "Gaussian" | Box, Pyramid, Pyramid Smoother, Gaussian | Effect Controls | Quality of the blur used to soften the shadow: Box (3 taps, fastest), Pyramid (5-tap tent), Pyramid Smoother (5-tap flatter kernel), Gaussian (5-tap binomial [1,4,6,4,1]/16, smoothest). |
| `gamma` | float | 1 | 0.1..4 x | Effect Controls | Gamma applied to the blurred shadow matte before Shadow Intensity (pow(matte, gamma)); values above 1 thin/darken soft shadow edges, values below 1 fatten/brighten them. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_drop` | Balanced default black drop shadow offset down-right. |
| `soft_title` | Large soft shadow for titles. |
| `hard_offset` | Hard-edged offset shadow with Box blur quality. |
| `blue_halo` | Zero-distance soft colored glow shadow. |
| `long_afternoon` | Long soft shadow cast down-left. |
| `inset_clipped` | Shadow clipped to the source alpha footprint (Avoid Clipping off). |
| `fade_source` | Half-faded source with a strong shadow that stays opaque. |
| `no_shadow` | Shadow disabled (Shadow Intensity 0); source passes through scaled by Source Opacity. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): `source_opacity = 1`, `avoid_clipping = true`, `shadow_distance = 12` px, `shadow_intensity = 50` %, `shadow_angle = 135` deg, `shadow_color = #000000`, `shadow_softness = 8` px, `blur_quality = "Gaussian"`, `gamma = 1.0`.
- **Ranges** (undocumented officially, chosen here): distance 0..500 px, intensity 0..100 %, angle -360..360 deg, softness 0..100 px, gamma 0.1..4, source opacity 0..1.
- **Blur Quality** options are not listed in the public control table; Box / Pyramid / Pyramid Smoother / Gaussian follow the sibling BCC+ Blur quality names and are approximated by the 5-point nearest cross with the weight sets above (constant 5 taps, independent of Softness). Nearest (non-bilinear) taps keep fuel low, so the soft shadow is a 5-point average rather than a smooth 2D convolution; small Softness values relative to the pixel grid collapse onto the same neighbor pixels.
- **Avoid Clipping** cannot expand the canvas (manifest `dimensions: "same"`); see the clipping-mask emulation above. Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor, Preserve Alpha switch and other shared Continuum controls are not implemented; alpha is always preserved through premultiplied compositing.
- **Gamma** shapes the shadow matte alpha (not the source image midtones); this is the clean-room interpretation of the documented midlevel-gray control for a shadow generator.
- **Fidelity:** clean-room approximation of the documented behavior; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** single shader, no passes, no loops over radius, nearest taps only. Shadow Softness > 0.5: 5 nearest source alpha fetches per pixel; Softness <= 0.5: 1 fetch. Avoid Clipping off adds at most 1 nearest alpha fetch. **Verified with SDK 1.8.0 CLI:** default renders OK at 64x64 and 512x288; at 1920x1080 the default exhausts the 2,000,000,000 fuel cap. The per-call budget is `min(2,000,000,000, 200,000,000 + width * height * 1024)`; an invocation needs roughly 3,000-4,100 fuel per pixel, which fits the scaled budget up to roughly 700x700-1000x1000 and fails at 1080p. No temporal state, deterministic; single RGBA8 output, 32-bit float internal math.

## Usage

```powershell
# Validate and build
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_drop_shadow' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_drop_shadow' --out 'D:\fx\ninocut-fx-test\wave2\bcc_drop_shadow\plugin.wasm' --json

# Apply with the default parameters or a preset
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_drop_shadow --session-id <ID> --json
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_drop_shadow --effect-preset classic_drop --session-id <ID> --json
```

Preset parameter sets:

```text
  --effect-preset classic_drop --effect-params '{"shadow_distance":12,"shadow_angle":135,"shadow_intensity":60,"shadow_softness":8,"blur_quality":"Gaussian","gamma":1}'
  --effect-preset soft_title --effect-params '{"shadow_distance":18,"shadow_angle":135,"shadow_intensity":55,"shadow_softness":24,"blur_quality":"Gaussian","gamma":1.2}'
  --effect-preset hard_offset --effect-params '{"shadow_distance":10,"shadow_angle":45,"shadow_intensity":80,"shadow_softness":0,"blur_quality":"Box","gamma":1}'
  --effect-preset blue_halo --effect-params '{"shadow_distance":0,"shadow_intensity":75,"shadow_softness":28,"shadow_color":"#2a4dff","blur_quality":"Pyramid Smoother","gamma":1}'
  --effect-preset long_afternoon --effect-params '{"shadow_distance":40,"shadow_angle":120,"shadow_intensity":45,"shadow_softness":30,"blur_quality":"Gaussian","gamma":1.4}'
  --effect-preset inset_clipped --effect-params '{"avoid_clipping":false,"shadow_distance":8,"shadow_angle":135,"shadow_intensity":70,"shadow_softness":6}'
  --effect-preset fade_source --effect-params '{"source_opacity":0.5,"shadow_intensity":80,"shadow_distance":10,"shadow_softness":6,"shadow_angle":135}'
  --effect-preset no_shadow --effect-params '{"shadow_intensity":0}'
```

## Compatibility

- Schema `ninocut.plugin/v3`, ABI `ninocut.effect/v2`, output `rgba8`, dimensions `same`, no extra inputs, no persistent state.
- Deterministic, non-temporal; animatable float/color parameters accept keyframes in `--effect-params` (global plugin renders) or scene generic channels (node plugin effects: `plugin_effect.<index>.<param>`).
- Standalone WASM payload is built outside the repository (for example `D:\fx\ninocut-fx-test\wave2\bcc_drop_shadow\plugin.wasm`); no binaries are checked into `plugins/bcc_drop_shadow/`.
