# DissolveShake

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvedshake` (clean-room remake of Boris FX Sapphire 2027 **DissolveShake**, `S_DissolveShake`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the outgoing foreground clip; the required input **`to`** is the incoming second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** (Sapphire *Dissolve Percent*) runs **0..1** (default 0). **Dissolve Off to Bg** (default): 0 shows source, 1 shows `to`; **Dissolve On from Bg** reverses. **Auto Trans** (default off) ramps by `frame/(duration_frames-1)`.
- **Exact early-outs**: effective progress `p <= 1e-6` returns source unchanged; `p >= 1 - 1e-6` returns `to` unchanged.
- **Timing**: **Dissolve Speed** (default 3, clamped 1..10) compresses only the clip cross-fade: `pd = clamp((p - 0.5) * speed + 0.5, 0, 1)`. Shaking uses envelope `env = sin(pi * p)` over the full transition, so it fades out smoothly at both endpoints. Both source and `to` receive the same shake transform and are cross-faded by `pd`.
- **Shake motion** (deterministic; `t = time + phase + channel_phase`, then multiplied by **Frequency**):
  - Random component per axis: `Amplitude * env * rand_amp * (noise1(t * rand_freq + seed*0.137, seed + k) * 2 - 1)`.
  - Wave component: `Amplitude * env * wave_amp * sin(2*pi * wave_freq * t)`.
  - **X/Y translation** is in pixels: `Amplitude * env * 0.01 * min(w,h) * (x/y component)`. With defaults (Amplitude 3, Frequency 10, X Rand Amp 0.2, Y Rand Amp 0.1, motion blur on), midpoint shake is about +/-6.5 px X and +/-3.2 px Y at 1080p (half at 540p).
  - **Z zoom** is relative: `zoom = max(0.02, 1 + Amplitude * env * 0.01 * z_component)`. **Tilt** is `Amplitude * env * tilt_component` degrees (defaults 0, so no zoom/tilt unless their amplitudes are raised). Positive Y moves content down unless **Flip Shake Vertically** is on; positive tilt rotates clockwise.
- **Channels**: when Red/Green/Blue Amplitude are equal and RGB Randomness is 0, all RGBA channels share one transform per tap. Otherwise red, green, blue and alpha are transformed independently: channel amplitude `c_amp` scales translation/zoom/tilt, channel phase shifts time, and `RGB Randomness * rand_amp` adds independent noise at `RGB Frequency`. Red/Green/Blue Amplitude defaults are 1 and phases 0 (no fringing by default).
- **Motion Blur** (default on, length 0.5): 3 time taps at `time + (i/2 - 0.5) * (Mo Blur Length / fps)`, i = 0,1,2, averaged. Off or zero length uses one tap at `time`. Shake position is recomputed for each tap.
- **Wrap X / Wrap Y** (default Reflect) apply to no/ tile/reflect bounds for both clips; with **No**, samples outside the frame are treated as zero (black/transparent) and skipped.
- **Opacity**: **Normal** (default) cross-fades straight RGBA and outputs premultiplied RGBA; **As Premult** cross-fades stored premultiplied RGBA and clamps RGB to alpha; these are algebraically identical for a constant-weight cross-fade after motion-blur averaging. **All Opaque** unpremultiplies the shaken average, ignores alpha and outputs alpha 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Manual dissolve ratio (Sapphire Dissolve Percent, documented 0..1). Ignored with Auto Trans. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Direction of the transition. |
| auto_trans | bool | false | bool | Automatically ramp by layer frame position. |
| dissolve_speed | float | 3 | 1..10 | Compresses the clip cross-fade ramp; shake still spans the full transition. |
| amplitude | float | 3 | 0..10 | Scales all shaking motion (clean-room range 0..10). |
| frequency | float | 10 | 0..64 | Overall shaking speed multiplier. |
| motion_blur | bool | true | bool | Average 3 shake time taps when on. |
| mo_blur_length | float | 0.5 | 0..4 | Motion-blur shutter length in frames. |
| seed | float | 0 | 0..100000 | Deterministic random shake seed. |
| wrap_x / wrap_y | enum | Reflect | No, Tile, Reflect | Horizontal / vertical out-of-bounds access. |
| x_rand_amp, x_rand_freq | float | 0.2, 1 | 0..8, 0..64 | Horizontal random amplitude and frequency. |
| x_wave_amp, x_wave_freq, x_phase | float | 0, 0.5, 0 | 0..8, 0..64, -3600..3600 | Horizontal periodic wave amplitude, cycles/s and time shift. |
| y_rand_amp, y_rand_freq | float | 0.1, 1 | 0..8, 0..64 | Vertical random amplitude and frequency. |
| y_wave_amp, y_wave_freq, y_phase | float | 0, 0.5, 0 | 0..8, 0..64, -3600..3600 | Vertical periodic wave amplitude, cycles/s and time shift. |
| z_rand_amp, z_rand_freq | float | 0, 1 | 0..8, 0..64 | Random zoom amplitude and frequency. |
| z_wave_amp, z_wave_freq, z_phase | float | 0, 0.5, 0 | 0..8, 0..64, -3600..3600 | Periodic zoom amplitude, cycles/s and time shift. |
| tilt_rand_amp, tilt_rand_freq | float | 0, 1 | 0..8, 0..64 | Random rotation amplitude (degrees at Amplitude 1) and frequency. |
| tilt_wave_amp, tilt_wave_freq, tilt_phase | float | 0, 0.5, 0 | 0..8, 0..64, -3600..3600 | Periodic rotation amplitude, cycles/s and time shift. |
| red_amplitude, green_amplitude, blue_amplitude | float | 1, 1, 1 | 0..4 | Per-channel shake amplitude multipliers. |
| red_phase, green_phase, blue_phase | float | 0, 0, 0 | -3600..3600 | Per-channel time shifts. |
| rgb_randomness | float | 0 | 0..8 | Independent per-channel random motion scale. |
| rgb_frequency | float | 2 | 0..64 | Frequency of per-channel random motion. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha handling mode. |
| flip_shake_vertically | bool | false | bool | Negates Y shake motion. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming second/background clip; shaken and cross-faded with source. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% default random shake. |
| half_defaults | 50% with documented defaults. |
| half_no_blur | 50% default shake without motion blur. |
| half_wave | 50% periodic X/Y waves plus Z zoom and tilt. |
| half_rgb_fringe | 50% differing RGB amplitudes/phases and per-channel randomness. |
| half_no_wrap | 50% stronger shake with black outside borders (Wrap No/No). |
| three_quarter | 75% default shake. |
| reverse_half | Reverse direction at 50%. |
| full | 100%: `to` only. |

## Caps, approximations and limits

- Direct procedural shader, no passes or buffers. Motion blur is a bounded **3-tap** temporal loop (1 tap when off/zero), and each transform does at most one nearest sample per clip per channel per tap (max 24 channel reads/pixel); axis noise calls are skipped when the axis amplitude/wave/randomness is zero (defaults evaluate only X/Y random noise). Exact endpoints do zero lookups. Written for NinoCut 1.8.0 fuel limits.
- Clean-room approximation: Sapphire documents controls/defaults but not its shake synthesis, units or transform. This remake uses value-noise random motion plus sine waves, amplitude scaling 1% of min frame dimension per translation unit / 1% zoom per Z unit / 1 degree tilt per unit (times Amplitude * sin(pi*p)), per-channel amplitude/phase/randomness folding, and a 3-tap linear shutter average. Clamps: Dissolve Speed 1..10, Amplitude 0..10, Frequency/Rand Freq/Wave Freq 0..64, Mo Blur Length 0..4, Seed 0..100000, Wrap enum, X/Y/Z/Tilt amps 0..8, phases -3600..3600, channel amplitudes 0..4, RGB Randomness 0..8. Phase values act as time shifts added to shake time before Frequency scaling.
- Both clips are shaken; when `to` has different dimensions, the same normalized inverse transform is mapped onto each clip's own bounds. No adaptive filter, Mocha/mask/tracking, OCIO, Load/Save Preset or UI widget (Show Glow Width-style host controls) is implemented.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
