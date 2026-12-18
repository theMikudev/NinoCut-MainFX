# GradientRadial

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 GradientRadial** effect (catalog id `fx-sapphire-gradientradial`, Sapphire Render submenu, plug-in id `S_GradientRadial`, category *Gradients, Grid & Shape*). Only public research documentation was used; no Sapphire source code was copied, and all formulas not stated in the docs are clean-room choices listed below.

## Behavior

Generates a smooth elliptical radial color gradient (opaque) controlled by Center, Inner Radius, Outer Radius, Rel Width, Rel Height and Rotate, then optionally combines it with the current layer (`source`, the documented Background clip) using Mult, Add, Screen, Difference or Overlay. Color controls (Pre Scale Lights, Pre Offset Darks, Inner/Mid/Outer stops, Swap Colors, Scale Lights, Offset Darks, Hue Shift, Saturation, Brightness, Add Noise, Smooth Curve), Bg Brightness, Input/Output Opacity and an optional Mask/Matte input are provided. Runs as one closed-form shader pass with no loops.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Ellipse center as a normalized offset from the frame center, measured in frame-width units ([0,0] = frame center; docs default [0 0]). |
| inner_radius | float | 0.14 | 0..8 | Distance from the center where the gradient starts, in frame-width units. |
| outer_radius | float | 1 | 0..8 | Distance from the center where the gradient ends, in frame-width units. |
| rel_height | float | 0.75 | 0.1..8 | Relative vertical size of the ellipse; larger makes a taller ellipse. |
| rel_width | float | 1 | 0.1..8 | Relative horizontal size of the ellipse; larger makes a wider ellipse. |
| rotate | float | 0 | -3600..3600 (degrees) | Clockwise rotation of the ellipse in degrees (no visual effect when Rel Width equals Rel Height). |
| pre_scale_lights | float | 1 | 0..8 | Scales the gradient color pattern before color controls are applied. |
| pre_offset_darks | float | 0 | -8..8 | Offsets darker regions of the gradient pattern before color controls are applied. |
| inner_color | color | "#ffffff" | color | Gradient color at the Inner Radius (docs default rgb [1 1 1]). |
| mid_color1_enable | bool | false | bool | Enables Mid Color1 at 25% of the gradient. |
| mid_color1 | color | "#b3b3b3" | color | Darker mid stop at 25% of the gradient (docs default rgb [0.7 0.7 0.7]). |
| mid_color2_enable | bool | false | bool | Enables Mid Color2 at 50% of the gradient. |
| mid_color2 | color | "#808080" | color | Middle stop at 50% of the gradient (docs default rgb [0.5 0.5 0.5]). |
| mid_color3_enable | bool | false | bool | Enables Mid Color3 at 75% of the gradient. |
| mid_color3 | color | "#333333" | color | Lighter mid stop at 75% of the gradient (docs default rgb [0.2 0.2 0.2]). |
| outer_color | color | "#000000" | color | Gradient color at the Outer Radius (docs default rgb [0 0 0]). |
| swap_colors | bool | false | bool | Reverses the gradient by swapping the Inner and Outer colors. |
| scale_lights | float | 1 | 0..8 | Scales the combined result after color controls are applied. |
| offset_darks | float | 0 | -8..2 | Adds a gray value to darker regions of the final result; negative increases contrast. |
| hue_shift | float | 0 | -100..100 (revolutions) | Rotates hue in revolutions (red to green to blue to red). |
| saturation | float | 1 | -2..8 | Scales color saturation around luma; 0 is monochrome, negative mirrors chroma. |
| brightness | float | 1 | 0..8 | Scales the brightness of the gradient image (inner and outer colors and stops). |
| add_noise | float | 0 | 0..4 | Adds deterministic per-channel noise to deband the gradient; 1.0 gives +-0.5 LSB of 8-bit dither. |
| smooth_curve | float | 0 | 0..1 | Blends linear interpolation toward a smoothstep S-curve between Inner and Outer radii. |
| bg_brightness | float | 1 | 0..8 | Scales the background (source) brightness before combining. |
| combine | enum | "Grad Only" | Grad Only, Mult, Add, Screen, Difference, Overlay | How the gradient is combined with the background (source layer). |
| input_opacity | enum | "Normal" | Normal, All Opaque, As Premult | How source opacity is treated before combining. |
| output_opacity | enum | "Copy From Input" | Copy From Input, All Opaque | Copy source opacity to the result or output fully opaque. |
| mask_use | enum | "Luma" | Luma, Alpha | Channel of the optional matte input used as mask: Rec.709 luma of stored RGB or alpha. |
| blur_mask | float | 0.05 | 0..4 | Softens the matte input; Gaussian sigma = blur_mask * min(width,height) * 0.5 (5-tap approximation). |
| invert_mask | bool | false | bool | Inverts the matte so the effect applies where matte is black. |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte input (missing inputs sample as 0, so mask mixing is gated by this switch). |

