# Electrify

NinoCut MainFX effect `com.themikudev.mainfx.universe_electrify` - clean-room remake of Maxon / Red Giant **Universe - Electrify** (Universe | Stylize, catalog `fx-rg-universe-electrify`). Output: source-sized premultiplied `rgba8`.

Written only from the public documentation notes in `research/parts/redgiant_u04.md` and the Maxon help page `Stylize_electrify.md`. No Red Giant code, binaries or presets were used. The docs describe every control and its qualitative behavior (plus a few example values and default statements that conflict on Blend Mode) but publish no formulas, most numeric ranges/defaults, or preset looks; every formula, default, range and preset here is an explicit clean-room choice.

## Behavior

### 1. Noise sources
- **Fractal Noise** (index 0): 4-octave `fbm2` of rotated/scaled coordinates. Centered normalized coords `px = (x+0.5)/height`, `py = (y+0.5)/height` are rotated by FN Rotation, `py` is divided by FN Aspect (low aspect stretches features horizontally → vertical bolts; high aspect compresses → horizontal ripples), multiplied by `freq = 1.5 + fn_scale*0.125`, shifted by FN Scroll X/Y (value*0.05 noise units), Evolution Offset (value*0.04) and `time*evolution_speed*0.05`. Seed = `17 + random_seed*3.7 + time*evolution_speed*0.09 + evolution_offset*0.23`.
- **Image Contours** (1): axial 1px nearest luma gradient `clamp((|L_left-L_right| + |L_up-L_down|)*2.2, 0, 1)` of the premultiplied source.
- **Noise + Image Contours** (2): `clamp(0.6*fractalField + 0.6*lumaContour, 0, 1)`.
- **Alpha Outline** (3): axial 1px nearest alpha gradient `clamp((|a_left-a_right| + |a_up-a_down|)*2.0, 0, 1)` (content without alpha yields scattered blobs, as the docs note).
- Luma/alpha contour samples are only read when a contour/outline Noise Source or Image Contours Matte is selected.

### 2. Distortion
When Distortion > 0, two domain-warp fields `fbm2` with Distortion Octaves (clamped 1..8) are sampled at `freq_d = 2 + (100 - distortion_scale)*0.14` (low Distortion Scale = fine jaggedness, high = large smooth wobble), rotated and aspect-stretched like the main field. Warp amplitude = `distortion/100 * (0.25 + 0.75*distortion_influence/100) * 1.35` noise units, added to the main field lookup coordinates. Distortion 0 skips the warp fields entirely (smooth pool-like field).

### 3. Coverage and color
Threshold `thr = 1 - fn_contrast/500` (clamped 0..0.995): FN Contrast 40 keeps roughly the top 8% of the field, 400 roughly the top 80% (as documented). Line coverage `g = clamp((n - thr)/(1 - thr), 0, 1)`. Color = `mix(Color 1, Color 2, g)`, so bright filament cores take Color 2. Coverage weight `ew = clamp(g * brightness/100 * 1.8, 0, 1)`; Brightness 0 renders Electrify invisible and 100 is scene-filling.

### 4. Glow halo (fractal-noise sources only)
When Glow Intensity > 0 and a fractal-noise mode is active, four single-octave `noise2` probes at ±`glow_radius*0.45` px (converted to field units) are averaged, passed through the same contrast threshold, and added to the ramp color and coverage by `hg * glow_intensity/100 * 0.85`. Contour-based modes skip the halo. This is a low-cost approximation, not a multi-pass blur.

### 5. Matte
When Matte Source is not None: **Fractal Noise** builds a 3-octave `fbm2` field rotated/scaled/aspect-stretched by Matte Scale/Aspect/Rotation/Scroll with `time*matte_evolution_speed*0.09` evolution; **Image Contours** reuses the luma contour field. The matte field goes through the same threshold mapping with Matte Contrast, then multiplies by Matte Brightness, giving the matte value 0..1. It multiplies effect coverage `ew`. When Matte Source Alpha is on, it also multiplies the source alpha. View Matte Source displays the contrast-shaped matte as opaque grayscale (before brightness).

### 6. Mask
Enable Mask builds a rotated Rectangle or Ellipse at Mask Position (normalized), Width/Height px and Angle degrees. Signed inside metric `d01` (rectangle: `min(hw-|lx|, hh-|ly|)/min(hw,hh)`; ellipse: `1 - hypot(lx/hw, ly/hh)`). Feather `fe = mask_feather/100` in -1..1, half-width `w = 0.02 + |fe|*0.48`:
- `fe >= 0`: `mk = smoothstep(0, 1, (d01 + w)/(2w))` — gradient centered on the boundary and pushed outward toward the edges as feather grows.
- `fe < 0`: `mk = smoothstep(0, 1, d01/(2w))` — gradient pulled inward toward the mask center.
At 0 the transition is only ±0.02 (effectively hard). Mask Invert flips it. The mask multiplies effect coverage. View Mask (when enabled) shows the mask as opaque grayscale and takes precedence over View Matte Source.

### 7. Blending, opacity, alpha
Final effect coverage `ew = ew * matte * mask * electrify_opacity/100`. The source is sampled at (x,y), converted to straight color, multiplied by Source Opacity (color and alpha). Let s = source straight color, sa = source alpha after opacity, C = effect ramp color, ew = coverage:

