# DissolveLightLeak

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvelightleak` (clean-room remake of Boris FX Sapphire 2027 **DissolveLightLeak** transition, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** computes `frame / (duration * fps - 1)`. **Slow In** and **Slow Out** (0..1, default 0.2) ease the transition curve with the cubic Hermite blend `(p^3 - 2p^2 + p)(1 - slow_in) + (-2p^3 + 3p^2) + (p^3 - p^2)(1 - slow_out)`. Exact effective-progress early-outs: `p <= 0` returns the source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged, bypassing the leak and glow.
- **Base dissolve:** `p_d = clamp((p - 0.5) * Dissolve Speed + 0.5, 0, 1)` (default speed 11 gives a fast crossfade). The clip mix uses straight RGB for Normal and All Opaque, stored premultiplied RGB for As Premult, and is scaled by **Bg Brightness**.
- **Leak elements:** three procedural elements (Element 1 and 2 enabled, Element 3 off by default) are evaluated in normalized frame space. Each has a moving centre `CenterN + (p - 0.5) * 1.2 * SpeedN * (1 + 0.25 * Speed) * (cos, sin)(AngleN) + Shift + random motion`, elliptical stretching by Rel Height, and pixel radius `SizeN * 0.14 * sizeScale` where sizeScale comes from Transition Scale Mode and Elements Min/Max Size. Radial coordinate `t = radius / R`; a centre -> mid -> outer colour ramp is blended at Midpoint with Softness, and the outer edge fades with smoothstep over `1 +/- 0.35 * Softness`.
- **Noise, motion and flicker:** each enabled element multiplies its brightness by `max(0, 1 + Noise Amp * (fbm - 0.5) * 1.3)` using bounded fBm (1..4 octaves from Noise Detail) at Noise Freq / Rel Y and evolving with Noise Boil Speed * time. Random Motion adds per-element noise1 offsets; Flicker Amp modulates overall leak brightness per frame with deterministic noise1 at Flicker Freq; Seed drives all noise.
- **Leak grade:** sum of elements is multiplied by Color, rotated around neutral grey for Hue Shift (revolutions), scaled around Rec.709 luma for Saturation, gamma-shaped as `pow(leak, 1 / Gamma)`, then multiplied by `sin(pi * p) * Transition Brightness * Scale Lights * flicker`.
- **Combine:** **Screen** (`bg + leak * (1 - bg)`), **Add** (`bg + leak`) or **Leaks Only** (leak alone over black). **Affect Alpha** adds `max(leak) * Affect Alpha` to alpha in non-All-Opaque modes and forms premultiplied Leaks Only opacity. **Offset Darks** adds `offset_darks * (1 - luminance)` to each channel after combine.
- **Post-combine glow:** the final shader thresholds the combined base pass and adds a bounded 5-tap cross glow (centre + 4 neighbour samples at `Glow Width * 0.05 * min(w,h)`, weights 0.4 / 0.15 each) scaled by Glow Brightness * 1.6. Exact 0/1 early-outs skip the glow.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Transition | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| slow_in | float | 0.2 | 0..1 | Transition | Slow In - If positive, causes the transition to start more gradually via a smooth ease on the dissolve curve. |
| slow_out | float | 0.2 | 0..1 | Transition | Slow Out - If positive, causes the transition to end more gradually via a smooth ease on the dissolve curve. |
| dissolve_speed | float | 11 | 1..30 | Transition | Dissolve Speed - Speed of the clip dissolve between the From and To clips. 1 spreads the dissolve across the whole effect; higher values finish the clip crossfade sooner while the light leak ramp-up and ramp-down still span the full transition. |
| transition_brightness | float | 1.5 | 0..16 | Light Leak | Transition Brightness - Overall maximum brightness of the light leak at the middle of the transition. |
| transition_scale_mode | enum | Size Up | No, Size Up Down, Size Up, Size Down | Light Leak | Transition Scale Mode - How the light-leak element sizes animate: No keeps them at Elements Max Size; Size Up Down grows to max at the midpoint and shrinks again; Size Up grows from min to max; Size Down shrinks from max to min. |
| elements_min_size | float | 1 | 0..16 | Light Leak | Elements Min Size - Minimum size the light-leak elements reach during the transition. |
| elements_max_size | float | 4.9 | 0..16 | Light Leak | Elements Max Size - Maximum size the light-leak elements reach during the transition. |
| scale_lights | float | 1.1 | 0..8 | Light Leak | Scale Lights - Scales the light leak brightness. Increase for a brighter result. |
| offset_darks | float | 0 | -8..2 | Light Leak | Offset Darks - Adds a gray value to darker regions of the combined result. Negative values deepen blacks; positive values lift them. |
| color | color | #ffffff | color | Light Leak | Color - Overall RGB color multiplier of the light leak. |
| hue_shift | float | 0 | -4..4 | Light Leak | Hue Shift - Shifts the hue of the light leak, in revolutions from red to green to blue to red. |
| saturation | float | 1 | -2..8 | Light Leak | Saturation - Scales light-leak color saturation. 0 is monochrome; higher values intensify colors. |
| gamma | float | 1 | 0.1..8 | Light Leak | Gamma - Increasing gamma brightens the light leak, especially its darker areas (output = pow(leak, 1 / gamma)). |
| speed | float | 0 | 0..20 | Light Leak | Speed - Scales the travel speed of all light-leak elements along their paths. |
| shift | vec2 | [0, 0] | vec2 | Light Leak | Shift - Shifts the position of all light-leak elements in normalized frame offsets (x right, y down). |
| flicker_amp | float | 0.2 | 0..4 | Light Leak | Flicker Amp - Amount of deterministic frame-to-frame flicker in light-leak brightness. |
| flicker_freq | float | 4 | 0..64 | Light Leak | Flicker Freq - Frequency of the flicker variation between frames. Increase for more variation; decrease for slower flicker. |
| random_motion | float | 0 | 0..4 | Light Leak | Random Motion - Amount of deterministic per-element random motion added to each leak path. |
| random_frequency | float | 0 | 0..20 | Light Leak | Random Frequency - Frequency of the random element motion. Increase for faster, more restless motion. |
| seed | float | 1 | 0..1000 | Light Leak | Seed - Seed for all deterministic leak noise, flicker and random motion. The same seed and frame always give the same result. |
| bg_brightness | float | 1 | 0..8 | Light Leak | Bg Brightness - Scales the brightness of the dissolved background before combining it with the leak. 0 leaves only the leak over black. |
| combine | enum | Screen | Screen, Add, Leaks Only | Light Leak | Combine - How the leak combines with the dissolved background: Screen prevents overly bright results, Add sums linearly, Leaks Only shows the leak alone over black. |
| affect_alpha | float | 1 | 0..4 | Light Leak | Affect Alpha - Scales how much opacity the brightest leak channel adds to output alpha. |
| glow_brightness | float | 0.5 | 0..16 | Glow | Glow Brightness - Scales the brightness of the thresholded glow applied to the whole combined image. |
| glow_width | float | 0.4 | 0..4 | Glow | Glow Width - Width of the post-combine glow. Increase for a softer glow; decrease for a sharper, tighter glow. |
| glow_threshold | float | 0.8 | 0..4 | Glow | Glow Threshold - Only combined image values brighter than this threshold contribute to the post-combine glow. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Output | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult blends stored premultiplied RGB and clamps RGB to alpha. |
| element1_enable | bool | true | bool | Element1 | Element1 Enable - Turns light-leak element 1 on and off. |
| size1 | float | 2 | 0..8 | Element1 | Size1 - Adjusts the base size of element 1 relative to the Elements Min/Max Size scale. |
| rel_height1 | float | 2 | 0.01..10 | Element1 | Rel Height1 - Scales the vertical dimension of element 1, making it elliptical instead of circular. |
| brightness1 | float | 2.4 | 0..16 | Element1 | Brightness1 - Scales the brightness of element 1. |
| speed1 | float | 1 | 0..10 | Element1 | Speed1 - Travel speed of element 1 along its path through the element centre at mid-transition. 0 keeps it stationary. |
| angle1 | float | -30 | -360..360 | Element1 | Angle1 - Angle of element 1's motion path in degrees. |
| center1 | vec2 | [0, -0.1] | vec2 | Element1 | Center1 - Centre point of element 1's motion at the midpoint, in normalized frame offsets. |
| outer_color1 | color | #ffffff | color | Element1 | Outer Color1 - Color at the outer edge of light-leak element 1. |
| mid_color1 | color | #0026ff | color | Element1 | Mid Color1 - Color at the midpoint between the centre and outer colors of element 1. |
| center_color1 | color | #ff1a00 | color | Element1 | Center Color1 - Color at the centre of light-leak element 1. |
| midpoint1 | float | 0.5 | 0..1 | Element1 | Midpoint1 - Moves the Mid Color location between centre (0) and outer edge (1) of element 1. |
| softness1 | float | 0.4 | 0.001..8 | Element1 | Softness1 - Blurs the color gradient and outer edge of element 1. Higher values give smoother, more diffuse leaks. |
| noise_amp1 | float | 2 | 0..8 | Element1 | Noise Amp1 - Amount of noise texture applied to element 1. |
| noise_freq1 | float | 1.5 | 0.01..64 | Element1 | Noise Freq1 - Spatial frequency of the noise applied to element 1; higher values make smaller blobs. |
| noise_freq_rel_y1 | float | 1 | 0.01..16 | Element1 | Noise Freq Rel Y1 - Relative vertical frequency of the noise pattern on element 1. |
| noise_detail1 | float | 0 | 0..1 | Element1 | Noise Detail1 - Fine-detail amount of the element 1 noise; maps to 1..4 bounded fBm octaves. |
| noise_boil1 | float | 1 | 0..20 | Element1 | Noise Boil Speed1 - Speed at which the noise pattern of element 1 evolves over time. 0 keeps the noise static. |
| element2_enable | bool | true | bool | Element2 | Element2 Enable - Turns light-leak element 2 on and off. |
| size2 | float | 2 | 0..8 | Element2 | Size2 - Adjusts the base size of element 2 relative to the Elements Min/Max Size scale. |
| rel_height2 | float | 2 | 0.01..10 | Element2 | Rel Height2 - Scales the vertical dimension of element 2, making it elliptical instead of circular. |
| brightness2 | float | 1 | 0..16 | Element2 | Brightness2 - Scales the brightness of element 2. |
| speed2 | float | 1 | 0..10 | Element2 | Speed2 - Travel speed of element 2 along its path through the element centre at mid-transition. 0 keeps it stationary. |
| angle2 | float | 0 | -360..360 | Element2 | Angle2 - Angle of element 2's motion path in degrees. |
| center2 | vec2 | [0, 0] | vec2 | Element2 | Center2 - Centre point of element 2's motion at the midpoint, in normalized frame offsets. |
| outer_color2 | color | #40261a | color | Element2 | Outer Color2 - Color at the outer edge of light-leak element 2. |
| mid_color2 | color | #b31f38 | color | Element2 | Mid Color2 - Color at the midpoint between the centre and outer colors of element 2. |
| center_color2 | color | #ffffff | color | Element2 | Center Color2 - Color at the centre of light-leak element 2. |
| midpoint2 | float | 0.5 | 0..1 | Element2 | Midpoint2 - Moves the Mid Color location between centre (0) and outer edge (1) of element 2. |
| softness2 | float | 0.4 | 0.001..8 | Element2 | Softness2 - Blurs the color gradient and outer edge of element 2. Higher values give smoother, more diffuse leaks. |
| noise_amp2 | float | 1 | 0..8 | Element2 | Noise Amp2 - Amount of noise texture applied to element 2. |
| noise_freq2 | float | 3 | 0.01..64 | Element2 | Noise Freq2 - Spatial frequency of the noise applied to element 2; higher values make smaller blobs. |
| noise_freq_rel_y2 | float | 1 | 0.01..16 | Element2 | Noise Freq Rel Y2 - Relative vertical frequency of the noise pattern on element 2. |
| noise_detail2 | float | 0 | 0..1 | Element2 | Noise Detail2 - Fine-detail amount of the element 2 noise; maps to 1..4 bounded fBm octaves. |
| noise_boil2 | float | 1 | 0..20 | Element2 | Noise Boil Speed2 - Speed at which the noise pattern of element 2 evolves over time. 0 keeps the noise static. |
| element3_enable | bool | false | bool | Element3 | Element3 Enable - Turns light-leak element 3 on and off. |
| size3 | float | 0.4 | 0..8 | Element3 | Size3 - Adjusts the base size of element 3 relative to the Elements Min/Max Size scale. |
| rel_height3 | float | 0.1 | 0.01..10 | Element3 | Rel Height3 - Scales the vertical dimension of element 3, making it elliptical instead of circular. |
| brightness3 | float | 1.6 | 0..16 | Element3 | Brightness3 - Scales the brightness of element 3. |
| speed3 | float | 4.4 | 0..10 | Element3 | Speed3 - Travel speed of element 3 along its path through the element centre at mid-transition. 0 keeps it stationary. |
| angle3 | float | 173 | -360..360 | Element3 | Angle3 - Angle of element 3's motion path in degrees. |
| center3 | vec2 | [-0.1, -0.4] | vec2 | Element3 | Center3 - Centre point of element 3's motion at the midpoint, in normalized frame offsets. |
| outer_color3 | color | #ffffff | color | Element3 | Outer Color3 - Color at the outer edge of light-leak element 3. |
| mid_color3 | color | #ff0000 | color | Element3 | Mid Color3 - Color at the midpoint between the centre and outer colors of element 3. |
| center_color3 | color | #0d00ff | color | Element3 | Center Color3 - Color at the centre of light-leak element 3. |
| midpoint3 | float | 0.5 | 0..1 | Element3 | Midpoint3 - Moves the Mid Color location between centre (0) and outer edge (1) of element 3. |
| softness3 | float | 1.8 | 0.001..8 | Element3 | Softness3 - Blurs the color gradient and outer edge of element 3. Higher values give smoother, more diffuse leaks. |
| noise_amp3 | float | 0.5 | 0..8 | Element3 | Noise Amp3 - Amount of noise texture applied to element 3. |
| noise_freq3 | float | 1 | 0.01..64 | Element3 | Noise Freq3 - Spatial frequency of the noise applied to element 3; higher values make smaller blobs. |
| noise_freq_rel_y3 | float | 1 | 0.01..16 | Element3 | Noise Freq Rel Y3 - Relative vertical frequency of the noise pattern on element 3. |
| noise_detail3 | float | 0 | 0..1 | Element3 | Noise Detail3 - Fine-detail amount of the element 3 noise; maps to 1..4 bounded fBm octaves. |
| noise_boil3 | float | 0 | 0..20 | Element3 | Noise Boil Speed3 - Speed at which the noise pattern of element 3 evolves over time. 0 keeps the noise static. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_warm_rise | 25% warm light-leak rise with default colours and Size Up scaling. |
| half_defaults | 50% midpoint with documented defaults (Screen, brightness 1.5, 11x dissolve speed, three element setup). |
| half_cool_cyan | 50% cool cyan/blue leak with hue shift, higher saturation and lower threshold glow. |
| half_add_bright | 50% additive light leak with stronger brightness and an aperture-bob size animation. |
| half_leaks_only | 50% leak-only overlay with alpha following the leak brightness. |
| half_element3_streak | 50% with element 3 enabled as a soft magenta/blue horizontal streak and seed 7. |
| half_flicker_grain | 50% with stronger flicker, random motion and boosted post-combine glow. |
| three_quarter_fast | 75% with snappier dissolve (Dissolve Speed 18) and lifted shadows. |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- **Bounded cost / fuel:** 1 base pass + 1 final shader; no state. Per active pixel, base evaluates up to 3 elements, each with at most 1 fBm call capped at 4 octaves (Noise Detail 0..1 maps to 1..4 octaves), 3 gradient channel calls, 1 random-motion noise1 pair, and 3x4 pass lookups. The final glow reads at most 5 base-pass samples per channel. All loops are constant-bound; there are no per-pixel loops over frames or unbounded radii. Exact 0/1 early-outs skip all work in the final shader (the base pass still executes for uniform pass layout).
- **Clean-room approximations:** Sapphire's exact leak shapes, noise generator and combine algebra are undocumented. This implementation uses radial elliptical gradient blobs with piecewise colour ramps, value-noise fBm capped at 4 octaves, deterministic `frame`-indexed flicker, random motion amplitude 0.22 frame units, element radius factor 0.14, path travel 1.2 * speed, path speed scaling `1 + 0.25 * Speed`, noise modulation gain 1.3 and gamma `pow(leak, 1/gamma)`. It is a visual approximation, not a bit-exact clone.
- **Combine / opacity nuance:** Screen and Add operate directly on the selected opacity workspace (straight for Normal/All Opaque, premultiplied for As Premult), so low-alpha Screen results can differ slightly from a fully straight-colour derivation. The post-combine glow is thresholded on the stored base values and adds its brightest channel to alpha (scaled by Affect Alpha) in non-All-Opaque modes. Transition Scale Mode "No" holds elements at Elements Max Size.
- **Not implemented:** crop-input sub-controls and host on-screen widgets are not listed by the consulted documentation for this effect; shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO) are not implemented. Nearest pass sampling only.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
