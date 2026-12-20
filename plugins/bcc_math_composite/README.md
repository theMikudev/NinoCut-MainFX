# BCC+ Math Composite

NinoCut MainFX effect `com.themikudev.mainfx.bcc_math_composite` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Math Composite** (BCC Key and Blend), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the foreground clip. The optional **`background`** input is the background layer. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Early-out.** `mix_with_original >= 100` returns the source unchanged without reading the background.
2. **Foreground (source).** Source premultiplied RGBA is read, clamped, and shaped by luma Black Clip and Level: `gain = (level/100) * clamp((luma - black_clip/100) / (1 - black_clip/100), 0, 1)`; RGB and alpha are scaled by `gain` (`luma` is Rec.709 luminance of the premultiplied source).
3. **Background selection.** `background_source` = *Background Input* samples the optional `background` input 1:1 at `(x, y)` (transparent black if absent); *Transparent Black* uses `(0,0,0,0)`; *Foreground* uses an unmodified copy of the source.
4. **Blend.** The mode is applied per channel to premultiplied background `b` and foreground `f`: Add `clamp(b+f)`, Subtract `clamp(b-f)`, Multiply `b*f`, Screen `b+f-b*f`, Difference `|b-f|`, Darken `min(b,f)`, Lighten `max(b,f)`.
5. **Channel.** `RGB` blends R, G, B and A with the mode; `Red` / `Green` / `Blue` blend only that channel and copy the other channels from the background; `Alpha` blends only alpha; `Luma` blends Rec.709 luminance of the two layers and adds the resulting luma delta equally to background R, G and B (alpha from background).
6. **View.** `Output` = composite mixed with the untouched source by Mix with Original; `Foreground` = leveled/clipped source; `Background` = selected background. Views are also blended by Mix with Original in this implementation.
7. **Mix with Original.** `mix(result, source, mix_with_original/100)` on premultiplied RGBA; 0% = composite, 100% = source.

### Clean-room approximations and limits

- The public research notes list 20 controls (View; Background; Blend with Add, Subtract, Multiply, Screen, Difference, Darken, Lighten; Level; Black Clip; Channel; Mix with Original; GPU Rendering options) without formulas, option lists or defaults. The Background pop-up options (*Background Input*, *Transparent Black*, *Foreground*), Channel options (*RGB*, *Red*, *Green*, *Blue*, *Alpha*, *Luma*), the exact formulas, and all numeric defaults/ranges are clean-room choices.
- Blend math runs on premultiplied RGBA channels (the same model as `bcc_holdout_composite`); Multiply with a transparent foreground therefore yields a transparent/black pixel. Supply an opaque background for classic multiply results.
- Luma channel mode is a clean-room approximation: it shifts background RGB equally by the blended luminance delta rather than reconstructing chroma.
- GPU Rendering is accepted as a parity no-op; NinoCut renders deterministically on its host path. Mocha / Pixel Chooser / Compare Mode host controls are omitted.
- **Taps / fuel:** one shader pass, no loops; at most 8 channel reads per pixel (4 source + 4 optional background) and constant arithmetic. Bounded work, well inside the host budget (200M base + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group | Animatable |
| --- | --- | --- | --- | --- | --- |
| view | enum | Output | Output, Foreground, Background | Effect controls | no |
| background_source | enum | Background Input | Background Input, Transparent Black, Foreground | Effect controls | no |
| blend | enum | Add | Add, Subtract, Multiply, Screen, Difference, Darken, Lighten | Effect controls | no |
| level | float | 100 | 0..200 | Effect controls | yes |
| black_clip | float | 0 | 0..100 | Effect controls | yes |
| channel | enum | RGB | RGB, Red, Green, Blue, Alpha, Luma | Effect controls | no |
| mix_with_original | float | 0 | 0..100 | Effect controls | yes |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls | no |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| background | background | no | Optional background layer (RGBA8 premultiplied), sampled 1:1 at source pixel coordinates (x, y). Supply with --effect-input background=bg.png. When omitted, Background Input behaves as transparent black. |

## Presets

`add_fire`, `screen_soft`, `multiply_shadow`, `subtract_burn`, `difference_match`, `darken_clean`, `lighten_max`, `luma_only_add`, `half_mix`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_math_composite --check --json
Build.exe --dir plugins/bcc_math_composite --out dist/bcc_math_composite.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_math_composite --effect-preset screen_soft --effect-input background=plate.png`. MIT license.
