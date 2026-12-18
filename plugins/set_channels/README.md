# Set Channels

NinoCut MainFX effect `com.themikudev.mainfx.set_channels` (After Effects 27.0.1 Channel, catalog `fx-native-set-channels`).

Copies channels from control layers into the red, green, blue and alpha channels of the effect layer. The effect layer (**Effect Layer**) is the plugin's own source input; up to four optional image inputs act as control layers (**Red Source Layer**, **Green Source Layer**, **Blue Source Layer**, **Alpha Source Layer**). All four output channels read original values before anything is written, so swaps (R<->B) and cross-channel copies are order-independent.

## Parameter design

For each output channel (Red, Green, Blue, Alpha) the manifest declares two enums in that channel's group:

| Output | Layer selector (enum) | Channel selector (enum) |
| --- | --- | --- |
| Red | `take_red_from` — Effect Layer, Red Source Layer, Green Source Layer, Blue Source Layer, Alpha Source Layer, Off; default **Effect Layer** | `take_red_channel` — Red, Green, Blue, Alpha, Luminance; default **Red** |
| Green | `take_green_from` — same options; default **Effect Layer** | `take_green_channel` — same options; default **Green** |
| Blue | `take_blue_from` — same options; default **Effect Layer** | `take_blue_channel` — same options; default **Blue** |
| Alpha | `take_alpha_from` — same options; default **Effect Layer** | `take_alpha_channel` — same options; default **Alpha** |

Evaluation per output channel:

1. **Off** writes constant 0 for that output channel (the channel selector is ignored).
2. Otherwise the layer selector picks the sampled premultiplied RGBA of **Effect Layer** (the source frame at the current pixel) or of the named optional image input, sampled at the current pixel coordinates with bilinear filtering and clamp wrap: `input_r/g/b/a("<name>", x, y, 1.0, 0.0)`.
3. The channel selector picks one of that layer's stored channels: **Red** (R), **Green** (G), **Blue** (B), **Alpha** (A), or **Luminance** = `clamp(0.2126*R + 0.7152*G + 0.0722*B, 0, 1)` computed from the layer's stored premultiplied RGB (Rec.709 weights, same convention as Shift Channels).
4. Each output value is clamped to 0..1 and written as RGBA8 premultiplied output. Channel copying does not re-premultiply: e.g. using Luminance as alpha changes coverage while RGB remains the copied values, which is standard Set Channels behavior.

With default parameters every channel reads its own channel from the Effect Layer, so the effect is an exact identity and needs no extra inputs.

## Optional inputs and missing-input behavior

| Input | Role | Required | Description |
| --- | --- | --- | --- |
| `red_source` | image | no | Control layer for **Red Source Layer** (`--effect-input red_source=<image>`). |
| `green_source` | image | no | Control layer for **Green Source Layer** (`--effect-input green_source=<image>`). |
| `blue_source` | image | no | Control layer for **Blue Source Layer** (`--effect-input blue_source=<image>`). |
| `alpha_source` | image | no | Control layer for **Alpha Source Layer** (`--effect-input alpha_source=<image>`). |

All four inputs are declared with `"required": false`. In the NinoCut 1.5.1 runtime an image input that is not supplied samples as transparent black `(0, 0, 0, 0)` at every pixel. The DSL has no input-presence query, and a supplied control layer may legitimately contain transparent-black pixels, so the shader cannot distinguish "input omitted" from "this pixel is zero". Consequence: if a layer selector names a source layer that was not supplied with `--effect-input`, that output channel writes 0 (the same result as **Off**). Automatic fallback to the source layer is therefore not implemented, because it would require guessing and could corrupt legitimate transparent-black pixels in a supplied control layer. The default **Effect Layer** selection always uses the source input. Supply every control layer you reference, for example:

```pwsh
ninocut render start project.json --output out.png --frame 0 --session-id <ID> \
  --effect-plugin com.themikudev.mainfx.set_channels \
  --effect-preset luma_to_blue --effect-input red_source=.\looks\luma_control.png --json
```

