# MisFire

NinoCut MainFX clean-room remake of **Universe - MisFire** (Maxon / Red Giant Universe, category Stylize, catalog fx-rg-universe-misfire, plugin id com.themikudev.mainfx.universe_misfire), itself the GPU re-implementation of the classic Magic Bullet MisFire film-damage plug-in. Output: source-sized premultiplied rgba8.

Written only from public research notes (research/parts/redgiant_u05.md, research/docs/maxon/Stylize_misfire.md); no Red Giant/Magic Bullet code, binaries or presets were used. The notes document 16 module names, a few example values and defaults (All On 100/100, Saturate default on, Saturation 100 neutral, Fading 100, Funk Opacity 15, Splotch Frequency 50, Dust Opacity 100, Dust Frequency 50, Flicker Frequency 50, Flicker Amount 10, Vignette Size 0..100, Displacement non-animating, Luminance Noise Persistence 1/30, Deep Scratches shift 0..7 px and near-green default tint, basic scratches fade to top/bottom, Weave Amplitude 5 px, Post Contrast 50) and presets All On, All Off, Simple Film Damage, Silent Film; all formulas, remaining defaults/ranges and other preset names are explicit clean-room choices.

## Behavior

Pipeline order in one shader (all colour math on straight RGB, output premultiplied):

1. **Gate Weave + Displacement (resample).** Gate Weave: horizontal offset = (sin(2*pi*time*Weave Frequency + phase) + jitter) * Weave Amplitude * Damage, where jitter is a per-frame hash scaled by Weave Noise Frequency/100. Displacement: two smooth value-noise samples at cell size 48/Scale px give offset = (noise - 0.5) * 2 * Displacement Amount * 0.6 * Damage px. Both offsets sum and one nearest source resample is taken (clamped edges).
2. **Fading (colour).** f = Fading/100 * Color. If f >= 0: rgb += (1 - rgb) * (f * 0.25) (100 = +25% toward white, 200 = +50%). If f < 0: rgb = 0.5 + (rgb - 0.5) * (1 - f) (contrast boost, -200 = 3x).
3. **Saturation (colour).** factor = mix(1, Saturation/100, Color); rgb = luma + (rgb - luma) * factor.
4. **Funk (colour, persistent).** n = noise2(x/(W*0.22)+5.3, y/(H*0.22)+9.1, seed) - 0.5 (no frame term). rgb *= (1 + 0.9*n*f, 1 - 0.15*n*f, 1 - 1.1*n*f) with f = Funk Opacity/100 * Color: warm/cool persistent tone blotches.
5. **Color Grain.** frame tick = floor(frame / max(Persistence,1)); coordinates x/Scale, y/Scale. Grain is hash3(px, py, tick*7.31 + seed + channel offset) - 0.5. If Softness is enabled, each tap becomes the average of two hashes offset by Softness px (plus per-channel Grain Red/Green/Blue Softness when Grain Color is off). Grain Color on: one shared grain added to all channels; off: per-channel grains weighted by Grain Red/Green/Blue percentages. Grain White/Black Suppression weight the grain by luminance. Strength = Grain Amount/100 * 0.75 * Damage.
6. **Luminance Noise.** tick = floor(frame / max(Persistence,1)); coordinates scaled by Scale and doubled when Supersample is on; signed noise n from hash3, shaped as sign(n) * |n|^(1/Contrast), added equally to RGB as shaped * Amount/100 * 1.4 * Opacity/100 * Damage. Softness blurs the taps like Color Grain.
7. **Splotches.** Active per 2-frame tick when hash < Splotch Frequency/100. Field = noise2(x/(90*Scale)+2.3, y/(90*Scale)+7.9, tick*2.17 + seed); threshold = 0.80 - 0.008*Splotch Number; blob = smoothstep(threshold, threshold + 0.07, field). Blob darkens and discolours toward a dark warm tone by blob * Opacity * Damage.
8. **Micro Scratches.** A single-pixel column is a scratch when hash(floor(x), floor(frame/2)) < (Number/100) * 0.03; segments of ~70 px modulate strength; darkens RGB by opacity * Damage.
9. **Dust.** Cell size = clamp(900/sqrt(Amount+1), 16, 180) px; each cell holds at most one particle at a hash-chosen position with radius clamp(cell*0.035*(0.5+h), 0.9, 5) px, present when hash < Frequency/100 * 0.85 and re-rolled per frame. Hash decides white or black speck; soft disc edge blends toward white (or near-black 0.02) by disc * Opacity * Damage.
10. **Deep Scratches.** Loop over min(Deep Count, 8) scratches. Each uses a sequence held for Deep Duration frames, active (hash < 0.62) with base x and a random shift in -7..+7 px (re-rolled every 3 frames) plus a sine wiggle of 6*Damage px. Distance under 1.6 px blends toward Deep Tint by up to 0.85 * Damage.
11. **Basic Scratches.** Loop over min(Basic Count, 8) scratches with their own sequence/duration, active (hash < 0.66), base x + sine wiggle 9 px + random shift -5..+5 px. Distance under 1.3 px blends toward white (or 0.02 when Invert Basic Scratches is on), multiplied by sin(pi*y/H) so lines fade toward top and bottom, up to 0.8 * Damage.
12. **Flicker.** Frame hash < Flicker Frequency/100 triggers brightness factor 1 + (hash - 0.5) * 1.2 * (Flicker Amount/100) * Damage.
13. **Vignette (static).** Normalized radius r = hypot((x/W - 0.5)*2, (y/H - 0.5)*2); inner = Vignette Size/100 * 1.5; v = smoothstep(inner, inner + 0.55, r) (at Size 100 inner = 1.5 > corner radius 1.414 so no darkening; at Size 0 everything outside r > 0.55 is darkened). RGB *= 1 - v * (Intensity/100) * Damage * 0.92.
14. **Post Contrast (colour).** p = Post Contrast/100 * Color; rgb = 0.5 + (rgb - 0.5) * (1 + 1.2p) - 0.12p (positive darkens and raises contrast, negative washes out).

