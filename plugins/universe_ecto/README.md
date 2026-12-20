# Ecto

NinoCut MainFX effect `com.themikudev.mainfx.universe_ecto` - clean-room remake of Maxon / Red Giant **Universe - Ecto** (Universe | Stylize, catalog `fx-rg-universe-ecto`). Output: source-sized premultiplied `rgba8`.

Written only from the public documentation notes in `research/parts/redgiant_u04.md` and the Maxon help page `Stylize_ecto.md`. No Red Giant code, binaries or presets were used. The docs describe every control and its qualitative behavior (including a few example values) but publish no formulas, ranges for most numeric controls, or preset looks; every formula, default, range and preset here is an explicit clean-room choice.

## Behavior

### 1. Animated distortion fractal field
When Distortion, Distort Source or Noise is non-zero, two field values are evaluated at the pixel with `ecf_field` to produce unit offsets `u1, u2` in -1..1 plus scalar `fv`:

- Normalized coordinates: `nx = (x+0.5)/height`, `ny = ((y+0.5)/height)/aspect`. They are rotated by Direction (degrees), scaled by `freq = mix(6.0, 0.7, scale/100)` (Scale 100 zooms in = fewer fractals, Scale 1 = many small fractals), and scrolled along the rotated x axis by `time * flow * 0.025`.
- Seed/evolution: `sd = 73.9 + evolution*0.41 + time*flow*0.06` drives all octaves; second field uses `sd + 31` at offset (17.3, 9.1).
- Pattern 0 Clouds: `fbm2(u,v,sd,complexity)`. Pattern 1 Plasma: ridged `1 - |2*fbm - 1|`. Pattern 2 Electric: `0.75*|sin(9*fbm)| + 0.25*fbm2(2u,2v,sd+7)`. Pattern 3 Brimstone: `0.65*(1 - clamp(worley2(2.2u,2.2v,sd)*1.3, 0, 1)) + 0.35*fbm`.
- Detail: adds `(noise2(u*5, v*5, sd+13) - 0.5) * clamp(detail/500, 0, 1) * 0.6` to the field. Complexity clamps to 1..8 octaves (SDK fbm2 limit).

### 2. Glow gather
- Glow growth `grow = 2^(glow_intensity*0.42) - 1` (0 at Glow Intensity 0 disables the glow); radius `R = max(1, grow * (1.5 + size*0.12))` px.
- Inner ring radius `Ri = R*(0.15 + 0.35*inner_thickness)`, outer ring radius `Ro = R*(0.55 + 0.25*outer_thickness)` (thickness clamped 0..2).
- Nine nearest taps: 4 inner axial taps at radius Ri (each weight 0.25 * inner_intensity/100), 4 outer diagonal taps at radius Ro (each 0.25 * outer_intensity/100), and one centre tap at radius 0 (weight 0.35 * inner_intensity/100). Tap coordinates are shifted by `u*distortion*0.6*R + (offset_position - 0.5)*noise*R*1.2/100`.
- Per-tap drive: transparent/alpha taps (`a < 0.999`) use `a * clamp(straight_luma*1.4 + 0.2, 0, 1)`; fully opaque taps use `clamp(premult_luma*1.35, 0, 1)`. This lets alpha text glow from coverage and opaque footage glow from brightness.
- Glow density: `gbase = clamp((sum(drive*w)/sum(w)) * 2.6, 0, 1)`; Contrast exponent `2^((50-contrast)/50)` (50 neutral); Fill multiplies; Noise adds field grain `gv *= 1 + (fv-0.5)*(noise/100)*0.9`.
- Glow color: `mix(Outer Color, Inner Color, smoothstep(0, 1, gbase))` — dense glow near the source takes Inner Color, taper takes Outer Color. Glow Color from Source mixes toward the tap-averaged straight source color. Pulse adds Inner Color × `(0.5+0.5*sin(time*pulse_speed*0.8 + evolution*0.05)) * pulse_intensity * gv * (1 - 0.5*io)`.

### 3. Source
- Distort Source samples the source (nearest) at `u * (distort_source/100) * (distort_detail/100) * (5 + size*0.15)` px; Distort Detail 0 gives exactly zero source distortion (as documented).
- Unmult derives alpha from max(RGB) and un-premultiplies. Tint mixes straight RGB toward Tint by Tint Strength; Preserve Luma rescales the tinted color to the original luma.

### 4. Spill
With Spill Width > 0 and Spill Intensity > 0, spill amount = `clamp(srcAlpha * spill_width * 0.2 * spill_intensity * (1 - 0.7*spill_soften/100), 0, 1)`. Spill Source picks Inner Color, Outer Color or the source's own color. Internal Blend mixes it into the source color: Normal (mix), Screen (`1-(1-s)(1-sp)`), Multiply (`s*sp`), Add (`s+sp`), Darken, Lighten. Spill Width 0 produces no spill regardless of Spill Intensity, matching the documented behavior.

### 5. Mask
Use Mask builds a rotated ellipse or rectangle centered at Mask Position (normalized), with Width/Height px and Angle degrees. Signed inside metric `d01`: rectangle `min(hw-|lx|, hh-|ly|)/min(hw,hh)`; ellipse `1 - hypot(lx/hw, ly/hh)`. Feather Size gives transition half-width `feather/100*0.5` via `smoothstep(-w, w, d01)` (0 = hard edge). Invert flips the mask. The glow coverage multiplies by the mask. Mask Spill additionally multiplies the source alpha (and therefore spill/source visibility) by the mask, making the unmasked source fully dark.