Control layers are sampled in the source frame's pixel coordinate space; use images matching the rendered frame's dimensions (and layer placement/transform is not applied). Missing inputs are never an error because they are optional.

## After Effects reference

After Effects 27.0.1 -> Channel -> Set Channels (catalog `fx-native-set-channels`). Adobe documents that Set Channels copies channels from control layers to the red, green, blue and alpha channels of the effect layer, gives the example of using a control layer's luminance values as the blue channel of the effect layer, and lists 8/16/32-bpc, GPU acceleration and multi-frame rendering support. The consulted official sources do not name individual controls, defaults, ranges or channel enumerations; the two-enum-per-channel design above is NinoCut's explicit model of the documented behavior.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| take_red_from | enum | "Effect Layer" | Effect Layer, Red Source Layer, Green Source Layer, Blue Source Layer, Alpha Source Layer, Off | Layer (or Off) supplying the red output channel: Effect Layer (the plugin source input), Red/Green/Blue/Alpha Source Layer (optional image inputs), or Off (writes 0). |
| take_red_channel | enum | "Red" | Red, Green, Blue, Alpha, Luminance | Channel read from the selected layer for the red output: Red, Green, Blue, Alpha, or Luminance (Rec.709 luma of stored premultiplied RGB, clamped 0..1). Ignored when the source is Off. |
| take_green_from | enum | "Effect Layer" | Effect Layer, Red Source Layer, Green Source Layer, Blue Source Layer, Alpha Source Layer, Off | Layer (or Off) supplying the green output channel: Effect Layer (the plugin source input), Red/Green/Blue/Alpha Source Layer (optional image inputs), or Off (writes 0). |
| take_green_channel | enum | "Green" | Red, Green, Blue, Alpha, Luminance | Channel read from the selected layer for the green output: Red, Green, Blue, Alpha, or Luminance (Rec.709 luma of stored premultiplied RGB, clamped 0..1). Ignored when the source is Off. |
| take_blue_from | enum | "Effect Layer" | Effect Layer, Red Source Layer, Green Source Layer, Blue Source Layer, Alpha Source Layer, Off | Layer (or Off) supplying the blue output channel: Effect Layer (the plugin source input), Red/Green/Blue/Alpha Source Layer (optional image inputs), or Off (writes 0). |
| take_blue_channel | enum | "Blue" | Red, Green, Blue, Alpha, Luminance | Channel read from the selected layer for the blue output: Red, Green, Blue, Alpha, or Luminance (Rec.709 luma of stored premultiplied RGB, clamped 0..1). Ignored when the source is Off. |
| take_alpha_from | enum | "Effect Layer" | Effect Layer, Red Source Layer, Green Source Layer, Blue Source Layer, Alpha Source Layer, Off | Layer (or Off) supplying the alpha output channel: Effect Layer (the plugin source input), Red/Green/Blue/Alpha Source Layer (optional image inputs), or Off (writes 0). |
| take_alpha_channel | enum | "Alpha" | Red, Green, Blue, Alpha, Luminance | Channel read from the selected layer for the alpha output: Red, Green, Blue, Alpha, or Luminance (Rec.709 luma of stored premultiplied RGB, clamped 0..1). Ignored when the source is Off. |

## Presets

| Preset | Description |
| --- | --- |
| `luma_to_blue` | Blue output reads Luminance from Red Source Layer; other channels stay identity. Needs `--effect-input red_source=<image>`. |
| `alpha_from_luma` | Alpha output reads Luminance from Effect Layer; RGB stay identity. |
| `mono_from_red` | Red, Green and Blue outputs read Luminance from Red Source Layer; alpha stays Effect Layer Alpha. Needs `--effect-input red_source=<image>`. |
| `swap_red_blue` | Red output reads Blue and Blue output reads Red from Effect Layer; G and A stay identity. |

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\set_channels' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\set_channels' --json
```

License MIT. Original NinoCut DSL v3 implementation.
