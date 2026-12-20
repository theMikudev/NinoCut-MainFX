# Turbulence Noise

NinoCut MainFX effect `com.themikudev.mainfx.universe_turbulence_noise` — a clean-room remake of Maxon/Red Giant **Universe — Turbulence Noise** (catalog `fx-rg-universe-turbulence-noise`, category Generators), implemented only from public documentation notes in `research/parts/redgiant_u02.md`. No Red Giant source code, binaries or presets were used.

## Behavior

A seeded grayscale procedural noise generator used as texture, overlay, or displacement/camera-filter source.

### Clean-room model

1. **Transform** — centered pixel coordinates are aspect-corrected, translated so Center maps to the origin, rotated by `Rotate` (the field spins opposite the dial), scaled by `Zoom / Aspect` on x and `Zoom` on y (higher Aspect stretches features horizontally; lower elongates vertically).
2. **Animation** — the lookup center moves on a closed circle of radius 0.8 with phase `2π * (Evolution + AutoAnimate ? frame * AnimationSpeed / 3000 : 0) * Cycles`. Manual keyframes on Evolution morph the pattern; Auto Animate evolves without keyframes. At integer Evolution values the pattern repeats seamlessly.
3. **Patterns** (seeded by `Seed * 1.37 + 3`):
   - Perlin: smooth fbm; Billowed: `|2n-1|`; Ridged: `(1-|2n-1|)^1.4`; Aero: swirl-warped fbm; Max: max of two fbm grids; Plasma: sine/cos trig field modulated by low fbm; Scramble: chaotic double warp with contrast; Default Positive: positive-lobe fbm `clamp((n-0.25)*1.6)`; Max Positive: max of two positive-lobe grids.
   - Complexity 1..16: up to 8 octaves from fbm2, and for >8 a second fbm2 tier at 4.7x frequency weighted 0.38 is added (clean-room extension, documented example maximum 16).
4. **Interpolation** — Advanced: full pattern; Spline: fewer octaves (0.75x) then smoothstep; Linear: 2-octave bilinear hash noise; Blocky Flat: constant hash per 1/6-unit block; Blocky Grad: bilinear hash gradient inside each 1/6-unit block. Filter (only active for blocky modes) applies a 5-tap cross average over the blocky field (center + 4 taps at half a block, center weight 1, tap weights 0.5).
5. **Advanced** — Turbulence Factor (around 133 = neutral) domain-warps the lookup by low-frequency fbm. Influence (33 = neutral): above 33 mixes in an extra detail layer; below 33 flattens contrast toward gray.
6. **Appearance** — `v = (n-0.5)*Contrast/100 + 0.5`, `v *= Brightness/100`, optional Invert (`1-v`), Gamma `pow(clamp(v,0,16), Gamma)`, then Output: HDR keeps the raw value (RGBA8 clamps at write), Clipped maps to 0.08..0.92 with 1.15 contrast, Soft Clamped applies `0.5 + 0.48*tanh((v-0.5)*1.6)`.
7. **Opacity / Blend Mode** — Normal, Multiply, Screen, Overlay, Soft Light, Add, Darken and Lighten composite the gray noise over the applied layer (premultiplied blend+source-over). None emits the noise as a transparent-backed layer (alpha = Opacity). Opacity 0 copies the source (or clears to transparent in None mode).

Output is premultiplied RGBA8 at source dimensions.

## Parameters

22 parameters: `pattern`, `interpolation`, `complexity`, `contrast`, `brightness`, `gamma`, `invert`, `output`, `evolution`, `cycles`, `animation_speed`, `auto_animate`, `zoom`, `aspect`, `center`, `rotate`, `filter`, `influence`, `turbulence_factor`, `seed`, `opacity`, `blend_mode`. See `marketplace.json` for types, defaults, ranges and descriptions.

## Presets

`default`, `perlin_clouds`, `billowed_plasma`, `ridged_electric`, `blocky_retro`, `blocky_grad_smooth`, `linear_cells`, `plasma_zoom`, `scramble_grunge`, `aero_mist`, `positive_overlay`, `hdr_plasma`.

## Clean-room approximations and limitations

- Documentation enumerates the controls and some examples (Complexity max 16 / example 2, Contrast max 400, Brightness 100, Gamma 0..10, Output HDR/Clipped/Soft Clamped, Cycles 3, Animation Speed 100, Zoom 0.01..100 and 2.25/20/200, Aspect 0/1/10, Influence 10/33/100, Turbulence Factor 50/133/400) but gives no formulas or defaults. All pattern math, interpolation, defaults, ranges and 12 presets are clean-room choices.
- The help text says eight pattern options while enumerating nine names; all nine are offered. Defaults for Pattern, Interpolation (Advanced), Filter, Auto Animate (on), Seed and Blend Mode are clean-room choices.
- Auto Animate maps Animation Speed 100 to one evolution per second at 30 fps (frame * speed / 3000); seamless looping is achieved by circular lookup motion.
- HDR output is written to RGBA8, so values above 1 clip at quantization; the raw range is kept until the final write.
- Blocky interpolation skips Influence/Turbulence domain warping and evaluates the block hash/gradient directly.
- No optional inputs; noise is grayscale RGB.

## Build

Built with NinoCut Plugin SDK 1.8.0: `Build.exe --dir plugins/universe_turbulence_noise --check --json` and `--out <path>/plugin.wasm --no-package --json`.
