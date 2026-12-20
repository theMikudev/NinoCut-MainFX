# Glimmer

NinoCut MainFX effect `com.themikudev.mainfx.universe_glimmer` - a clean-room remake of Maxon/Red Giant **Universe - Glimmer** (catalog `fx-rg-universe-glimmer`, category Blurs and Glows), implemented only from public documentation notes in `research/parts/redgiant_u01.md` / `research/docs/maxon/Blurs-and-Glows-glimmer.md`. No third-party source code, binaries or presets were used.

## Behavior

Creates colorful glints and twinkling star streaks in the bright areas of the image. Single-pass pixel shader; each pixel evaluates up to six streaks with a 5-tap ray kernel (center + two taps per half), gated by a thresholded input channel and modulated by optional fractal Shimmer noise.

1. **Input Channel / Threshold**: `input_channel` Luminance (Rec.709 weighted, default), Lightness (midpoint of max/min RGB), Red, Green, Blue or Alpha (premultiplied values). `threshold` (default 85%) and `threshold_softness` (default 10%) give `lo = thr - soft/2`, `hi = thr + soft/2`; the gate is `smoothstep(lo, hi, value)` (hard step when softness is 0).
2. **Streaks 1-6**: Each streak has Enable, Color Map (A/B/C), Intensity, Angle, Length A/B (%) and Hue Shift (degrees). Direction = Angle + Rotation; per-side ray length = `streak_length * length_pct/100` px. Five taps at offsets `-1.0 LA, -0.5 LA, 0, +0.5 LB, +1.0 LB` along the direction, weights `0.16, 0.50, 1.0, 0.50, 0.16`, multiplied by ray falloff `1 - 0.5*f` (`f = |k|/2`, 0.30 in Legacy Mode). Each tap samples the source at that offset and applies the same gate, so rays appear where a bright source lies along the streak line (inverse ray gathering).
3. **Color Maps**: `colormap_a/b/c` are tri-tone gradients (Highlight at 0, Midtone at 0.5, Shadow at 1). Taps at the origin use Highlight, half-length taps use Midtone, end taps use Shadow. Per-streak Hue Shift rotates the gradient color with a standard 3x3 hue-rotation matrix.
4. **Shimmer**: With Amount > 0 and Legacy Mode off, each tap weight is multiplied by `mix(1, clamp(fbm2(p*scale + scroll + drift, seed, complexity)*2.4, 0, 2.4) * (0.4 + 0.6*amount), clamp(amount,0,1))` where `amount = shimmer_amount/200`, scale frequency = `shimmer_scale/100 * 0.06` per px, scroll offset = `scroll_x/y * 0.02`, and drift is a circular path `0.6*(cos(phase), sin(phase))` with `phase = 2*pi*mod(time * animation_speed / loop_duration, 1)` (seamless loop). Animating Scroll X/Y causes sparkle.
5. **Energy / Boost**: Summed streak color is scaled by `boost_light * 0.30 * (legacy ? 1.25 : 1)` and clamped to 0..1 per channel.
6. **Mask**: Parametric mask spanning Point A and Point B (normalized, default full frame [0,0]-[1,1]): half extents = `|B-A|/2 + mask_radius/200`, ellipse distance `1 - hypot((u-cx)/hx, (v-cy)/hy)` or rectangle distance `min((hx-|u-cx|)/hx, (hy-|v-cy|)/hy)`. Feather `f = mask_feather/100 * 0.5` shifts by `(feather_direction/100)*f*0.5` and maps through `smoothstep(-f, f, d)` (sharp `step(0,d)` when f=0). Invert flips it; Mask Alpha (optional, default off) multiplies by source alpha. Show Masked Area outputs the grayscale matte.
7. **Composite**: Glow G = glimmer * glimmer_opacity/100 * mask, glow alpha Ag = clamp(max(G)). Source S = src RGB premultiplied by source_opacity/100, alpha As likewise. Output uses standard premultiplied blend compositing `(1-As)*G + (1-Ag)*S + As*Ag*B(S/As, G/Ag)` with Normal, Add (default), Screen, Overlay, Soft Light, Multiply, Lighten, Darken; alpha = `Ag + As - Ag*As`; RGB clamped to the output alpha.

### Clean-room approximations and limitations