## Inputs and output

- `source` (implicit, premultiplied RGBA8): current layer, used as the documented **Background** clip when Combine is not Grad Only, and as the opacity source when Output Opacity = Copy From Input.
- `matte` (optional extra input, role `matte`, premultiplied RGBA8): documented **Mask** input. Because NinoCut 1.5.1 samples a missing input as 0 (black), mask mixing is gated by the `use_mask` bool (default off, NinoCut adaptation). When on, white areas use the effect result and black areas use the source clip, exactly as documented. Same-size 1:1 sampling is recommended (no rescaling is possible in DSL v3).
- Output: `rgba8`, same dimensions, premultiplied RGBA.

## Clean-room formulas and defaults

Let pixel coordinates be pixel centers `(x,y)`, frame size `(width,height)`, and `w = max(width,1)`.

1. **Center**: `center` is a normalized offset from the frame center in frame-width units (the documented default is `[0 0]`, which here means the frame center):
   `cx = (width-1)/2 + center.x*w`, `cy = (height-1)/2 + center.y*w`.
   `dx = (x-cx)/w`, `dy = (y-cy)/w`.
2. **Ellipse**: rotate `(dx,dy)` clockwise by `rotate` degrees: `rx = dx*cos(a) - dy*sin(a)`, `ry = dx*sin(a) + dy*cos(a)`. Normalized elliptical distance `d = hypot(rx/max(rel_width,0.1), ry/max(rel_height,0.1))`. Semiaxes are `outer_radius*rel_width` horizontally and `outer_radius*rel_height` vertically in frame-width units; increasing Rel Height widens the vertical axis (taller ellipse), increasing Rel Width widens the horizontal axis.
3. **Radial ramp**: `lin = clamp((d - inner_radius)/(outer_radius - inner_radius), 0, 1)`; if `outer_radius <= inner_radius`, the ramp degrades to a hard step (`0` for `d < inner_radius`, else `1`). Inner Radius and Outer Radius are clamped to `>= 0`; defaults 0.14 and 1.0.
4. **Smooth Curve** (0..1, default 0): `s = smoothstep(0,1,lin) = lin^2*(3-2*lin)`; `t = mix(lin, s, smooth_curve)`.
5. **Stops and mid colors**: five stops at `t = 0, 0.25, 0.5, 0.75, 1`. Stop 0 is Inner Color (default `#ffffff`, rgb [1 1 1]) and stop 4 is Outer Color (default `#000000`, rgb [0 0 0]); disabled mid stops default to the linear mix of inner and outer at their position. Mid Color1/2/3 (defaults `#b3b3b3` = 0.7, `#808080` = 0.5, `#333333` = 0.2, all disabled) replace their stop when their Enable bool is on. Colors are linearly interpolated within each quarter segment. `swap_colors` swaps only Inner and Outer colors (as documented), leaving enabled mid colors in place.
6. **Tone before color**: `rgb *= max(pre_scale_lights,0)` (default 1). Then pre-offset darks: `luma = clamp(0.2126R+0.7152G+0.0722B, 0, 1)`; add `pre_offset_darks * (1 - luma)` to each channel (default 0). Clean-room darkness weighting.
7. **Color controls** (applied to the gradient only): Hue Shift (default 0) rotates YIQ chroma (I,Q) by `2*pi*hue_shift`; Saturation (default 1, range -2..8) multiplies the rotated (I,Q) chroma (0 = monochrome luma, negative mirrors chroma); Brightness (default 1) multiplies RGB. The YIQ block is skipped when hue_shift = 0 and saturation = 1 to keep defaults exact. These transforms are clean-room choices because the docs list only qualitative behavior.
8. **Add Noise** (default 0): deterministic per-channel uniform hash noise `(hash3(x+o,y+o,seed)-0.5) * add_noise / 255` using seeds 11/23/37, i.e. at 1.0 each channel gets +/-0.5 LSB of 8-bit quantization (documented as effective debanding at 1.0). Noise is static per pixel (frame-independent), deterministic, no external randomness.
9. **Background and Combine**: background working RGB is `source_straight` for Input Opacity = Normal, stored premultiplied RGB for As Premult, or stored RGB treated as opaque for All Opaque. `bg = bg * max(bg_brightness,0)` (default 1).
   - Grad Only: result = gradient.
   - Mult: `bg * grad`.
   - Add: `bg + grad`.
   - Screen: `1 - (1-bg)*(1-grad)`.
   - Difference: `abs(bg - grad)`.
   - Overlay: base = background, blend = gradient: `bg < 0.5 ? 2*bg*grad : 1 - 2*(1-bg)*(1-grad)` per channel.
