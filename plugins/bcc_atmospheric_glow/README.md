# BCC+ Atmospheric Glow

NinoCut MainFX effect `com.themikudev.mainfx.bcc_atmospheric_glow` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Atmospheric Glow** (BCC Film Style), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Atmospheric Glow is a glow-style mega-filter from the BCC Film Style category that brings instant atmospheric looks to a flat scene. Built around a film glow, it bundles independently controlled groups: film glow with blend modes and RGB scales, deterministic light flicker, a procedural smoke/fog generator, procedural film grain, on-lens orbs, a colored vignette and a full post color-correct group, finished with Mix with Original.

### Clean-room implementation

Three 5-tap passes build the glow: `ag_prep` thresholds source luma (with optional Glow from Alpha), multiplies by Glow Color and source alpha; `ag_h` and `ag_v` apply 5-tap separable Gaussian blur (weights exp(-0.5 k^2), spacing = glow_radius/2) with Edge Mode handling. The final shader then applies, in order: **(1) Glow** intensity and optional RGB scales composited with Blend Mode (Screen/Add/Lighten/Overlay/Soft Light/Normal); Glow Under Source mixes toward a behind-source composite that only shows through transparency. **(2) Fog** (when enabled): 2-octave `fbm2` drifting with time, contrast-shaped around 0.5 and screened over the scene with Fog Color. **(3) Grain** (when enabled): 4-tap value-noise lattice per active channel (mono uses one lattice), hard/soft blended by Softness, re-seeded every frame, added at 0.3 amplitude. **(4) Orbs** (when enabled): up to 24 seeded orbs orbiting seeded base positions plus shared drift inside a centered feathered illumination mask, Screen-blended with opacity and a gentle sine flicker; bounding-box early reject per orb. **(5) Flicker** (when enabled): deterministic pulse envelope from `time * speed` with Smooth/Spiky/Linear shaping, brightness/darkness polarity styles, timing and intensity randomness and per-frame noise, applied as a brighten (`v + (1-v)k`) or darken (`v(1+k)`) gain. **(6) Vignette** (when enabled): radial mask from 0.5*size to `start + softness*(1.05 - start)` mixing toward Vignette Color. **(7) Post Color Correct**: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta and RGB offsets. **(8)** premultiply, Mix with Original, RGBA8 output with extended alpha where the glow extends into transparency.

### Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Glow, Threshold | Output = full atmosphere result; Glow = raw blurred glow layer over black; Threshold = intermediate thresholded emission map. |
| glow_intensity | float | 60 | 0..300 (percent) | Strength of the blurred film-glow layer. |
| glow_color | color | "#ffffff" | color | Tint applied to the glow emission. |
| glow_radius | float | 20 | 0..200 (pixels) | Glow spread radius in pixels (5-tap Gaussian, tap spacing = radius/2). |
| glow_threshold | float | 45 | 0..100 (percent) | Source luminance threshold for glow emission (0 = all pixels, 100 = none). |
| glow_from_alpha | enum | "Off" | Off, Color and Alpha, Alpha Only | Clean-room mode set: Off = color threshold only; Color and Alpha = alpha is screened into the emission factor; Alpha Only = emission follows alpha. |
| glow_under_source | float | 0 | 0..100 (percent) | 0 = glow over the source; 100 = glow behind opaque regions so it only extends into transparent areas. |
| glow_edge_mode | enum | "Repeat" | Repeat, Transparent, Reflect, Wrap | How blur taps outside the frame are treated: Repeat clamps, Transparent treats outside as zero, Reflect mirrors, Wrap tiles. |
| glow_rgb_independent | bool | false | bool | Enables independent per-channel glow scales. |
| glow_red_scale | float | 100 | 0..200 (percent) | Red glow scale when RGB Independent Glows is enabled. |
| glow_green_scale | float | 100 | 0..200 (percent) | Green glow scale when RGB Independent Glows is enabled. |
| glow_blue_scale | float | 100 | 0..200 (percent) | Blue glow scale when RGB Independent Glows is enabled. |
| glow_blend_mode | enum | "Screen" | Screen, Add, Lighten, Overlay, Soft Light, Normal | How the glow layer is composited over the scene. Default Screen. |
| flicker_enable | bool | true | bool | Enables the deterministic auto-animated light flicker group. |
| flicker_speed | float | 2 | 0..20 (cycles/s) | Flicker pulse rate in pulses per second. |
| flicker_amount | float | 10 | 0..100 (percent) | Intensity of the flicker applied to the scene. |
| flicker_type | enum | "Smooth" | Smooth, Spiky, Linear | Smooth = curved pulsing; Spiky = sharp flashes with flat intervals; Linear = triangular ramps. |
| flicker_style | enum | "Alternate Bright and Dark" | Brighten Only, Darken Only, Alternate Bright and Dark, Bidirectional | Brighten Only, Darken Only, Alternate Bright and Dark (one pulse per cycle alternating polarity) or Bidirectional (two half-cycle pulses alternating). |
| flicker_randomness | float | 30 | 0..100 (percent) | Randomly jitters pulse timing. |
| flicker_intensity_randomness | float | 30 | 0..100 (percent) | Randomly varies pulse peak intensity. |
| flicker_noise | float | 5 | 0..100 (percent) | Erratic per-frame noise added to the flicker envelope. |
| flicker_seed | float | 0 | 0..10000 | Offsets the deterministic flicker sequence. |
| fog_enable | bool | false | bool | Enables the procedural smoke/fog layer (2-octave fBm, Screen blend). |
| fog_opacity | float | 30 | 0..100 (percent) | Overall opacity of the fog layer. |
| fog_scale | float | 2 | 0.1..10 (x) | Spatial scale of the fog noise pattern. |
| fog_speed | float | 0.5 | 0..10 (x) | Speed of the fog noise drift over time. |
| fog_contrast | float | 30 | 0..100 (percent) | Contrast between light and dark areas of the fog. |
| fog_color | color | "#c8c8c8" | color | Color of the fog layer. |
| fog_seed | float | 0 | 0..10000 | Adjusts the randomness of the fog noise. |
| grain_enable | bool | false | bool | Enables procedural animated film grain. |
| grain_monochrome | bool | true | bool | When checked the grain is monochrome and only Red Amount is used. |
| grain_size | float | 1.5 | 0.25..8 (pixels) | Grain cell size in pixels. |
| grain_red_amount | float | 25 | 0..100 (percent) | Intensity of the red grain (shared intensity in Monochrome mode). |
| grain_green_amount | float | 25 | 0..100 (percent) | Intensity of the green grain (ignored in Monochrome mode). |
| grain_blue_amount | float | 25 | 0..100 (percent) | Intensity of the blue grain (ignored in Monochrome mode). |
| grain_softness | float | 0.25 | 0..1 (ratio) | Grain edge softness: 0 = hard lattice, 1 = smooth clumps. |
| grain_seed | float | 0 | 0..10000 | Offsets the animated grain hash sequence. |
| orbs_enable | bool | false | bool | Enables procedural on-lens orbs (Screen blended, illuminated from frame center). |
| orbs_count | int | 8 | 1..24 | Number of orbs (1..24, bounding-box early reject per orb). |
| orbs_scale | float | 10 | 0..100 (percent) | Base orb radius as a percentage of the frame min dimension. |
| orbs_intensity | float | 50 | 0..200 (percent) | Peak brightness of the orbs. |
| orbs_color | color | "#ffd9a0" | color | Base orb color. |
| orbs_color_randomness | float | 40 | 0..100 (percent) | Blends each orb toward a seeded random RGB color. |
| orbs_falloff | float | 60 | 0..100 (percent) | Feathers the illumination mask and orb edges. |
| orbs_illumination_radius | float | 80 | 0..200 (percent) | Radius of the centered illumination mask in frame min-dimension units. |
| orbs_speed | float | 0.6 | 0..20 (x) | Speed of the automatic orb movement. |
| orbs_seed | float | 0 | 0..10000 | Offsets orb positions, colors and motion. |
| cc_enable | bool | false | bool | Enables the Post Color Correct group. |
| cc_hue | float | 0 | -180..180 (degrees) | Rotates hue around the neutral gray axis. |
| cc_saturation | float | 0 | -100..100 (percent) | Positive saturates, negative desaturates. |
| cc_brightness | float | 0 | -100..100 (percent) | Additive brightness offset (+100 adds 0.5). |
| cc_contrast | float | 0 | -100..100 (percent) | Contrast around mid-gray. |
| cc_gamma | float | 0 | -100..100 (percent) | Positive lightens midtones, negative darkens them, keeping 0 and 1 fixed. |
| cc_temperature | float | 0 | -100..100 (percent) | Positive = cooler (bluer), negative = warmer (redder). |
| cc_cyan_magenta | float | 0 | -100..100 (percent) | Positive pushes toward magenta, negative toward cyan. |
| cc_red | float | 0 | -100..100 (percent) | Adds to or subtracts from red (+100 adds 0.5). |
| cc_green | float | 0 | -100..100 (percent) | Adds to or subtracts from green (+100 adds 0.5). |
| cc_blue | float | 0 | -100..100 (percent) | Adds to or subtracts from blue (+100 adds 0.5). |
| vignette_enable | bool | false | bool | Enables the colored radial vignette. |
| vignette_color | color | "#000000" | color | Color of the vignette (default black). |
| vignette_opacity | float | 40 | 0..100 (percent) | Opacity of the vignette. |
| vignette_size | float | 60 | 0..100 (percent) | Vignette size: inner radius as a fraction of the corner distance where darkening starts. |
| vignette_softness | float | 50 | 0..100 (percent) | Feathering of the vignette falloff toward the corners. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the final atmospheric result with the original source: 0 = full effect, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC rendering preference (Default = 16-bit half-float GPU, 16 Bit Float, 32 Bit Float, Disabled = CPU). NinoCut WASM renders one deterministic RGBA8 path for every option. |

### Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| atmospheric_default | Balanced starting look: white screen film glow plus gentle auto-animated flicker. | view=Output, glow_intensity=60, glow_color=#ffffff, glow_radius=20, glow_threshold=45, glow_from_alpha=Off, glow_under_source=0, glow_edge_mode=Repeat, glow_rgb_independent=false, glow_red_scale=100, glow_green_scale=100, glow_blue_scale=100, glow_blend_mode=Screen, flicker_enable=true, flicker_speed=2, flicker_amount=10, flicker_type=Smooth, flicker_style=Alternate Bright and Dark, flicker_randomness=30, flicker_intensity_randomness=30, flicker_noise=5, flicker_seed=0, fog_enable=false, fog_opacity=30, fog_scale=2, fog_speed=0.5, fog_contrast=30, fog_color=#c8c8c8, fog_seed=0, grain_enable=false, grain_monochrome=true, grain_size=1.5, grain_red_amount=25, grain_green_amount=25, grain_blue_amount=25, grain_softness=0.25, grain_seed=0, orbs_enable=false, orbs_count=8, orbs_scale=10, orbs_intensity=50, orbs_color=#ffd9a0, orbs_color_randomness=40, orbs_falloff=60, orbs_illumination_radius=80, orbs_speed=0.6, orbs_seed=0, cc_enable=false, cc_hue=0, cc_saturation=0, cc_brightness=0, cc_contrast=0, cc_gamma=0, cc_temperature=0, cc_cyan_magenta=0, cc_red=0, cc_green=0, cc_blue=0, vignette_enable=false, vignette_color=#000000, vignette_opacity=40, vignette_size=60, vignette_softness=50, mix_with_original=0 |
| hazy_morning | Warm wide glow through soft low-contrast fog with a subtle warm vignette. | view=Output, glow_intensity=80, glow_color=#ffe9c8, glow_radius=34, glow_threshold=35, glow_from_alpha=Off, glow_under_source=0, glow_edge_mode=Repeat, glow_rgb_independent=false, glow_red_scale=100, glow_green_scale=100, glow_blue_scale=100, glow_blend_mode=Screen, flicker_enable=true, flicker_speed=2, flicker_amount=6, flicker_type=Smooth, flicker_style=Alternate Bright and Dark, flicker_randomness=30, flicker_intensity_randomness=30, flicker_noise=5, flicker_seed=0, fog_enable=true, fog_opacity=28, fog_scale=2.4, fog_speed=0.4, fog_contrast=25, fog_color=#e6dccb, fog_seed=3, grain_enable=false, grain_monochrome=true, grain_size=1.5, grain_red_amount=25, grain_green_amount=25, grain_blue_amount=25, grain_softness=0.25, grain_seed=0, orbs_enable=false, orbs_count=8, orbs_scale=10, orbs_intensity=50, orbs_color=#ffd9a0, orbs_color_randomness=40, orbs_falloff=60, orbs_illumination_radius=80, orbs_speed=0.6, orbs_seed=0, cc_enable=true, cc_hue=0, cc_saturation=0, cc_brightness=0, cc_contrast=8, cc_gamma=0, cc_temperature=-10, cc_cyan_magenta=0, cc_red=0, cc_green=0, cc_blue=0, vignette_enable=true, vignette_color=#1c1408, vignette_opacity=25, vignette_size=65, vignette_softness=60, mix_with_original=0 |
| dusty_projector | Old-projector atmosphere: warm glow, linear flutter, mono grain, floating dust orbs and a dark vignette. | view=Output, glow_intensity=55, glow_color=#ffd9a8, glow_radius=16, glow_threshold=48, glow_from_alpha=Off, glow_under_source=0, glow_edge_mode=Repeat, glow_rgb_independent=false, glow_red_scale=100, glow_green_scale=100, glow_blue_scale=100, glow_blend_mode=Screen, flicker_enable=true, flicker_speed=9, flicker_amount=28, flicker_type=Linear, flicker_style=Bidirectional, flicker_randomness=60, flicker_intensity_randomness=65, flicker_noise=22, flicker_seed=7, fog_enable=false, fog_opacity=30, fog_scale=2, fog_speed=0.5, fog_contrast=30, fog_color=#c8c8c8, fog_seed=0, grain_enable=true, grain_monochrome=true, grain_size=1.8, grain_red_amount=38, grain_green_amount=25, grain_blue_amount=25, grain_softness=0.3, grain_seed=2, orbs_enable=true, orbs_count=10, orbs_scale=5, orbs_intensity=35, orbs_color=#ffe6bd, orbs_color_randomness=20, orbs_falloff=75, orbs_illumination_radius=85, orbs_speed=0.5, orbs_seed=5, cc_enable=true, cc_hue=0, cc_saturation=-12, cc_brightness=0, cc_contrast=10, cc_gamma=0, cc_temperature=-6, cc_cyan_magenta=0, cc_red=0, cc_green=0, cc_blue=0, vignette_enable=true, vignette_color=#000000, vignette_opacity=45, vignette_size=58, vignette_softness=55, mix_with_original=0 |
| neon_rain_glow | Cool blue independent-RGB additive glow with dense fog, RGB grain, magenta orbs and spiky brighten flashes. | view=Output, glow_intensity=115, glow_color=#8fd0ff, glow_radius=30, glow_threshold=38, glow_from_alpha=Off, glow_under_source=0, glow_edge_mode=Repeat, glow_rgb_independent=true, glow_red_scale=85, glow_green_scale=110, glow_blue_scale=150, glow_blend_mode=Add, flicker_enable=true, flicker_speed=6, flicker_amount=18, flicker_type=Spiky, flicker_style=Brighten Only, flicker_randomness=45, flicker_intensity_randomness=40, flicker_noise=12, flicker_seed=4, fog_enable=true, fog_opacity=18, fog_scale=3.2, fog_speed=0.8, fog_contrast=35, fog_color=#7fa8d8, fog_seed=9, grain_enable=true, grain_monochrome=false, grain_size=1.2, grain_red_amount=20, grain_green_amount=16, grain_blue_amount=26, grain_softness=0.35, grain_seed=1, orbs_enable=true, orbs_count=16, orbs_scale=9, orbs_intensity=70, orbs_color=#ff5ad1, orbs_color_randomness=85, orbs_falloff=55, orbs_illumination_radius=120, orbs_speed=1.5, orbs_seed=8, cc_enable=true, cc_hue=0, cc_saturation=18, cc_brightness=0, cc_contrast=14, cc_gamma=0, cc_temperature=8, cc_cyan_magenta=0, cc_red=0, cc_green=0, cc_blue=0, vignette_enable=true, vignette_color=#050818, vignette_opacity=40, vignette_size=60, vignette_softness=50, mix_with_original=0 |
| golden_film_bloom | Warm golden bloom with light fog, fine mono grain, warm vignette and a soft vintage grade. | view=Output, glow_intensity=90, glow_color=#ffcf8a, glow_radius=26, glow_threshold=42, glow_from_alpha=Off, glow_under_source=0, glow_edge_mode=Repeat, glow_rgb_independent=false, glow_red_scale=100, glow_green_scale=100, glow_blue_scale=100, glow_blend_mode=Screen, flicker_enable=true, flicker_speed=1.5, flicker_amount=8, flicker_type=Smooth, flicker_style=Bidirectional, flicker_randomness=35, flicker_intensity_randomness=30, flicker_noise=4, flicker_seed=1, fog_enable=true, fog_opacity=12, fog_scale=1.8, fog_speed=0.25, fog_contrast=20, fog_color=#ffe2bf, fog_seed=2, grain_enable=true, grain_monochrome=true, grain_size=1.4, grain_red_amount=22, grain_green_amount=25, grain_blue_amount=25, grain_softness=0.4, grain_seed=0, orbs_enable=false, orbs_count=8, orbs_scale=10, orbs_intensity=50, orbs_color=#ffd9a0, orbs_color_randomness=40, orbs_falloff=60, orbs_illumination_radius=80, orbs_speed=0.6, orbs_seed=0, cc_enable=true, cc_hue=0, cc_saturation=6, cc_brightness=0, cc_contrast=8, cc_gamma=4, cc_temperature=-14, cc_cyan_magenta=0, cc_red=0, cc_green=0, cc_blue=0, vignette_enable=true, vignette_color=#1a0f05, vignette_opacity=32, vignette_size=62, vignette_softness=62, mix_with_original=0 |
| clean_atmosphere | Minimal clean look: only a restrained white glow, every other group disabled. | view=Output, glow_intensity=35, glow_color=#ffffff, glow_radius=14, glow_threshold=55, glow_from_alpha=Off, glow_under_source=0, glow_edge_mode=Repeat, glow_rgb_independent=false, glow_red_scale=100, glow_green_scale=100, glow_blue_scale=100, glow_blend_mode=Screen, flicker_enable=false, flicker_speed=2, flicker_amount=10, flicker_type=Smooth, flicker_style=Alternate Bright and Dark, flicker_randomness=30, flicker_intensity_randomness=30, flicker_noise=5, flicker_seed=0, fog_enable=false, fog_opacity=30, fog_scale=2, fog_speed=0.5, fog_contrast=30, fog_color=#c8c8c8, fog_seed=0, grain_enable=false, grain_monochrome=true, grain_size=1.5, grain_red_amount=25, grain_green_amount=25, grain_blue_amount=25, grain_softness=0.25, grain_seed=0, orbs_enable=false, orbs_count=8, orbs_scale=10, orbs_intensity=50, orbs_color=#ffd9a0, orbs_color_randomness=40, orbs_falloff=60, orbs_illumination_radius=80, orbs_speed=0.6, orbs_seed=0, cc_enable=false, cc_hue=0, cc_saturation=0, cc_brightness=0, cc_contrast=0, cc_gamma=0, cc_temperature=0, cc_cyan_magenta=0, cc_red=0, cc_green=0, cc_blue=0, vignette_enable=false, vignette_color=#000000, vignette_opacity=40, vignette_size=60, vignette_softness=50, mix_with_original=0 |