- Documentation lists the controls and some examples (Threshold 75/95/100, Softness 3/10/37, Boost 0..10, Shimmer Amount 10/100/500, Scale 20/200, Feather Direction -100..100) but no algorithm, defaults, colour-map presets, streak default angles, or blend-mode list. The 5-tap ray-gathering kernel, weights, falloff, gradient positions, hue rotation, Shimmer mapping, energy gain, mask math, colour-map defaults (warm gold / cool blue / magenta-violet), streak angle defaults (-45, 45, 0, 90, -22.5, 67.5) and blend-mode set are original clean-room choices.
- Because rays are gathered with 5 discrete taps per streak, very thin isolated highlights can fall between taps and sparkle intermittently; faceted/segment-like rays are expected at long Streak Length. Shimmer noise adds the twinkle.
- "Colormap A/B/C" are gradient parameters; the docs' Choose Color Map buttons / tri-tone preset library are replaced by the gradient editor and plugin presets.
- Mask Point A/B define opposite corners of the mask bound (default full frame Rectangle); the docs do not define the default shape.
- Mask Alpha defaults to `false` (clean-room) so glints can extend over transparent areas around titles; enable it to gate by source alpha.
- Legacy Mode is approximated as shimmer bypass + flatter ray falloff + 1.25x gain; the real compatibility behavior is undocumented.

## Parameters

