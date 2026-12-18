# Colorama

NinoCut MainFX effect `com.themikudev.mainfx.colorama` (After Effects 27.0.1 Color Correction, catalog `fx-native-colorama`).

## After Effects reference
Colorama converts a chosen color attribute of an image to grayscale and remaps those grayscale values onto one or more cycles of an output color palette. Black pixels map to the color at the top of the Output Cycle wheel and progressively lighter grays map to colors clockwise around the wheel; with the default Hue Cycle palette black becomes red and 50% gray becomes cyan.

Adobe documents: **Get Phase From** (Zero documented), **Add Phase** (second layer) and **Add Phase From**, **Add Mode** (Wrap, Clamp, Average, Screen), **Phase Shift** (animatable; positive moves the start clockwise), **Use Preset Palette**, **Output Cycle** (1-64 color triangles, animatable palette positions/colors), **Cycle Repetitions** (1 = one iteration, 2 = two iterations, ...), **Interpolate Palette** (smooth vs posterized), **Modify** (None documented; full list not documented), **Modify Alpha**, **Change Empty Pixels** (only with Modify Alpha), **Matching Color**, **Matching Tolerance** (0 = exact color only, 1 = all colors match), **Matching Softness**, **Matching Mode** (Off, RGB, Chroma), **Mask Layer** / **Masking Mode**, **Composite Over Layer**, and **Blend With Original** (0%-100%). Adobe does not publish numeric defaults, most ranges, or internal formulas.

## NinoCut implementation
All color math is on straight (unpremultiplied) RGB; alpha is preserved or modified as described below and output is premultiplied RGBA8.

### Phase and palette mapping
- **Get Phase From** returns a 0..1 phase: Zero = 0; Intensity = Rec.709 luma `0.2126R + 0.7152G + 0.0722B`; Red/Green/Blue = channel value; Hue = HSL hue / 360 (achromatic = 0); Lightness = HSL lightness; Saturation = HSL saturation; Alpha = source alpha.
- **Add Phase From** reads the same attributes from straight RGB/alpha of the optional `add_phase` image input (input 1, sampled at the same pixel). If that input is not supplied it reads 0. The default `add_phase_from` is Zero.
- **Add Mode**: Wrap `mod(a+b, 1)`; Clamp `min(a+b, 1)`; Average `(a+b)/2`; Screen `1-(1-a)(1-b)`.
- **Palette coordinate**: `shift = mod(phase_shift/360, 1)`; `u = mod(mod(phase + shift, 1) * cycle_repetitions, 1)`. Position 0 is the top of the wheel; positive Phase Shift rotates the start clockwise.
- **Output Cycle** is a v3 typed `gradient` parameter (2..8 stops, `{position, color}`, colors may carry alpha as `#rrggbbaa` or rgba). NinoCut caps Adobe's 1-64 triangles at 8 gradient stops. Colours between stops are linearly interpolated in RGBA. The default 7-stop Hue Cycle is red (0), yellow (1/6), green (2/6), cyan (1/2), blue (4/6), magenta (5/6), red (1).
- **Cycle Repetitions** (1..16): multiplies the shifted phase before wrapping, so 2 repeats a palette twice over the 0..1 input range.
- **Interpolate Palette off**: the cycle coordinate is posterized to 8 equal bands (`floor(u*8)/8`, sampled at each band start). This is NinoCut's approximation of Adobe's posterized palette (Adobe posterizes between an animatable number of triangles).

### Modify and matching
- **Modify = RGB**: target RGB is the palette color. **None**: RGB unchanged (use with Modify Alpha). **Hue / Saturation / Lightness**: convert source and palette color to HSL, replace only the named attribute of the source with the palette color's attribute, convert back to RGB. This is an approximation of Adobe's undocumented Modify attribute list.
- **Matching Mode Off**: every pixel gets mask 1. **RGB**: `d = sqrt(((sR-mR)^2+(sG-mG)^2+(sB-mB)^2)/3)`. **Chroma**: Rec.709 Cb/Cr distance `d = clamp(hypot(Cb-Cbm, Cr-Crm)/sqrt(2), 0, 1)`. With `tol = matching_tolerance`, `soft = matching_softness`, `outer = min(1, tol + soft*(1-tol))`: `mask = 1 - smoothstep(tol, outer, d)` when `outer > tol`, otherwise a hard cutoff `d <= tol`. Tolerance 0 matches only the exact color; tolerance 1 matches everything.
- **Use Mask Layer** (bool, default off) multiplies the mask by the Rec.709 luminance of the optional `mask_layer` matte input. It replaces Adobe's layer picker / Masking Mode with an explicit image input.

