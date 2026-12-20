# BCC Damaged TV Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_damaged_tv_dissolve` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Damaged TV Dissolve** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Damaged TV Dissolve imitates a weak or distorted video signal on a CRT monitor as a transitional element between two images. The documented controls span Damage (roll, edge distortion shapes/jaggedness, static, degraded color, interference, brightness/contrast adjust), Chromatic Aberration (intensity, shift, smoothness), Scanline Control (thickness, spacing, smoothness, alpha), Color (brightness/contrast peaks) and Animation Tuning (damage ease in/mid/out, dissolve/roll duration, UI-only view ease curve).

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions. The remade effect targets opaque CRT-style footage; alpha from the rolled/distorted center sample is preserved.
2. **Early-outs**: completion 0 returns source unchanged; completion 100 returns `to` unchanged. Timing, roll, tearing, static, interference, chroma, scanlines and grade are bypassed at both endpoints.
3. **Timing**: `t = completion/100`. The underlying dissolve/roll progress is `d = clamp(0.5 + (t - 0.5)/max(Dissolve/Roll Duration/100, 0.0001), 0, 1)`, so duration 100 spans the full transition and lower values concentrate it around the midpoint. For damage, Ease In blends toward `t^2`, Ease Out blends toward `1-(1-u)^2`, Ease Mid blends toward smoothstep `u^2(3-2u)`; the damage envelope is `dmg = clamp(4u(1-u), 0, 1)`, zero at both ends and one at the midpoint.
4. **Roll and edge distortion**: vertical roll offset is `Roll Offset * dmg` pixels; rows are sampled at `sy = mod(y + roll, height)`. Horizontal tear profile uses normalized row `ru = y/height`, `jag = Edge Jaggedness/100`, drift `time*(0.65+1.1*jag) + dmg*0.37`:
   - Triangle: `4*|fract(ru*(2+12*jag)+drift) - 0.5| - 1` (range -1..1);
   - Sawtooth: `fract(ru*(2+12*jag)+drift)*2 - 1`;
   - Noise: `clamp(2*noise1(ru*(3+22*jag)+0.6*drift, 7+drift) - 1 + 2*jag*(hash2(floor(y/(7-5*jag)), floor(time*24)+3) - 0.5), -1, 1)`.
   Horizontal edge shift is `Edge Distortion Amount * dmg * profile`; sampling x is wrapped modulo width.
5. **Base dissolve**: nearest RGBA samples of source and `to` at `(mod(x+edge,width), sy)`, mixed premultiplied by `d`, then un-premultiplied to straight RGB using the mixed alpha.
6. **Chromatic Aberration**: active when CA Intensity > 0, shift > 0.05 px and alpha > 0. Peak shift `S = CA Shift Amount * dmg` pixels. Red samples at `+offset`, blue at `-offset`. With CA Smoothness 0 a single tap at S is used; otherwise three taps are averaged with weights 0.25, 0.5, 0.25 at offsets S*(1 - 0.5*s), S, S*(1 + 0.5*s), where `s = CA Smoothness/100`. Red/blue are blended toward the base by CA Intensity/100. Taps use nearest sampling and are normalized by the center alpha (opaque-equivalent).
7. **Degraded Color**: straight RGB is mixed toward Rec.709 luma by `Degraded Color/100 * dmg`.
8. **Static**: block coordinates use `block = static_size` pixels; per 24 Hz tick `tick = floor(time*24)`, `v = mix(hash2(bx,by,tick), hash2(row, tick), 0.35)`; RGB mixes toward monochrome `v` by `Static Amount/100 * dmg`.
9. **Interference**: drifting horizontal bands `ip = fract(ru*(7+5*w) + time*1.1 + 0.19*w)` where `w = noise1(time*2.3+4.1, 17)`; band mask `smoothstep(0.70,0.92,ip)*(1-smoothstep(0.95,1.0,ip))`. Band brightness is `0.65 + 0.35*hash2(row_time_tick)`; RGB mixes toward it by `Interference/100 * dmg * band`.
10. **Brightness/Contrast peaks**: `bri = (Brightness Adjust + Brightness Peak)/100 * dmg`; `cmul = max(1 + ((Contrast Adjust - 100) + Contrast Peak)/100 * dmg, 0.05)`; each channel `(c - 0.5)*cmul + 0.5 + bri`, clamped 0..1.
11. **Scanlines**: raster-locked period `max(scanline_spacing, 0.5)` px. Phase `ph = mod(y+0.5, period)`. With softness `soft = scanline_smoothness/100 * period * 0.4`, line mask is a hard `ph < thickness` step at 0 softness, otherwise `1 - smoothstep(thickness-soft, thickness+soft, ph)`. Dark multiplier `1 - 0.82 * clamp(scanline_alpha/100 * dmg * mask, 0, 1)`.
12. **Output**: straight RGB multiplied by preserved alpha and clamped.