| Blend Mode | Straight output RGB | Alpha |
| --- | --- | --- |
| None | C | ew |
| Normal | `mix(s, C, ew)` | `sa + ew*(1-sa)` |
| Screen | `mix(s, 1-(1-s)(1-C), ew)` | `sa + ew*(1-sa)` |
| Add | `clamp(s + C*ew, 0, 1)` | `sa + ew*(1-sa)` |
| Multiply | `mix(s, s*C, ew)` | `sa + ew*(1-sa)` |
| Overlay | `mix(s, s<0.5 ? 2sC : 1-2(1-s)(1-C), ew)` | `sa + ew*(1-sa)` |
| Saturation | `mix(s, luma(s) + (s - luma(s))*chroma(C), ew)` | `sa + ew*(1-sa)` |
| Cutout | `mix(s, C, step(0.5, ew))` (hard edge) | `sa + ew*(1-sa)` |

Unmult (on) sets alpha to `max(RGB)` of the straight result, turning black areas transparent. Output is premultiplied RGBA8: `rgb * alpha`, clamped so RGB ≤ alpha. The docs state Blend Mode default as both None (examples) and Screen (mask text); this plugin defaults to None.

## Parameters

43 parameters across Source and Distortion / Distortion Settings / Brightness & Evolution / Blending / Fractal Noise Settings / Matte Settings / Mask Settings / Remaining: `noise_source`, `color_1`, `color_2`, `distortion`, `distortion_scale`, `distortion_influence`, `distortion_octaves`, `brightness`, `evolution_speed`, `evolution_offset`, `blend_mode`, `fn_contrast`, `fn_scale`, `fn_aspect`, `fn_rotation`, `fn_scroll_x`, `fn_scroll_y`, `matte_source`, `matte_evolution_speed`, `matte_brightness`, `matte_contrast`, `matte_scale`, `matte_aspect`, `matte_rotation`, `matte_scroll_x`, `matte_scroll_y`, `view_matte_source`, `enable_mask`, `mask_shape`, `mask_position`, `mask_width`, `mask_height`, `mask_angle`, `mask_invert`, `mask_feather`, `view_mask`, `glow_intensity`, `glow_radius`, `random_seed`, `unmult`, `matte_source_alpha`, `electrify_opacity`, `source_opacity`. See `marketplace.json` for types, defaults, ranges and descriptions.

## Presets

`electric_fractal_default`, `lightning_bolts`, `plasma_currents`, `aqua_purple_swap`, `grunge_cutout`, `contour_arcs`, `masked_halo`, `matte_ripples`.

## Clean-room approximations and limits

- Documented: Noise Source options and behavior; Color 1/Color 2; Distortion default 20 (0 smooth, 100 maximum); Distortion Scale default 5, Distortion Influence default 50, Distortion Octaves default 4 (examples 1/4/8); Brightness 0..100; Evolution Speed/Offset; Blend Mode names None, Normal, Saturation, Cutout, Screen (conflicting defaults); FN Contrast examples 40 (~8%) and 400 (~80%); FN Aspect 0.1 vertical, 1.0 neutral, 1.5+ horizontal, >7 ripples; FN Rotation/Scroll X/Y; Matte Source Fractal Noise/Image Contours, Matte Contrast examples 25/500, other matte controls; Mask Shape/Position/Width/Height/Angle/Invert/Feather -100..100/View; Glow Intensity and Glow Radius (examples 5 and 90); Random Seed; Unmult; Matte Source Alpha; Electrify Opacity; Source Opacity. No formulas, most numeric ranges/defaults, distortion scale units, glow implementation, or preset names are published.
- The electric currents are a thresholded fractal field / contour field with two-fbm domain warping, an original clean-room approach; the real Electrify noise/tiling algorithm is undocumented.
- Fractal-noise octaves are fixed at 4 for the main field and 3 for the matte (SDK fbm2 cap 8); Distortion Octaves is honored 1..8.
- Threshold mapping `1 - contrast/500` is derived from the documented 40→~8% and 400→~80% examples.
- Glow is a 4-tap single-octave halo in the main field domain and only runs for fractal-noise modes; contour modes have no halo.
- Image Contours/Alpha Outline use 1px axial premultiplied gradients, not edge detection with thinning.
- Saturation blend adopts the chroma (max-min over luma) of the ramp color; Cutout is a hard 50% coverage step. Overlay/Saturation/Cutout are clean-room formulas.
- View Mask and View Matte Source output opaque grayscale regardless of Unmult or Source Opacity; View Mask wins if both are set.
- Unmult is applied after blending and sets alpha to max(RGB) rather than keying black before blending.
- No extra inputs, buffers, passes or persistent state.

## Performance and fuel

Single pass. Defaults (Fractal Noise, distortion 20): main field = 2 distortion `fbm2` calls (Distortion Octaves, default 4) + 1 main `fbm2` (4 octaves) + 4 `noise2` halo taps; no contour reads. Contour/outline sources add 8 axial nearest reads (4 neighbors × RGBA) instead of the main field. Matte adds 1 `fbm2` (3 octaves) only when Matte Source is set (Image Contours matte reuses the contour field). Distortion 0 skips warp calls; glow 0, matte None, mask off, and view branches all early-out. Fuel stays within the NinoCut 1.8.0 per-pixel budget at defaults.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_electrify' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_electrify' --out 'D:\fx\ninocut-fx-test\wave7\universe_electrify\plugin.wasm' --no-package --json
```

License MIT. Original NinoCut DSL v3 implementation.
