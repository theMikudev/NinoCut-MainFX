# CloudsVortex

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_cloudsvortex` (catalog `fx-sapphire-cloudsvortex`, vendor Boris FX Sapphire 2027, category Fractal Clouds, plug-in id S_CloudsVortex, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

CloudsVortex generates procedural fractal-cloud noise twisted into a vortex. Vortex Speed automatically animates the amount of vortex rotation over time. It optionally combines with a background clip (optional `background` input, or the implicit source layer) using Clouds Only, Mult, Add, Screen, Difference or Overlay.

### Vortex warp (clean-room)
- **Coordinates**: frame-centred `u, v` normalised by `min(width, height)`; `dx = u - Center.x`, `dy = v - Center.y` (Center is relative to the frame centre, 1 = smaller frame dimension).
- **Polar twist**: `r = hypot(dx, dy)`, `a = atan2(dy, dx)`. Edge radius is 0.5 (half the smaller frame dimension). With `k = clamp(r / 0.5, 0, 1)` and `gate = smoothstep(InnerRadius, max(0.5, InnerRadius + 0.001), r)`, the vortex weight `w = k * gate` phases twist in from Inner Radius (0 = no twist near the centre) to full strength at the frame edge.
- **Angle**: `a2 = a + radians(VortexStart + VortexSpeed * time) * w + radians(AngleOffset) * (1 - w)`. The vortex rotates the outer region by up to Vortex Start + Vortex Speed * time degrees at the edge; Angle Offset rotates the inner region (where w = 0) by Angle Offset degrees, so a negative offset rotates inner and outer regions in opposite directions.
- **Plane tilt and distance**: rotated offsets `(rx, ry) = r * (cos a2, sin a2)`; Latitude tilts the plane with `sf = cos(lat) / max(cos(lat) - ry * sin(lat), 0.05)` (horizon guard floor 0.05; lat -80..80 allowed, ±35 recommended as documented), then `p_warp = (rx, ry) * sf * ZDist`. Larger Z Dist moves the plane farther (smaller pattern), smaller values enlarge it.
- **Mask (warp-amplitude semantics)**: as documented for this effect, gray mask values scale the warping amplitude instead of crossfading with the source. With `use_mask` on and the optional `mask` input present, `p = mix(p_flat, p_warp, M)` with `p_flat = (dx, dy) * ZDist` and M from Mask Use (Luma/Alpha), Blur Mask (5-tap Gaussian approximation) and optional Invert Mask. M = 1 is full vortex, M = 0 untwisted/un-tilted clouds (still zoomed by Z Dist).
- **Frequency**: `(p.x * Frequency * FrequencyRelX, p.y * Frequency)`; Frequency is clamped to 0.01..64. **Octaves**: documented 1..10, default 6, clean-room capped at **8** for fuel. Octave `i` uses `noise2` (or `noise3` when Boiling Mode is on) at `f * 2^i`, amplitude `0.5^i`, seed `Seed*53+3 + i*17.31`, normalised and expanded with `(n - 0.5) * 1.9 + 0.5`.
- **Boiling Mode**: `z_i = time * BoilSpeed * (0.35 + 1.3 * BoilDetails * i / max(Octaves-1,1)) + i * 7.3`.

### Tone, colour and grade (clean-room)
- **Pre Scale Lights** scales the noise; **Pre Offset Darks** adds `value * (1 - clamp(n,0,1))`; clamped result is ramp position `t`.
- **Ramp**: Color0 (+Offset0) at 0, optional Mid Color3 at 0.25, optional Mid Color2 at 0.5, optional Mid Color1 at 0.75, Color1 * Brightness1 at 1; disabled mids skipped; piecewise-linear RGB.
- **Scale Lights**, **Offset Darks** (`OffsetDarks * (1 - luma)`), **Hue Shift** (revolutions around neutral grey), **Saturation** around Rec.709 luma (-2..8). Clamped 0..1.

### Combine, opacity and mask
- **Background** from optional `background` input or source, scaled by Bg Brightness; **Input Opacity** Normal / All Opaque / As Premult; **Combine** Clouds Only/Mult/Add/Screen/Difference/Overlay (Overlay uses background as base); **Output Opacity** All Opaque or Copy From Input. RGB premultiplied by output alpha.
- **Show Center** is the host on-screen widget toggle documented for AE/Premiere; it is stored in the manifest for parity and has no effect on rendered pixels in NinoCut.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frequency | float | 2 | 0.01..64 | Spatial frequency of the texture; increase to zoom out, decrease to zoom in. Documented default 2, range 0.01 or greater; clean-room caps at 64. |
| frequency_rel_x | float | 1 | 0.01..100 | Relative horizontal frequency of the texture. Increase to compress horizontally (stretch vertically) or decrease to stretch horizontally. Default 1. |
| octaves | int | 6 | 1..8 | Number of summed noise layers; each octave doubles frequency and halves amplitude. Documented default 6, range 1..10; clean-room caps at 8 for fuel. |
| seed | float | 0.234 | 0..10000 | Initialises the deterministic noise seed; different values give different clouds, the same value repeats identically. Default 0.234. |
| center | vec2 | [0, 0] | vec2 | Centre of the vortex in screen coordinates relative to the centre of the frame, in frame units (1 = smaller frame dimension). Default [0, 0]. |
| z_dist | float | 1 | 0.001..100 | Scales the distance of the texture plane: values greater than 1 move it farther away and make the pattern smaller, values below 1 enlarge it. Default 1, range 0.001 or greater; clean-room caps at 100. |
| latitude | float | 30 | -80..80 | Tilt of the texture plane in degrees; positive latitude tilts the image down and negative tilts it up. Keep within about -35..35 to avoid aliasing toward the horizon. Default 30, range -80..80. |
| boiling_mode | bool | false | bool | When on, the clouds evolve (boil) smoothly over time using a third noise dimension. Default off. |
| boil_details | float | 0.55 | 0..1 | Amount of fine high-frequency detail in the boiling motion; 0 evolves all octaves together smoothly, 1 makes high-frequency octaves evolve faster and noisier. Default 0.55; only used when Boiling Mode is on. |
| boil_speed | float | 1 | -8..8 | Speed of cloud boiling over time; 0 gives no boiling. Default 1. Documented range any; clean-room caps at -8..8. Only used when Boiling Mode is on. |
| vortex_start | float | 72 | -36000..36000 | Amount of vortex rotation in approximate degrees at the edge of the frame (radius 0.5 in frame units). Default 72. Documented range any; clean-room caps at -36000..36000. |
| vortex_speed | float | 30 | -36000..36000 | Speed of vortex rotation in approximate degrees per second at the edge of the frame; non-zero animates the vortex automatically. Default 30. Documented range any; clean-room caps at -36000..36000. |
| angle_offset | float | 0 | -36000..36000 | Rotation in degrees combined with the vortex, applied to the inner region while the outer region follows the vortex; negative values rotate inner and outer regions in opposite directions. Default 0. Documented range any; clean-room caps at -36000..36000. |
| inner_radius | float | 0.04 | 0..2 | Radius in frame units from the vortex centre at which the vortexing is phased in (smoothstep to the frame edge), reducing distortion at the very centre. Default 0.04, range 0 or greater; clean-room caps at 2. |
| pre_scale_lights | float | 1 | 0..8 | Scales the raw noise pattern before Pre Offset Darks and the colour ramp. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| pre_offset_darks | float | 0 | -8..8 | Offsets the darker regions of the noise pattern before the colour parameters: adds value * (1 - clamp(pattern, 0, 1)). Default 0. Documented range any; clean-room caps at -8..8. |
| brightness1 | float | 1 | 0..8 | Scales Color1 before the colour ramp; increase for more contrast. Default 1. |
| color1 | color | [1, 1, 1] | color | Colour of the brighter parts of the texture (top stop of the ramp). Documented default rgb [1, 1, 1]. |
| mid_color1_enable | bool | false | bool | Turns the Mid Color1 stop on or off. Default off. |
| mid_color1 | color | [0.7, 0.7, 0.7] | color | Darker mid color stop placed at noise position 0.75 (between Color1 and Color0). Documented default rgb [0.7, 0.7, 0.7]; only used when Mid Color1 Enable is on. |
| mid_color2_enable | bool | false | bool | Turns the Mid Color2 stop on or off. Default off. |
| mid_color2 | color | [0.5, 0.5, 0.5] | color | Middle mid color stop placed at noise position 0.5. Documented default rgb [0.5, 0.5, 0.5]; only used when Mid Color2 Enable is on. |
| mid_color3_enable | bool | false | bool | Turns the Mid Color3 stop on or off. Default off. |
| mid_color3 | color | [0.2, 0.2, 0.2] | color | Lighter mid color stop placed at noise position 0.25 (between Color0 and Color2). Documented default rgb [0.2, 0.2, 0.2]; only used when Mid Color3 Enable is on. |
| color0 | color | [0, 0, 0] | color | Colour of the darker parts of the texture (bottom stop of the ramp). Documented default rgb [0, 0, 0]. |
| offset0 | float | 0 | -4..4 | Adds this value to every channel of Color0; negative values increase contrast. Default 0. Documented range any; clean-room caps at -4..4. |
| scale_lights | float | 1 | 0..8 | Scales the result after the colours are applied. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| offset_darks | float | 0 | -8..2 | Adds this gray value to the darker regions of the result, weighted by (1 - luma); negative values increase contrast. Default 0, range -8..2. |
| hue_shift | float | 0 | -8..8 | Shifts the hue of the texture in revolutions (red to green to blue to red = 1). Default 0. Documented range any; clean-room caps at -8..8. |
| saturation | float | 1 | -2..8 | Scales color saturation around Rec.709 luma; 0 is monochrome, negative values invert chroma. Default 1, range -2..8. |
| bg_brightness | float | 1 | 0..8 | Scales the Background layer brightness before combining with the texture. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| combine | enum | Clouds Only | "Clouds Only", "Mult", "Add", "Screen", "Difference", "Overlay" | How the vortex cloud texture is combined with the Background (optional background input, else the source): Clouds Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Clouds Only. |
| input_opacity | enum | Normal | "All Opaque", "Normal", "As Premult" | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| output_opacity | enum | Copy From Input | "All Opaque", "Copy From Input" | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| use_mask | bool | false | bool | NinoCut integration toggle: activates the optional mask image input. Default off (Sapphire Mask: None). |
| mask_use | enum | Luma | "Luma", "Alpha" | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| blur_mask | float | 0.05 | 0..100 | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. Only used when the mask input is active. |
| invert_mask | bool | false | bool | Invert the matte after blurring so the effect applies where the mask is black instead of white. Default off. |
| show_center | bool | true | bool | Host on-screen widget toggle for the Center parameter (After Effects / Premiere only). Default on. Kept for manifest parity; it has no visual effect on the rendered pixels. |


## Inputs and output

- `background` (optional, role background): `--effect-input background=<png>`. Falls back to the implicit source layer when omitted.
- `mask` (optional, role matte): `--effect-input mask=<png>`. Only evaluated when `use_mask` is on.
- Output: premultiplied RGBA8, same dimensions as the source (`dimensions: "same"`), no custom bounds. All float/int/color/vec2 parameters (and shift start/speed, phase and vortex rotation) are animatable; enum modes and boolean toggles are step/static.

## Presets

| Preset | Description |
| --- | --- |
| `classic_vortex` | Documented Sapphire defaults: 6-octave clouds twisted 72 degrees at the edge on a 30 degree tilted plane, rotating at 30 degrees per second. |
| `spiral_galaxy` | Opaque six-octave blue-violet spiral screened over the background, with counter-rotating inner region. |
| `cyclone` | Fast-spinning slate storm vortex with tight inner radius and an opaque cool ramp. |
| `golden_whirl` | Reverse-spinning warm amber vortex overlaid on the source. |
| `boiling_storm` | Boiling violet-to-teal vortex overlaid opaque on the source. |
| `masked_twist` | Static 180 degree vortex overlaid only where the mask input is white; gray mask values scale the warp amplitude (supply --effect-input mask=...). |
| `twin_galaxy` | Off-centre opaque six-octave violet spiral with opposite inner/outer rotation, screened over the background. |

Use `--effect-preset NAME`; `--effect-params` JSON overrides apply on top. Presets that set `use_mask: true` need `--effect-input mask=<png>`; without the input the mask is inactive.

## Clean-room approximations and limits

- Official documentation does not publish the vortex angle profile, plane projection or noise basis; the smoothstep-phased radial twist, counter-rotating inner region via Angle Offset, horizon guard, 1.9 contrast expansion, ramp positions and 5-tap blur kernel are clean-room definitions. Mask gray values scale the warp coordinates because the texture is generated procedurally.
- **Fuel**: 1..8 octaves (default 6) = 1 `noise2` call per octave per pixel (`noise3` when boiling) plus polar/trig and projection math. Capped at 8 octaves for fuel.
- **Manifest**: schema `ninocut.plugin/v3`, id `com.themikudev.mainfx.sapphire_cloudsvortex`, no `version` field, skills `["SKILL.md"]`.
- **Fuel**: fuel is deterministic per pixel (base 200M + 1024 per source pixel). All passes (3 mask passes + shader) run per pixel; the mask passes are cheap and the noise loop dominates. Octaves are clamped internally to the manifest range so fuel stays bounded.
