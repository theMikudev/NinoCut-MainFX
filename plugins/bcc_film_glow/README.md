# BCC+ Film Glow

NinoCut MainFX effect `com.themikudev.mainfx.bcc_film_glow` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Film Glow** (BCC Film Style), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Film Glow creates a soft photographic glow by thresholding bright parts of the image, desaturating them, blurring them horizontally and vertically with independent radii, and applying the resulting glow back over the source through a selectable apply mode. It includes Glow From Alpha, Boost Alpha, Glow Under Alpha, RGB Independent Glows, Edge Mode, diagnostic views and Mix with Original.

### Clean-room implementation

Three 5-tap separable passes run before the compositing shader: **(1) `fg_prep`** unpremultiplies the source, converts to Rec.709 luma, and computes a threshold factor `clamp((luma - thr_c) / (1 - thr_c), 0, 1)` per channel where `thr_c = glow_threshold + threshold_color_c`; alpha modes may add or replace the factor; emission is `mix(channel * f, luma * f, desaturation) * alpha`. **(2) `fg_h`** and **(3) `fg_v`** are 5-tap Gaussian blurs (weights `exp(-0.5 k^2)`, k = -2..2, spacing = radius/2; Radius X/Y fall back to Glow Radius when set to 0). Edge Mode selects clamped repeat, zero-outside transparent taps, mirrored reflect, or wrapped sampling for the horizontal/vertical taps. **Final shader:** the blurred emission is multiplied by Glow Intensity and Glow Color (and optional per-channel RGB scales), then composited with the source using Glow Apply Mode (Screen / Add / Lighten / Overlay / Soft Light / Multiply / Normal). Glow Boost Alpha extends output alpha into transparent regions proportionally to glow coverage; Glow Under Alpha mixes toward a behind-the-source composite that only shows through transparency. Mix with Original blends the premultiplied result back to the source.

### Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| allow_resizing | bool | false | bool | Documented Adobe After Effects host-only auto-resize option. NinoCut always renders source-sized output, so this control is accepted for parity and ignored. |
| view | enum | "Output" | Output, Glow, Threshold | Output = full result over the source; Glow = raw glow layer over black; Threshold = intermediate thresholded emission map. |
| glow_intensity | float | 100 | 0..400 (percent) | Strength of the blurred glow layer (0 = no glow; 100 = single-strength emission). |
| glow_color | color | "#ffffff" | color | Tint applied to the glow layer; white leaves the source emission colors unchanged. |
| glow_radius | float | 24 | 0..250 (pixels) | Uniform glow spread radius. Used for an axis whose Radius X/Y control is 0. |
| glow_radius_x | float | 24 | 0..250 (pixels) | Horizontal glow spread radius (tap spacing = radius/2). Set 0 to fall back to Glow Radius. |
| glow_radius_y | float | 24 | 0..250 (pixels) | Vertical glow spread radius (tap spacing = radius/2). Set 0 to fall back to Glow Radius. |
| glow_desaturation | float | 0 | 0..100 (percent) | Desaturates the glow emission before blurring: 0 = source chroma, 100 = Rec.709 luma only. |
| glow_threshold | float | 35 | 0..100 (percent) | Source luminance threshold for glow emission: 0 glows every pixel, 100 glows nothing. |
| glow_from_alpha | enum | "Off" | Off, Color and Alpha, Alpha Only | Clean-room mode set: Off = color threshold only; Color and Alpha = alpha is screened into the emission factor; Alpha Only = glow emission follows the alpha channel. |
| glow_boost_alpha | float | 0 | 0..100 (percent) | Extends output alpha into transparent regions in proportion to glow coverage. |
| glow_under_alpha | float | 0 | 0..100 (percent) | 0 = glow over the source; 100 = glow composited behind opaque regions so it only shows through transparent areas. |
| edge_mode | enum | "Repeat" | Repeat, Transparent, Reflect, Wrap | How blur taps outside the frame are treated: Repeat clamps to edge pixels, Transparent treats outside as zero (frame edge fades), Reflect mirrors, Wrap tiles. |
| rgb_independent_glows | bool | false | bool | Enables per-channel glow scales (Red/Green/Blue Scale). |
| red_scale | float | 100 | 0..200 (percent) | Red glow channel scale when RGB Independent Glows is enabled. |
| green_scale | float | 100 | 0..200 (percent) | Green glow channel scale when RGB Independent Glows is enabled. |
| blue_scale | float | 100 | 0..200 (percent) | Blue glow channel scale when RGB Independent Glows is enabled. |
| red_scale_x | float | 100 | 0..200 (percent) | Additional horizontal red glow scale when RGB Independent Glows is enabled. |
| red_scale_y | float | 100 | 0..200 (percent) | Additional vertical red glow scale when RGB Independent Glows is enabled. |
| green_scale_x | float | 100 | 0..200 (percent) | Additional horizontal green glow scale when RGB Independent Glows is enabled. |
| green_scale_y | float | 100 | 0..200 (percent) | Additional vertical green glow scale when RGB Independent Glows is enabled. |
| blue_scale_x | float | 100 | 0..200 (percent) | Additional horizontal blue glow scale when RGB Independent Glows is enabled. |
| blue_scale_y | float | 100 | 0..200 (percent) | Additional vertical blue glow scale when RGB Independent Glows is enabled. |
| threshold_color | color | "#000000" | color | RGB values added to Glow Threshold per channel, producing a color-selective threshold. |
| glow_apply_mode | enum | "Screen" | Screen, Add, Lighten, Overlay, Soft Light, Multiply, Normal | How the glow layer is composited over the source. Default Screen. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result with the original source: 0 = full effect, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC rendering preference (Default = 16-bit half-float GPU, 16 Bit Float, 32 Bit Float, Disabled = CPU). NinoCut WASM renders one deterministic RGBA8 path for every option. |

### Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| classic_film_glow | Balanced white screen glow around highlights, the Continuum-style default look. | view=Output, glow_intensity=100, glow_color=#ffffff, glow_radius=24, glow_radius_x=24, glow_radius_y=24, glow_desaturation=15, glow_threshold=35, glow_from_alpha=Off, glow_boost_alpha=0, glow_under_alpha=0, edge_mode=Repeat, rgb_independent_glows=false, threshold_color=#000000, glow_apply_mode=Screen, mix_with_original=0 |
| dreamy_diffusion | Wide, soft, low-threshold diffusion for romantic close-ups. | glow_intensity=135, glow_color=#fff4e8, glow_radius=46, glow_radius_x=46, glow_radius_y=46, glow_desaturation=35, glow_threshold=18, glow_apply_mode=Screen, mix_with_original=0 |
| warm_halation | Tight warm orange glow on bright highlights with additive punch. | glow_intensity=150, glow_color=#ff9a5c, glow_radius=18, glow_radius_x=18, glow_radius_y=18, glow_desaturation=20, glow_threshold=55, glow_apply_mode=Add, mix_with_original=0 |
| cool_night_glow | Cold blue stretched horizontal bloom for night exteriors. | glow_intensity=120, glow_color=#8fc4ff, glow_radius_x=70, glow_radius_y=22, glow_radius=24, glow_desaturation=25, glow_threshold=40, glow_apply_mode=Screen, mix_with_original=0 |
| rgb_streak_glow | Independent RGB scales for tinted anamorphic-style color fringing in the glow. | glow_intensity=140, glow_color=#ffffff, glow_radius_x=60, glow_radius_y=20, glow_radius=24, glow_desaturation=0, glow_threshold=30, rgb_independent_glows=true, red_scale=130, green_scale=100, blue_scale=70, glow_apply_mode=Screen |
| soft_subtle | Gentle low-intensity film glow mixed slightly back toward the source. | glow_intensity=60, glow_color=#ffffff, glow_radius=14, glow_radius_x=14, glow_radius_y=14, glow_desaturation=60, glow_threshold=50, glow_apply_mode=Soft Light, mix_with_original=20 |

### Clean-room approximations and omissions

- Defaults, ranges and exact keyframe behavior are not stated in the public Continuum documentation, so all defaults and slider ranges are clean-room choices.
- "Glow From Alpha" modes are a clean-room enumeration (Off, Color and Alpha, Alpha Only) because the official page did not list the option names; Boost Alpha and Under Alpha are closed-form alpha-coverage approximations.
- Glow Matte and Glow Matte Type (alternate matte clip) are not implemented — there is no second image input in this single-input remake.
- Allow Resizing is an Adobe After Effects host option accepted for parity only.
- GPU Rendering is accepted for parity; every option runs the same deterministic RGBA8 WASM path.
- The blur is a 5-tap separable Gaussian approximation, not Continuum's internal optical diffusion kernel.

### Fuel and performance

Per pixel: one prep pass, one 5-tap horizontal pass and one 5-tap vertical pass (3 channels each), plus one compositing evaluation. Glow view skips the composite branch; `glow_intensity = 0` or `mix_with_original = 100` early-outs to identity in the final shader. No loops beyond the fixed 5-tap kernels and no extra inputs; designed to stay far inside the SDK 1.8.0 default fuel budget (200M base + 1024 per source pixel).

## License

MIT — plugin metadata, shader source and documentation authored by theMikudev for NinoCut MainFX.
