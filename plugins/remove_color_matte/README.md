# Remove Color Matting

NinoCut MainFX effect `com.themikudev.mainfx.remove_color_matte` (After Effects 27.0.1 Channel, catalog `fx-native-remove-color-matting`; formerly known as Unmultiply).

Removes the contribution of a matte/background color that was premultiplied into semi-transparent pixels, removing color fringes (halos) that would otherwise appear when the layer is composited over a different background. It does not create alpha from color (unlike Unmult / Knoll Unmult); alpha is left unchanged.

## Exact formula (premultiplied RGBA pipeline)

Input is premultiplied RGBA: RGB = P, alpha = a (0..1). Let B = **Background Color** straight RGB (the `#rrggbbaa` alpha component, if any, is ignored).

- Matte weight: `w = 1 - a`
- Raw output RGB: `P' = P - w * B = P - (1 - a) * B`
- Recovered straight foreground color: `F = (P - (1 - a) * B) / a = P' / a` (for a > 0)
- Output alpha: `a' = a` (unchanged, clamped 0..1)

Derivation: if a foreground color F with coverage a was observed/premultiplied over background B, the premultiplied pixel is `P = a*F + (1 - a)*B`. Solving for F gives `F = (P - (1 - a)*B) / a`. NinoCut's plugin ABI consumes and produces premultiplied RGBA, so the plugin writes the re-premultiplied result `a*F = P - (1 - a)*B` into RGB. This equals unpremultiplying (`C = P/a`), removing the premultiplied background (`(C - (1 - a)*B) / a`), and multiplying by a again. Compositing the result over a new background D yields `P' + (1 - a)*D = a*F + (1 - a)*D`, with no trace of B.

### Worked examples

- **White matte, semi-transparent pixel:** a = 0.5, B = white (1,1,1), input P = (0.6, 0.7, 0.8) (which is 0.5*(0.2,0.4,0.6) + 0.5*(1,1,1)). Output RGB = P - 0.5*(1,1,1) = **(0.1, 0.2, 0.3)**, alpha stays **0.5**. Straight foreground = output / 0.5 = (0.2, 0.4, 0.6), the original F. Quantized to RGBA8: (26, 51, 77, 128) before rounding conventions.
- **Black matte:** B = (0,0,0) gives P' = P. Black contributes nothing to a premultiplied matte, so Remove Color Matting with black is an identity for in-range input (and the `black_matte` preset reflects this).
- **Opaque pixel:** a = 1 gives P' = P.
- **Fully transparent pixel:** a = 0 gives P' = P - B. For P = (0,0,0) and white B this is (-1,-1,-1), which clamps to (0,0,0) when Clip HDR Values is on.
- **Green fringe:** a = 0.5, B = green (0,1,0), P = (0.4, 0.65, 0.3) gives P' = (0.4, 0.15, 0.3), removing the (0, 0.5, 0) green matte contribution.

### Clip HDR Values

- **On (default):** each raw output RGB channel is clamped to 0..1 before writing, so negative results (common when the matte color is brighter than the pixel) and values above 1 become 0 and 1.
- **Off:** raw values are written unclamped inside the shader (allowing negative or >1 results in the float expression), but this plugin's declared output is RGBA8, whose quantization still maps values to 0..1. Values above 1 can only arise from out-of-range background colors or HDR float data, not from in-range RGBA8 input. AE's 32-bpc unclipped output range is therefore not preserved end-to-end by NinoCut's RGBA8 output format; the checkbox faithfully controls the shader's clamp step.

Alpha is always passed through unchanged (clamped 0..1), including fully transparent pixels.

## After Effects reference

After Effects 27.0.1 -> Channel -> Remove Color Matting (catalog `fx-native-remove-color-matting`; previously Unmultiply). Adobe documents **Background Color** (the matte/new background color used when unpremultiplying) and **Clip HDR Values** (deselect to allow color values outside 0.0-1.0 in 32-bpc color), 8/16/32-bpc support, and describes the effect as unpremultiplying color channels and removing the background color's contribution for areas of partial transparency. The consulted sources do not document numeric defaults for either control.

## NinoCut choices (Adobe does not document defaults or formula details)

- Background Color default is `#000000` (black); Clip HDR Values default is `true` (on).
- Exact premultiplied formula as derived above: `outRGB = inRGB - (1 - alpha) * backgroundRGB`, alpha unchanged, with optional 0..1 clamp controlled by Clip HDR Values.
- Color is read as straight (unassociated) RGB from the color parameter; an alpha component in `#rrggbbaa` or 4-number form is ignored.
- Output is RGBA8, same dimensions.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| background_color | color | "#000000" | color | Matte/background color previously premultiplied into semi-transparent pixels (#rrggbb, #rrggbbaa, or 3/4 numbers; the alpha component is ignored). NinoCut default: black #000000; AE default is not documented in the consulted sources. |
| clip_hdr_values | bool | true | bool | Clamp output RGB to 0..1 after matte removal. When off, out-of-range values pass through the float expression unclamped, but this plugin's RGBA8 output still quantizes them. NinoCut default: on; AE default is not documented in the consulted sources. |

## Presets

| Preset | Description |
| --- | --- |
| `black_matte` | Background Color #000000, Clip HDR Values on. Identity for in-range premultiplied input (black adds no fringe). |
| `white_matte` | Background Color #ffffff, Clip HDR Values on. Removes white fringe from semi-transparent edges and clamps to 0..1. |
| `green_matte` | Background Color #00ff00, Clip HDR Values on. Removes pure-green screen fringe from semi-transparent edges and clamps to 0..1. |
| `white_matte_unclipped` | Background Color #ffffff, Clip HDR Values off. Leaves raw values unclamped in the shader; RGBA8 output still quantizes to 0..1. |

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\remove_color_matte' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\remove_color_matte' --json
```

License MIT. Original NinoCut DSL v3 implementation.