### Clean-room approximations and omitted controls

- The research notes list control names/groups and purposes but no internal formulas, defaults, ranges or signal-processing models. The roll/tear shapes, jitter, static hash model, interference bands, 3-tap chromatic aberration, scanline mask, grade accumulation, ease curves and all numeric defaults are original clean-room choices by MainFX.
- `Edge Shapes` is exposed as one enum `edge_shape` with Noise / Triangle / Sawtooth options (the research table shows the enum heading and its three entries as separate rows). Brightness/Contrast Adjust (Damage) and Brightness Peak/Contrast Peak (Color) are both auto-animated by the same midpoint damage envelope and sum together, since the research notes describe both as midpoint-peaked controls.
- Documented UI-only control `View Ease Curve` and shared Continuum host framework features (Mocha/Pixel Chooser, Compare Mode, Beat Reactor, GPU rendering selector) are not exposed. The transition is driven by `completion`, not hidden clip-length auto-animation.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. Exact 0/1 return source/to untouched. |
| `roll_offset` | float | 120 | -500..500 pixels | Additional vertical CRT picture roll in pixels at peak signal breakup; sign selects roll direction, 0 disables roll. |
| `edge_distortion_amount` | float | 80 | -500..500 pixels | Horizontal edge distortion amplitude in pixels at peak breakup; sign reverses the direction. |
| `edge_shape` | enum | Noise | Noise / Triangle / Sawtooth | Shape of the horizontal tear profile: organic Noise, triangular Triangle peaks, or jagged Sawtooth spikes. |
| `edge_jaggedness` | float | 40 | 0..100 percent | Jaggedness along the distorted picture edge; raises tear frequency and adds per-row noisy jitter. |
| `static_amount` | float | 35 | 0..100 percent | Opacity and strength of blocky TV static noise particles at peak breakup. |
| `static_size` | int | 2 | 1..20 pixels | Size of static noise blocks in pixels; larger values create coarser TV snow. |
| `degraded_color` | float | 50 | 0..100 percent | Desaturation applied to the picture during signal breakup; 0 keeps colors, 100 becomes monochrome. |
| `interference` | float | 35 | 0..100 percent | Opacity of animated horizontal picture interference bands. |
| `brightness_adjust` | float | 0 | -100..100 percent | Brightness offset that auto-animates to this peak at the midpoint of the transition and returns to neutral at the ends. |
| `contrast_adjust` | float | 100 | 0..200 percent | Contrast setting that auto-animates to this peak at the midpoint of the transition and returns to neutral at the ends; 100 is neutral. |
| `ca_intensity` | float | 30 | 0..100 percent | Opacity of the red/blue chromatic aberration shift during breakup. |
| `ca_shift_amount` | float | 6 | 0..100 pixels | Horizontal red/blue channel separation distance in pixels at peak breakup. |
| `ca_smoothness` | float | 50 | 0..100 percent | Softness of chromatic aberration: 0 uses one hard shifted tap, higher values average three taps spread around the shift distance. |
| `scanline_thickness` | float | 2.5 | 0..20 pixels | Thickness of each horizontal CRT scan line in pixels; 0 disables scanlines. |
| `scanline_spacing` | float | 6 | 1..100 pixels | Distance between consecutive horizontal scan lines in pixels. |
| `scanline_smoothness` | float | 40 | 0..100 percent | Edge softness of the scan lines relative to their spacing. |
| `scanline_alpha` | float | 30 | 0..100 percent | Opacity of the dark scan lines at peak breakup. |
| `brightness_peak` | float | 0 | -100..100 percent | Additional maximum brightness change at the midpoint of the transition; auto-animates with the damage envelope and adds to Brightness Adjust. |
| `contrast_peak` | float | 0 | 0..100 percent | Additional maximum contrast increase at the midpoint of the transition; auto-animates with the damage envelope and adds to Contrast Adjust. |
| `damage_ease_in` | float | 0 | 0..100 percent | Slows the start of the damage envelope by blending progress toward a quadratic ease-in. |
| `damage_ease_mid` | float | 0 | 0..100 percent | Blends progress toward smoothstep to change how quickly the middle of the damage envelope advances. |
| `damage_ease_out` | float | 0 | 0..100 percent | Slows the end of the damage envelope by blending progress toward a quadratic ease-out. |
| `dissolve_roll_duration` | float | 100 | 0..100 percent | Fraction of the transition over which the underlying dissolve and roll run around the midpoint; 100 spans the full transition, lower values concentrate them in the middle. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `signal_breakup` | Halfway CRT signal breakup with moderate roll, noisy tearing, static, interference and chromatic fringing. | `{"completion":50,"roll_offset":140,"edge_distortion_amount":90,"edge_shape":"Noise","edge_jaggedness":55,"static_amount":40,"static_size":2,"degraded_color":55,"interference":45,"ca_intensity":35,"ca_shift_amount":8,"scanline_alpha":30}` |
| `vhold_roll` | Halfway vertical-hold roll with large Sawtooth tears, lighter static and strong scanlines. | `{"completion":50,"roll_offset":260,"edge_distortion_amount":160,"edge_shape":"Sawtooth","edge_jaggedness":75,"static_amount":22,"degraded_color":35,"interference":28,"ca_intensity":25,"ca_shift_amount":5,"scanline_thickness":3,"scanline_spacing":6,"scanline_smoothness":20,"scanline_alpha":42}` |
| `tri_tear` | 45% negative horizontal Triangle tearing with strong smooth chromatic aberration. | `{"completion":45,"roll_offset":70,"edge_distortion_amount":-190,"edge_shape":"Triangle","edge_jaggedness":80,"static_amount":18,"degraded_color":38,"interference":25,"ca_intensity":55,"ca_shift_amount":12,"ca_smoothness":85,"scanline_alpha":25}` |
| `scanline_soft` | Gentle halfway CRT transition dominated by soft wide-spaced scanlines and subtle roll. | `{"completion":50,"roll_offset":12,"edge_distortion_amount":20,"edge_jaggedness":20,"static_amount":8,"degraded_color":20,"interference":12,"ca_intensity":15,"ca_shift_amount":3,"ca_smoothness":70,"scanline_thickness":3,"scanline_spacing":5,"scanline_smoothness":75,"scanline_alpha":45}` |
| `midpoint_flash` | Halfway noisy interference flash with lifted brightness/contrast peaks and coarse static. | `{"completion":50,"roll_offset":60,"edge_distortion_amount":120,"static_amount":50,"static_size":3,"interference":65,"brightness_peak":28,"contrast_peak":35,"scanline_alpha":15}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 and 100 take early-outs (source return / four nearest `to` taps) and skip all breakup math. The active path is a single pass with no extra passes and nearest sampling only: base 2 nearest RGBA taps (source and `to`); optional Chromatic Aberration loop of 1 iteration when CA Smoothness <= 0 or 3 iterations otherwise, each iteration taking 4 nearest channel taps (source/to R and source/to B); then direct arithmetic. The Noise edge shape adds 1 `noise1` + 1 `hash2` (Triangle/Sawtooth add none), static adds 2 `hash2` calls when active, and interference adds 1 `noise1` + 1 `hash2` when active, followed by grade and scanline math. Worst case is 2 RGBA taps + 12 channel taps + 2 `noise1` + 4 `hash2` calls, with no loops other than the bounded 3-iteration CA loop. Per-pixel cost is constant for fixed parameters and independent of resolution. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