- `input_channel` (enum, default `Luminance`), one of Luminance / Lightness / Red / Green / Blue / Alpha: Image information that receives the Glimmer effect: Luminance (Rec.709 weighted), Lightness (midpoint of max/min RGB), Red, Green, Blue or Alpha. Premultiplied RGB is used.
- `threshold` (float, default `85`), 0..100: Brightness threshold above which areas emit glints (0 = almost everything, 100 = highlights only).
- `threshold_softness` (float, default `10`), 0..100: Feathers the Threshold boundary (soft half-width = softness/100 * 0.5); documented examples 10, 37, 3.
- `streak_length` (float, default `120`), 0..500: Overall length in pixels of all Glimmer streaks (per-streak Length A/B scale each half).
- `boost_light` (float, default `2`), 0..10: Overall intensity of the effect (energy gain = boost_light * 0.30; documented examples 0 and 10).
- `rotation` (float, default `0`), -180..180: Rotates all streak angles together in degrees.
- `legacy_mode` (bool, default `false`): Backward-compatibility approximation: bypasses Shimmer noise modulation and uses flatter ray falloff (0.30 vs 0.50) with a 1.25x gain.
- `streak1_enable` (bool, default `true`): Enables Streak 1 (docs: streaks 4, 5 and 6 are usually off by default).
- `streak1_map` (enum, default `Colormap A`), one of Colormap A / Colormap B / Colormap C: Tri-tone gradient applied to Streak 1: Highlight at the origin, Midtone in the transition, Shadow toward the streak end.
- `streak1_intensity` (float, default `1`), 0..3: Individual intensity (and thickness) of Streak 1.
- `streak1_angle` (float, default `-45`), -180..180: Orientation of Streak 1 in degrees (default -45; with no rotation Streak 1 runs center to top-left and bottom-right).
- `streak1_length_a` (float, default `100`), 0..200: Length percentage of the negative half (A side) of Streak 1.
- `streak1_length_b` (float, default `100`), 0..200: Length percentage of the positive half (B side) of Streak 1.
- `streak1_hue_shift` (float, default `0`), -180..180: Shifts the hue of Streak 1 in degrees (hue-rotation matrix).
- `streak2_enable` (bool, default `true`): Enables Streak 2 (docs: streaks 4, 5 and 6 are usually off by default).
- `streak2_map` (enum, default `Colormap B`), one of Colormap A / Colormap B / Colormap C: Tri-tone gradient applied to Streak 2: Highlight at the origin, Midtone in the transition, Shadow toward the streak end.
- `streak2_intensity` (float, default `1`), 0..3: Individual intensity (and thickness) of Streak 2.
- `streak2_angle` (float, default `45`), -180..180: Orientation of Streak 2 in degrees (default 45).
- `streak2_length_a` (float, default `100`), 0..200: Length percentage of the negative half (A side) of Streak 2.
- `streak2_length_b` (float, default `100`), 0..200: Length percentage of the positive half (B side) of Streak 2.
- `streak2_hue_shift` (float, default `0`), -180..180: Shifts the hue of Streak 2 in degrees (hue-rotation matrix).
- `streak3_enable` (bool, default `true`): Enables Streak 3 (docs: streaks 4, 5 and 6 are usually off by default).
- `streak3_map` (enum, default `Colormap C`), one of Colormap A / Colormap B / Colormap C: Tri-tone gradient applied to Streak 3: Highlight at the origin, Midtone in the transition, Shadow toward the streak end.
- `streak3_intensity` (float, default `1`), 0..3: Individual intensity (and thickness) of Streak 3.
- `streak3_angle` (float, default `0`), -180..180: Orientation of Streak 3 in degrees (default 0).
- `streak3_length_a` (float, default `100`), 0..200: Length percentage of the negative half (A side) of Streak 3.
- `streak3_length_b` (float, default `100`), 0..200: Length percentage of the positive half (B side) of Streak 3.
- `streak3_hue_shift` (float, default `0`), -180..180: Shifts the hue of Streak 3 in degrees (hue-rotation matrix).
- `streak4_enable` (bool, default `false`): Enables Streak 4 (docs: streaks 4, 5 and 6 are usually off by default).
- `streak4_map` (enum, default `Colormap A`), one of Colormap A / Colormap B / Colormap C: Tri-tone gradient applied to Streak 4: Highlight at the origin, Midtone in the transition, Shadow toward the streak end.
- `streak4_intensity` (float, default `0.7`), 0..3: Individual intensity (and thickness) of Streak 4.
- `streak4_angle` (float, default `90`), -180..180: Orientation of Streak 4 in degrees (default 90).
- `streak4_length_a` (float, default `70`), 0..200: Length percentage of the negative half (A side) of Streak 4.
- `streak4_length_b` (float, default `70`), 0..200: Length percentage of the positive half (B side) of Streak 4.
- `streak4_hue_shift` (float, default `0`), -180..180: Shifts the hue of Streak 4 in degrees (hue-rotation matrix).
- `streak5_enable` (bool, default `false`): Enables Streak 5 (docs: streaks 4, 5 and 6 are usually off by default).
- `streak5_map` (enum, default `Colormap B`), one of Colormap A / Colormap B / Colormap C: Tri-tone gradient applied to Streak 5: Highlight at the origin, Midtone in the transition, Shadow toward the streak end.
- `streak5_intensity` (float, default `0.6`), 0..3: Individual intensity (and thickness) of Streak 5.
- `streak5_angle` (float, default `-22.5`), -180..180: Orientation of Streak 5 in degrees (default -22.5).
- `streak5_length_a` (float, default `60`), 0..200: Length percentage of the negative half (A side) of Streak 5.
- `streak5_length_b` (float, default `60`), 0..200: Length percentage of the positive half (B side) of Streak 5.
- `streak5_hue_shift` (float, default `0`), -180..180: Shifts the hue of Streak 5 in degrees (hue-rotation matrix).
- `streak6_enable` (bool, default `false`): Enables Streak 6 (docs: streaks 4, 5 and 6 are usually off by default).
- `streak6_map` (enum, default `Colormap C`), one of Colormap A / Colormap B / Colormap C: Tri-tone gradient applied to Streak 6: Highlight at the origin, Midtone in the transition, Shadow toward the streak end.
- `streak6_intensity` (float, default `0.5`), 0..3: Individual intensity (and thickness) of Streak 6.
- `streak6_angle` (float, default `67.5`), -180..180: Orientation of Streak 6 in degrees (default 67.5).
- `streak6_length_a` (float, default `50`), 0..200: Length percentage of the negative half (A side) of Streak 6.
- `streak6_length_b` (float, default `50`), 0..200: Length percentage of the positive half (B side) of Streak 6.
- `streak6_hue_shift` (float, default `0`), -180..180: Shifts the hue of Streak 6 in degrees (hue-rotation matrix).
- `colormap_a` (gradient, default `[{"position":0,"color":"#ffffff"},{"position":0.5,"color":"#ffd27a"},{"position":1,"color":"#ff5e3a"}]`): Tri-tone gradient A: Highlight (position 0, streak origin), Midtone (0.5), Shadow (1, streak end). Clean-room default warm gold.
- `colormap_b` (gradient, default `[{"position":0,"color":"#ffffff"},{"position":0.5,"color":"#7ad7ff"},{"position":1,"color":"#3a4dff"}]`): Tri-tone gradient B: Highlight, Midtone, Shadow. Clean-room default cool blue.
- `colormap_c` (gradient, default `[{"position":0,"color":"#ffffff"},{"position":0.5,"color":"#ff8ae2"},{"position":1,"color":"#8a3aff"}]`): Tri-tone gradient C: Highlight, Midtone, Shadow. Clean-room default magenta/violet.
- `shimmer_amount` (float, default `80`), 0..500: Strength of the fractal noise applied to the streaks (0 disables Shimmer; documented examples 10, 100, 500).
- `shimmer_scale` (float, default `100`), 1..1000: Magnification of the fractal noise pattern: higher values give denser noise and thinner streaks (docs compare 20 and 200).
- `shimmer_complexity` (int, default `4`), 1..8: Fractal noise octaves (1..8; values above 8 clamp to 8 octaves in the SDK).
- `shimmer_scroll_x` (float, default `0`), -500..500: Horizontal offset of the Shimmer noise field (animatable to create sparkle).
- `shimmer_scroll_y` (float, default `0`), -500..500: Vertical offset of the Shimmer noise field (animatable to create sparkle).
- `shimmer_animation_speed` (float, default `3`), 0..20: Rate of the looped circular drift of the noise field (with Loop Duration).
- `shimmer_loop_duration` (float, default `4`), 0.1..30: Seconds for the Shimmer noise drift to return to its start (circular path, seamless at time = Loop Duration / Animation Speed).
- `show_masked_area` (bool, default `false`): Outputs the mask matte as grayscale (after invert and optional Mask Alpha gating).
- `mask_shape` (enum, default `Rectangular`), one of Elliptical / Rectangular: Elliptical or rectangular mask spanning Point A and Point B (clean-room default Rectangular full frame).
- `point_a` (vec2, default `[0,0]`): Top/left control point of the mask in normalized layer coordinates (default [0, 0]).
- `point_b` (vec2, default `[1,1]`): Bottom/right control point of the mask in normalized layer coordinates (default [1, 1]).
- `mask_radius` (float, default `10`), 0..100: Spreads the mask outward from its center (adds radius/200 to both normalized half-extents).
- `mask_feather` (float, default `20`), 0..100: Edge feather width (fraction 0..0.5 of the normalized mask distance; 0 = sharp edge).
- `feather_direction` (float, default `0`), -100..100: Shifts the feather gradient: -100 contracts it toward the mask center, +100 expands it toward the edges.
- `invert_mask` (bool, default `false`): Applies Glimmer outside the mask instead of inside.
- `mask_alpha` (bool, default `false`): When enabled, multiplies the mask by source alpha (default off so glow can extend beyond transparent text; clean-room deviation).
- `glimmer_opacity` (float, default `100`), 0..100: Opacity of the Glimmer layer.
- `source_opacity` (float, default `100`), 0..100: Opacity of the original source layer.
- `blend_mode` (enum, default `Add`), one of Normal / Add / Screen / Overlay / Soft Light / Multiply / Lighten / Darken: How Glimmer is composited over the original source (clean-room mode set; docs do not list the modes).

