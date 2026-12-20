# FilmDamage

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_filmdamage` (catalog `fx-sapphire-filmdamage`, vendor Boris FX Sapphire 2027, category Film Effects & Grain, plug-in id S_FilmDamage). Built only from the public Boris FX documentation summary and documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

FilmDamage simulates damaged film with dust, hairs, stains, scratches, defocus, flicker, grain, gate shake, vignette and interframe bars.

### Pipeline order (clean-room)

1. **Source sampling (bounded 5 taps)**: every pixel samples the source with a fixed 5-tap bilinear cross — centre weight 0.4, horizontal ±Defocus sigma weight 0.15 each, vertical ±hypot(sigma, |shift| * Shake Motion Blur * 0.5) weight 0.15 each — shifted vertically by the gate shake offset. When shake and defocus are both 0 the five taps coincide and reproduce the source exactly.
2. **Opacity**: `opacity` = All Opaque (stored RGB treated as opaque, output alpha 1), Normal (unpremultiply by alpha, re-premultiply at the end) or As Premult (stored RGB used directly, re-premultiplied by source alpha).
3. **Colour Correct**: Saturation around Rec.709 luma -> multiply Scale Lights and Tint Lights -> add `(Offset Darks + Tint Darks) * (1 - luma)`.
4. **Flicker**: factor `clamp(1 + Flicker * (RandAmp * rand + 0.25 * WaveAmp * sin(2π * time * WaveFreq)), 0, 8)`, where `rand = 2*hash1(floor(time*RandFreq)*1.71 + seedKey + 21.3) - 1`. Multiplies RGB.
5. **Dust**: 3x3 bounded cell search around the pixel on a grid of `clamp(round(24 / Dust Size), 2, 128)` cells across the smaller frame dimension. Each cell holds at most one dust speck per sub-layer (print and negative); speck existence probability per cell = `Dust Density * frameVary * weight / cellCount` (Poisson approximation). Speck centre is jittered inside the cell, radius = `cellSize * 0.16 * sizeVariation` (min 0.35 px), alpha falls off with `1 - smoothstep(0.45 r, r, dist)`, opacity and colour mix (Color1..Color2, brightness/colour variation) are per-speck hashes. Sub-layers are alpha-composited.
6. **Stains**: same 3x3 scheme on a coarser grid (`clamp(round(5 / Stain Size), 1, 48)` cells across the smaller dimension), soft blobs of radius `cellSize * 0.42` with falloff starting at 0.2 r. All stain density/size/opacity/brightness/colour variation controls apply; print and negative sub-layers.
7. **Hairs**: up to 4 persistent slots (`floor(frame / Hair Persistence)` bucket). Slot s is active with weight `clamp(Hairs - s, 0, 1)`. Each hair is a vertical curved stroke starting at a random x and y, length `height*(0.18 + 0.35*rnd)`, arc `0.28*minDim*sin(π t)` plus wiggle `0.06*minDim*WiggleAmp*sin(2π t * WiggleFreq + time*2.5 + phase)`, Gaussian cross-section of thickness `max(0.55, minDim*0.0016*Hair Size*sizeVariation)` px and `smoothstep` end fades. Composited in Hair Color with Hair Opacity.
8. **Scratches**: 6 lanes (0..2 black, 3..5 white). Per-lane presence probability = `clamp(Scratches * Black/White Scratches / 3, 0, 1)`; a lane re-rolls its position every Black/White Scratch Length frames. Horizontal position = area centre ± area width/2, plus weave `Weave Amount * width/2 * sin(3.1*y/height + frame*WeaveFreq*2π + phase)` and roughness `(2*hash-1) * Roughness * width * 1.2`. Width in px = `max(0.55, Scratch Width * max(height/480, 1) * 0.8 * widthVariation)`. Alpha = Opacity * edge falloff * taper * gap gate (gap probability = Gaps * 0.5 per roughness segment, `Gaps Freq * 0.25` segments per frame height). Black lanes draw black, white lanes draw white.
9. **Vignette**: `1 - Darkness * smoothstep(Radius - EdgeSoftness, Radius + EdgeSoftness, hypot(2x/W - 1, (2y/H - 1) * RelHeight))`.
10. **Interframe border**: unexposed black bars of thickness `0.5 * Interframe Border Height * height` at the top and bottom, faded in proportion to `gate * clamp(Shake Amplitude, 0, 1)` (no bars when Shake Amplitude is 0).
11. **Grain**: per-channel hash value noise at cell size `max(0.5, Grain Size * (1 + Grain Blur * relativeBlur * 40))` px. Grain Mono uses the red cell size/pattern for all channels. Tonal weight per channel c = `Darks*(1-c) + (1 - |2c - 1|) + Brights*c`; delta = `Grain Amp * Grain Amp Channel * weight * noiseSigned * 0.1`. Grain Hold: Field = `floor(frame*2)`, Frame = `floor(frame)`, 3:2 Pulldown at p = two held patterns per 5-frame cycle shifted by p.
12. **Mask blend**: optional `mask` input, active only when `use_mask` is on and the input is supplied (Luma = Rec.709 of straight mask RGB, Alpha = mask alpha, fixed normalized 5-tap separable Gaussian Blur Mask, Invert Mask). Output = `mix(Source, Damaged, matte)`, then premultiplied by the output alpha.

### Gate shake and time-varying effects (clean-room)

- Shake gate = 1 when Shake Always = 1, 0 when 0, otherwise per-slice `step(hash + 0.0001, Shake Always)` (slice = `floor(time * Shake Frequency)`). Shift in px = `clamp(Shake Amplitude * 0.02 * height * gate * (Jumpiness*bigHop + Random*smallRand), ±0.45*height)`.
- Defocus sigma = `clamp(Defocus * (RandAmp * hash1(floor(time*RandFreq)*1.93 + seedKey + 31.7) + WaveAmp * (0.5 + 0.5*sin(2π*time*WaveFreq))), 0, 64)` px.
- Flicker random slices use `floor(time * Flicker Rand Freq)`.

### Neutral early-outs

- Grain, dust, stains, hairs, scratches, vignette, flicker (factor 1), shake (shift 0), defocus (sigma 0) and border (no shake) each skip their work when their controlling value is 0 or unavailable (e.g. negative layer skipped when weight is 0; hairs skipped when Hairs or Hair Opacity is 0; scratch lanes skipped when probability is 0).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| grain_size | float | 1 | 0.001..16 px | Scales the size of the grain in pixels; cell size = max(0.5, Grain Size * (1 + Grain Blur * relative blur * 40)) px. Default 1. |
| grain_amp | float | 0.1 | 0..2 | Scales the amplitude of the film grain added to the result; 0 disables all grain (skipped entirely). Default 0.1, range 0..2. |
| grain_amp_red | float | 0.9 | 0..8 | Scales the red grain amplitude. Default 0.9, range 0 or greater (clean-room caps at 8). |
| grain_amp_green | float | 1 | 0..8 | Scales the green grain amplitude. Default 1. |
| grain_amp_blue | float | 1.6 | 0..8 | Scales the blue grain amplitude (amplifies both blue and yellow speckles since grain is added and subtracted). Default 1.6. |
| grain_amp_darks | float | 0.2 | 0..2 | Relative grain amount in the darkest regions, per channel. Default 0.2, range 0..2. |
| grain_amp_brights | float | 0 | 0..2 | Relative grain amount in the brightest regions, per channel. Default 0, range 0..2. Midtone weight is fixed at 1.0 (triangular kernel peaking at 0.5). |
| grain_blur | float | 0 | 0..8 | Smooths the grain; increase for coarser grain. Default 0, range 0 or greater (clean-room caps at 8). Each pipeline multiplies its grain cell size by (1 + Grain Blur * relative blur * 40). |
| grain_blur_red | float | 1 | 0..8 | Relative blur amount for the red grain. Default 1. |
| grain_blur_green | float | 0.9 | 0..8 | Relative blur amount for the green grain. Default 0.9. |
| grain_blur_blue | float | 1.2 | 0..8 | Relative blur amount for the blue grain. Default 1.2. |
| grain_mono | bool | false | bool | When on, the same grain pattern is used for red, green and blue (clean-room: all channels use the red grain cell size and pattern; channel amplitudes still apply). Default off. |
| grain_hold | enum | Frame | Field, Frame, 3:2 Pulldown at 0, 3:2 Pulldown at 1, 3:2 Pulldown at 2, 3:2 Pulldown at 3, 3:2 Pulldown at 4 | How often a new grain pattern is generated. Field: new pattern every field (2 per frame); Frame: every frame (default); 3:2 Pulldown at 0..4: two held patterns per 5-frame cycle (frames 0-1 hold A, frames 2-4 hold B, shifted by the pulldown offset). |
| saturation | float | 1 | -8..8 | Scales colour saturation around Rec.709 luma; 0 is monochrome. Default 1, documented range any (clean-room caps at -8..8). |
| scale_lights | float | 1 | 0..8 | Multiplies the result before dark weighting; increase for brighter. Default 1, range 0 or greater (cap 8). |
| offset_darks | float | 0 | -8..8 | Grey offset added weighted by (1 - luma) of the scaled image; negative values increase contrast. Default 0, documented any (cap -8..8). |
| tint_lights | color | [1, 1, 1] | color | Multiplies the result per channel, tinting lighter regions. Default rgb [1, 1, 1]. |
| tint_darks | color | [0, 0, 0] | color | Adds this colour weighted by (1 - luma), tinting darker regions. Default rgb [0, 0, 0]. |
| stain_density | float | 0.2 | 0..1000 | Number of stains per frame (clean-room Poisson cell probability). Default 0.2, range 0 or greater. |
| vary_stain_density | float | 0.2 | 0..1 | Frame-to-frame variation of stain density; per-frame multiplier = 1 + vary*(2*hash-1). Default 0.2. |
| stain_print | float | 1 | 0..1 | Relative density of stains on the print layer. Default 1. |
| stain_negative | float | 0 | 0..1 | Relative density of stains on the negative layer. Default 0. |
| stain_size | float | 1 | 0.02..16 | Scales the width and height of stains. Default 1, range 0 or greater (cap 16). |
| vary_stain_size | float | 0.5 | 0..8 | Amount to vary stain size from one stain to the next. Default 0.5. |
| stain_opacity | float | 0.5 | 0..1 | Scales the opacity of the stains. Default 0.5, range 0..1. |
| vary_stain_opacity | float | 0.5 | 0..8 | Amount to vary opacity from one stain to the next. Default 0.5. |
| vary_stain_brightness | float | 0 | 0..8 | Amount to vary stain brightness from one stain to the next. Default 0. |
| vary_stain_color | float | 0 | 0..8 | Additional random per-channel colour variation per stain; values above 0 can move colours outside Color1..Color2. Default 0. |
| stain_color1 | color | [0, 0, 0] | color | Beginning of the stain colour range. Default rgb [0, 0, 0]. |
| stain_color2 | color | [0.25, 0.125, 0] | color | End of the stain colour range; each stain picks a random mix between Color1 and Color2. Default rgb [0.25, 0.125, 0]. |
| dust_density | float | 30 | 0..10000 | Average number of dust pieces per frame (clean-room Poisson cell probability). Default 30, range 0 or greater. |
| vary_dust_density | float | 0.2 | 0..1 | Frame-to-frame variation of dust density. Default 0.2. |
| dust_on_print | float | 1 | 0..1 | Relative density of dust on the print layer. Default 1. |
| dust_on_negative | float | 0 | 0..1 | Relative density of dust on the negative layer. Default 0. |
| dust_size | float | 1 | 0.02..16 | Scales the width and height of dust pieces. Default 1, range 0 or greater (cap 16). |
| vary_dust_size | float | 0.5 | 0..8 | Amount to vary dust size from one piece to the next. Default 0.5. |
| dust_opacity | float | 0.8 | 0..1 | Scales the opacity of the dust. Default 0.8, range 0..1. |
| vary_dust_opacity | float | 0.5 | 0..8 | Amount to vary dust opacity from one piece to the next. Default 0.5. |
| vary_dust_brightness | float | 0 | 0..8 | Amount to vary dust brightness from one piece to the next. Default 0. |
| vary_dust_color | float | 0 | 0..8 | Additional random per-channel colour variation per dust piece. Default 0. |
| dust_color1 | color | [0, 0, 0] | color | Beginning of the dust colour range. Default rgb [0, 0, 0]. |
| dust_color2 | color | [0, 0, 0] | color | End of the dust colour range. Default rgb [0, 0, 0]. |
| hairs | float | 2 | 0..4 | Number of hairs stuck in the projector gate. Documented default 2, range 0 or greater; clean-room uses up to 4 persistent hair slots (fractional amounts act as per-slot probability; values above 4 clamp to 4). |
| hair_persistence | float | 3 | 0.1..1000 | Frames a hair persists before a new hair appears; default 3, range 0.1 or greater. Hair bucket = floor(frame / Hair Persistence). |
| hair_wiggle_amp | float | 0.1 | 0..8 | Random movement/stretching of each hair. Default 0.1. |
| hair_wiggle_freq | float | 1 | 0..100 | Frequency of the hair wiggle. Default 1. |
| hair_opacity | float | 1 | 0..1 | Scales the opacity of the hairs. Default 1. |
| hair_size | float | 1 | 0.02..16 | Scales the width and height of hairs (thickness = minDim * 0.0016 * size * variation, min 0.55 px). Default 1. |
| vary_hair_size | float | 1 | 0..8 | Amount to vary the size from one hair to the next. Default 1. |
| hair_color | color | [0, 0, 0] | color | Colour of the hairs. Default rgb [0, 0, 0]. |
| scratches | float | 5 | 0..24 | Average number of scratches per frame. Documented integer default 5, range 0 or greater; clean-room uses 6 lanes (3 black, 3 white) with per-lane presence probability clamp(count * relative / 3, 0, 1), so values above 18 saturate. |
| black_scratches | float | 1 | 0..1 | Number of black scratches relative to Scratches. Default 1, range 0..1. |
| white_scratches | float | 0.1 | 0..1 | Number of white scratches relative to Scratches. Default 0.1, range 0..1. |
| black_scratch_length | float | 10 | 1..10000 | Length of the black scratches in frames, on average. Default 10, range 0 or greater (effective min 1). A new scratch is chosen every length frames. |
| white_scratch_length | float | 2 | 1..10000 | Length of the white scratches in frames, on average. Default 2. |
| scratch_width | float | 0.15 | 0..64 | Width of the average scratch in approximate NTSC-sized pixels (scaled by max(height / 480, 1) and floored at 0.55 px). Default 0.15. |
| vary_scratches_width | float | 1 | 0..1 | 0 = all scratches share one width; 1 = each scratch varies. Default 1. |
| scratch_taper | float | 0.1 | 0..0.5 | Pointiness of scratch ends: fraction of frame height faded at top and bottom; 0 = no taper. Default 0.1, range 0..1 (capped at 0.5). |
| scratch_opacity | float | 1 | 0..1 | Maximum opacity of the scratches; 0 fades scratches out entirely. Default 1. |
| scratch_roughness | float | 1 | 0..8 | Roughens the scratch edges. Default 1. |
| scratch_rough_freq | float | 150 | 0.01..10000 | Frequency of the edge roughness. Default 150, range 0.01 or greater. |
| gaps | float | 0.28 | 0..1 | How much the scratch skips along its length (gap probability per roughness segment). Default 0.28, range 0..1. |
| gaps_freq | float | 120 | 0..10000 | How often scratch gaps occur. Default 120. |
| scratch_area_center | float | 0 | -8..8 | Horizontal centre of the scratch area: 0 = middle, -1 = left edge, 1 = right edge. Default 0. |
| scratch_area_width | float | 1 | 0..8 | Width of the area covered by scratches (1 = full frame). Default 1. |
| weave_amount | float | 1 | 0..4 | How far each scratch weaves horizontally in frame widths (0 = straight vertical). Default 1. |
| weave_frequency | float | 0.1 | 0.01..100 | How fast scratches weave in cycles per frame. Default 0.1, range 0.01 or greater. |
| shake_amplitude | float | 0 | 0..20 | Vertical shaking amplitude; shift in pixels = Amplitude * 0.02 * height * gate * (jump + random). Default 0, range 0 or greater (cap 20). |
| shake_frequency | float | 1 | 0..100 | Scales the frequency of shaking (hop/slice rate). Default 1. |
| shake_jumpiness | float | 1 | 0..8 | Amount of large-scale jumpy shaking. Default 1. |
| shake_random | float | 0.1 | 0..4 | Amount of small-scale random shaking (per frame). Default 0.1. |
| shake_always | float | 0.5 | 0..1 | How often shaking occurs: 1 = constantly, 0 = never, intermediate values gate shaking per slice with probability Shake Always. Default 0.5. |
| interframe_border_height | float | 0.1 | 0..1 | Size of the black unexposed interframe bar (0.5 * value * height at top and bottom), faded in proportion to active shaking. Default 0.1. |
| shake_time_offset | float | 0 | -10000..10000 | Offsets the shake pattern in time. Default 0. |
| shake_motion_blur | float | 0.1 | 0..4 | Blurs proportionally to the vertical shake shift; widens the vertical blur radius of the 5-tap source sampling by /shift/ * value * 0.5. Default 0.1. |
| vignette_darkness | float | 0.1 | 0..1 | Corner/edge darkening amount; 0 disables the vignette. Default 0.1, range 0..1. |
| vignette_radius | float | 1 | 0..8 | Distance from the centre where the vignette applies. Default 1. |
| vignette_edge_softness | float | 0.5 | 0.0001..8 | Width of the soft vignette edge. Default 0.5. |
| vignette_rel_height | float | 0.75 | 0.1..8 | Aspect ratio of the vignette ellipse (vertical normalized coordinate multiplier). Default 0.75, range 0.1 or greater. |
| flicker | float | 0.2 | 0..8 | Scales colours over time: factor = clamp(1 + Flicker * (RandAmp*rand + 0.25*WaveAmp*sin), 0, 8). Default 0.2. |
| flicker_rand_amp | float | 1 | 0..8 | Amplitude of random brightness flickering. Default 1. |
| flicker_rand_freq | float | 10 | 0..100 | Frequency of random flicker changes per second. Default 10. |
| flicker_wave_amp | float | 0 | 0..8 | Amplitude of periodic wave flickering. Default 0. |
| flicker_wave_freq | float | 5 | 0..100 | Frequency of the wave flicker in Hz. Default 5. |
| defocus | float | 0 | 0..64 | Maximum blur radius in pixels; sigma = Defocus * (RandAmp*rand + WaveAmp*(0.5+0.5*sin)). 0 disables defocus (taps coincide). Default 0. |
| defocus_rand_amp | float | 1 | 0..8 | Amplitude of randomly changing defocus. Default 1. |
| defocus_rand_freq | float | 10 | 0..100 | Frequency of random defocus changes per second. Default 10. |
| defocus_wave_amp | float | 0 | 0..8 | Amplitude of periodic wave defocus. Default 0. |
| defocus_wave_freq | float | 5 | 0..100 | Frequency of the wave defocus in Hz. Default 5. |
| seed | float | 0.123 | 0..10000 | Initialises the deterministic random generator; same value repeats identically. Default 0.123. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity handling: All Opaque treats stored RGB as opaque and outputs alpha 1; Normal unpremultiplies by alpha and re-premultiplies; As Premult uses stored premultiplied RGB directly and re-premultiplies by source alpha. Default Normal. |
| flip_stamps_vertically | bool | false | bool | Flips all stamp fields (dust, stains, hairs, scratches) vertically. Default off. |
| use_mask | bool | false | bool | NinoCut integration toggle: blend the result with the source through the optional mask input (white = damaged result, black = source). Default off. Active only when the mask input is supplied. |
| mask_use | enum | Luma | Luma, Alpha | How the mask input becomes a monochrome matte: Luma = Rec.709 of straight mask RGB, Alpha = mask alpha. Default Luma. |
| blur_mask | float | 0.05 | 0..100 | Gaussian blur sigma in pixels applied to the matte (fixed normalized 5-tap separable approximation). Default 0.05. |
| invert_mask | bool | false | bool | Invert the matte after blurring. Default off. |

## Inputs

- **mask** (optional, role matte, `--effect-input mask=<png>`): damaged-result/source blend matte, active only when `use_mask` is on.

## Presets

- `documented_defaults`: Documented Sapphire defaults: grain 0.1 (R 0.9, G 1, B 1.6, Darks 0.2, Brights 0, Hold Frame), CC neutral, stains 0.2, dust 30, hairs 2, scratches 5, no shake, vignette 0.1, flicker 0.2, no defocus, opacity Normal.
- `clean_print`: Lightly aged print: sparse dust/stains, no hairs or scratches, low grain and flicker.
- `heavy_damage`: Heavily worn print: dense dust/stains, 3 hairs, 9 scratches, stronger shake, flicker, defocus and vignette.
- `silent_era`: Desaturated silent-film look with coarse grain, frequent flicker, gate shake and a heavy vignette.
- `projector_mishap`: Projector trouble: strong continuous shake with interframe bars, random defocus, flicker and mixed black/white scratches.
- `damaged_negative`: Damage dominated by the negative layer with warm stains and light dust colours.
- `masked_damage`: Full damage blended through a soft mask input (supply --effect-input mask=...).
- `flipped_stamps`: Vertical stamp flip with 3 hairs, 7 scratches and extra dust.
- `field_grain_pulldown`: 3:2 pulldown grain hold at 1 with fine grain and subtle flicker.

## Cost, fuel and limits

- 3 rgba32f mask passes + final shader (4 pass units). Mask passes exit without sampling when no mask is active; with an active mask they cost at most 1 + 5 + 5 scalar taps per pixel.
- Source sampling: fixed 5 bilinear RGBA taps per pixel (20 scalar reads) regardless of shake/defocus, so cost is independent of shake amplitude and defocus radius.
- Bounded stamp loops: dust = 3x3 cells x 2 sub-layers (inactive sub-layer exits on the first hash); stains = 3x3 cells x 2 sub-layers; hairs = 4 slots; scratches = 6 lanes. Worst case roughly 55-70 hash2/hash3 calls per pixel when every stamp group is enabled; defaults exercise dust (print only), stains (print only), hairs (2 slots) and scratches (3 black + 1 white lane probability), so typical cost is lower. Grain adds 12 hash2 calls (3 channels x 4 corners).
- All loops have fixed small bounds independent of Dust Density, Stain Density, Hairs or Scratches (densities are probabilities, not loop counts). Even so, full 1080p frames with every stamp enabled may approach the host fuel budget (200M + 1024 fuel/pixel, 2B cap); reduce Dust Density/Stains/Hairs/Scratches to 0 to skip whole groups. Fuel was not measured by CLI renders in the clean-room authoring pass.
- Clean-room approximations and reductions: Grain Hold 3:2 patterns are a two-hold-per-5-frames definition; no Midtone Pos controls are included (midtone weight is a fixed triangular kernel at 0.5); Hairs is capped at 4 slots; Scratches uses 6 lanes with probability scaling; grain blur widens the value-noise cell instead of smoothing a filtered noise layer; defocus and shake motion blur share one 5-tap cross; interframe bars appear only in proportion to active shake; Opacity All Opaque outputs alpha 1. Mocha/tracking, preset browser and host widgets are not implemented. Output is premultiplied RGBA8 at source dimensions.