10. **Tone after combine**: `rgb *= max(scale_lights,0)` (default 1), then `rgb += offset_darks * (1 - clamp(luma,0,1))` (default 0, range -8..2). Applying Scale Lights/Offset Darks to the combined result is a clean-room reading of "after the colors are applied / regions of the result".
11. **Opacity and alpha**:
    - `Output Opacity = Copy From Input` (default): output alpha copies source alpha, except Input Opacity = All Opaque forces alpha 1 (input assumed/taken as opaque).
    - `Output Opacity = All Opaque`: output alpha is 1.
    - `Input Opacity = Normal`: source RGB is unpremultiplied, combined in straight RGB, then the result RGB is premultiplied by output alpha. A fully opaque source alpha (RGB8 test background is alpha 1) gives alpha 1 and unmodified RGB.
    - `Input Opacity = As Premult`: combine uses stored premultiplied background RGB and the result is left in premultiplied form without re-premultiplication (documented as slightly faster and "sometimes less correct").
    - For Grad Only with Copy From Input and Normal, the gradient is premultiplied by source alpha, giving a gradient fill masked by the layer's existing opacity.
12. **Mask / Matte** (only when `use_mask` is on and the `matte` input is supplied):
    - `mask_use = Luma` (default): Rec.709 luma of stored (premultiplied) matte RGB; `Alpha`: matte alpha.
    - `blur_mask` (default 0.05): Gaussian sigma `sigma = blur_mask * min(width,height) * 0.5` pixels; approximated with a fixed 5-tap Gaussian at offsets `-2sigma,-sigma,0,+sigma,+2sigma` with normalized weights `[0.0544886845, 0.2442013420, 0.4026199469, 0.2442013420, 0.0544886845]`, bilinear sampling (filter 1), clamp wrapping. No blur taps when sigma <= 0.0001.
    - `invert_mask` flips the mask; final output = `mix(source_pixel, effect_pixel, mask)` on premultiplied RGBA, so white uses the effect and black uses the source clip.

## Defaults (Sapphire 2027 docs)

Center [0 0]; Inner Radius 0.14; Outer Radius 1; Rel Height 0.75; Rel Width 1; Rotate 0; Pre Scale Lights 1; Pre Offset Darks 0; Inner Color rgb [1 1 1]; Mid Color1/2/3 Enable off with rgb [0.7 0.7 0.7] / [0.5 0.5 0.5] / [0.2 0.2 0.2]; Outer Color rgb [0 0 0]; Swap Colors off; Scale Lights 1; Offset Darks 0 (-8..2); Hue Shift 0; Saturation 1 (-2..8); Brightness 1; Add Noise 0; Smooth Curve 0 (0..1); Bg Brightness 1; Combine Grad Only; Input Opacity Normal; Output Opacity Copy From Input; Mask Use Luma; Blur Mask 0.05; Invert Mask off.

## Caps, approximations and omissions

- One pass, closed-form, no loops. Default render uses zero resampling taps; matte path uses at most 15 bilinear channel taps (5 positions x 3 channels in Luma mode) plus channel reads, well inside the <= ~17-25 tap guideline and the 200M fuel/frame budget at 64x64.
- Fixed 5-tap isotropic mask blur approximates a Gaussian and does not separate horizontally/vertically; very large `blur_mask` values become undersampled.
- Documented shared Sapphire controls not implemented in the shader because they are host/Mocha UI features: Load/Save Preset, Mocha mask/tracking group (Mocha Project, Blur Mocha, Mocha Opacity, Invert Mocha, Resize Mocha, Resize Rel X/Y, Shift Mocha, Dilate Mocha, Dilation Quality, Bypass Mocha, Show Mocha Only, Combine Masks), and AE/Premiere on-screen widgets (Show Outer Radius, Show Inner Radius, Show Rotate). Motion blur, OCIO color management, pixel-aspect overrides and GPU selection are similarly host-level Sapphire framework features not part of this single-effect remake.
- `use_mask` is added because NinoCut cannot distinguish an absent optional input from an all-black matte (missing inputs sample as 0).
- Parameter ranges use practical manifest bounds where the docs say "any" or "0 or greater". RGBA8 output clamps at 0..1 after each channel is computed.
- Presets are clean-room examples, not Sapphire factory presets.
