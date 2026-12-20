# BCC+ Orbs

NinoCut MainFX effect `com.themikudev.mainfx.bcc_orbs` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Orbs** (BCC Film Style), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Orbs produces colored orb shapes that animate automatically along random paths. You can adjust how fast and how coherently they move, the size of each orb, depth blur, intensity, color and flicker, restrict where they appear with an illumination mask around a light source, blend orbs with each other and with the input, and finish with optional prism and color correction.

### Clean-room implementation

Single shader pass, fully procedural (no extra inputs or passes). **(1) Illumination mask:** distance from the Light Source in frame min-dimension units; inside radius `illumination_radius/100` is lit; the edge is feathered by `falloff` (inner radius `r * (1 - clamp(0.1 + 0.88 * falloff, 0.05, 0.97))`), optionally inverted. **(2) Orb loop (count 1..24):** each orb draws nine hash3 values from `random_seed`. Base position is seeded in the central 8..84% of the frame; an elliptical orbit (radius 3..15% of the diagonal, speed × 0.4..1.0) is blended with a shared coherent drift by `coherence` (higher = more shared drift). Orb radius = `scale * min(w,h) * (0.35..1.6) * mix(1, 0.2..1.8, scale_randomness)`. A square bounding-box test rejects pixels outside the orb before any profile math. Inside, the profile is `1 - smoothstep(1 - w, 1, d)` with edge width `w = clamp(0.18 + 0.72*falloff + 0.6*depth_blur*blurVar, 0.04, 0.98)` plus a small hot core. Flicker is a sine whose rate/phase are randomized per orb, shaped from smooth to spiky by `flicker_smoothness` and scaled by `flicker_amount`. Each orb mixes the base Color toward a seeded random RGB by `color_randomness`. **(3) Inter-orb accumulation:** Screen, Add, Lighten (emissive) or Normal (premultiplied over). **(4) Input blend (premultiplied):** Screen = `base + layer - base*layer`, Add = `base + layer`, Normal = `base*(1 - layer_a) + layer`, None = opaque orb layer; alpha is extended by orb coverage unless Preserve Alpha masks the layer by source alpha. **(5) Optional Prism** radially separates source R/G/B through bilinear source sampling, **(6) Color Correct** runs on straight RGB (Enable, Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, R/G/B offsets), then the result is premultiplied and blended with the original by Mix with Original.

### Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| count | int | 8 | 1..24 | Number of procedurally placed orbs (1..24; each orb is evaluated with a bounding-box early skip). |
| illumination_radius | float | 75 | 0..200 (percent) | Radius of the illumination mask around Light Source, in units of the frame min dimension (100 = one min-dimension). 0 = nothing lit. |
| invert_illumination | bool | false | bool | When enabled orbs appear outside the illumination region mask instead of inside it. |
| falloff | float | 50 | 0..100 (percent) | Feathering of both the light-source illumination edge and the individual orb edges (higher = softer). |
| depth_blur | float | 20 | 0..100 (percent) | Adds apparent out-of-focus softness to the orb edges (larger edge feather width). |
| depth_blur_randomness | float | 50 | 0..100 (percent) | Randomizes the depth blur per orb in z-order. |
| intensity | float | 60 | 0..200 (percent) | Peak brightness/opacity of the orbs (0 = neutral early-out). |
| intensity_randomness | float | 30 | 0..100 (percent) | Randomizes peak intensity between individual orbs. |
| light_source | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | XY position of the light source in normalized layer coordinates (0..1); drives the illumination mask. |
| scale | float | 12 | 0..100 (percent) | Base orb radius as a percentage of the frame min dimension (before per-orb randomness). |
| scale_randomness | float | 50 | 0..100 (percent) | Randomizes the radius of individual orbs. |
| color | color | "#ffd9a0" | color | Base orb color. |
| color_randomness | float | 40 | 0..100 (percent) | Blends each orb toward a seeded random RGB color. |
| speed | float | 1 | 0..20 (x) | Speed of the automatic orb movement (orbits around seeded base positions plus shared drift). |
| coherence | float | 60 | 0..100 (percent) | Higher values make orbs follow the shared coherent drift; lower values give more independent, chaotic orbits. |
| flicker_amount | float | 30 | 0..100 (percent) | Depth of the per-orb brightness flicker. |
| flicker_speed | float | 3 | 0..20 (x) | Speed of the per-orb flicker oscillation. |
| flicker_randomness | float | 50 | 0..100 (percent) | Randomizes flicker phase, rate and depth between orbs. |
| flicker_smoothness | float | 50 | 0..100 (percent) | 100 = smooth sine flicker, 0 = sharp on/off flicker. |
| inter_orb_blend_mode | enum | "Screen" | Screen, Add, Lighten, Normal | How overlapping orbs are accumulated with each other (clean-room four-mode set). |
| input_blend_mode | enum | "Screen" | Screen, Add, Normal, None | How the accumulated orb layer is blended into the scene: Screen, Add, Normal (layer over source) or None (opaque orb layer only). |
| preserve_alpha | bool | false | bool | When enabled the orb layer is masked by the source alpha and the output keeps the original alpha channel; when disabled alpha is extended where orbs appear. |
| random_seed | float | 0 | 0..10000 | Sets the starting seed for orb placement, animation, color and flicker. |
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
| dust_motes | Small warm floating dust motes lit from the upper left with soft bokeh edges. | count=14, illumination_radius=85, invert_illumination=false, falloff=75, depth_blur=55, depth_blur_randomness=70, intensity=45, intensity_randomness=60, light_source=[0.5, 0.35], scale=5, scale_randomness=60, color=#ffe2b0, color_randomness=25, speed=0.5, coherence=75, flicker_amount=35, flicker_speed=2, flicker_randomness=70, flicker_smoothness=70, inter_orb_blend_mode=Screen, input_blend_mode=Screen, preserve_alpha=false, random_seed=0, prism_enable=false, enable=true, saturation=0, brightness=0, contrast=0, gamma=0, temperature=0, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| bokeh_particles | Large soft white bokeh circles with heavy depth blur and randomized sizes. | count=18, illumination_radius=130, falloff=70, depth_blur=95, depth_blur_randomness=80, intensity=80, intensity_randomness=55, light_source=[0.5, 0.5], scale=14, scale_randomness=75, color=#ffffff, color_randomness=55, speed=1.2, coherence=55, flicker_amount=45, flicker_speed=3.5, flicker_randomness=65, flicker_smoothness=55, inter_orb_blend_mode=Screen, input_blend_mode=Screen, preserve_alpha=false, random_seed=0, enable=true, saturation=10, brightness=0, contrast=0, gamma=0, temperature=0, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| golden_orbs | Medium golden orbs clustered around a warm off-center light source. | count=10, illumination_radius=90, falloff=65, depth_blur=40, depth_blur_randomness=45, intensity=70, intensity_randomness=25, light_source=[0.3, 0.4], scale=13, scale_randomness=40, color=#ffc46b, color_randomness=20, speed=0.7, coherence=70, flicker_amount=25, flicker_speed=2.5, flicker_randomness=40, flicker_smoothness=80, inter_orb_blend_mode=Screen, input_blend_mode=Screen, preserve_alpha=false, random_seed=2, enable=true, saturation=8, brightness=0, contrast=5, gamma=0, temperature=-8, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| lens_droplets | Many small crisp cool droplets spread across the frame with harder edges. | count=22, illumination_radius=120, falloff=25, depth_blur=25, depth_blur_randomness=65, intensity=55, intensity_randomness=40, light_source=[0.5, 0.5], scale=7, scale_randomness=65, color=#cfe6ff, color_randomness=15, speed=0.9, coherence=35, flicker_amount=20, flicker_speed=1.5, flicker_randomness=50, flicker_smoothness=40, inter_orb_blend_mode=Screen, input_blend_mode=Screen, preserve_alpha=false, random_seed=4, enable=true, saturation=0, brightness=0, contrast=0, gamma=0, temperature=6, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| neon_club | Fast multi-colored flickering orbs with prism fringing and a saturated grade. | count=16, illumination_radius=150, falloff=55, depth_blur=50, depth_blur_randomness=60, intensity=85, intensity_randomness=45, light_source=[0.5, 0.5], scale=9, scale_randomness=60, color=#ff5ad1, color_randomness=85, speed=3, coherence=30, flicker_amount=60, flicker_speed=5, flicker_randomness=80, flicker_smoothness=25, inter_orb_blend_mode=Screen, input_blend_mode=Screen, preserve_alpha=false, random_seed=6, prism_enable=true, prism_amount=22, prism_weight=40, enable=true, saturation=20, brightness=0, contrast=15, gamma=0, temperature=0, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=0 |
| subtle_lens_orbs | Few, faint, slow floating orbs that gently blend with the source. | count=6, illumination_radius=60, falloff=80, depth_blur=70, depth_blur_randomness=50, intensity=30, intensity_randomness=20, light_source=[0.5, 0.5], scale=6, scale_randomness=45, color=#fff1dc, color_randomness=15, speed=0.4, coherence=85, flicker_amount=15, flicker_speed=1.5, flicker_randomness=40, flicker_smoothness=75, inter_orb_blend_mode=Screen, input_blend_mode=Screen, preserve_alpha=false, random_seed=0, enable=true, saturation=0, brightness=0, contrast=0, gamma=0, temperature=0, cyan_magenta=0, red=0, green=0, blue=0, mix_with_original=15 |

### Clean-room approximations and omissions

- Defaults, ranges, motion paths, profile curve and randomness distribution are not published; the seeded orbit model, soft-disc profile and illumination mask are clean-room approximations of the documented controls.
- The official Inter Orb Blend Mode options are not enumerated in the public control list; Screen, Add, Lighten and Normal are implemented. Input Blend Mode implements the documented None, Normal, Add and Screen.
- Illumination Radius is measured in frame min-dimension units from the Light Source (100 = one min dimension), not in pixels. Depth Blur only changes edge softness; there is no true z-buffer.
- Prism operates on the source before orb compositing (output-stage sampling is not possible in a single pass) and Prism tint colors weight the mapped channel (Long = red, Mid = green, Short = blue).
- GPU Rendering is accepted for parity; every option runs the same deterministic RGBA8 WASM path.

### Fuel and performance

Single shader pass with one loop over up to 24 orbs per pixel. Each iteration costs nine hash3 calls, a few trig calls and (only when the pixel falls inside the orb bounding box) a sqrt profile; pixels outside the lit illumination mask or outside every orb bounding box skip all profile/flicker/color math. Neutral early-out at intensity 0 (with no prism/CC) or mix_with_original 100. Typical pixel cost stays well within the SDK 1.8.0 fuel budget (200M base + 1024 per pixel), with headroom at default Count = 8.

## License

MIT — plugin metadata, shader source and documentation authored by theMikudev for NinoCut MainFX.