**Damage Amount vs Color Amount.** Damage scales the artifact modules (weave, displacement, grain, noise, splotches, dust, scratches, flicker, vignette). Color scales the colour-changing modules (fading, saturation, funk, post contrast); saturation is also unaffected by Damage. Alpha is preserved from the resampled source; RGB is clamped to 0..1 and premultiplied.

## Parameters
| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| damage_amount | float | 100 | 0..100 (%) | Overall | Master amount of damage applied to footage; scales every enabled damage module (dust, flicker, grain, splotches, scratches, vignette, displacement, weave, softness, blur of grain). Documented maximum 100 (All On uses 100). |
| color_amount | float | 100 | 0..100 (%) | Overall | Amount of colour change applied; 0 leaves original footage colour untouched, 100 lets the enabled colour effects (Fading, Saturation, Funk, Post Contrast) fully control the colour. Documented range 0..100. |
| random_seed | float | 0 | 0..10000 | Overall | Changes initial random starting points of all damage modules for variety across layers. |
| enable_softness | bool | false | bool | Softness & Tone | Enables Softness: blurs the applied grain (colour grain and luminance noise taps average two samples offset by Softness). |
| softness | float | 1 | 0..10 | Softness & Tone | Blur amount of applied grain; smaller values give harder grain edges, larger values add a diffuse look (documented illustration 1.0, low values recommended). |
| enable_saturation | bool | false | bool | Softness & Tone | Enables the Saturation colour module. |
| saturation | float | 100 | 0..200 (%) | Softness & Tone | Image saturation: 0 completely desaturated, 100 neutral, 200 highly saturated (documented endpoints). |
| enable_fading | bool | false | bool | Softness & Tone | Enables Fading: overall lightening / lower contrast; negative values boost contrast. |
| fading | float | 100 | -200..200 | Softness & Tone | Fading amount: positive lightens toward white (100 = +25% mix toward white, 200 = +50%), 0 neutral, negative boosts contrast (factor 1 - fading/100; documented illustrations -200, 0, 200). |
| enable_funk | bool | false | bool | Softness & Tone | Enables Funk: persistent full-frame tone variation (fungus/mildew-like discoloration that does not change per frame). |
| funk_opacity | float | 15 | 0..100 (%) | Softness & Tone | Opacity of the Funk tone field (documented default 15%). |
| enable_post_contrast | bool | false | bool | Softness & Tone | Enables Post Contrast: darkened high-contrast film look; negative values wash out. |
| post_contrast | float | 50 | -100..100 | Softness & Tone | Post Contrast strength (documented default 50; values beyond 50 look unrealistic, negative values wash out). |
| enable_splotches | bool | true | bool | Splotches | Enables Splotches: local blobby discoloration appearing per frame with its own frequency. |
| splotch_number | int | 6 | 0..64 | Splotches | Splotch count / density per active frame (higher lowers the blob threshold, covering more area). |
| splotch_scale | float | 1 | 0.1..4 | Splotches | Approximate size of splotches (blob feature size = 90 px x scale; larger values cover more area). |
| splotch_opacity | float | 40 | 0..100 (%) | Splotches | Darkness/opacity of discoloured splotch areas. |
| splotch_frequency | float | 50 | 0..100 (%) | Splotches | Percentage of frames where splotches appear (documented default 50 = half of frames). |
| enable_dust | bool | true | bool | Dust & Flicker | Enables Dust: black and white specks drawn onto the frame. |
| dust_amount | int | 30 | 0..500 | Dust & Flicker | Maximum dust density (number of particles for a reference frame; drives cell size from 180 px down to 16 px, ~amount/3 particles at 1080p). |
| dust_opacity | float | 100 | 0..100 (%) | Dust & Flicker | Dust particle opacity (documented default 100%; 40-60% makes particles look smaller). |
| dust_frequency | float | 50 | 0..100 (%) | Dust & Flicker | Percentage of frame/cell instances where a dust particle appears (documented default 50). |
| enable_flicker | bool | true | bool | Dust & Flicker | Enables Flicker: frame-to-frame brightness variation. |
| flicker_frequency | float | 50 | 0..100 (%) | Dust & Flicker | Percentage of frames that change brightness (documented default 50). |
| flicker_amount | float | 10 | 0..100 | Dust & Flicker | Degree of brightness change (documented default 10 = small variation, 70 almost strobing). |
| enable_vignette | bool | false | bool | Vignette & Displacement | Enables Vignette: static edge darkening (does not animate). |
| vignette_size | float | 50 | 0..100 | Vignette & Displacement | Vignette width: 0 darkens all the way to the centre, 100 does not darken the frame at all (documented). |
| vignette_intensity | float | 50 | 0..100 (%) | Vignette & Displacement | Amount of edge darkening (higher darkens more). |
| enable_displacement | bool | false | bool | Vignette & Displacement | Enables Displacement: film-bend image warping (does not auto-animate; keyframe displacement_amount). |
| displacement_amount | float | 20 | 0..100 (px) | Vignette & Displacement | Level of image warping in pixels (max offset = amount x 0.6 px, scaled by Damage Amount; a little goes a long way). |
| displacement_scale | float | 2 | 0.1..10 | Vignette & Displacement | Warp feature size: noise cell = max(48 / scale, 2) px. |
| enable_micro_scratches | bool | false | bool | Micro Scratches | Enables Micro Scratches: very thin faint black lines across the whole image. |
| micro_number | float | 20 | 0..100 | Micro Scratches | Scratch density (higher yields a denser field of black lines; ~0.03% of columns per unit). |
| micro_opacity | float | 50 | 0..100 (%) | Micro Scratches | Transparency of micro scratch lines (adjust in tandem with Number). |
| enable_color_grain | bool | false | bool | Color Grain | Enables Color Grain: multi-coloured clumped film grain. |
| grain_amount | float | 15 | 0..100 | Color Grain | Grain density/strength (best used sparingly). |
| grain_color | bool | true | bool | Color Grain | On (default): the same grain on all RGB channels. Off: grain colour disappears into a tinted per-channel noise based on the Grain Red/Green/Blue percentages. |
| grain_scale | float | 1 | 0.1..10 | Color Grain | Grain size: larger values zoom the grain coordinates (bigger clumps). |
| grain_persistence | float | 1 | 0..30 | Color Grain | How long the grain pattern persists: 1 changes randomly every frame, 30 holds the pattern for up to 30 frames (documented). |
| grain_red | float | 100 | 0..100 (%) | Color Grain | Red channel percentage when Grain Color is off (tinted per-channel noise weights). |
| grain_green | float | 100 | 0..100 (%) | Color Grain | Green channel percentage when Grain Color is off. |
| grain_blue | float | 100 | 0..100 (%) | Color Grain | Blue channel percentage when Grain Color is off. |
| grain_red_softness | float | 0.5 | 0..10 | Color Grain | Blurs the red grain channel: extra tap offset added to Softness for red. |
| grain_green_softness | float | 0.5 | 0..10 | Color Grain | Blurs the green grain channel: extra tap offset added to Softness for green. |
| grain_blue_softness | float | 0.5 | 0..10 | Color Grain | Blurs the blue grain channel: extra tap offset added to Softness for blue. |
| grain_suppress_black | float | 0 | 0..100 (%) | Color Grain | Grain Black Suppression: percentage of darkness below which grain fades out toward black areas. |
| grain_suppress_white | float | 0 | 0..100 (%) | Color Grain | Grain White Suppression: grain is not drawn in the brightest pixels and fades in below this percentage of white (e.g. 10 = full grain at 10% white or darker). |
| enable_luminance_noise | bool | true | bool | Luminance Noise | Enables Luminance Noise: fast self-animating luminance grain (documented default-like 35mm look). |
| lum_amount | float | 10 | 0..100 | Luminance Noise | Amount of luminance noise added to the image. |
| lum_contrast | float | 1 | 0.05..10 | Luminance Noise | Contrast of the luminance noise: higher values push noise toward black/white, lower values soften it (power 1/contrast on the signed noise). |
| lum_scale | float | 1 | 0.1..10 | Luminance Noise | Luminance noise size: higher values enlarge the noise grain. |
| lum_persistence | float | 1 | 0..30 | Luminance Noise | How much the noise changes per frame: 1 = random every frame, 30 = held up to 30 frames (documented). |
| lum_supersample | bool | false | bool | Luminance Noise | Creates a finer noise pattern by doubling the noise sampling frequency. |
| lum_opacity | float | 50 | 0..100 (%) | Luminance Noise | Opacity of the luminance noise over the original image. |
| enable_deep_scratches | bool | false | bool | Deep Scratches | Enables Deep Scratches: coloured scratches with depth that wiggle and move frame to frame. |
| deep_count | int | 2 | 0..8 | Deep Scratches | Number of deep scratches drawn (loops at most 8 for fuel safety). |
| deep_duration | int | 24 | 1..120 (frames) | Deep Scratches | Maximum duration in frames a deep scratch stays before a new random set appears (actual duration random up to this value in the clean-room model). |
| deep_tint | color | #33ff44 | color | Deep Scratches | Deep scratch colour (documented default close to pure green, the colour of real scratched film). |
| enable_basic_scratches | bool | false | bool | Basic Scratches | Enables Basic Scratches: thin bright or dark lines that wiggle and fade toward the top/bottom of the frame. |
| basic_count | int | 2 | 0..8 | Basic Scratches | Number of basic scratches drawn (loops at most 8 for fuel safety). |
| basic_duration | int | 24 | 1..120 (frames) | Basic Scratches | Maximum duration in frames a basic scratch stays before a new random set appears. |
| basic_invert | bool | false | bool | Basic Scratches | On: dark scratch lines. Off (default): light scratch lines (documented Invert Basic Scratches). |
| enable_gate_weave | bool | false | bool | Vignette & Displacement | Enables Gate Weave: side-to-side frame motion from worn sprockets (no vertical weave). |
| weave_frequency | float | 0.6 | 0.05..10 | Vignette & Displacement | Speed of left-right weave motion (cycles per second of the sine component). |
| weave_amplitude | float | 5 | 0..50 (px) | Vignette & Displacement | Horizontal weave distance in pixels (documented default 5: frame moves 5 px left/right). |
| weave_noise_frequency | float | 20 | 0..100 (%) | Vignette & Displacement | Varies the weave motion by this percentage: higher values make the frame jitter. |

