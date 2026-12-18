# 3D Glasses

NinoCut MainFX effect `com.themikudev.mainfx.3d_glasses` (After Effects 27.0.1 Perspective, catalog `fx-native-3d-glasses`).

3D Glasses combines two same-size eye views into one stereoscopic output: the effect's **source layer is the Left View** and the required extra image input **`right` is the Right View**. **Swap Left-Right** interchanges them for every mode. Output is `rgba8` at the source dimensions; all sampling is premultiplied RGBA bilinear (nearest-in-pixel layout scaling uses the pixel center formula below).

**Same-size input assumption:** NinoCut delivers the `right` input at its own dimensions; the shader assumes it matches the source (width x height) and samples it with the source's width and height. It does not auto-resize the right view and does not need it to be visible in a composition. Apply the effect to only one layer.

## Formula (explicit NinoCut definition)

Let `W = width`, `H = height`, and `conv`, `val` be the Scene Convergence and Vertical Alignment offsets in pixels. With Units = `% of Source`, `conv = value * W / 100` and `val = value * H / 100`; with Pixels they are used directly (clamped to +/-10000 px). Units, Scene Convergence and Vertical Alignment apply only when 3D View is not Stereo Pair or Over Under.

1. **Sampling slots.** The left-eye slot samples at `(x + conv/2, y + val/2)` and the right-eye slot at `(x - conv/2, y - val/2)` (positive conv pushes the views apart horizontally, positive val shifts the left view up and right view down). Samples outside `[0, W-1] x [0, H-1]` are transparent (no edge pixel duplication, matching the documented convergence edge behavior). Without Swap, the left-eye slot reads `source` and the right-eye slot reads `right`; Swap reverses this.
2. **Stereo Pair (Side by Side):** the left half of the output shows the left-eye slot and the right half the right-eye slot. Each half maps its pixel centers across the full source: for a pixel in a half at local coordinate `q` (0-based within the half, width `W/2`), the source x is `clamp(((q + 0.5) / (W/2)) * W - 0.5, 0, W-1)`; y is unchanged. Convergence/Vertical Alignment are disabled. Swap gives cross-eyed output.
3. **Over Under:** the top half shows the left-eye slot and the bottom half the right-eye slot, using the same center mapping vertically over `H/2` and unchanged x. Convergence/Vertical Alignment are disabled.
4. **Interlace Upper L Lower R:** even rows (`mod(floor(y), 2) < 0.5`, the upper/first field) come from the left-eye slot and odd rows from the right-eye slot (Swap switches the fields). The offsets above are still applied.
5. **Anaglyph modes** use Rec.709 luminance `Y = 0.2126 R + 0.7152 G + 0.0722 B` of the premultiplied views (so each eye's alpha is already baked into its channel) and output alpha `max(aLeft, aRight)`:
   - **Red Green LR:** `(R, G, B) = (Yright, Yleft, 0)` (right view tinted red, left view green).
   - **Red Blue LR:** `(R, G, B) = (Yright, Yleft, Yleft)` (right view red, left view cyan = green + blue; cyan filters red more efficiently than pure blue, as Adobe notes).
   - **Balanced modes:** with `k = clamp(Balance, 0, 200) / 100`, common luminance `g = k * min(Yright, Yleft)` is subtracted from both eye luminances and clamped to 0: `Yright' = max(Yright - g, 0)`, `Yleft' = max(Yleft - g, 0)`, then the same tint formulas apply. `k = 0` leaves the view unbalanced, `k = 1` removes common shadow/ghost luminance, and `k > 1` over-subtracts (saturated output or reversed shadow), matching the documented Balance behavior.
   - **Balanced Colored Red Blue:** uses original RGB channels directly: `(R, G, B) = (right.r, left.g, left.b)`; Balance subtracts `leak = k * min(right.r, 0.5 * (left.g + left.b))` from those three channels (clamped to 0). This preserves color while allowing ghosting/balance control.

Every output channel is clamped so premultiplied RGB never exceeds output alpha.

## Defaults and NinoCut choices

Adobe documents the controls and mode behavior but not numeric defaults or ranges. NinoCut defaults: Scene Convergence 0, Vertical Alignment 0, Units Pixels, Swap Left-Right off, 3D View `Stereo Pair (Side by Side)`, Balance 0. Ranges: offsets -1000..1000, Balance 0..200 (percent-equivalent, where 100 = k 1.0). The documented modes are implemented under their AE names; "Red Blue" is the red/cyan anaglyph.

## Parameters

${paramsTable(params)}

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| right | image | yes | Right View layer; must have the same pixel dimensions as the source (Left View). Output is same-size. |

## Limits and edge cases

- Single pass, up to 8 bilinear channel lookups per pixel (2 views x RGBA); no loops. Fuel budget 200M per frame is ample.
- Scene Convergence and Vertical Alignment are ignored in Stereo Pair and Over Under, as documented. Animating Scene Convergence may cause erratic motion, as Adobe warns.
- Animated Balance only affects Balanced modes; animated offsets move both views continuously.
- Interlace uses even/odd rows rather than field metadata because NinoCut effect plugins receive progressive RGBA frames; de-interlace interlaced stereoscopic sources before applying the effect, as Adobe recommends.
- Content shifted by convergence/vertical alignment outside the frame becomes transparent; scale the layer to avoid vacant edges.

## Presets

${presets.map(p => '- **' + p.name + '**: ' + p.description).join('\n')}

## Build

`Build.exe --dir plugins\3d_glasses --check --json` then `Build.exe --dir plugins\3d_glasses --json`.
License MIT. Original NinoCut DSL v3 implementation.
