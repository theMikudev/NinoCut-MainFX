# CloudsPerspective

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_cloudsperspective` (catalog `fx-sapphire-cloudsperspective`, vendor Boris FX Sapphire 2027, category Fractal Clouds, plug-in id S_CloudsPerspective, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

CloudsPerspective generates procedural fractal-cloud noise transformed onto a 3D plane with perspective and optionally combines it with a background clip (optional `background` input, or the implicit source layer) using Clouds Only, Mult, Add, Screen, Difference or Overlay.

### Plane projection (clean-room)
- **Coordinates**: `u = (x - (width-1)/2) / min(width, height)`, `v` likewise (y down, smaller frame dimension = 1).
- **Ray / plane**: camera at the origin, pixel ray `d = (u, v, Tele Lens Width)`. The texture plane is at `z = Z Dist` in world space and is rotated by `R = Rz(Roll) * Rx(Latitude) * Ry(Swing)`. The ray is transformed to plane space as `local = Ry(-Swing) * Rx(-Latitude) * Rz(-Roll) * d`; the hit point is `p = local * Z Dist / local.z`. At zero angles this reduces to `(u * ZDist / Tele, v * ZDist / Tele)`: larger Tele zooms in with less perspective, larger Z Dist moves the plane farther (smaller pattern).
- **Horizon guard**: `local.z` is floored at 0.06 so grazing rays near latitude extremes stay finite (no true infinite horizon; lat ±80 deg is allowed but ±35 deg is recommended as documented).
- **Frequency**: base frequency clamped to 0.01..64 cycles per plane unit; Frequency Rel X scales x only. Unlike S_Clouds, frequency is not limited by octave count (the perspective plane itself provides zoom).
- **Octaves**: documented 1..10 with default 6; clean-room caps at **8** for fuel. Noise value `noise2` (or `noise3` with boiling) at `(p + Shift) * f * 2^i`, amplitude `0.5^i`, seed `Seed*53+3 + i*17.31`, normalised, then expanded with `(n-0.5)*1.9+0.5`.
- **Boiling Mode**: `z_i = time * BoilSpeed * (0.35 + 1.3 * BoilDetails * i / max(Octaves-1, 1)) + i * 7.3`.
- **Shift Start / Shift Speed**: added to the plane hit point `p` before frequency scaling, in frame units.

### Tone, colour and grade (clean-room)
- **Pre Scale Lights** scales the noise; **Pre Offset Darks** adds `value * (1 - clamp(n,0,1))`; result clamped as ramp position `t`.
- **Ramp stops**: Color0 (+Offset0) at 0, optional Mid Color3 at 0.25, optional Mid Color2 at 0.5, optional Mid Color1 at 0.75, Color1 * Brightness1 at 1; disabled mids are skipped. Piecewise-linear RGB interpolation.
- **Scale Lights** multiplies RGB; **Offset Darks** adds `OffsetDarks * (1 - luma)`; **Hue Shift** rotates around neutral (1,1,1) by revolutions; **Saturation** scales chroma around Rec.709 luma (-2..8). Clamped 0..1.

### Combine, opacity and mask
- **Background** from the optional `background` input or source, scaled by Bg Brightness; **Input Opacity** Normal / All Opaque / As Premult; **Combine** Clouds Only/Mult/Add/Screen/Difference/Overlay (Overlay uses the background as base); **Output Opacity** All Opaque or Copy From Input. RGB premultiplied by output alpha.
- **Mask (warp-amplitude semantics)**: as documented for this effect, gray values scale the warping amplitude instead of crossfading with the source. With `use_mask` on and the optional `mask` input present, the matte M (Mask Use Luma/Alpha, Gaussian Blur Mask 5-tap approximation, optional Invert) is used as `p = mix(p_flat, p_perspective, M)`, where `p_flat = (u*ZDist/Tele, v*ZDist/Tele)`. M = 1 gives the full rotated perspective plane, M = 0 gives flat, un-tilted cloud coordinates; the effect then still combines with the source/background through Combine.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frequency | float | 2 | 0.01..64 | Spatial frequency of the texture in the cloud plane; increase to zoom out, decrease to zoom in. Documented default 2, range 0.01 or greater; clean-room caps at 64. |
| frequency_rel_x | float | 0.4 | 0.01..100 | Relative horizontal frequency of the texture. Increase to compress horizontally (stretch vertically) or decrease to stretch horizontally. Default 0.4. |
| octaves | int | 6 | 1..8 | Number of summed noise layers; each octave doubles frequency and halves amplitude. Documented default 6, range 1..10; clean-room caps at 8 for fuel. |
| seed | float | 0.234 | 0..10000 | Initialises the deterministic noise seed; different values give different clouds, the same value repeats identically. Default 0.234. |
| z_dist | float | 1 | 0.001..100 | Scales the distance of the texture plane: values greater than 1 move it farther away and make the pattern smaller, values below 1 enlarge it. Default 1, range 0.001 or greater; clean-room caps at 100. |
| latitude | float | -35 | -80..80 | Tilt of the texture plane in degrees; positive latitude tilts the image down and negative tilts it up. Keep within about -35..35 to avoid aliasing toward the horizon. Default -35, range -80..80. |
| swing | float | 0 | -1080..1080 | Rotation of the texture plane around its vertical axis in degrees in its initial frame. Default 0. Documented range any; clean-room caps at -1080..1080. |
| roll | float | 0 | -1080..1080 | Tilts/rotates the result from side to side in degrees around the view axis. Default 0. Documented range any; clean-room caps at -1080..1080. |
| tele_lens_width | float | 1 | 0.2..3 | Amount of lens telescoping: increase to zoom in with less perspective, decrease for a wider viewing angle with more perspective. Default 1, range 0.2..3. |
| boiling_mode | bool | false | bool | When on, the clouds evolve (boil) smoothly over time using a third noise dimension. Default off. |
| boil_details | float | 0.55 | 0..1 | Amount of fine high-frequency detail in the boiling motion; 0 evolves all octaves together smoothly, 1 makes high-frequency octaves evolve faster and noisier. Default 0.55; only used when Boiling Mode is on. |
| boil_speed | float | 1 | -8..8 | Speed of cloud boiling over time; 0 gives no boiling. Default 1. Documented range any; clean-room caps at -8..8. Only used when Boiling Mode is on. |
| shift_start | vec2 | [0, 0] | vec2 | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| shift_speed | vec2 | [0.5, 0] | vec2 | Automatic translation speed of the texture in frame units per second, added as Shift Start + Shift Speed * time. Default [0.5, 0]. |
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
| combine | enum | Clouds Only | "Clouds Only", "Mult", "Add", "Screen", "Difference", "Overlay" | How the perspective cloud texture is combined with the Background (optional background input, else the source): Clouds Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Clouds Only. |
| input_opacity | enum | Normal | "All Opaque", "Normal", "As Premult" | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| output_opacity | enum | Copy From Input | "All Opaque", "Copy From Input" | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| use_mask | bool | false | bool | NinoCut integration toggle: activates the optional mask image input. Default off (Sapphire Mask: None). |
| mask_use | enum | Luma | "Luma", "Alpha" | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| blur_mask | float | 0.05 | 0..100 | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. Only used when the mask input is active. |
| invert_mask | bool | false | bool | Invert the matte after blurring so the effect applies where the mask is black instead of white. Default off. |


## Inputs and output

- `background` (optional, role background): `--effect-input background=<png>`. Falls back to the implicit source layer when omitted.
- `mask` (optional, role matte): `--effect-input mask=<png>`. Only evaluated when `use_mask` is on.
- Output: premultiplied RGBA8, same dimensions as the source (`dimensions: "same"`), no custom bounds. All float/int/color/vec2 parameters (and shift start/speed, phase and vortex rotation) are animatable; enum modes and boolean toggles are step/static.

## Presets

| Preset | Description |
| --- | --- |
| `classic_perspective` | Documented Sapphire defaults: 6-octave white-to-black clouds on a plane tilted by latitude -35 degrees. |
| `horizon_dawn` | Gently tilted warm dawn ramp overlaid on the source with modest swing and roll. |
| `aerial_sky` | Opaque blue-white sky deck seen from a longer tele lens at greater distance. |
| `storm_deck` | Opaque slate storm clouds with all three mid stops and a positive 25 degree tilt. |
| `boiling_nebula` | Boiling magenta-to-teal six-octave nebula on a swinging plane, screened opaque over the background. |
| `masked_tilt` | Rolled perspective clouds overlaid only where the mask input is white; gray mask values scale the warp amplitude (supply --effect-input mask=...). |

Use `--effect-preset NAME`; `--effect-params` JSON overrides apply on top. Presets that set `use_mask: true` need `--effect-input mask=<png>`; without the input the mask is inactive.

## Clean-room approximations and limits

- Official documentation does not publish the projection matrices, horizon handling, noise basis or ramp positions; this is a clean-room ray/plane projection of deterministic NinoCut value-noise fBm. The mask scaling is applied to the plane coordinates rather than to an image warp, because the texture is generated procedurally.
- **Fuel**: 1..8 octaves (default 6) = 1 `noise2` call per octave per pixel (`noise3` when boiling), one pass over the geometry. Capped at 8 octaves for fuel; latitude extremes stretch the plane and can alias more than the fuel cost.
- **Manifest**: schema `ninocut.plugin/v3`, id `com.themikudev.mainfx.sapphire_cloudsperspective`, no `version` field, skills `["SKILL.md"]`.
- **Fuel**: fuel is deterministic per pixel (base 200M + 1024 per source pixel). All passes (3 mask passes + shader) run per pixel; the mask passes are cheap and the noise loop dominates. Octaves are clamped internally to the manifest range so fuel stays bounded.
