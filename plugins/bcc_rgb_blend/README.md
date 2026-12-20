# BCC RGB Blend

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rgb_blend` (catalog `fx-bcc-bcc-rgb-blend`). Clean-room remake of the documented **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC RGB Blend** filter, implemented only from public research notes (`research/docs/bcc/bcc-rgb-blend.md`, `research/parts/third_continuum.md`, `research/docs/shared_bcc.md`). No vendor source code, binaries, or presets were used.

## Function (documented)

BCC RGB Blend composites the source image's RGB channels independently with the **Mix Layer**'s RGB channels. Documented controls include Mix Layer, Apply Geometrics to Mix Layer, Scale X/Y (Lock scale to X), Position XY/Z, Tumble, Spin, Rotate, Crop Top-Left/Bot-Right, Blend, Order (Mix On Top / Original On Top), Lock Mix, Red/Green/Blue Mix, Alpha Mix, Apply Mode, Apply Mix, Lock Brightness, Red/Green/Blue Brightness, Lock Contrast, Red/Green/Blue Contrast, Enable Mix Back, and Mix Back modes (Slider, Pixel Chooser, Original Alpha).

## Clean-room model (explicit NinoCut definition)

The vendor documentation lists controls qualitatively with no formulas, defaults, slider ranges, mode lists, or Mix Layer transform math. The following deterministic model is used; no vendor presets or internals were consulted.

### Inputs and coordinate sampling

- Implicit `source` and required `mix_layer` image input (supply `--effect-input mix_layer=layer.png`), both RGBA8 premultiplied. Straight RGB is recovered by dividing RGB by alpha (0 when alpha = 0).
- **Apply Geometrics to Mix Layer off** (default): mix_layer is sampled nearest 1:1 at `(x, y)` and all Mix Layer Geometrics parameters are ignored.
- **Apply Geometrics to Mix Layer on:** a clean-room 2D inverse affine transform maps output pixel centers `(x+0.5, y+0.5)` back into Mix Layer normalized coordinates `(u, v)`:
  - Position `(px, py) = position_xy` normalized to frame center `(px*width, py*height)`.
  - Translate: `dx = (x+0.5) - px*width`, `dy = (y+0.5) - py*height`.
  - Inverse rotate by -angle (`rotate` degrees): `rx = cos*dx + sin*dy`, `ry = -sin*dx + cos*dy`.
  - Inverse scale: `sx = clamp(scale_x, 0.05, 4)`, `sy = lock_scale_to_x ? sx : clamp(scale_y, 0.05, 4)`.
  - `u = 0.5 + rx/(sx*width)`, `v = 0.5 + ry/(sy*height)`.
  - Crop rectangle: corners `crop_top_left`, `crop_bot_right` normalized and clamped 0..1, ordered min/max (`x0..x1, y0..y1`). Inside distance `d = min(u-x0, x1-u, v-y0, y1-v)`. Outside (`d < 0`) the Mix Layer is transparent. Inside feather width `fw = (mix_layer_blend/100) * 0.5 * min(x1-x0, y1-y0)`; mask = 1 when `fw <= 0.000001`, else `smoothstep(0, fw, d)`.
  - Sample mix_layer bilinearly at absolute pixel coordinates `(u*width - 0.5, v*height - 0.5)` with clamp wrap, multiply Mix alpha by the crop/feather mask, and unpremultiply RGB by the raw Mix alpha.
- **3D parity controls:** `position_z`, `tumble` and `spin` are declared for control parity but are no-ops in this 2D clean-room renderer. No perspective projection, 3D rotation or 3D depth is applied.
- `apply_geometrics_to_mix_layer` defaults off. When on with default params ([0.5,0.5] position, scale 1, rotate 0, crop [0,0]–[1,1], blend 0), the transform is identity and sampling matches the 1:1 case except for bilinear filtering.

### Channel composite

Per RGB channel, with source straight channel `s`, Mix Layer straight channel `m`, original source alpha `a_s`, Mix Layer alpha `a_m` (after geometry/crop mask):

- **Alpha for compositing:** normally `a_sc = a_s`. When Enable Mix Back is on and Mix Back mode is **Original Alpha**, the source behaves like a fully opaque layer during compositing: `a_sc = 1`.
- **Order:**
  - **Mix On Top** (default): backdrop `cb = s`, top `cs = m`, top alpha `topa = a_m`, backdrop color `back = s`.
  - **Original On Top**: backdrop `cb = m`, top `cs = s`, top alpha `topa = a_sc`, backdrop color `back = m`.
- **Apply Mode** `B(mode, cb, cs)` with inputs clamped 0..1:
  - Normal: `cs`; Add: `clamp(cb+cs)`; Subtract: `clamp(cb-cs)`; Multiply: `cb*cs`; Screen: `cb+cs-cb*cs`; Darken: `min(cb,cs)`; Lighten: `max(cb,cs)`; Difference: `abs(cb-cs)`; Exclusion: `cb+cs-2*cb*cs`.
  - Overlay: `cb <= 0.5 ? 2*cb*cs : 1-2*(1-cb)*(1-cs)`.
  - Soft Light: standard W3C/Photoshop soft-light with backdrop `cb`, source `cs`.
  - Hard Light: `cs <= 0.5 ? 2*cb*cs : 1-2*(1-cb)*(1-cs)`.
- **Apply Mix** `am = clamp(apply_mix, 0, 100)/100`: effective blend `B_eff = mix(cs, B(mode,cb,cs), am)`. With Apply Mode = Normal, `B_eff = cs` (Apply Mix has no effect).
- **Order composite:** `comp = clamp(topa * B_eff + (1 - topa) * back, 0, 1)`. For Normal with `topa=1` this is the top color; for `topa=0` it is the backdrop.
- **Per-channel Mix:** effective weights `w_r = clamp(red_mix)/100`, `w_g = lock_mix ? w_r : clamp(green_mix)/100`, `w_b = lock_mix ? w_r : clamp(blue_mix)/100`. Final channel `c = clamp(mix(s, comp, w_c), 0, 1)`: 0 = source channel, 100 = full computed composite.
- **Alpha Mix:** `alpha_mix = clamp(alpha_mix,0,100)/100`; composite alpha `a_comp = clamp(mix(a_sc, a_m, alpha_mix), 0, 1)`. Per the docs, 0 uses source alpha, 100 uses Mix Layer alpha, and 50 is an equal mix (a linear mix, not source-over alpha). Note that with Mix On Top and Normal mode, the channel mix `w` scales how much of the top Mix Layer color enters; `red_mix = 100` gives the full Normal top-over-backdrop channel.

### Brightness and contrast

- Brightness `B_c = clamp(brightness_c, -100, 100)`; contrast `C_c = clamp(contrast_c, -100, 100)`.
- Lock Brightness makes Green/Blue use Red Brightness; Lock Contrast makes Green/Blue use Red Contrast.
- `graded_c = clamp((c + B_c/200 - 0.5) * (1 + C_c/100) + 0.5, 0, 1)` per channel. Brightness is additive (`±0.5` at ±100); contrast scales around 0.5 (-100 flattens to 0.5, +100 doubles contrast).
- Premultiplied composite: `compRGB_c = graded_c * a_comp`, alpha `a_comp`.

### Mix Back

When **Enable Mix Back** is off (default), output is the premultiplied graded composite.

When on, a scalar weight `w` in -100..100 is computed:

- **Slider** mode: `w = clamp(mix_back, -100, 100)` on every pixel.
- **Original Alpha** mode: `w = mix(clamp(mix_back_min,-100,100), clamp(mix_back_max,-100,100), a_s)` using the original source alpha (0 selects Min, 1 selects Max). Source is also treated as opaque while compositing (above). The Pixel Chooser option is a host-only Continuum feature and is not offered.

Then:

- `w <= 0`: `t = -w/100`; output RGBA = `mix(composite_premult, source_premult, t)`, so `w = -100` outputs the untouched source RGBA and `w = 0` the full composite.
- `w > 0`: `t = w/100`; output RGBA = `mix(composite_premult, mix_layer_premult, t)` using the (optionally transformed/cropped) Mix Layer, so `w = +100` outputs the Mix Layer RGBA.
- This matches the documented Slider endpoints (-100 source opaque, 0 composite, positive toward Mix Layer) and the Original Alpha interpolation role.

All channels are clamped 0..1; output is RGBA8, same dimensions. Deterministic, non-temporal.

### Clean-room choices and omissions

- Defaults and ranges (not published by the vendor): lock_mix true; red/green/blue_mix 50%; alpha_mix 0%; order Mix On Top; apply_mode Normal; apply_mix 100; lock_brightness/contrast true; brightness/contrast 0 (-100..100); enable_mix_back false; mix_back_mode Slider; mix_back/min/max 0 (-100..100); geometry off; position [0.5,0.5]; scale 1 (0.05..4); rotate 0 (-180..180); crop [0,0]–[1,1]; mix_layer_blend 0..100%; position_z 0; tumble/spin 0.
- Mix Layer is a required image input because the effect composites with it. Mocha/Pixel Chooser, Compare Mode, and 3D geometry are host-level or omitted; a 2D affine transform is provided instead. The Mode list and blend formulas are the explicit clean-room model above. Results are an approximation and not pixel-identical to Boris FX Continuum.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mix_layer | image | yes | Mix Layer composited per RGB channel. Supply with `--effect-input mix_layer=layer.png`. RGBA8 premultiplied; nearest 1:1 when geometry is off, bilinear through the 2D transform/crop when geometry is on. Use source-sized dimensions for exact results. |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| apply_geometrics_to_mix_layer | bool | false | bool | Enable 2D transform/crop/blend of Mix Layer. |
| lock_scale_to_x | bool | true | bool | Scale Y follows Scale X. |
| scale_x | float | 1 | 0.05..4 | Horizontal Mix Layer scale. |
| scale_y | float | 1 | 0.05..4 | Vertical scale (ignored when locked). |
| position_xy | vec2 | [0.5, 0.5] | normalized [x,y] | Transform center in frame coordinates. |
| position_z | float | 0 | -1000..1000 | 3D depth parity no-op. |
| tumble | float | 0 | -180..180 deg | 3D X-rotation parity no-op. |
| spin | float | 0 | -180..180 deg | 3D Y-rotation parity no-op. |
| rotate | float | 0 | -180..180 deg | 2D in-plane rotation. |
| crop_top_left | vec2 | [0, 0] | normalized 0..1 | Crop TL corner on original Mix Layer. |
| crop_bot_right | vec2 | [1, 1] | normalized 0..1 | Crop BR corner. |
| mix_layer_blend | float | 0 | 0..100% | Inward edge feather inside crop. |
| order | enum | "Mix On Top" | Mix On Top, Original On Top | Composite order. |
| lock_mix | bool | true | bool | Red Mix drives G/B Mix. |
| red_mix | float | 50 | 0..100% | Red channel mix (0 source, 100 composite). |
| green_mix | float | 50 | 0..100% | Green channel mix. |
| blue_mix | float | 50 | 0..100% | Blue channel mix. |
| alpha_mix | float | 0 | 0..100% | Linear mix of source alpha (0) and Mix Layer alpha (100). |
| apply_mode | enum | "Normal" | Normal, Add, Subtract, Multiply, Screen, Darken, Lighten, Difference, Exclusion, Overlay, Soft Light, Hard Light | Per-channel blend mode. |
| apply_mix | float | 100 | 0..100% | Mix selected Apply Mode (100) with Normal (0). |
| lock_brightness | bool | true | bool | Red Brightness drives G/B. |
| red_brightness | float | 0 | -100..100 | Red additive brightness (+brightness/200). |
| green_brightness | float | 0 | -100..100 | Green additive brightness. |
| blue_brightness | float | 0 | -100..100 | Blue additive brightness. |
| lock_contrast | bool | true | bool | Red Contrast drives G/B. |
| red_contrast | float | 0 | -100..100 | Red contrast around 0.5 (gain 1+c/100). |
| green_contrast | float | 0 | -100..100 | Green contrast. |
| blue_contrast | float | 0 | -100..100 | Blue contrast. |
| enable_mix_back | bool | false | bool | Enable Mix Back. |
| mix_back_mode | enum | "Slider" | Slider, Original Alpha | Mix Back weight source. |
| mix_back | float | 0 | -100..100 | Slider weight: -100 source, 0 composite, +100 Mix Layer. |
| mix_back_min | float | 0 | -100..100 | Original Alpha weight at source alpha 0. |
| mix_back_max | float | 0 | -100..100 | Original Alpha weight at source alpha 1. |

## Presets

| Preset | Description |
| --- | --- |
| `balanced_50` | Default 50/50 Normal blend, Mix On Top, locked mixes, source alpha. |
| `red_tint_channels` | Unlocked per-channel mixes 80/20/20 (red-tinted composite). |
| `multiply_mix` | 100% channel mix, Multiply blend, Mix On Top. |
| `screen_mix` | 100% channel mix, Screen blend, Mix On Top. |
| `difference_blend` | 100% channel mix, Difference blend. |
| `original_on_top` | Original On Top, 100% channel mix, Alpha Mix 50. |
| `warm_channel_grade` | Full mix with red +10 brightness/+20 contrast, blue -10 brightness/+10 contrast. |
| `matte_inset_mix` | Geometry on: 70% scale, rotated 12°, 25% edge blend, 70% channel mix. |
| `fade_to_mix_layer` | Slider Mix Back +100: output only Mix Layer. |
| `mix_back_original_alpha` | Original Alpha Mix Back (-100..+100), 100% channel/alpha mix, Screen mode. |
| `soft_half_apply` | 100% channel mix with 50% Apply Mix softening Overlay toward Normal. |

## CLI examples

```pwsh
ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.bcc_rgb_blend --effect-preset screen_mix `
  --effect-input mix_layer=./mix_layer.png --session-id <ID> --json

ninocut render start project.json --output out_inset.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.bcc_rgb_blend --effect-preset matte_inset_mix `
  --effect-input mix_layer=./mix_layer.png --session-id <ID> --json
```

## Performance and fuel

Single shader pass, no loops. Per pixel: source RGBA is read once (4 nearest samples), Mix Layer RGBA is read up to four times when bilinear geometry is on (or once nearest when off), and all blending/grading is closed-form arithmetic. Fuel use is negligible at any resolution, far below the host budget `min(2,000,000,000, 200,000,000 + 1024 * width * height)`. Output is RGBA8 at source dimensions and deterministic.

## Build

`Build.exe --dir plugins\bcc_rgb_blend --check --json` then `Build.exe --dir plugins\bcc_rgb_blend --out <wave6>\bcc_rgb_blend\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation. Results are an approximation and not pixel-identical to Boris FX Continuum.
