# Gradient Wipe

NinoCut MainFX effect `com.themikudev.mainfx.gradient_wipe` (After Effects 27.0.1 Transition, catalog `fx-native-gradient-wipe`). It is a transition revealing the underlying image input **`to`**; **source** is the outgoing image. The required second extra input **`gradient`** is the gradient layer (supply with `--effect-input to=<path> --effect-input gradient=<path>`).

## Behavior and formulas

- Gradient luminance is Rec.709 luma of the bilinearly sampled premultiplied gradient pixel: `lum = 0.2126*r + 0.7152*g + 0.0722*b`. Transparent gradient pixels therefore count as black (reveal early). With **Invert Gradient** `v = 1 - lum`, otherwise `v = lum`.
- `c = clamp(completion, 0, 100) / 100`. At `c <= 1e-6` the source is shown unchanged (mask 0); at `c >= 1 - 1e-6` the `to` image is shown fully (mask 1).
- Softness `s = clamp(softness, 0, 100) / 100`:
  - `s = 0`: hard per-pixel cutoff `mask = (v <= c) ? 1 : 0`.
  - `s > 0`: `mask = 1 - smoothstep(c - s, c, v)`. Pixels with `v >= c` are still source; pixels with `v <= c - s` are fully replaced by `to`; pixels in between are a smooth blend. At 100% softness the band spans the whole 0..1 luminance range.
- Final output is a premultiplied RGBA mix: `out = mix(source, to, mask)` per channel including alpha.

### Gradient Placement and same-size assumption

The DSL does not expose the pixel dimensions of extra inputs. `gradient_width` / `gradient_height` declare the gradient image size; `0` means "same as the source frame" (the default). When both images are the same size, **Stretch Gradient To Fit** and **Center Gradient** both map 1:1 and **Tile Gradient** yields a single tile; the modes differ when you set a smaller `gradient_width`/`gradient_height`.

| Placement | Mapping (`gw`, `gh` = effective gradient size) | Filter / edge |
| --- | --- | --- |
| Stretch Gradient To Fit | `gx = x*(gw-1)/(width-1)`, `gy = y*(gh-1)/(height-1)` | Bilinear, clamp edge |
| Center Gradient | `gx = x-(width-gw)/2`, `gy = y-(height-gh)/2` | Bilinear inside `0..gw-1, 0..gh-1`; outside the gradient layer luma is 0 (black, reveals early) |
| Tile Gradient | `gx = mod(x, gw)`, `gy = mod(y, gh)` | Bilinear, repeat wrap |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image. |
| to | image | yes | Incoming image revealed by the wipe. |
| gradient | map | yes | Gradient layer image whose luminance drives the wipe order. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Progress of the transition; 0 shows source, 100 shows the full to image. |
| softness | float | 10 | 0..100 (percent) | Width of the semitransparent progress band. 0 = hard per-pixel cutoff, 100 = full luminance range ramps across each completion value. |
| gradient_placement | enum | "Stretch Gradient To Fit" | Tile Gradient, Center Gradient, Stretch Gradient To Fit | How gradient-layer pixels map to source pixels. |
| invert_gradient | bool | false | bool | Lighter gradient pixels reveal earlier instead of darker ones. |
| gradient_width | int | 0 | 0..16384 (pixels) | Pixel width of the gradient image for Tile/Center placement. 0 = assume same width as source. |
| gradient_height | int | 0 | 0..16384 (pixels) | Pixel height of the gradient image for Tile/Center placement. 0 = assume same height as source. |

## Presets
- **quarter**: 25% revealed with a soft luminance edge (stretched same-size gradient).
- **half_inverted**: 50% revealed with inverted gradient so light gradient pixels go first.
- **tile_half**: 50% revealed with a tiled half-size gradient tile.
- **center_hard**: Hard-edged reveal using a centered half-size gradient layer.
- **full**: Fully on the to image.

## Notes and limits
Adobe documents the behavior and the three placement modes but not numeric defaults, ranges or the luminance-space formula; NinoCut uses Rec.709 luma, completion default 0, softness default 10% and the formulas above. `gradient_width`/`gradient_height` are NinoCut-only helper controls (0..16384 px) needed because extra-input dimensions are not visible to the shader; maximum useful size is the host max dimension (16384). Sampling is three bilinear taps per pixel on the gradient layer plus one bilinear tap per channel on `to`, well inside the 200M fuel budget.