### Clean-room approximations and omissions

- This is a compact 3-pass + shader clean-room approximation of a 125-control mega-filter, not a bit-exact clone. Defaults, ranges and internal formulas are not published and are chosen heuristically.
- Omitted documented groups/controls: Volumetric Rays (entire group), Prism (entire group), Smoke/Fog Configuration and matte/smoky-ray views, Smoke sub-group (only the fog layer is implemented), curve-view/time-view overlays, and the Smoke Softness/Grain Response Position/Range/Minimum sliders in this compact variant (grain here has a single strength per channel).
- Flicker Style in the mega-filter uses fixed flatness (15%), no time-symmetry slider and frame-rate noise only (no Noise Smoothing slider); for the full controls use bcc_light_flicker.
- Orbs in this mega-filter are a simplified Screen-only variant illuminated from the frame center; for full orb controls (invert, light source, coherence, blend modes, prism) use bcc_orbs.
- Glow uses one uniform radius (no Radius X/Y), a 5-tap Gaussian approximation and clean-room alpha handling.
- GPU Rendering is accepted for parity; every option runs the same deterministic RGBA8 WASM path.

### Fuel and performance

Per pixel: prep pass + 5-tap H pass + 5-tap V pass (3 channels each) and one shader evaluation. Optional groups add bounded work: fog = one 2-octave fbm2; grain = 1 lattice (mono) or 3 lattices (RGB); orbs = at most 24 iterations with a square bounding-box reject and a lit-mask gate that skips the loop entirely outside the illumination radius; flicker/vignette/color correct are straight-line math. Neutral early-out when every group is disabled or mix_with_original = 100. Defaults enable only glow + flicker (no loops); heavier configurations remain within the SDK 1.8.0 per-pixel fuel allowance.

## License

MIT — plugin metadata, shader source and documentation authored by theMikudev for NinoCut MainFX.