## Inputs and output

- Implicit `source` RGBA8 premultiplied only; no extra inputs.
- Output: `rgba8`, same dimensions as the source; premultiplied RGBA8.

## Presets

`golden_sparkle`, `prism_star`, `six_point_crown`, `soft_twinkle`, `neon_burst`, `masked_center`, `hot_green_streak`.

## Fuel and performance

Single shader pass, no passes/buffers. Default: 3 enabled streaks x 5 taps = 15 source taps (4 channel reads each) + 1 fbm2 per tap when Shimmer is active (default 80). Early-outs: disabled streak -> skipped; Intensity, Boost Light or Streak Length 0 -> streak skipped; tap gate 0 -> no noise, gradient or hue rotation; full-frame rectangle mask with 0 feather still costs one mask evaluation. All six streaks enabled with Shimmer cost 30 taps/pixel and 30 fbm2 calls (up to 8 octaves) - the heaviest configuration; on large HD frames prefer 2-4 active streaks or Shimmer 0. No loops exceed 5 iterations.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_glimmer' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_glimmer' --out 'D:\fx\ninocut-fx-test\wave8\universe_glimmer\plugin.wasm' --no-package --json
```

License MIT.

- Fuel note: source taps in all streaks use nearest sampling (filter 0) and Shimmer fbm is evaluated only when the gate weight is nonzero; verified all presets/default pass at 64x64 on CLI 1.8.0 (six_point_crown fixed from fuel exhaustion).
