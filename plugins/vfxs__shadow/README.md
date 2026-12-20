# VFX Shadow

NinoCut MainFX clean-room effect `com.themikudev.mainfx.vfxs__shadow` (catalog slug `vfxs__shadow`, type effect). Clean-room remake of Maxon Red Giant VFX Suite **Shadow**.

## Clean-room note

Public Maxon/Red Giant help documentation (Shadow page and the VFX Suite notes in `redgiant_v03.md`) was consulted only for the documented control groups and their intent: Shadow Plane (Clip to Bounding Box, Axis Setup, Axis Start, Axis End, Slant & Height, Axis Color), Shadow Style (Shadow Source, Shadow Color, Add 2nd Color, 2nd Color, Opacity, Softness, Softness Aspect, Softness Type, Fade Start/Length/Type, Scale/Offset shadow), Shadow Bend (Enable Bend, Bend Axis Center, Bend Slant & Height, Bend Axis Color, Seam Style/Size/Intensity/Color), Shadow Blend (Gamma, Brightness, Random Seed, Fade Noise, Post Softness, Shadow Only, Source Opacity, Blend Mode), Displacement and Motion Blur (Shutter Angle/Phase, Samples, Render Method). Internal algorithms, kernels, ranges and defaults are undocumented; every formula, bound, default and preset here is a clean-room choice.

## Behavior and formulas

