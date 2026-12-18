# Zebrafy

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_zebrafy` — a clean-room, single-shader remake of the documented Boris FX Sapphire 2027 (Other Stylize) effect **Zebrafy** (`S_Zebrafy`, catalog `fx-sapphire-zebrafy`), implemented only from public documentation summaries and parameter descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

Modulates the brightness of the source clip with a sinusoid derived from source luminance to give a black-and-white solarized (zebra-band) look. Dark, mid and bright areas of the source map to successive black/white bands following luminance contours; Frequency sets how many cycles fit in the 0..1 luminance range and Phase Start/Speed shift or animate the bands. Brightness, Color and Offset trim the band result; Scale By Source/Amp dims bands by source brightness; Mix With Source blends the untouched original back in. An optional Mask matte limits the effect to white mask areas.

### Research basis and clean-room choices

The public Sapphire documentation gives the effect summary, the parameter names, defaults, ranges and descriptions, and notes that Zebrafy copies alpha unchanged from the first input. It does not publish the internal formulas. The following clean-room math was chosen and is exact for this plugin:

1. **Working color** — Normal mode unpremultiplies the premultiplied NinoCut input (`working = RGB / alpha`, 0 when alpha is 0). All Opaque and As Premult treat stored RGB as the working color directly.
2. **Source Blur** — 4-tap bilinear box blur on premultiplied RGBA at offsets `(±r, ±r)` with weight 0.25 each, where `r = source_blur` pixels; skipped (identity) when `source_blur <= 0.0001`. Working luminance is measured on the blurred result (re-unpremultiplied in Normal mode, channels clamped 0..1).
3. **Source brightness** — Rec.709 luma of the working color: `L = 0.2126 R + 0.7152 G + 0.0722 B` (clamped 0..1).
4. **Sinusoid** — phase in cycles: `phase = frequency * L + phase_start + phase_speed * time`, where `time` is the frame time in seconds; `s = 0.5 + 0.5 * sin(2*pi * phase)`, a 0..1 solarized sine (at Frequency 4 one full luminance sweep gives 4 black→white→black cycles).
5. **Scale By Source** — `factor = mix(1, clamp(L * scale_by_src_amp, 0, 1), scale_by_source)`. At Scale By Source 1 and amp 1 the output is scaled by source brightness; raising Scale By Src Amp above 1 lets mid-grays (e.g. L = 0.5 with amp 2) retain full brightness.
6. **Trim** — `resultRGB = s * factor * brightness * Color + offset` (Color is a per-channel RGB multiplier; Offset is a flat gray add).
7. **Mix With Source** — `outRGB = mix(resultRGB, sourceWorkingRGB, mix_with_source)`; 0 = full effect, 1 = original source.
8. **Mask** (only when `use_mask` is true) — mask value `m` is sampled from the optional `mask` input, optionally 4-tap blurred by `blur_mask` pixels with the same box kernel as Source Blur, taken as Rec.709 luma of the mask RGB (Mask Use = Luma) or mask alpha (Alpha), clamped 0..1, inverted if Invert Mask is on; then `outRGB = mix(sourceWorkingRGB, outRGB, m)` so white mask areas show the result and black areas the original source. With no mask input supplied the input reads black, so keep `use_mask` off (the default) when no mask is connected.
9. **Order** — working color → Source Blur → luminance → sinusoid → Scale By Source → Brightness/Color/Offset → Mix With Source → Mask → clamp 0..1 → output alpha/premultiply.

### Worked examples (Normal mode, opaque input, defaults except as noted)

- Source luminance L = 0.25, defaults (Frequency 4, Phase Start 0): `phase = 1`, `s = 0.5 + 0.5*sin(2*pi) = 0.5` → gray 0.5.
- Source luminance L = 0.125: `phase = 0.5`, `s = 0.5 + 0.5*sin(pi) = 0.5`; L = 0.0625 → `phase = 0.25`, `s = 1.0` (white band); L = 0.1875 → `phase = 0.75`, `s = 0.0` (black band).
- Scale By Source = 1, Scale By Src Amp = 1, L = 0.4: factor 0.4, so a white band (`s = 1`) becomes 0.4 instead of 1.0.
- Scale By Source = 1, Scale By Src Amp = 2, L = 0.5: factor `clamp(1.0) = 1.0`, mid-gray retains full band brightness.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| source_blur | float | 0.088 | 0..100 (px) | Smooths the source before its luminance drives the sinusoid (clean-room 4-tap bilinear box at offsets (+-r, +-r); 0 disables). Documented default 0.088, range 0 or greater. |
| frequency | float | 4 | 0.01..64 (cycles) | Stripe frequency in sinusoid cycles per unit source luminance. Each +1 adds one more black-to-white-to-black cycle over the 0..1 luminance range; 0.01 or greater (slider cap 64). Default 4. |
| phase_start | float | 0 | -1000..1000 (cycles) | Phase shift of the stripe pattern in cycles (1.0 = one full 2*pi period, identical result). Default 0; clean-room bounds -1000..1000. |
| phase_speed | float | 0 | -1000..1000 (cycles/s) | Automatic phase animation in cycles per second (phase += phase_speed * time). 0 keeps stripes static. Default 0; clean-room bounds -1000..1000. |
| brightness | float | 1 | 0..100 (x) | Scales the brightness of the sinusoidal result before Offset. Default 1; range 0 or greater (slider cap 100). |
| color | color | "#ffffff" | color | Scales the color of the result channel-wise (e.g. yellow #ffff00 sets blue to 0). Default rgb [1 1 1] = white. |
| offset | float | 0 | -8..2 (gray) | Adds this gray value to the result (subtracts if negative): 0 no effect, 0.5 middle gray, 1 white. Default 0, range -8..2. |
| scale_by_source | float | 0 | 0..1 (x) | Blends in scaling of the output by the source brightness: 0 = no source scaling, 1 = output multiplied by clamp(source_luma * scale_by_src_amp, 0..1). Default 0, range 0..1. |
| scale_by_src_amp | float | 1 | 0..16 (x) | Amplifies source luminance inside Scale By Source so mid-grays can retain full brightness (at 2.0 a 0.5 gray reaches full scale). No effect unless scale_by_source > 0. Default 1; range 0 or greater (slider cap 16). |
| mix_with_source | float | 0 | 0..1 (x) | Interpolates between the effect result (0) and the original source (1). Default 0, range 0..1. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling. Normal: unpremultiply premultiplied input to straight RGB, process, re-premultiply; alpha copied unchanged. All Opaque: ignore input alpha, treat stored RGB as opaque, output alpha 1. As Premult: process stored premultiplied RGB directly, output stays premultiplied; alpha copied unchanged. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input becomes monochrome: Luma = Rec.709 luminance of its RGB channels (0.2126 R + 0.7152 G + 0.0722 B); Alpha = its alpha channel only. Default Luma. |
| blur_mask | float | 0.05 | 0..100 (px) | Softens the sampled mask before use with the same 4-tap bilinear box kernel as Source Blur. No effect unless use_mask is enabled (and a mask input is supplied). Default 0.05, range 0 or greater (slider cap 100). |
| invert_mask | bool | false | bool | Inverts the monochrome mask so the effect applies to black mask areas instead of white. No effect unless use_mask is enabled. |
| use_mask | bool | false | bool | Clean-room gate: when true, the optional mask input is sampled and blends result (white mask) over the original source (black mask). Default false because the NinoCut DSL cannot detect an absent optional input; leave false when no mask is supplied. |

All parameter names, defaults and ranges for the effect controls (Source Blur 0.088, Frequency 4, Phase Start 0, Phase Speed 0, Brightness 1, Color [1 1 1], Offset 0 range -8..2, Scale By Source 0, Scale By Src Amp 1, Mix With Source 0, Opacity Normal, Mask Use Luma, Blur Mask 0.05, Invert Mask off) follow the public Sapphire 2027 documentation. Clean-room practical slider caps where the docs only say "any" or "0 or greater": source_blur/blur_mask 100 px, frequency 64, phase_start/phase_speed ±1000 cycles, brightness 100, scale_by_src_amp 16. `use_mask` is an added NinoCut-only gate because the v3 DSL cannot detect an absent optional input; it does not exist in Sapphire. `Phase Start` and `Phase Speed` are interpreted in cycles (1.0 = full 2*pi period; speed in cycles per second), consistent with other Sapphire phase parameters.

### Not implemented (host-level Sapphire/AE features)

Load Preset, Save Preset and the Mocha group (Mocha Project, Blur Mocha, Mocha Opacity, Invert Mocha, Resize Mocha, Resize Rel X/Y, Shift Mocha, Dilate Mocha, Dilation Quality, Bypass Mocha, Show Mocha Only, Combine Masks) are After Effects host/preset-browser/Mocha tracking controls not available inside NinoCut WASM plugins. Use the optional `mask` input with `use_mask` (plus blur/invert/mask_use) as the NinoCut mask path. Motion blur is not applied. Presets shipped here are clean-room NinoCut presets, not Boris FX presets.

## Inputs

- `source` (implicit): RGBA8 premultiplied frame.
- `mask` (optional, role `matte`): RGBA8 image used only when `use_mask` is true. White areas receive the effect result, black areas the original source. Sample with `--effect-input mask=mask.png`.

## Alpha and Opacity

- **Normal (default):** unpremultiply input RGB by alpha, process straight color, clamp to 0..1, re-premultiply by the source alpha. Alpha is copied unchanged from the source (per Sapphire's documented alpha handling for Zebrafy).
- **All Opaque:** ignore input alpha, use stored RGB as fully opaque color, output RGB clamped and alpha = 1.
- **As Premult:** treat stored RGB as already premultiplied, process it directly without unpremultiplying or re-premultiplying, clamp, and copy source alpha unchanged.
- Transparent pixels in Normal mode output transparent black. In All Opaque mode output alpha is always 1.

## Performance and limits

Single shader pass, no loops, no buffers. Per pixel: 16 bilinear channel samples for Source Blur (skipped when source_blur <= 0.0001) and 12 extra channel samples only when `use_mask` samples Luma (4 for Alpha); mask sampling is skipped entirely when `use_mask` is false. This stays well within the 200M fuel/frame budget at any supported resolution, including 64x64. Output is RGBA8, same dimensions. Deterministic; temporal behavior only via `phase_speed * time` (0 at frame 0).

## Presets

- `classic_zebra` — documented defaults (Frequency 4, white, no scaling/mixing).
- `fine_solarize` — Frequency 12, Phase Start 0.25, Scale By Source 0.35, Scale By Src Amp 1.6.
- `bold_bands` — Source Blur 0.6, Frequency 2, Phase Start 0.1, Brightness 1.15, Scale By Source 0.6, Amp 1.3.
- `cyan_zebra` — Frequency 6, Phase Start 0.125, Color #66ccff, Offset 0.04.
- `magenta_flow` — Frequency 5, Phase Speed 0.75 cycles/s, Color #ff66cc, Scale By Source 0.5, Amp 1.4, Mix With Source 0.1.
- `amber_solarize` — Frequency 3.5, Color #ffb347, Offset 0.06, Scale By Source 0.8, Amp 1.8, Mix With Source 0.15.
- `soft_overlay` — Source Blur 2, Frequency 8, Brightness 0.85, Scale By Source 0.25, Mix With Source 0.45.
- `masked_zebra` — Use Mask Input on, Mask Use Luma, Blur Mask 2, Frequency 4, Phase Start 0.3, Scale By Source 0.5, Amp 1.5; supply `--effect-input mask=<mask.png>` (without a mask it renders the unchanged source).

## Approximations

Because the formulas are clean-room choices from public documentation, output is not pixel-identical to Boris FX Sapphire: stripe phase/orientation (here: luminance-driven, not spatial), phase units, blur kernels, masking gate and practical bounds are defined by this document. Preset names and colors are clean-room.

## Build

`Build.exe --dir plugins\sapphire_zebrafy --check --json` then `Build.exe --dir plugins\sapphire_zebrafy --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
