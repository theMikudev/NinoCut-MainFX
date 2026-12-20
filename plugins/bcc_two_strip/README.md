# BCC+ Two Strip

NinoCut MainFX effect `com.themikudev.mainfx.bcc_two_strip` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Two Strip** (category BCC Film Style), implemented only from public documentation and repository research notes. No Boris FX code, binaries, LUTs or presets were used.

## Behavior

Two Strip emulates the early Technicolor two-strip process, in which two black-and-white records are photographed through red and green filters. The WASM implementation uses **4 passes**:

1. **Isolation matte pass (`two_matte`)** — unpremultiplies the source to straight RGB, derives two strip records plus a synthesized blue record and multiplies each by its exposure gain `gain = 2^((intensity - 50)/50 * 0.85)` (50 = 1.0, 100 = 1.80, 0 = 0.55):
   - `R_iso = clamp((R - 0.14 * max(G, B)) / 0.86, 0, 1)` (red strip)
   - `G_iso = clamp((G - 0.14 * max(R, B)) / 0.86, 0, 1)` (green strip)
   - `B_iso = clamp(0.32 * R_iso + 0.28 * G_iso + 0.40 * B_source, 0, 1)` (synthesized blue record)
   - The 14% isolation term and /0.86 renormalization keep white at 1.0 and gray neutral. The synthesized blue reproduces the limited two-strip gamut: white stays white (0.32 + 0.28 + 0.40 = 1.0), reds pick up a warm blue floor (0.32), greens a slight cyan floor (0.28), yellow becomes creamy (0.60), and pure blue drops to dark slate blue (0.40). The pass stores `clamp(iso * gain, 0, 1)` in R/G/B.
2. **`two_blur_h` and `two_blur_v`** — per-channel 3-tap separable Gaussian (weights 0.25, 0.50, 0.25) of the strip mattes. Each channel uses its own offset `0.5 + smooth * 0.12` px from Red/Green/Blue Smooth (0.5..12.5 px reach), so smoothing can differ per strip. The horizontal pass samples the matte pass, the vertical pass samples the horizontal pass, both with bilinear filtering.
3. **Final shader** — for each channel, `matte = mix(raw_matte, blurred_matte, smooth/100)`, then dye-transfer tone shaping `strip = mix(matte, smoothstep(0, 1, matte), 0.50)` (increases separation and contrast). The strips are recombined directly as RGB and passed through the Color Correct chain:

Shared Color Correct chain used by both plugins:
- **Hue / Saturation**: RGB -> YIQ (Y = 0.299R + 0.587G + 0.114B, I = 0.596R - 0.274G - 0.322B, Q = 0.211R - 0.523G + 0.312B), rotate (I,Q) by the hue angle, scale by (1 + saturation/100), convert back with R = Y + 0.956I + 0.621Q, G = Y - 0.272I - 0.647Q, B = Y - 1.106I + 1.703Q.
- **Brightness** adds (brightness/100) * 0.35; **Contrast** multiplies around 0.5 by 1 + c (c >= 0) or 1 / (1 - 0.8c) (c < 0); **Gamma** raises RGB to 2^(-1.5 * gamma/100) so positive lightens midtones and negative darkens them.
- **Temperature**: positive cools (R *= 1 - 0.18t, G *= 1 - 0.04t, B *= 1 + 0.18t), negative warms.
- **Cyan/Magenta**: adds +0.12m to R and B and -0.12m to G (m = cyan_magenta/100). **Red / Green / Blue** add (value/100) * 0.25 to their channel.
- **Opacity / Mix with Original**: graded strips first blend with the straight source by Opacity/100, then with the source by Mix/100; Opacity 0 or Mix 100 is a neutral early-out in Output view (source returned unchanged). Diagnostic Red/Green/Blue Views bypass Opacity/Mix and display the post-Color-Correct strip channel as grayscale.

4. **Output** — clamp RGB, premultiply by the original source alpha and quantize to RGBA8. Alpha is preserved; dimensions are unchanged.

### Clean-room palette notes