- **Shadow plane projection (single pass `vs_matte`, rgba32f)**: the base axis runs from `axis_start` to `axis_end` (normalized frame coordinates, y down). Preset setups override the axis parameters: Bottom = axis (0,0.90)-(1,0.90), Slant & Height (0.68,0.42); Top = (0,0.10)-(1,0.10), S (0.68,0.58); Left = (0.10,0)-(0.10,1), S (0.58,0.50); Right = (0.90,0)-(0.90,1), S (0.42,0.50); Custom uses `axis_start`, `axis_end` and `slant_height`. With base center `C0 = (start+end)/2`, `Axis = end-start` and `H = S-C0` (pixels), an output pixel `P` (after subtracting Offset Shadow * frame size and dividing by Scale Shadow about `C0`) is solved with the 2x2 inverse of `[Axis H]` for `a` and `b`: `P' = C0 + a*Axis + b*H`. Source coordinates are `s = a + 0.5`, `t = 1 - b`; the shadow exists where `s,t` are inside [0,1]. `b` is the shadow progress: 0 at the baseline, 1 at Slant & Height. Degenerate axes (|det| <= 1e-4) produce no shadow.
- **Bend**: when Enable Bend is on, the bend line position `p_bend` is the projection of Bend Axis Center onto the H axis (clamped 0.05..0.95). Pixels with `b > p_bend` are re-solved relative to the bend point using the second direction vector `Bend Slant & Height - Bend Axis Center`, continuing progress from `p_bend`.
- **Shadow Source matte** at source pixel `(s*W-0.5, t*H-0.5)`, nearest clamp: Alpha = A; Lightness = (R+G+B)/3; Luminance = 0.2126R + 0.7152G + 0.0722B; Red/Green/Blue = that channel. RGB inputs are premultiplied layer values, so translucent edges cast proportionally weaker shadows.
- **Fade**: progress `p = clamp(b,0,1)`, `t = clamp((p - Fade Start)/(Fade Length), 0, 1)`; fade = `(1-t)^2` (Square), `1-t` (Linear) or `1-t^2` (Inverse Square). Fade Start/Length are percentages of total shadow length.
- **Fade noise dither**: in fade-out areas (`fade < 1`), deterministic value noise `noise2(px*0.61 + seed*17.31 + 3.7, py*0.61 - seed*9.17 + 5.1, seed + 11)` (blended 50/50 with a copy offset by 1.9*Post Softness pixels when Post Softness > 0.01) multiplies the matte by `clamp(1 + (n-0.5)*0.04*Fade Noise*(1-fade), 0, 2)`. At Fade Noise 1 this is a subtle ±2% dither against banding; 0 disables the noise evaluations.
- **Displacement**: optional `displacement_map` input, nearest taps, Center Map (1:1 at center, outside = 0.5 neutral) or Stretch Map to Fit. Map value = chosen channel (Luminance = Rec.709 of RGB) or Alpha. With Smooth > 0, a compact 5-tap cross average (0.40 centre, 0.15 per neighbour at Smooth px) is applied. Values are quantized to `round(m*Contour Detail)/Contour Detail`, then `dx = (m-0.5)*2*Horizontal*att`, `dy = (m-0.5)*2*Vertical*att` with `att = 1/(1 + (Falloff/100)*4*|m-0.5|)`. The matte is sampled at `(x+dx, y+dy)`.
- **Softness**: at Softness 0 the shader takes a single matte tap. Above 0, the matte is blurred with a compact 5-tap cross (0.36 centre + 0.16 at each of ±sigmaX in x and ±sigmaY in y) where `sigmaX = eff`, `sigmaY = eff * Softness Aspect`. `eff` = Softness for Simple; `Softness*(0.35+0.65*sqrt(p))` for Mipmap; `Softness*(0.25+0.75*p)` for Progressive Linear; `Softness*(0.25+1.5*p^2)` for Progressive Square, using the pixel's progress `p` stored in the pass green channel. Blur taps read the matte pass (clamped at frame edges).
- **Shadow color**: Shadow Color (RGB clamped, alpha scales shadow opacity); with Add 2nd Color, RGB = `mix(Shadow Color, 2nd Color, matte)`. Then `rgb = pow(clamp(rgb * Brightness, 0, 1), Gamma)`. With Enable Bend, Seam Color is screened over the shadow color by `seam * Seam Intensity` (seam shape from Seam Style over normalized distance d to `p_bend`, half-width = Seam Size/200 in progress units).
- **Composite**: shadow alpha `sa = clamp(matte * Opacity/100 * Shadow Color alpha, 0, 1)`. Shadow Only outputs `rgb * sa, sa`. Otherwise the source is scaled by Source Opacity and composited over the shadow using Blend Mode: `B(backdrop = shadow color, source = source straight color)` via the standard premultiplied blend formula `Co = (1-so)*sa*Cb + src'*(1-sa) + so*sa*B(Cb,Cs)`, `ao = sa + so*(1-sa)`. Normal = source-over-shadow.
- **Early-outs**: Show Displacement Map skips shadow geometry entirely; Softness 0 skips blur taps and the progress read; no displacement or missing map skips map sampling (0 reads); matte below 0.0005 skips color/blend math; Fade Noise 0 or fully opaque fade skips noise; Declining p_bend outside range clamps.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| clip_to_bounding_box | bool | `true` | bool | Shadow Plane | Vendor parity toggle; NinoCut output is always source-sized, so the shadow is clipped to the frame either way. |
| axis_setup | enum | `"Bottom"` | Bottom, Top, Left, Right, Custom | Shadow Plane | Preset base-axis placement; Custom uses Axis Start/End and Slant & Height. |
| axis_start | vec2 | `[0, 0.9]` | normalized | Shadow Plane | Custom axis leftmost base point. |
| axis_end | vec2 | `[1, 0.9]` | normalized | Shadow Plane | Custom axis rightmost base point. |
| slant_height | vec2 | `[0.68, 0.42]` | normalized | Shadow Plane | Custom point extending from base center setting slant and height. |
| axis_color | color | `"#00c8ff"` | color | Shadow Plane | Non-rendering overlay color compatibility control. |
| shadow_source | enum | `"Alpha"` | Alpha, Lightness, Luminance, Red, Green, Blue | Shadow Style | Source matte mode. |
| shadow_color | color | `"#000000"` | color | Shadow Style | Shadow color; alpha scales shadow opacity. |
| add_second_color | bool | `false` | bool | Shadow Style | Maps Shadow Color to 2nd Color by shadow density. |
| second_color | color | `"#ffffff"` | color | Shadow Style | Color for denser shadow areas. |
| opacity | float | `100` | 0..100 % | Shadow Style | Shadow opacity. |
| softness | float | `0` | 0..100 px | Shadow Style | Compact 5-tap cross blur radius (0 = crisp early-out). |
| softness_aspect | float | `1` | 0.1..10 | Shadow Style | >1 stretches blur vertically, <1 horizontally. |
| softness_type | enum | `"Progressive Linear"` | Simple, Mipmap, Progressive Linear, Progressive Square | Shadow Style | Direction-independent or distance-progressive blur scaling. |
| fade_start | float | `0` | 0..100 % | Shadow Style | Opaque length from the baseline before fading starts. |
| fade_length | float | `40` | 0..100 % | Shadow Style | Distance from Fade Start to full transparency. |
| fade_type | enum | `"Linear"` | Square, Inverse Square, Linear | Shadow Style | Fade gradient curve. |
| scale_shadow | float | `1` | 0.1..4 x | Shadow Style | Shadow size relative to source about the base center. |
| offset_shadow | vec2 | `[0, 0]` | -1..1 | Shadow Style | Shadow offset relative to the axis in frame units. |
| enable_bend | bool | `false` | bool | Shadow Bend | Enables the second shadow segment past the bend line. |
| bend_axis_center | vec2 | `[0.5, 0.55]` | normalized | Shadow Bend | Bend line position (projected onto the height axis). |
| bend_slant_height | vec2 | `[0.8, 0.2]` | normalized | Shadow Bend | Direction/end point of the bent segment. |
| bend_axis_color | color | `"#ff5a00"` | color | Shadow Bend | Non-rendering overlay color compatibility control. |
| seam_style | enum | `"Linear"` | Constant, Linear, Square, Inverse Square | Shadow Bend | Gradient across the bend seam. |
| seam_size | float | `10` | 0..100 % | Shadow Bend | Seam width as a percentage of shadow length. |
| seam_intensity | float | `1` | -10..10 | Shadow Bend | Strength/sign of the screened seam color. |
| seam_color | color | `"#ffffff"` | color | Shadow Bend | Seam color. |
| gamma | float | `1` | 0.1..10 | Shadow Blend | Gamma on the shadow color after gain. |
| brightness | float | `1` | 0..10 | Shadow Blend | Gain on the shadow color RGB. |
| random_seed | int | `0` | 0..9999 | Shadow Blend | Fade-noise kernel seed. |
| fade_noise | float | `1` | 0..10 | Shadow Blend | Fade-out dither amount (1 = subtle ±2% at 0.04 scale). |
| post_softness | float | `1` | 0..10 | Shadow Blend | Softens the fade noise with a second noise tap. |
| shadow_only | bool | `false` | bool | Shadow Blend | Render only the premultiplied shadow. |
| source_opacity | float | `100` | 0..100 % | Shadow Blend | Opacity of the source layer in the composite. |
| blend_mode | enum | `"Normal"` | Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Color Dodge, Color Burn, Difference, Exclusion, Subtract | Shadow Blend | Blend mode when compositing source over shadow. |
| use_for_displacement | enum | `"Luminance"` | Luminance, Red, Green, Blue, Alpha | Displacement | Channel read from displacement_map. |
| displacement_horizontal | float | `0` | -500..500 px | Displacement | Horizontal shadow displacement at full map deflection. |
| displacement_vertical | float | `0` | -500..500 px | Displacement | Vertical shadow displacement at full map deflection. |
| displacement_falloff | float | `0` | 0..100 % | Displacement | Reverts displaced shadow toward its original position. |
| contour_detail | int | `4` | 1..8 | Displacement | Quantization levels of the displacement map. |
| displacement_smooth | float | `0` | 0..50 px | Displacement | 5-tap cross smoothing of the displacement map (0 = single tap). |
| displacement_map_behavior | enum | `"Stretch Map to Fit"` | Center Map, Stretch Map to Fit | Displacement | Positioning of the displacement map. |
| show_displacement_map | bool | `false` | bool | Displacement | Grayscale diagnostic overlay of the quantized map value. |
| motion_blur | enum | `"Off"` | Off, Shadow's Own, Comp Settings | Motion Blur | Parity control; non-rendering single-frame implementation. |
| shutter_angle | float | `180` | 0..720 degrees | Motion Blur | Parity control; non-rendering. |
| shutter_phase | float | `-90` | -360..360 degrees | Motion Blur | Parity control; non-rendering. |
| motion_samples | int | `8` | 1..16 | Motion Blur | Parity control; non-rendering. |
| render_method | enum | `"GPU"` | GPU, CPU | Motion Blur | Parity choice; both use the same deterministic WASM path. |