## Presets
| Preset | Description |
| --- | --- |
| all_on | Documented All On preset: all 16 modules enabled, Damage Amount and Color Amount at 100. |
| all_off | Documented All Off preset: all modules disabled, Damage Amount and Color Amount 0 (identity plus resample copy). |
| simple_film_damage | Documented Simple Film Damage: light dust, flicker, luminance noise and bright basic scratches. |
| silent_film | Documented Silent Film: vignette, strong flicker, grain, deep green scratches, dark basic scratches, post contrast and dust. |
| old_projector | Shaky projector: dust, flicker, gate weave, basic scratches and light luminance noise. |
| color_grain_only | Color Grain alone at a visible level for grain studies. |
| scratch_archive | Archive print with deep, basic and micro scratches plus dust and light flicker. |
| aged_print | Faded, low-saturation, funky vintage print with splotches, dust, vignette and grain. |
| heavy_damage | All 16 modules with boosted counts for a heavily destroyed print. |

## Clean-room approximations

- **Documented**: 16 modules and names, All On sets Damage and Color Amount to 100, presets All On / All Off / Simple Film Damage / Silent Film, Damage Amount, Color Amount (0 untouched, 100 fully controlled by effects), Random Seed, Softness (1.0 illustration), Saturation (0/100/200), Fading (default 100, -200/0/200), Funk / Funk Opacity 15%, Splotches (Number, Scale 1.0 covering ~40% DV / ~16% 2K frame, Opacity, Frequency 50), Dust (Black/White amount max particles, Opacity 100%, Frequency 50), Flicker (Frequency 50, Amount 10/70), Vignette (static; Size 0..100; Intensity 20/100), Displacement (non-animating; Amount; Scale), Micro Scratches (Number, Opacity), Color Grain (Amount, Color toggle, Scale, Persistence 1/30, RGB softness, Black/White suppression), Luminance Noise (Amount, Contrast, Scale, Persistence 1/30, Supersample, Opacity), Deep Scratches (Number, Duration, Tint near pure green, 0..7 px shift), Basic Scratches (Number, Duration, Invert), Gate Weave (Frequency, Amplitude default 5 px, Noise Frequency), Post Contrast (default 50, >50 unrealistic, negative washes out).
- **Clean-room choices**: every formula and every numeric default/range not stated above; Softness blurs grain taps by averaging two hashes; Funk as one value-noise field with RGB channel multipliers; Splotches as one thresholded value-noise blob field per 2 frames instead of N discrete splotches (Number controls threshold/density); Dust as one seeded speck per cell (so very high Dust Amount is approximated by smaller cells and may miss specks within 5 px of a cell edge); Deep/Basic scratch loops capped at 8; scratch durations modelled as sequence periods with random re-rolls rather than per-scratch random lifetimes; Deep shift +/-7 px fixed in pixels; Vignette radial formula; Fading/Post Contrast formulas; all preset names other than the four documented ones and all preset values.
- Grain is hash noise (not band-limited multi-octave clumps); grain clumping comes from grain_scale coordinate zooming.

