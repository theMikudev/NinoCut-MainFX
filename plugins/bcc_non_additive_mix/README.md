# BCC+ Non-Additive Mix

NinoCut MainFX effect `com.themikudev.mainfx.bcc_non_additive_mix` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Non-Additive Mix** (BCC Key and Blend), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the foreground clip. The optional **`background`** input is the background layer. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Early-out.** `mix_with_original >= 100` returns the source unchanged without reading the background.
2. **Foreground Black Clip.** The source is scaled by `clamp((luma - black_clip/100) / (1 - black_clip/100), 0, 1)`; RGB and alpha are multiplied by that factor (dark foreground pixels become black / transparent).
3. **Background selection.** `background_source` = *Background Input* samples the optional `background` input 1:1 at `(x, y)` (transparent black if absent); *Transparent Black* uses `(0,0,0,0)`; *Foreground* uses an unmodified copy of the source.
4. **Non-additive luminance-priority mix.** With `t = mix/100`, foreground premultiplied luma `Lf`, background premultiplied luma `Lb`:
   - dominance `d = Lf / (Lf + Lb + 1e-6)` (0.5 when both layers are equally bright);
   - foreground weight `w = t*(d+0.25) / (t*(d+0.25) + (1-t)*(1-d+0.25))`;
   - result = `mix(background, foreground, w)` on premultiplied R, G, B and A.
   Equal-luminance pixels crossfade linearly (`w = t`); the brighter source takes over earlier as Mix rises, the darker source later. The result is always a convex combination of the two layers, never a sum, so highlights are retained without additive blow-out. At Mix 0% the background is shown, at Mix 100% the foreground.
5. **View.** `Output` = mix blended with the untouched source by Mix with Original; `Foreground` = black-clipped source; `Background` = selected background. Views are also blended by Mix with Original.
6. **Mix with Original.** `mix(result, source, mix_with_original/100)` on premultiplied RGBA; 0% = mix result, 100% = source.

### Clean-room approximations and limits

- The public research notes list 13 controls (View; Background; Mix; Black Clip; Mix with Original; GPU Rendering options) and describe the filter only as combining two images "by controlling their luminance levels relative to one another along with a set mix percentage" for smoke/fire over another image. The Background pop-up options, the luminance-priority weight formula (including its 0.25 softening constant), and all defaults/ranges are clean-room choices; no official formula or numeric default is published.
- With no background input (transparent black), Output reduces to the black-clipped foreground weighted by Mix.
- GPU Rendering is accepted as a parity no-op; Mocha / Pixel Chooser / Compare Mode host controls are omitted.
- **Taps / fuel:** one shader pass, no loops; at most 8 channel reads per pixel (4 source + 4 optional background) and constant arithmetic. Bounded work, well inside the host budget.

## Parameters

| Name | Type | Default | Range / Options | Group | Animatable |
| --- | --- | --- | --- | --- | --- |
| view | enum | Output | Output, Foreground, Background | Effect controls | no |
| background_source | enum | Background Input | Background Input, Transparent Black, Foreground | Effect controls | no |
| mix | float | 50 | 0..100 | Effect controls | yes |
| black_clip | float | 0 | 0..100 | Effect controls | yes |
| mix_with_original | float | 0 | 0..100 | Effect controls | yes |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls | no |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| background | background | no | Optional background layer (RGBA8 premultiplied), sampled 1:1 at (x, y). Supply with --effect-input background=plate.png. When omitted, Background Input behaves as transparent black, so the mix reduces to foreground weighted by Mix. |

## Presets

`smoke_fire_50`, `fire_dominant`, `plate_favor`, `full_lighten`, `clean_black_clip`, `half_original`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_non_additive_mix --check --json
Build.exe --dir plugins/bcc_non_additive_mix --out dist/bcc_non_additive_mix.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_non_additive_mix --effect-preset smoke_fire_50 --effect-input background=plate.png`. MIT license.