### Alpha, compositing and blending
- Let `m` be the mask, `target` the modified RGB, `A` source alpha, `P_a` palette alpha.
- **Modify Alpha on**: `A_mod = mix(A, P_a, m)`; off: `A_mod = A`. **Change Empty Pixels** only has an effect when Modify Alpha is on: when off, pixels with `A <= 0.00001` are left untouched; when on they are processed normally (straight RGB 0), so a palette alpha above 0 can reveal them.
- **Composite Over Layer off**: output is the modified result only: premultiplied `mix(s, target, m) * A_mod`. **On**: modified result is composited over the original layer: `A_out = A_mod + A*(1-A_mod)`, `premul_out = target_eff*A_mod + s*A*(1-A_mod)`. With opacity in the palette and/or Modify Alpha this lets the original show through; with fully opaque pixels both settings give the palette color.
- **Blend With Original**: final premultiplied result `mix(effect_premul, source_premul, blend/100)`; alpha `mix(A_out, A, blend/100)`. 0 = full effect, 100 = original layer.
- Defaults are NinoCut choices (Adobe defaults are undocumented): Intensity phase, Wrap, Hue Cycle, 1 repetition, Interpolate on, Modify RGB, Modify Alpha off, Change Empty Pixels off, Composite Over Layer off, Blend 0, Matching Off (red, tolerance 0.5, softness 0.2), Use Mask Layer off.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| get_phase_from | enum | "Intensity" | Zero, Intensity, Red, Green, Blue, Hue, Lightness, Saturation, Alpha | Source attribute converted to a 0..1 phase: Zero, Intensity (Rec.709 luma), Red, Green, Blue, Hue, Lightness, Saturation or Alpha. |
| add_phase_from | enum | "Zero" | Zero, Intensity, Red, Green, Blue, Hue, Lightness, Saturation, Alpha | Attribute of the optional add_phase image input combined as a second phase; Zero contributes 0. |
| add_mode | enum | "Wrap" | Wrap, Clamp, Average, Screen | Combines the two phases: Wrap adds modulo 1, Clamp clips at 1, Average takes the mean, Screen computes 1-(1-a)(1-b). |
| phase_shift | float | 0 | -360..360 (degrees) | Moves the cycle start clockwise; 360 degrees equals one full cycle. |
| output_cycle | gradient | [{"position":0,"color":"#ff0000"},{"position":0.1666667,"color":"#ffff00"},{"position":0.3333333,"color":"#00ff00"},{"position":0.5,"color":"#00ffff"},{"position":0.6666667,"color":"#0000ff"},{"position":0.8333333,"color":"#ff00ff"},{"position":1,"color":"#ff0000"}] |  | Palette ramp mapped by phase (v3 gradient, 2..8 stops, colors may include alpha). Position 0 is the top of the wheel; default is a 7-stop Hue Cycle (red, yellow, green, cyan, blue, magenta, red). |
| cycle_repetitions | float | 1 | 1..16 (cycles) | Number of palette cycles mapped across the 0..1 input phase. |
| interpolate_palette | bool | true | bool | On: smooth gradient interpolation. Off: posterizes the cycle into 8 equal bands sampled at band starts. |
| modify | enum | "RGB" | RGB, Hue, Saturation, Lightness, None | RGB replaces color with the palette color; Hue/Saturation/Lightness replace only that HSL attribute of the source with the palette color attribute; None leaves RGB unchanged. |
| modify_alpha | bool | false | bool | Also maps alpha from the Output Cycle alpha value (gradient stop opacity / color alpha). |
| change_empty_pixels | bool | false | bool | Only with Modify Alpha: lets fully transparent pixels (alpha 0) be processed and become visible when the palette alpha is above 0. |
| composite_over_layer | bool | false | bool | On: modified pixels are composited over the original layer with standard premultiplied over. Off: only the modified result is output. |
| blend_with_original | float | 0 | 0..100 (percent) | Mixes the effect result back toward the original layer in premultiplied space; 0 = full effect, 100 = original. |
| matching_mode | enum | "Off" | Off, RGB, Chroma | Restricts modification to colors near Matching Color (RGB distance or Rec.709 chroma distance); Off modifies every pixel. |
| matching_color | color | "#ff0000" | color | Center color of the matching range. |
| matching_tolerance | float | 0.5 | 0..1 | 0 = only the exact Matching Color is fully matched; 1 = every color matches. |
| matching_softness | float | 0.2 | 0..1 | Feather band beyond tolerance over which the match fades to 0. |
| use_mask_layer | bool | false | bool | When on, multiplies the modification mask by the luminance of the optional mask_layer matte input. |

## Presets
| Preset | Description |
| --- | --- |
| hue_cycle | Default Hue Cycle remap of Intensity to RGB (black -> red, 50% gray -> cyan). |
| fire | Intensity remapped to a black, deep red, orange, amber, pale yellow fire palette. |
| ice | Intensity remapped to a near-black blue, deep blue, cyan, pale ice palette. |
| two_cycles | Hue Cycle repeated twice across the input range. |
| phase_shift_90 | Hue Cycle rotated 90 degrees clockwise. |
| posterized | Hue Cycle with Interpolate Palette off (8 posterized bands). |
| recolor_hue_only | Refines only Hue from the Hue Cycle palette while keeping source saturation and lightness. |
| half_blend | Hue Cycle remap blended 50% with the original layer. |
| alpha_fade | Leaves RGB unchanged and maps Intensity to alpha through a white-to-transparent Output Cycle (Modify Alpha on). |
| composite_over | Fire palette composited over the original layer and blended 25% with it. |

## Inputs and limits
- Optional inputs: `add_phase` (role image) and `mask_layer` (role matte). Both are read at the pixel center with bilinear filtering; missing inputs read 0 and are guarded by `add_phase_from` / `use_mask_layer`.
- Output Cycle is limited to 8 v3 gradient stops (Adobe documents 1-64 triangles); preset palettes are manifest presets instead of Adobe's "Use Preset Palette" list.
- Single pass, no loops or buffers; per-pixel cost is dominated by four gradient samples, a handful of HSL conversions and optional input taps.
- Alpha is preserved unless Modify Alpha is enabled; RGB is always re-premultiplied for the RGBA8 output.

## Build

~~~pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/colorama' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/colorama' --json
~~~

License MIT. Original NinoCut DSL v3 implementation.
