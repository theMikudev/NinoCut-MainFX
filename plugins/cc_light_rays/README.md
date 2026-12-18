# CC Light Rays

NinoCut MainFX effect `com.themikudev.mainfx.cc_light_rays` (After Effects 27.0.1 Cycore CC Light Rays, catalog `fx-native-cc-light-rays`).

CC Light Rays creates radiating streaks of light from a source at **Center**, typically overlaid on a background with a Transfer Mode. Adobe documents Intensity, Center, Radius, Warp Softness, Shape (Round, Square), Direction (rotation of the source, unused when Round), Color from Source (on by default), Allow Brightening (on by default, boost at Intensity 100 or greater), Color and Transfer Mode (None, Add, Lighten, Screen), with extended ranges for Intensity, Radius and Warp Softness, but publishes no internal algorithm or numeric defaults.

## Behavior

- **Center, shape & aperture:** `center` is a normalized vec2 converted to pixels `C = (center.x*width, center.y*height)`; pixel offset is `(px, py) = (x - Cx, y - Cy)`, Euclidean distance `d_e = hypot(px, py)` and angle `theta = atan2(py, px)`. With `shape = Round`, shape distance `d = d_e`. With `shape = Square`, the offset is rotated by `direction` degrees into `(rx, ry)` and `d = max(|rx|, |ry|)`; the source aperture is then a square rotated by Direction and the angular ray pattern uses `theta - direction`. `radius` (pixels, clamped to >= 0.5) defines the aperture; along a pixel's radial line the aperture boundary sits at scale `s_a = clamp(radius / max(d, 1e-4), 0, 1)` (pixels inside the aperture have `s_a = 0`).
- **Radial taps (capped):** 16 bilinear taps `k = 0..15`, `f = k/15`, `s = mix(s_a, 1, f)`. Tap weight `w = max(1 - f, 0)^p + 1e-4` with `p = mix(2.4, 0.75, softness)` (`softness = warp_softness/100`), so taps concentrate near the aperture and streaks extend outward to the pixel. Taps are averaged per channel to give the premultiplied ray sample `(A_rgb, A_a)`.
- **Warp Softness (0..100):** Two effects run together. (1) Each tap's sampling angle is offset by `warp = softness * 0.30 * sin(theta_used*3 + k*2.3999632 + f*4)`, applied in pixel space as `theta + warp * (0.25 + 0.75*s)`. At 0 every tap is strictly radial and rays stay distinct; at 100 taps fan across angles, mixing neighboring rays into soft haze. (2) Angular striation `1 + (1 - softness) * 0.30 * sin(theta_used*11 + 1.5*sin(theta_used*3 + 0.7))` modulates ray brightness; it is strongest (30%) at softness 0 and vanishes at 100. The falloff exponent `p` also drops from 2.4 to 0.75, spreading light farther from the aperture.
- **Radius & attenuation:** A larger Radius makes `s_a` larger (longer tap span near the aperture) and reduces radial attenuation `att = 1 / (1 + 0.6 * max(d/radius - 1, 0))`, so rays start stronger and reach farther before fading. Outside the aperture brightness falls as `1/(1 + 0.6*(d/radius - 1))`.
- **Intensity & Allow Brightening:** `g = clamp(intensity, 0, 1000) / 100`. With Allow Brightening on, effective gain is `g_eff = g * (1 + 0.5 * max(g - 1, 0))`: values at or below 100% behave linearly, values above 100% get an extra superlinear boost (for example 200% -> 3x, 400% -> 8x). With Allow Brightening off, `g_eff = g`. Total ray modulation `mod = striation * att * g_eff`.
- **Color from Source on:** Ray premultiplied color is `(A_rgb * mod, clamp(A_a * mod, 0, 1))`. Ray straight color is recovered as `A_rgb / max(A_a, 1e-5)`.
- **Color from Source off:** The sampled source luminance `lum = clamp(0.2126*A_r + 0.7152*A_g + 0.0722*A_b, 0, 1)` drives brightness while the ray color is the straight `color` RGB with alpha `color.a`: `ray_pm = color.rgb * color.a * lum * mod`, `ray_a = clamp(lum * color.a * mod, 0, 1)`. The ray pattern still follows the source's luminance structure, so bright source areas still emit the strongest rays.
- **Transfer Mode:** Let rays be a layer with straight color `Cr = ray_pm / max(ray_a, 1e-5)` and alpha `ar = ray_a`; the original source has premultiplied color `src_p`, alpha `ab = src_a` and straight color `Cb = src_p / max(ab, 1e-5)`.
  - `None`: output is only the ray layer.
  - `Add`, `Lighten`, `Screen`: composite rays over the source per channel: `co = ray_pm*(1-ab) + src_p*(1-ar) + ar*ab*B(Cb, Cr)`, `ao = ar + ab*(1-ar)`, with `B` = `min(1, Cb+Cr)` (Add), `max(Cb, Cr)` (Lighten), `Cb + Cr - Cb*Cr` (Screen).
