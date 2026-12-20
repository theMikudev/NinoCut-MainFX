# BCC+ Optical Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_optical_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Optical Dissolve** (BCC Key and Blend), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the A-side (outgoing) clip; the required input **`to`** is the B-side (incoming) clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `opacity <= 0` returns the A-side source; if the `to` input is unavailable the A-side also passes through. `opacity >= 100` returns the B-side `to` input. All three are early-outs.
2. **Optical response.** For the B-side pixel, the straight (unpremultiplied) Rec.709 luminance `L` is computed. The local power exponent is `e = power^(2*L - 1)`: bright B areas get `e = power` (> 1 for the default power 2) and therefore arrive earlier, dark B areas get `e = 1/power` and arrive later, mid-gray B areas get `e = 1` (linear). `power = 1` makes the exponent 1 everywhere, i.e. a plain linear crossfade.
3. **Weight.** With `p = opacity/100`, the B-side weight is `w = 1 - (1 - p)^e`, and the A/B pixels are mixed in premultiplied RGBA: `out = A + (B - A) * w`.
4. **Result properties.** Monotonic in Opacity for every pixel, exactly A at 0% and exactly B at 100%, never overshoots either input.

### Clean-room approximations and limits

- The public research notes list only Opacity, GPU Rendering and its options for this filter, and describe it as using "a power function to emulate an optical film dissolve" where "bright areas on the B side appear earlier than darker areas". The specific power law `w = 1-(1-p)^(power^(2L-1))`, the clean-room **Power** control, and all defaults/ranges are MainFX choices; no official formula or numeric default is published.
- The dissolve is applied to premultiplied RGBA with nearest 1:1 sampling of `to`; no blur, displacement, grain or host Mocha/Compare/Mix-with-Original controls are included.
- GPU Rendering is accepted as a parity no-op.
- **Taps / fuel:** one shader pass, no loops; at most 8 channel reads per pixel (4 source + 4 `to`) plus one `pow` per pixel for the exponent and one for the weight. Constant bounded work, far inside the host fuel budget.

## Parameters

| Name | Type | Default | Range / Options | Group | Animatable |
| --- | --- | --- | --- | --- | --- |
| opacity | float | 0 | 0..100 | Effect controls | yes |
| power | float | 2 | 0.25..8 | Effect controls | yes |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls | no |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming B-side clip (RGBA8 premultiplied) that the source dissolves into, sampled 1:1 at (x, y). Supply with --effect-input to=clipB.png. If omitted at render time, the A-side source passes through unchanged. |

## Presets

`start`, `quarter`, `halfway`, `three_quarter`, `complete`, `linear_half`, `highlight_bloom`, `gentle_film`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_optical_dissolve --check --json
Build.exe --dir plugins/bcc_optical_dissolve --out dist/bcc_optical_dissolve.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_optical_dissolve --effect-preset halfway --effect-input to=clipB.png`. MIT License.
