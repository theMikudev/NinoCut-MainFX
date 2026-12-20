# BCC Composite (classic, slug bcc_composite_2)

NinoCut MainFX effect `com.themikudev.mainfx.bcc_composite_2` (clean-room remake of the classic **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC Composite**, kept distinct from the BCC+ Composite remake in `bcc_composite`). Implemented only from the public controls table in `research/parts/third_continuum.md` (39 controls in 5 groups). No vendor source, binaries, presets or internal formulas were used; every formula below is an explicit clean-room choice.

## Function (documented)

BCC Composite selects a Mix Layer, optionally applies Mix Layer Geometrics (Scale X/Y with Lock to Scale X, Position XY/Z, Tumble, Spin, Rotate, Crop Top-Left/Bot-Right, Blend), composites with Apply Mode / Apply Mix, optionally grades with Bright/Contrast and Levels/Gamma (Input/Output Black/White, Gamma), mixes the Mix Layer in front of or behind the source, selects output Alpha (Original / Composite / Mix Layer) and offers Mix Back (Slider / PixelChooser / Original Alpha with Mix Back Min/Max). The vendor documentation gives no formulas, defaults or ranges.

## Clean-room model

### Inputs and Mix Layer transform
- Implicit `source` (RGBA8 premultiplied) and required `mix_layer` image input (`--effect-input mix_layer=layer.png`). Source straight RGB is recovered by dividing by alpha (0 when alpha = 0).
- `apply_geometrics_to_mix_layer` off (default): `mix_layer` is sampled nearest 1:1 at `(x, y)`; all geometry params are ignored.
- On: 2D inverse transform of output pixel centres `(x+0.5, y+0.5)`: translate by `position_xy * (width, height)`, inverse-rotate by -rotate, inverse-scale by `scale_x`, `scale_y = lock_scale_to_x ? scale_x : scale_y` (clamped 0.05..4), yielding normalized Mix Layer coordinates `(u, v) = (0.5 + rx/(sx*width), 0.5 + ry/(sy*height))`. Crop rectangle corners `crop_top_left`, `crop_bot_right` (clamped 0..1, ordered min/max); inside distance `d = min(u-x0, x1-u, v-y0, y1-v)`; outside the layer alpha is 0; inside feather width `fw = (mix_layer_blend/100) * 0.5 * min(x1-x0, y1-y0)`, mask = 1 if `fw <= 1e-6` else `smoothstep(0, fw, d)`. Mix Layer is sampled bilinearly at `(u*width - 0.5, v*height - 0.5)` clamped, unpremultiplied by its raw alpha, and alpha multiplied by the crop mask.
- 3D parity controls from the vendor list (Position Z, Tumble, Spin) are not implemented in this 2D clean-room model.

### Apply Mode and Apply Mix
Let `s` = source straight RGB, `m` = Mix Layer straight RGB, `a_s` = source alpha, `a_m` = Mix Layer alpha after geometry. Blend modes `B(md, Cb, Cs)` use backdrop `Cb = s` and top `Cs = m`:
- Normal: `Cs`; Add: `clamp(Cb+Cs)`; Subtract: `clamp(Cb-Cs)`; Multiply: `Cb*Cs`; Screen: `Cb+Cs-Cb*Cs`; Darken: `min`; Lighten: `max`; Difference: `|Cb-Cs|`; Exclusion: `Cb+Cs-2*Cb*Cs`; Overlay: `Cb<=0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Soft Light: W3C/Photoshop soft-light (backdrop Cb, source Cs); Hard Light: `Cs<=0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`.
- `am = apply_mix/100`; effective blend `B_eff = mix(Cs, B(md, Cb, Cs), am)` (with Normal, `B_eff = m`).

### Front / Behind mixing
- Mix Layer in front (top) over source: `pm_front = a_m * B_eff + (1-a_m) * a_s * s`, `a_front = a_m + (1-a_m)*a_s`.
- Source over Mix Layer behind: `pm_behind = a_s*s + (1-a_s)*a_m*m`, `a_behind = a_s + (1-a_s)*a_m` (source-over, no blend mode).
- Weights `wf = mix_in_front/100`, `wb = mix_behind/100` (defaults 1 and 0). If `wf+wb > 1`, both are divided by `wf+wb`; remaining weight `ws = max(0, 1-wf-wb)` stays pure source. `pm = wf*pm_front + wb*pm_behind + ws*a_s*s`, `a = wf*a_front + wb*a_behind + ws*a_s`.

### Grades
- Composite straight color `c = pm / a` (0 when a = 0).
- Enable Bright/Contrast: `c = clamp((c + brightness/200 - 0.5) * (1 + contrast/100) + 0.5, 0, 1)`.
- Enable Levels/Gamma: `n = clamp((c - input_black) / max(1e-4, input_white - input_black), 0, 1)`; `c = clamp(output_black + pow(n, 1/max(0.05, gamma)) * (output_white - output_black), 0, 1)`.

### Output Alpha and Mix Back
- Alpha mode: `a_out = a` (Composite, default), `a_s` (Original) or `a_m` (Mix Layer). Output RGB is the straight graded composite multiplied by `a_out` (premultiplied encoding).
- Mix Back (Enable Mix Back): weight `w = mix_back` in Slider mode, or `mix(mix_back_min, mix_back_max, a_s)` in Original Alpha mode. `w <= 0`: `t = -w/100`, result = mix(current composite, original premultiplied source, t) for RGB and alpha. `w > 0`: `t = w/100`, result = mix(current composite, premultiplied Mix Layer `m*a_m`, t) including alpha. -100 = source, 0 = composite, +100 = Mix Layer.

## Omitted vendor controls
PixelChooser / Mocha / Compare Mode, Preserve Alpha, GPU Rendering selector, 3D Position Z / Tumble / Spin, the drop-down filter kernels for geometric resampling (bilinear only), and host-specific layer pickers are not implemented. Mix Back From offers Slider and Original Alpha (PixelChooser omitted).

## Defaults, presets, fuel
All defaults/ranges are NinoCut choices. Presets: `composite_normal`, `multiply_front`, `screen_glow`, `soft_light`, `mix_behind_source`, `half_front_half_behind`, `graded_composite`, `levels_legal`, `original_alpha`, `mix_layer_alpha`, `fade_to_mix_layer`, `original_alpha_mix_back`, `matte_inset_transform`.

Fuel: single shader pass, zero loops. 4 nearest Mix Layer taps (RGBA) when geometry is off, up to 4 bilinear RGBA taps when on. Early-outs: geometry branch skipped when off; mix layer skipped when crop mask is 0; grades skipped unless enabled; Mix Back skipped unless enabled. Output RGBA8, same dimensions.