- Red and green stay strong; blues are deliberately limited to a blend of the red/green strip records and 40% of the source blue. This reproduces the documented early two-strip limitation (weak/absent blue record) while keeping white neutral and providing the documented Blue Intensity / Blue Smooth controls on the synthesized blue matte. The 14% cross-subtraction, 0.32/0.28/0.40 synthesis and 0.50 S-curve blend are clean-room approximations.

## Parameters

| Name | Label | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- | --- |
| view | View | enum | Output | Output, Red, Green, Blue | Effect controls |
| opacity | Opacity | float | 100 | 0..100 | Effect controls |
| red_intensity | Red Intensity | float | 55 | 0..100 | Strips Group |
| red_smooth | Red Smooth | float | 10 | 0..100 | Strips Group |
| green_intensity | Green Intensity | float | 55 | 0..100 | Strips Group |
| green_smooth | Green Smooth | float | 10 | 0..100 | Strips Group |
| blue_intensity | Blue Intensity | float | 55 | 0..100 | Strips Group |
| blue_smooth | Blue Smooth | float | 10 | 0..100 | Strips Group |
| hue | Hue | float | 0 | -180..180 | Color Correct Group |
| saturation | Saturation | float | 0 | -100..100 | Color Correct Group |
| brightness | Brightness | float | 0 | -100..100 | Color Correct Group |
| contrast | Contrast | float | 0 | -100..100 | Color Correct Group |
| gamma | Gamma | float | 0 | -100..100 | Color Correct Group |
| temperature | Temperature | float | 0 | -100..100 | Color Correct Group |
| cyan_magenta | Cyan/Magenta | float | 0 | -100..100 | Color Correct Group |
| red | Red | float | 0 | -100..100 | Color Correct Group |
| green | Green | float | 0 | -100..100 | Color Correct Group |
| blue | Blue | float | 0 | -100..100 | Color Correct Group |
| mix_with_original | Mix with Original | float | 0 | 0..100 | Color Correct Group |
| gpu_rendering | GPU Rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Color Correct Group |

## Presets

| Preset | Description |
| --- | --- |
| two_strip_classic | Balanced two-strip palette: reds and greens rich, blues muted slate, warm skin tones. |
| golden_age | Warm early-cinema look with amber temperature, magenta bias and softened blue. |
| crimson_velvet | Red-dominant two-strip grade with boosted red strip, magenta bias and strong saturation. |
| olive_grove | Green-forward two-strip look with a subtle olive/cyan cast. |
| faded_tapestry | Faded, bright and low-contrast two-strip finish with smoothed mattes. |
| cool_twilight | Cooler blue-gray two-strip variant with boosted blue and harder contrast. |

## Fidelity notes

- The official documentation lists **20 controls in 3 groups** (Effect controls: View, Opacity; Strips Group: Red/Green/Blue Intensity and Red/Green/Blue Smooth; Color Correct Group: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue, Mix with Original, GPU Rendering). All 20 are exposed with the documented labels and groups.
- The official docs do not publish numeric defaults, ranges or formulas; all defaults, ranges and math above are clean-room approximations.
- Red/Green/Blue Smooth is implemented as a true 3-tap separable spatial blur of each channel's isolation matte (not a full host-quality wide blur); max reach is 12.5 px.
- Red/Green/Blue Views return the post-Color-Correct graded strip channel as grayscale and bypass Opacity, Mix with Original and Mix blending.
- `gpu_rendering` is a parity-only no-op (Default, 16 Bit Float, 32 Bit Float and Disabled all use the same deterministic RGBA8 path). Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor and Continuum host controls are not implemented.

## Output and performance notes

- Output: `rgba8`, source dimensions (`same`), premultiplied RGBA with source alpha preserved; no extra inputs.
- Passes: 3 intermediate `rgba32f` passes (`matte`, `blur_h`, `blur_v`) + final shader = 4 of the maximum 8 passes. Each pass uses 3 bilinear taps per channel (9 taps per blur pass).
- Early-outs: Output view with Opacity 0 or Mix 100 returns the source directly in the final shader (the three matte/blur passes still run because passes execute for every frame).
- Deterministic per frame; no state, buffers, inputs, external textures or LUTs.
