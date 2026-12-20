# BCC+ Sunset

NinoCut MainFX effect `com.themikudev.mainfx.bcc_sunset` — clean-room v3 implementation of **BCC+ Sunset** (Boris FX Continuum 2027, category *BCC Grads and Tints*).

Applies three photographic colour filters and blends them across the image with a directional gradient: Color 1 corresponds to the first/top third, Color 2 to the middle third and Color 3 to the last/lower third. Built only from public documentation; no vendor code was used.

## Documentation mapping

| Documented control / group | Implementation |
| --- | --- |
| View (Output / Grad) | `view`: Output renders the blended photographic filters; Grad shows the blended three-colour gradient layer over black, premultiplied by source alpha. |
| Color 1 / 2 / 3 → Color | `color_1`, `color_2`, `color_3`: filter colours for the first, middle and last gradient thirds. |
| Color 1 / 2 / 3 → Opacity | `opacity_1`, `opacity_2`, `opacity_3` 0..100%: strength of each colour within the blend, also removing it when 0. |
| Color groups → Presets | Host colour-preset menus are UI shortcuts; NinoCut exposes complete look presets at effect level instead (classic_sunset, golden_hour, magenta_dusk, tropical, desert_glow, blue_hour, diagonal_sunset, grad_preview). |
| Highlights → Preserve Highlights | `preserve_highlights` 0..100%; reduces filter weight on bright pixels. |
| Highlights → Exposure Compensation | `exposure_compensation` -4..4 stops; gain 2^stops applied to the filtered colour. |
| Grad → Type | `type`: Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip. |
| Grad → Size / Angle | `size` 0..100%, `angle` -180..180 degrees. |
| Grad → Corner Pin | `upper_left`, `upper_right`, `lower_right`, `lower_left` normalised vec2 corners. |
| Mix with Original | `mix_with_original` 0..100%; 0 = filtered, 100 = original. |
| GPU Rendering | `gpu_rendering` compatibility enum; NinoCut always computes in f32, so it has no visual effect. |

Boris FX does not publish numeric defaults, ranges or internal formulas. Defaults, bounds, presets and formulas below are clean-room choices. Mocha/Pixel Chooser masks, Compare Mode, FX Editor controls and host GPU/colour-management controls are omitted.

## Formulas (clean-room)

1. **Coordinates and corner pin.** Pixel centres `(pu, pv) = ((x+0.5)/width, (y+0.5)/height)`. Identity corners skip the solve; otherwise the forward bilinear quad map is inverted with 3 fixed Newton iterations, skipping steps with |det| <= 1e-6.
2. **Direction.** Base vector: Top-to-bottom `(0,1)`, Bottom-to-top `(0,-1)`, Left-to-right `(1,0)`, Right-to-left `(-1,0)`; strips use symmetric axes `(0,1)` / `(1,0)`. Angle rotates the vector. Linear coordinate `coord = 0.5 + proj/(2*ext)`; strip coordinate `|proj|/ext`, clamped 0..1. Coord 0 is the Color 1 end; coord 1 is the Color 3 end.
3. **Three colour thirds.** Smooth partition of unity over coord: `w1 = 1 - smoothstep(0, 1/3, coord)` (Color 1 at coord 0, gone by 1/3), `w3 = smoothstep(2/3, 1, coord)` (Color 3 from 2/3 to 1), and `w2 = 1 - w1 - w3` (Color 2 fills the middle third and cross-fades into the neighbours).
4. **Blended photographic filter.** `k_i = w_i * opacity_i/100`, `ksum = k1 + k2 + k3`, blended filter colour `FC = (k1*C1 + k2*C2 + k3*C3) / max(ksum, 1e-6)`.
5. **Graduated limit.** With `s = size/100`: `gm = 1 - smoothstep(0, s, coord)` when `s > 0`, else 0. Size 100 covers nearly the entire frame; smaller sizes limit the blend toward the Color 1 end and fade back to the original.
6. **Highlights and exposure.** Rec.709 source luma `Y`; `hp = 1 - preserve_highlights/100 * smoothstep(0.5, 1.0, Y)`; `ev = 2^exposure_compensation`. Filter weight `wf = clamp(ksum, 0, 1) * gm * hp`; final weight `w = wf * (1 - mix_with_original/100)`.
7. **Filtered colour and output.** `filtered = clamp(src * FC * ev, 0, 1)` per channel on straight RGB; `out = mix(src, filtered, w)`, re-premultiplied by source alpha.
8. **Grad view.** Displays `clamp(FC * ev, 0, 1) * wf`, premultiplied by source alpha. Mix with Original is not applied to the diagnostic view.

## Alpha and colour handling

