# BCC+ Light Flicker

NinoCut MainFX effect `com.themikudev.mainfx.bcc_light_flicker` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Light Flicker** (BCC Film Style), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Light Flicker adds precise or random light flicker to any shot. It can brighten or darken the filtered source with Smooth, Spiky or Linear pulse shapes, Brighten Only / Darken Only / Alternate Bright and Dark / Bidirectional styles, per-channel RGB amounts, Time Symmetry, Flatness, timing/intensity randomness, envelope noise, an optional radial RGB prism for chromatic aberration toward the frame edge, a full color-correct group and Mix with Original.

### Clean-room implementation

Single shader pass; the flicker is a deterministic function of `time` and the integer `frame`: **(1)** phase `t = time * speed`; Bidirectional runs at two half-cycles per pulse period, all other styles at one. **(2)** Cycle index `n = floor(phase)`, cycle fraction `p = fract(phase)`; timing jitter `(hash2(n, seed) - 0.5) * flicker_randomness * 0.6` shifts `p`. **(3)** The pulse centre `c = 0.5 + (time_symmetry/100 - 0.5) * 0.6` skews the normalized distance `d` (0 at the peak, 1 at cycle edges) and the bell is `0.5 + 0.5*cos(pi*d)`. **(4)** Type shaping: Smooth = smoothstepped hold-compressed bell; Spiky = cubed hold-compressed bell; Linear = hold-compressed triangle `1 - d`. Flatness compresses the base by up to 0.92. **(5)** Pulse peak is scaled by an intensity-random hash; polarity is +1 (Brighten Only), -1 (Darken Only), or alternates per cycle (Alternate Bright and Dark / Bidirectional). **(6)** Noise adds `noise * 0.6` times white frame noise blended toward slower frame noise by Noise Smoothing; the result is clamped to [-1, 1]. **(7)** Each channel applies `k = signed * amount * channel_amount`: brighten `v + (1 - v) * k`, darken `v * (1 + k)` on straight RGB. **(8)** Optional prism samples the source bilinearly (`input_*(source, ...)`) with radial offsets scaled 1.0 / 0.55 / 0.2 for R / G / B and masked by a radial step-to-smooth ramp (Weight). **(9)** Color Correct applies Enable, Hue (hue-rotation matrix), Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta and RGB offsets; Mix with Original blends the premultiplied result back to the source.

### Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| speed | float | 4 | 0..20 (cycles/s) | Flicker rate in light pulses per second (0 = no pulses, static). |
| amount | float | 30 | 0..100 (percent) | Overall intensity of the flicker (0 = neutral early-out). |
| red_amount | float | 100 | 0..100 (percent) | Red-channel flicker intensity. |
| green_amount | float | 100 | 0..100 (percent) | Green-channel flicker intensity. |
| blue_amount | float | 100 | 0..100 (percent) | Blue-channel flicker intensity. |
| flicker_type | enum | "Smooth" | Smooth, Spiky, Linear | Smooth = curved raised-cosine pulses that fade in and out; Spiky = sharp narrow pulses with a flat interval; Linear = constant-rate triangular ramps. |
| flicker_style | enum | "Bidirectional" | Brighten Only, Darken Only, Alternate Bright and Dark, Bidirectional | Brighten Only = positive flashes; Darken Only = dropouts; Alternate Bright and Dark = one pulse per cycle alternating polarity; Bidirectional = two half-cycle pulses alternating bright/dark with a flat interval after each spike. |
| time_symmetry | float | 50 | 0..100 (percent) | Shifts the pulse peak within each cycle: 50 = centered, lower = late peak (slow rise), higher = early peak (fast attack). |
| flatness | float | 20 | 0..100 (percent) | Peak-hold/duration of the light spike: higher values flatten the curve and extend the flat interval between spikes. |
| flicker_randomness | float | 30 | 0..100 (percent) | Randomly jitters the timing of each pulse. |
| intensity_randomness | float | 30 | 0..100 (percent) | Randomly varies the peak intensity of each pulse. |
| noise | float | 5 | 0..100 (percent) | Level of erratic noise added to the flicker envelope. |
| noise_smoothing | float | 50 | 0..100 (percent) | Blends frame-rate noise toward slower, smoothly varying noise (100 = slowest). |
| random_seed | float | 0 | 0..10000 | Offsets the deterministic random sequence of pulse timing, intensity and noise. |
| prism_enable | bool | false | bool | Enables the radial RGB prism separation toward the frame edges (clean-room direction: red shifted most, green less, blue least). |
| prism_amount | float | 0 | 0..100 (percent) | Overall prism strength (radial channel offset up to ~4.5% of the frame min dimension at the corners). |
| prism_weight | float | 50 | 0..100 (percent) | Smoothness of the prism onset: low values give a stepped edge, high values a smooth continuous radial ramp. |
| prism_short_color | color | "#0000ff" | color | Tint weight for the blue (short wavelength) channel; default blue keeps the channel untouched. |
| prism_mid_color | color | "#00ff00" | color | Tint weight for the green (mid wavelength) channel; default green keeps the channel untouched. |
| prism_long_color | color | "#ff0000" | color | Tint weight for the red (long wavelength) channel; default red keeps the channel untouched. |
| enable | bool | true | bool | Enables the color-correction group. When disabled the image bypasses all controls below. |
| hue | float | 0 | -180..180 (degrees) | Rotates hue around the neutral gray axis using the standard hue-rotation matrix. |
| saturation | float | 0 | -100..100 (percent) | Positive values saturate, negative values desaturate (-100 = Rec.709 grayscale). |
| brightness | float | 0 | -100..100 (percent) | Additive brightness offset (+100 adds 0.5, -100 subtracts 0.5 in straight RGB). |
| contrast | float | 0 | -100..100 (percent) | Contrast around mid-gray. Positive steepens the tone curve, negative flattens it. |
| gamma | float | 0 | -100..100 (percent) | Positive values lighten midtones (exponent 2^(-gamma/100)), negative values darken them, keeping 0 and 1 fixed. |
| temperature | float | 0 | -100..100 (percent) | Positive values make the image cooler (bluer), negative values warmer (redder). |
| cyan_magenta | float | 0 | -100..100 (percent) | Positive values push toward magenta, negative values toward cyan. |
| red | float | 0 | -100..100 (percent) | Adds to or subtracts from the red channel (+100 adds 0.5). |
| green | float | 0 | -100..100 (percent) | Adds to or subtracts from the green channel (+100 adds 0.5). |
| blue | float | 0 | -100..100 (percent) | Adds to or subtracts from the blue channel (+100 adds 0.5). |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result with the original source: 0 = full effect, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC rendering preference (Default = 16-bit half-float GPU, 16 Bit Float, 32 Bit Float, Disabled = CPU). NinoCut WASM renders one deterministic RGBA8 path for every option. |

### Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| warm_tungsten_flicker | Slow, gentle warm-biased pulsing as from a tungsten lamp on unstable power. | speed=3, amount=22, red_amount=100, green_amount=100, blue_amount=100, flicker_type=Smooth, flicker_style=Bidirectional, time_symmetry=50, flatness=15, flicker_randomness=40, intensity_randomness=35, noise=8, noise_smoothing=60, random_seed=0, enable=true, saturation=0, brightness=0, contrast=0, gamma=0, temperature=-20, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| fluorescent_buzz | Fast spiky dropouts with cool desaturated color and light noise. | speed=9, amount=35, flicker_type=Spiky, flicker_style=Darken Only, time_symmetry=50, flatness=10, flicker_randomness=15, intensity_randomness=20, noise=25, noise_smoothing=20, random_seed=3, enable=true, saturation=-15, brightness=5, contrast=0, gamma=0, temperature=8, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| old_projector | Rapid linear flutter with strong randomness and slightly lifted contrast. | speed=12, amount=45, flicker_type=Linear, flicker_style=Bidirectional, time_symmetry=35, flatness=28, flicker_randomness=65, intensity_randomness=70, noise=30, noise_smoothing=15, random_seed=7, enable=true, saturation=-10, brightness=0, contrast=12, gamma=0, temperature=-8, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| candle_dropouts | Organic alternating bright surges and dark dips with high randomness. | speed=2.2, amount=55, flicker_type=Smooth, flicker_style=Alternate Bright and Dark, time_symmetry=70, flatness=30, flicker_randomness=80, intensity_randomness=85, noise=15, noise_smoothing=70, random_seed=11, enable=true, saturation=0, brightness=-5, contrast=0, gamma=0, temperature=-12, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| neon_pulse | Brighten-only smooth pulse with the prism enabled for edge color fringing. | speed=5, amount=30, flicker_type=Smooth, flicker_style=Brighten Only, time_symmetry=50, flatness=35, flicker_randomness=20, intensity_randomness=25, noise=4, noise_smoothing=75, random_seed=0, prism_enable=true, prism_amount=18, prism_weight=60, enable=true, saturation=20, contrast=10, mix_with_original=0 |
| subtle_mains | Very gentle brighten-only hum for a barely perceptible light instability. | speed=6, amount=12, flicker_type=Smooth, flicker_style=Brighten Only, time_symmetry=45, flatness=30, flicker_randomness=10, intensity_randomness=15, noise=3, noise_smoothing=80, random_seed=0, enable=false, prism_enable=false, mix_with_original=0 |

### Clean-room approximations and omissions

- Defaults, ranges and exact pulse-curve formulas are not published; the envelope shapes, randomness model, prism falloff and color-correct math are clean-room approximations tuned to the documented control descriptions.
- Curve View (Off / Render Over Black / Render Over Effect) and Time View from the official control list are preview-only graph overlays and are omitted.
- Time Symmetry is interpreted as pulse-peak position within the cycle (50 = centered). Bidirectional runs two alternating half-cycle pulses per period; Alternate Bright and Dark runs one pulse per period with alternating polarity.
- The prism samples raw source channels through bilinear filtering (premultiplied alpha is not divided out per sample) and uses default channel-mapped tint colors (Long = red, Mid = green, Short = blue).
- GPU Rendering is accepted for parity; every option runs the same deterministic RGBA8 WASM path.

### Fuel and performance

Single shader pass: a constant number of hash calls (~8) for the flicker envelope, 3 bilinear source samples only when the prism is active, and straight-line color-correct math. Neutral early-out when amount = 0 with no prism and color correct disabled, or mix_with_original = 100. No pixel loops; well inside the default SDK 1.8.0 fuel budget.

## License

MIT — plugin metadata, shader source and documentation authored by theMikudev for NinoCut MainFX.