## Presets

| Preset | Description |
| --- | --- |
| floor_shadow | Balanced floor-direction shadow, softness 6, opacity 85, deep blue-black color. |
| soft_fade_shadow | Softness 18 Progressive Linear, 55% fade length, opacity 70. |
| long_afternoon | Long slant (1.05, 0.35), softness 10, inverse-square fade over 75%. |
| bent_shadow | Bend enabled with linear seam (size 12, intensity 0.7, warm white) and softness 4. |
| double_color | 2nd color #3b2a7a mapped into denser shadow areas, softness 8. |
| displaced_shadow | Luminance displacement map (45, 25 px), contour detail 5, smooth 2, falloff 15. |
| top_axis_soft | Top baseline, softness 14, fade start 10, fade length 60. |
| shadow_only_clean | Shadow Only isolated matte, softness 6, opacity 90. |
| luma_light_cast | Luminance shadow source, violet shadow color, softness 5, fade length 45. |

## Inputs and output

Implicit `source` (premultiplied RGBA) plus optional `displacement_map` (role `map`). `rgba8`, dimensions `same`, premultiplied RGBA at source dimensions.

## Caps, approximations, and fuel

- **Projection model**: the vendor's shadow-plane rasterizer is undocumented; this remake uses a clean-room affine shadow-plane projection of the source rectangle onto the base axis and Slant & Height vector, with a second linear segment when Bend is enabled. Shadows outside the frame are clipped because output dimensions stay `same`.
- **Documented defaults vs clean-room choices**: Gamma 1, Brightness 1, Softness Aspect 1, Softness Type Progressive Linear, Fade Length percentage semantics, Seam Style Linear, Fade Noise 1, Post Softness 1 and Motion Blur enum follow the public docs. Axis presets, Slant & Height default, Softness default 0, fade defaults (0/40%), opacity 100, Lightness mean, R/G/B channel reading, blend list, ranges and all numeric caps are clean-room choices. Softness default 0 keeps the default path crisp and fuel-light.
- **Lightness / Luminance**: Lightness is the mean of the three premultiplied channels (not a histogram); Luminance is Rec.709 weights on premultiplied channels.
- **Fade Noise / Post Softness**: implemented as deterministic value-noise dither on the fade-out alpha (amplitude 0.04 * Fade Noise around 0.5) with an optional second tap at 1.9*Post Softness pixels, not as a vendor fractal noise kernel.
- **Contour Detail / Smooth**: map quantization into N levels and a 5-tap cross smoothing instead of a contour extraction kernel.
- **Bend**: the second segment uses the Bend Slant & Height vector as an affine continuation from the bend line; the vendor's screen-space bend is undocumented.
- **Compatibility-only controls**: `clip_to_bounding_box` (output is always frame-clipped), `axis_color`, `bend_axis_color` (host overlays are not drawn), the whole Motion Blur group (single-frame WASM has no shutter/time sampling; `prev_*`/`next_*` are not declared), and `render_method` (one deterministic f32 path).
- **Softening kernel**: 5-tap cross blur (0.36/0.16) with aspect-scaled offsets; progressive types change the effective radius with shadow progress instead of using mip pyramids or directional kernels. Blur taps clamp at pass-buffer edges near the frame border.
- **Fuel (SDK 1.8.0, 2,000,000,000 cap at HD)**: one rgba32f pass `vs_matte` + final shader, no loops in the shader. Pass default path: Alpha source = 1 source read/px, Luminance = 3 reads, Lightness = 3 reads, RGB channel = 1 read; optional displacement map adds 1 tap (Luminance = 3 reads, other channels = 1 read) or 5 taps when Smooth > 0 (3-15 reads); fade noise adds 1-2 noise evaluations only during fade-out; Show Displacement Map skips shadow geometry. Final shader: Softness 0 = 1 pass read + 4 default source reads (about 5-9 reads/px total); Softness > 0 = 4 more pass_r taps + progress pass read; compositing adds no texture reads. This is intentionally lighter than a two-pass separable blur, but full-frame HD with Smooth > 0 and large Softness is the heaviest case; prefer smaller padded regions when using displacement smoothing plus softness.