## Fuel and limits

- Passes: 1 shader only; no buffers, state, extra inputs or samples beyond one nearest resample of the source (4 channel reads).
- Early-outs: every module is skipped completely when its enable toggle is off, when Damage/Color Amount is 0 for that module, or when the module-specific gate (frequency, count, zero amount) is off. Default state enables only Splotches, Dust, Flicker and Luminance Noise.
- Active cost (rough): weave 1 hash, displacement 2 noise2, color grain 1-6 hash3 taps, luminance noise 1-2 hash3 taps, splotches 1 noise2 + 2 hashes, micro 1-2 hashes, dust 3 hash3, deep scratches 4 hashes x up to 8, basic scratches 4 hashes x up to 8, flicker 2 hashes, legacy none. No loops except the two scratch loops capped at 8 iterations each.
- Fuel note: because all modules share one shader, heavy combinations (particularly All On / heavy_damage with deep + basic scratches, dust, splotches and grain) are the most expensive per pixel and may approach or exceed the SDK 1.8.0 HD budget min(2B, 200M + px*1024) at 1080p; simple presets and default settings are much lighter. If a CLI render reports fuel exhaustion, lower the resolution or disable some modules. Build-only validation (no CLI renders were run).

## Build

    Build.exe --dir plugins\universe_misfire --check --json
    Build.exe --dir plugins\universe_misfire --out D:\fx\ninocut-fx-test\wave7\universe_misfire\plugin.wasm --no-package --json

License MIT. Original NinoCut DSL v3 clean-room implementation from public research notes.
