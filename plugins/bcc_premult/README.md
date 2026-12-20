# BCC Premult

NinoCut MainFX effect `com.themikudev.mainfx.bcc_premult` (catalog `fx-bcc-bcc-premult`). Clean-room remake of the documented **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC Premult** filter, implemented only from public research notes (`research/docs/bcc/bcc-premult.md`, `research/parts/third_continuum.md`). No vendor source code, binaries, or presets were used.

## Behavior and clean-room notes

The public documentation describes BCC Premult as setting the color channels of all transparent pixels to a selected color (**Premult With Color**), so that later image operations mix a controlled color into empty areas instead of the old background fringe. Only one control is documented; no numeric default, units, or exact internal formula are published.

NinoCut model (exact for this plugin):

- Let `(r,g,b,a)` be the premultiplied RGBA sample, each clamped to 0..1.
- If `a <= 0.0001` (fully transparent): output RGB = **Premult With Color** (straight RGB parsed from the color parameter; any color alpha component is ignored), output alpha = 0.
- Otherwise (semi-transparent or opaque): output = source, unchanged.
- Colors are clamped to 0..1; output is RGBA8, same dimensions.
- Default **Premult With Color** is `#000000` (a clean-room choice; the vendor does not publish a default). The control description in the vendor docs ("Sets the color that will be removed") is ambiguous; the plugin follows the documented filter function (sets transparent-pixel RGB to the selected color) and treats the color as the fill color stored under zero alpha.

**Premultiplied-output caveat:** NinoCut passes premultiplied RGBA8. Writing a non-zero RGB under alpha 0 does not change how the result is alpha-over composited (RGB is ignored at alpha 0), but it does control the color that blur/scale/resampling afterwards will pull into edges, and it is visible if the stored RGBA is inspected directly. Black is the neutral choice.

## Inputs

None beyond the implicit `source` input.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| premult_with_color | color | "#000000" | color (`#rrggbb`, `#rrggbbaa`, or 3/4 numbers) | Color written into RGB of fully transparent pixels (alpha <= 0.0001). Alpha component ignored. |

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `black_premult` | Fill transparent pixels with black, the neutral premultiplied zero. | `{"premult_with_color":"#000000"}` |
| `white_premult` | Fill transparent pixels with white to avoid dark fringes after resampling. | `{"premult_with_color":"#ffffff"}` |
| `gray_premult` | Fill transparent pixels with mid gray. | `{"premult_with_color":"#808080"}` |
| `green_premult` | Fill transparent pixels with pure chroma-key green. | `{"premult_with_color":"#00ff00"}` |
| `blue_premult` | Fill transparent pixels with pure blue. | `{"premult_with_color":"#0000ff"}` |
| `warm_premult` | Fill transparent pixels with copper. | `{"premult_with_color":"#cc7a4d"}` |

## Performance and fuel

Single pass, one branch per pixel, zero neighbor taps and zero loops. Fully transparent pixels only perform four parameter reads; opaque pixels are a pass-through. Fuel use is negligible at any resolution (well below the scaled host budget of `200,000,000 + 1024 * width * height`). Deterministic, non-temporal, output RGBA8 at source dimensions.

## Build

`Build.exe --dir plugins\bcc_premult --check --json` then `Build.exe --dir plugins\bcc_premult --out <wave6>\bcc_premult\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation. Results are a clean-room interpretation and are not pixel-identical to Boris FX Continuum.
