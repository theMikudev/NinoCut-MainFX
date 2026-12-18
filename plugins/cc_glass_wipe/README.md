# CC Glass Wipe

NinoCut MainFX effect `com.themikudev.mainfx.cc_glass_wipe` (After Effects 27.0.1 Transition -> Cycore -> CC Glass Wipe, catalog `fx-native-cc-glass-wipe`). Two-input transition: **source** is the outgoing layer, **`to`** (Layer to Reveal, `--effect-input to=<image>`) is the incoming image, and **`gradient`** (Gradient Layer, role map, `--effect-input gradient=<image>`) is the luminance map that shapes the melt.

## Behavior and formulas

1. **Gradient luminance**: `L(x, y) = 0.2126*R + 0.7152*G + 0.0722*B` of the `gradient` input sampled at pixel-snapped nearest taps (filter 0; at integer coordinates identical to bilinear) at pixel coordinates 1:1 with the frame (clamped edges).
2. **Softness** `s` px: if `s > 0.001`, the luminance is blurred by a 5-tap cross kernel with taps at `(x±s, y)` and `(x, y±s)`: `g = (4*L(x,y) + 2*(L(x+s,y) + L(x-s,y) + L(x,y+s) + L(x,y-s))) / 12`; otherwise the center tap is used. `g` is the clamped blurred luminance in 0..1.
3. **Reveal mask** with `c = clamp(Completion, 0, 100) / 100` and `band = clamp(0.03 + 0.5*s / max(width, height), 0.01, 0.25)`:
   - `c <= 1e-6`: `m = 0` (source only); `c >= 1 - 1e-6`: `m = 1` (to only).
   - otherwise `m = 1 - smoothstep(c - band, c + band, g)`: dark gradient pixels (`g < c`) reveal `to` first, bright pixels keep the source until Completion reaches them.
4. **Glass displacement**: the raw gradient luminance central differences give `gx = clamp((L(x+1,y) - L(x-1,y)) * width / 2, -1, 1)`, `gy = clamp((L(x,y+1) - L(x,y-1)) * height / 2, -1, 1)`. With `D = Displacement Amount` px, the source is sampled bilinearly at `(x + gx*D*(1-m), y + gy*D*(1-m))` (clamped). The shift is strongest away from revealed areas and fades to zero as the wipe front passes, so the outgoing layer refracts like glass while it melts away.
5. **Output**: premultiplied RGBA `mix(sourceSample, to, m)`.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image. |
| to | image | required | Layer to Reveal: image shown where the gradient reveals it. |
| gradient | map | required | Gradient Layer whose luminance is the displacement and reveal map. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Completion percentage of the wipe; animate 0..100 to melt the source away. 0 = source only, 100 = to only. |
| softness | float | 4 | 0..100 (pixels) | Blur radius applied to the Gradient Layer before it drives reveal and displacement. Higher values remove small details and smooth the transition. |
| displacement_amount | float | 25 | 0..500 (pixels) | Maximum glass-like refraction shift of the outgoing source along the gradient luminance direction. |

## Presets
- **quarter**: Completion 25, Softness 4 px, Displacement 25 px.
- **half**: Completion 50, Softness 6 px, Displacement 35 px.
- **soft_glass**: Completion 45, Softness 16 px, Displacement 60 px (smooth, deep glass).
- **no_displacement**: Completion 50, Softness 8 px, Displacement 0 px (pure luminance wipe).
- **full**: Completion 100 (to image only).

## Notes and limits
Adobe/Cycore document Completion, Layer to Reveal, Gradient Layer, Softness and Displacement Amount but publish no defaults, ranges or underlying math. NinoCut defaults (Completion 0, Softness 4 px, Displacement Amount 25 px), the 5-tap cross blur, the luminance band mask and the gradient-direction refraction are documented NinoCut choices. Gradient Layer is mapped 1:1 to frame pixel coordinates because NinoCut cannot read extra-input dimensions; pre-scale a differently sized gradient to the frame size. Per-pixel cost is at most 9 gradient luminance taps (center, 4 blur taps, 4 central-difference taps) + 2 image taps; closed-form. Presets fit the 200M fuel budget at 64x64; large frames with high Softness use more fuel.