### 6. Compositing
Glow layer: alpha = `glow_density * mask * glow_opacity`, premultiplied color = palette color × alpha. Source layer: alpha = `srcAlpha * source_opacity * (mask_spill ? mask : 1)`, premultiplied color = source color × alpha. Let S/G be premultiplied source/glow, sa/ga their alphas, and Cg the glow palette color:

| Blend Mode | Premultiplied output RGB | Alpha |
| --- | --- | --- |
| Normal | Glow Behind on: `S + G*(1-sa)`; off: `G + S*(1-ga)` | `sa + ga - sa*ga` |
| Screen | `S + G - S*G` | `sa + ga - sa*ga` |
| Multiply | `S * mix(1, Cg, ga) + G*(1-sa)` | `sa + ga*(1-sa)` |
| Add | `S + G` (clamped) | `clamp(sa+ga, 0, 1)` |
| Darken | `min(S + G*(1-sa), S*(1-ga) + G)` | `sa + ga*(1-sa)` |
| Lighten | `max(S + G*(1-sa), S*(1-ga) + G)` | `sa + ga*(1-sa)` |

Final alpha is `max(alpha, max(rgb))` clamped 0..1 so additive modes keep valid premultiplied RGBA8; RGB is clamped to alpha.

## Parameters

48 parameters across Source / Glow / Glow Settings / Distortion Settings / Animation / Mask / Remaining: `unmult`, `tint`, `tint_strength`, `preserve_luma`, `distort_source`, `distort_detail`, `glow_intensity`, `distortion`, `size`, `inner_color`, `outer_color`, `glow_color_from_source`, `contrast`, `inner_thickness`, `outer_thickness`, `fill`, `inner_intensity`, `outer_intensity`, `spill_width`, `spill_intensity`, `spill_source`, `spill_soften`, `noise`, `offset_position`, `internal_blend`, `pattern`, `complexity`, `scale`, `detail`, `aspect`, `direction`, `flow`, `evolution`, `pulse_speed`, `pulse_intensity`, `use_mask`, `mask_shape`, `mask_position`, `mask_width`, `mask_height`, `mask_angle`, `feather_size`, `mask_invert`, `mask_spill`, `glow_opacity`, `source_opacity`, `blend_mode`, `glow_behind`. See `marketplace.json` for types, defaults, ranges and descriptions.

## Presets

`ghost_blue`, `flame_outline`, `lightning`, `phantom`, `proton_beam`, `infection`, `ghost_wind`.

## Clean-room approximations and limits

- Documented: all control names and qualitative meanings; Distort Source default 50, Distort Detail default 20, Detail default 231, Glow Intensity 0..10 exponential, Inner/Outer Thickness up to 2, Fill 0..100 (Phantom 100%), Spill Width 0/2/5 and Spill Intensity up to 10, Spill Soften 0..100, Noise 0..100 displacement+grain, Patterns Clouds/Plasma/Electric/Brimstone, Complexity 1..10 (clamped here to SDK's 8 octaves), Scale 1..100 behavior, Aspect examples 0/2/10 (clamped here to 0.05..10), Direction/Flow/Evolution/Pulse examples (0x90 deg, 24, 71, speed 5, intensity 0; second clip 0x37 deg, 10, 10, 20, 50), mask options, Glow Behind default on, and blend names Multiply/Screen/Diffusion (Diffusion is not implemented as a separate mode; the list here is an original set of six modes). No formulas, most ranges/defaults or preset looks are published.
- The glow is a 9-tap nearest-sampled ring gather around each pixel, not a true multi-pass radial diffusion; radius and tap placement are original approximations.
- Inner/Outer color mapping uses accumulated glow density (denser = Inner) rather than a measured distance to the source.
- Distortion displaces the whole tap grid for a pixel by a field vector (two field octave evaluations), rather than warping each tap independently; Pattern formulas are original.
- Evolution is modeled as a seed shift plus flow-driven travel; Pulse is a sine on Inner Color. There is no Ambient/random clock.
- Glow Color from Source uses tap-averaged premultiplied source color as a proxy for glow color inheritance.
- Spill Soften reduces spill amount rather than running an edge blur; Mask Spill cuts source alpha outside the mask.
- Noise acts as displacement toward Offset Position plus luminance grain (the docs note Noise behaves partly like displacement due to coding constraints).
- No extra passes, buffers, inputs or state.

## Performance and fuel

Single pass. When Distortion, Distort Source or Noise is non-zero: 2 field evaluations = 2 complex fractal calls per pixel (Clouds/Plasma/Brimstone: fbm2 up to 8 octaves + 1 noise2 detail; Electric: 2 fbm2 + 1 noise2). Glow: 9 iterations × 4 nearest source reads (36 reads) only when Glow Intensity > 0. Source: 4 nearest reads. All optionals (spill, mask, pulse, noise grain) early-out at zero. Fuel scales with Complexity (octaves) and stays inside the NinoCut 1.8.0 budget at defaults (complexity 4).

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_ecto' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_ecto' --out 'D:\fx\ninocut-fx-test\wave7\universe_ecto\plugin.wasm' --no-package --json
```

License MIT. Original NinoCut DSL v3 implementation.