Input/output are premultiplied RGBA8. Straight RGB is recovered by dividing by alpha when alpha > 1e-6 and clamped 0..1; output RGB is re-premultiplied by unchanged alpha. Transparent pixels output RGB 0. Colour values are clamped 0..1; any alpha in colour parameters is ignored.

## Caps, approximations and performance

- Single `shader` pass, zero texture taps. Neutral Output settings (size 0, all three opacities 0, or Mix with Original 100) return the source early; geometry and corner-pin iterations are skipped. Corner pin only iterates when corners differ from identity (3 fixed steps).
- **Three-colour gradient blending** is a clean-room interpretation: the public docs say three photographic filters correspond to the three thirds and are blended with a gradient, but do not publish the weight curve. A smooth shortest partition of unity is used so each colour dominates its third and cross-fades at the boundaries.
- **Size** limits the overall gradient toward the Color 1 edge, like the other graduated BCC+ filters; the vendor's exact geometric meaning is unpublished.
- **Colour Preset menus** inside each colour group are omitted because the preset names are not published; effect presets cover complete looks instead.
- Preserve Highlights uses a smoothstep over Rec.709 luma 0.5..1.0; Exposure Compensation is a linear-stop gain. Corner pin uses 3 Newton iterations for convex quads.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grad | Output shows the filtered image; Grad shows the blended three-colour gradient layer over black (premultiplied by source alpha) for positioning. |
| color_1 | color | "#ff8a3d" | colour | Photographic filter colour for the first third of the gradient (top third for Top-to-bottom). Clean-room default warm orange. |
| opacity_1 | float | 80 | 0..100 (percent) | Opacity of Color 1's photographic filter; 0 removes this colour from the blended gradient. |
| color_2 | color | "#ff4f7b" | colour | Photographic filter colour for the middle third of the gradient. Clean-room default rose pink. |
| opacity_2 | float | 70 | 0..100 (percent) | Opacity of Color 2's photographic filter; 0 removes this colour from the blended gradient. |
| color_3 | color | "#3f3fa8" | colour | Photographic filter colour for the last third of the gradient (lower third for Top-to-bottom). Clean-room default deep blue-violet. |
| opacity_3 | float | 75 | 0..100 (percent) | Opacity of Color 3's photographic filter; 0 removes this colour from the blended gradient. |
| preserve_highlights | float | 30 | 0..100 (percent) | Reduces the filter weight on bright pixels with a smoothstep over Rec.709 luma 0.5..1.0 so white areas stay white. |
| exposure_compensation | float | 0 | -4..4 (stops) | Brightens (positive) or darkens (negative) the filtered colour in stops to add back brightness lost to the filters; gain 2^stops. |
| type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Gradient direction (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left) or symmetric strip orientation (Horizontal Strip, Vertical Strip). |
| size | float | 100 | 0..100 (percent) | Extent of the gradient transition from the Color 1 end toward the untouched image; 100 spans the frame, 0 disables the effect. |
| angle | float | 0 | -180..180 (degrees) | Rotates the gradient direction vector around gradient-space centre. |
| upper_left | vec2 | [0,0] | normalised vec2 | Upper-left corner of the gradient quad in normalised layer coordinates (x right, y down). |
| upper_right | vec2 | [1,0] | normalised vec2 | Upper-right corner of the gradient quad. |
| lower_right | vec2 | [1,1] | normalised vec2 | Lower-right corner of the gradient quad. |
| lower_left | vec2 | [0,1] | normalised vec2 | Lower-left corner of the gradient quad. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result back toward the original source; 0 = fully filtered, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented Continuum GPU Rendering menu kept for control parity; NinoCut always computes in f32, so it does not change output. |

## Presets

| Preset | Description |
| --- | --- |
| classic_sunset | Warm orange top, rose-pink middle and deep blue-violet lower third blended top-to-bottom across the full frame. |
| golden_hour | Soft golden-amber through peach to muted plum for warm late-afternoon light. |
| magenta_dusk | Vivid coral, hot magenta and deep violet blended across the frame. |
| tropical | Golden-yellow, coral-red and ocean-teal blend with mild highlight protection and exposure recovery. |
| desert_glow | Straw-gold, burnt orange and dusty rose filters with stronger highlight preservation. |
| blue_hour | Cool periwinkle, slate-indigo and midnight navy blend for a twilight mood. |
| diagonal_sunset | Classic sunset colours rotated 35 degrees and blended 10% with the original source. |
| grad_preview | Diagnostic Grad view of the default three-colour sunset gradient over black. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_sunset' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_sunset' --out 'D:/fx/ninocut-fx-test/wave2/bcc_sunset/plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-sunset/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