- **Output:** RGBA8, source dimensions, premultiplied, clamped 0..1. One shader, one 16-iteration loop (64 bilinear channel fetches per pixel); 64x64 renders are comfortably inside the 200M fuel budget.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| intensity | float | 100 | 0..1000 (percent) | Power of the light (100% = neutral). With Allow Brightening on, values above 100 receive an extra superlinear boost; with it off the gain stays linear and clamps at the RGBA8 output. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Origin of the radiating light rays in normalized layer coordinates (0..1 = layer width/height). |
| radius | float | 32 | 0..2048 (px) | Radius (size) of the light source in pixels. Larger radii enlarge the emitting aperture, brighten the accumulated rays and let them reach farther before attenuating. |
| warp_softness | float | 50 | 0..100 (percent) | Softness/warping of the rays: 0 keeps taps strictly radial with sharp distinct rays; higher values fan taps across angles and drop the angular striation, merging rays into larger, subtler glow. |
| shape | enum | "Round" | Round, Square | Shape of the light source: Round uses the Euclidean distance from Center; Square uses the rotated Chebyshev distance, so the aperture is a square rotated by Direction. |
| direction | float | 0 | -360..360 (degrees) | Rotates the square light source (and its angular ray pattern). Unused when Shape is Round. |
| color_from_source | bool | true | bool | On: ray color is sampled from the source layer. Off: rays use the Color parameter tinted by the sampled source luminance. |
| allow_brightening | bool | true | bool | On: Intensity values of 100% or more get an additional boost (effective gain = g * (1 + 0.5 * max(g - 1, 0))). Off: effective gain is the plain linear Intensity/100. |
| color | color | "#ffffff" | color | Ray color used when Color from Source is off. |
| transfer_mode | enum | "None" | None, Add, Lighten, Screen | How the rays combine with the source layer: None outputs only the rays; Add, Lighten and Screen composite the ray layer over the source. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| soft_white_round | 16-tap round ray burst using source colors, rendered alone. | intensity=110, center=[0.5,0.5], radius=28, warp_softness=55, shape="Round", direction=0, color_from_source=true, allow_brightening=true, color="#ffffff", transfer_mode="None" |
| golden_sun_screen | Warm golden rays from a manual Color, screened over the source. | intensity=140, center=[0.5,0.45], radius=36, warp_softness=35, shape="Round", direction=0, color_from_source=false, allow_brightening=true, color="#ffd27a", transfer_mode="Screen" |
| square_starburst_add | Rotated 25 degree square aperture starburst added to the source. | intensity=160, center=[0.5,0.5], radius=30, warp_softness=20, shape="Square", direction=25, color_from_source=false, allow_brightening=true, color="#fff1c9", transfer_mode="Add" |
| soft_haze_lighten | High Warp Softness haze that lightens the source with sampled colors. | intensity=80, center=[0.5,0.5], radius=48, warp_softness=90, shape="Round", direction=0, color_from_source=true, allow_brightening=true, color="#ffffff", transfer_mode="Lighten" |
| crimson_beacon | Tight crimson ray beacon with low softness, screened over the source. | intensity=180, center=[0.35,0.6], radius=18, warp_softness=10, shape="Round", direction=0, color_from_source=false, allow_brightening=true, color="#ff3b5c", transfer_mode="Screen" |

## Defaults and fidelity notes

Adobe documents no numeric defaults, ranges or ray algorithm for CC Light Rays, only that Intensity, Radius and Warp Softness have extended ranges and that Allow Brightening boosts at Intensity 100 or greater. NinoCut defines: Intensity `100` (0..1000 percent), Center `[0.5, 0.5]`, Radius `32 px` (0..2048), Warp Softness `50` (0..100 percent), Shape `Round` (Round, Square), Direction `0` degrees (-360..360), Color from Source on, Allow Brightening on, Color `#ffffff`, Transfer Mode `None` (None, Add, Lighten, Screen). The 16-tap radial aperture model, angular tap fanning, striation, attenuation and the superlinear brightening curve are NinoCut's own closed-form design filling in Adobe's undocumented internals. AE's sources disagree on 32-bpc support; NinoCut outputs RGBA8 (Allow Brightening can still brighten until RGBA8 clipping).

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.cc_light_rays `
  --effect-preset golden_sun_screen --session-id <ID> --json
```

Pulse the rays by animating Intensity and Radius:

```json
{"intensity":{"keyframes":[{"frame":0,"value":80},{"frame":15,"value":220},{"frame":45,"value":100}],"interpolation":"ease"},"radius":{"keyframes":[{"frame":0,"value":24},{"frame":15,"value":44},{"frame":45,"value":30}],"interpolation":"ease"}}
```