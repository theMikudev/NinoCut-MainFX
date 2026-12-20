# BCC Damaged TV

NinoCut MainFX effect `com.themikudev.mainfx.bcc_damaged_tv` (category BCC Stylize, clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC Damaged TV** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The public documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC Damaged TV recreates a CRT television receiving a weak antenna signal: image roll, torn horizontal bands, distorted top/bottom picture edges, offset RGB guns, ghost echoes, degraded color, noise, scanlines, slanted lines and interference streaks, in Auto or Manual control.

## Behavior and formulas (explicit NinoCut definition)

- **Control Type / Signal:** Auto animates signal quality with a slow deterministic sine phase `ph = 0.5 + 0.5 sin(time * (1 + 5*BreakingFrequency) + seed*0.37)`, `qual = mix(min(Min Signal Threshold, Max Signal Threshold), max(...), ph) / 100`. Manual uses `qual = 1`. Damage severity `sev = clamp(1 - (Signal Strength/100) * qual, 0, 1)`: Signal Strength 100 in Manual gives a clean image (sev 0); lower signal multiplies the severity of every damage group. Auto also time-drives rolling (speed * time), scanline phase, noise seed, line motion and interference; Manual freezes those phases (speeds are ignored, explicit offsets apply).
- **Rolling:** horizontal/vertical roll offsets `roll_x = H Offset + (Auto ? H Speed * time : 0)`, `roll_y = V Offset + (Auto ? V Speed * time : 0)` px; positive moves the picture right/down. Source sampling uses repeat wrap so rolled image content wraps around the frame.
- **Distorted Edge:** edge weight `ew = max(1 - smoothstep(0, 0.22, y/height), smoothstep(0.78, 1, y/height))` concentrates distortion on the top and bottom 22% of the frame. Waveform `sh` in [-1, 1]: **Noise** = hash of floor-row and a column block of width `u / (4 + 60*jag)` (animated row in Auto); **Triangle** = `1 - 4*abs(fract(phase*(1+jag)) - 0.5)`; **Sawtooth** = `2*fract(phase*(1+jag)) - 1`, with `phase = u*(2 + 8*(1-jag)) + (Auto ? 0.6*time : 0)`. Displacement (sampling offsets; positive values move the picture right/down): `dx_edge = sh * ew * Distorted Amount/100 * sev * (24 + 40*jag)`, `dy_edge = sh * ew * Distorted Amount/100 * sev * 5`, `jag = Edge Jaggedness/100`.
- **Breaking Frequency:** clean-room tear bands: band height `bh = 6 + 26*(1 - bf)` px, band index `floor(y/bh)`; hash `th` of band (animated in Auto); if `th > 0.55`, horizontal picture shift `dx_tear = (th - 0.775) * 2 * bf * Distorted Amount/100 * sev * 90` px. 0 disables tears.
- **Color Gun Offset:** Red/Green/Blue Offset vec2 values are clamped to -64..64 px; positive x/y moves that gun right/down. Picture coordinates after roll/edge/tear are `(qx, qy) = (x - roll_x - dx_edge - dx_tear, y - roll_y - dy_edge)`; RGB samples at `(qx - offset_x, qy - offset_y)` with repeat wrap so positive offsets move that gun right/down; alpha is sampled at the red-gun coordinate.
- **Ghosting:** up to 2 echoes displaced to `(+d, +0.35d)` and `(+2.1d, +0.735d)` px to the right/down (repeat-wrapped source samples at `(qx - d, qy - 0.35d)` and `(qx - 2.1d, qy - 0.735d)`; `d = min(Ghost Distance, 64)`), converted to luma. Weights `w1 = 0.65*GhostStrength/100*sev`, `w2 = 0.40*GhostStrength/100*sev` (only when Ghost Count >= 2); sum of weights is clamped to 0.85 and replaces the displacement image by `col = col*(1 - gm) + sum(luma_i*w_i)`, keeping premultiplied alpha.
- **Degraded Color:** Rec.709 luma of the displaced RGB; `deg = Degraded Amount/100 * sev`. Black and White blends RGB toward luma. Tint blends RGB toward `luma * DegradedColor.rgb` (tinted monochrome overlay).
- **Noise:** grain blocks of `Noise Size` px: `nx = floor(x/Size)`, `ny = floor(y/Size)`; three deterministic `hash3` channels centered to [-1, 1] (Auto advances seed at 24 steps/s; Manual uses frame seed 0), added with scale `0.6 * Noise Amount/100 * sev`.
- **Scanlines:** dark lines centered at `y + phase = 0 (mod Spacing)`, phase advancing `(2*Spacing + 1) px/s` in Auto and 0 in Manual; half-thickness `Thickness/2` (Thickness capped at 90% of Spacing), edge softness `sw = max(0.5, Smoothness/100 * Thickness)`, coverage `1 - smoothstep(ht - sw/2, ht + sw/2, distance)`; RGB multiplied by `1 - coverage * Scanline Alpha/100 * sev`.
- **Lines Group:** stripes normal coordinate `p = -x*sin(Direction) + y*cos(Direction)`; 0 deg = horizontal lines. Bright stripes every `Line Spacing` px, thickness `Line Thickness` px with 1 px soft edge, hashed per-line brightness `0.35 + 0.65*hash`, additive white scaled by `Strength/100 * sev * 0.65`. In Auto the pattern moves along its normal at `20 + 30*Strength` px/s.
- **Interference:** bands of height `1.5 * Line Spacing` selected by hash > 0.78 in Auto (animated in vertical jumps and seed steps) or static in Manual; selected bands add `(h - 0.78)/0.22 * Interference/100 * sev` scaled mostly to red, giving bright horizontal streaks.
- **Mix with Original:** premultiplied `out = mix(damaged, source, Mix with Original/100)`; 0 = full damage, 100 = original. RGB is clamped to the damaged alpha before mixing.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `control_type` | enum | "Auto" | Auto, Manual | Effect Controls | Auto time animation vs Manual frozen phases. |
| `seed` | int | 1 | 0..9999 | Effect Controls | Deterministic random pattern seed. |
| `signal_strength` | float | 85 | 0..100 % | Effect Controls | Reception quality; 100 = clean, lower = more damage. |
| `breaking_frequency` | float | 20 | 0..100 % | Effect Controls | Tear band rate/strength. |
| `max_signal_threshold` | float | 90 | 0..100 % | Effect Controls | Auto quality upper bound. |
| `min_signal_threshold` | float | 35 | 0..100 % | Effect Controls | Auto quality lower bound. |
| `distorted_amount` | float | 20 | 0..100 % | Distorted Edge Group | Edge/tear distortion strength. |
| `edge_shapes` | enum | "Noise" | Noise, Triangle, Sawtooth | Distorted Edge Group | Edge waveform shape. |
| `edge_jaggedness` | float | 50 | 0..100 % | Distorted Edge Group | Edge waveform frequency/amplitude. |
| `degraded_amount` | float | 15 | 0..100 % | Degraded Color Group | Desaturation/tint amount. |
| `degraded_to` | enum | "Black and White" | Black and White, Tint | Degraded Color Group | Degraded target. |
| `degraded_color` | color | #7fd6c2 | color | Degraded Color Group | Tint overlay color. |
| `red_offset` | vec2 | [-3, 0] | clamped -64..64 px | Color Gun Offset Group | Red gun offset [x, y]. |
| `green_offset` | vec2 | [0, 0] | clamped -64..64 px | Color Gun Offset Group | Green gun offset [x, y]. |
| `blue_offset` | vec2 | [3, 0] | clamped -64..64 px | Color Gun Offset Group | Blue gun offset [x, y]. |
| `ghost_strength` | float | 15 | 0..100 % | Ghosting Group | Echo opacity. |
| `ghost_count` | int | 1 | 0..2 | Ghosting Group | Number of echoes. |
| `ghost_distance` | float | 12 | 0..64 px | Ghosting Group | Echo displacement. |
| `noise_amount` | float | 12 | 0..100 % | Noise Group | Noise amplitude. |
| `noise_size` | float | 2 | 0.5..16 px | Noise Group | Noise block size. |
| `line_strength` | float | 10 | 0..100 % | Lines Group | Slanted line opacity. |
| `line_direction` | float | 0 | -180..180 deg | Lines Group | Line angle. |
| `line_spacing` | float | 8 | 2..64 px | Lines Group | Line / interference band spacing. |
| `line_thickness` | float | 1 | 0.25..16 px | Lines Group | Slanted line thickness. |
| `scanline_thickness` | float | 1 | 0.25..16 px | Scanline Control Group | Scanline thickness. |
| `scanline_spacing` | float | 4 | 2..64 px | Scanline Control Group | Scanline spacing. |
| `scanline_smoothness` | float | 50 | 0..100 % | Scanline Control Group | Scanline edge softness. |
| `scanline_alpha` | float | 35 | 0..100 % | Scanline Control Group | Scanline darkening. |
| `v_rolling_speed` | float | 30 | -200..200 px/s | Miscellaneous Group | Auto vertical roll speed. |
| `v_rolling_offset` | float | 0 | -512..512 px | Miscellaneous Group | Vertical roll offset. |
| `h_rolling_speed` | float | 8 | -200..200 px/s | Miscellaneous Group | Auto horizontal roll speed. |
| `h_rolling_offset` | float | 0 | -512..512 px | Miscellaneous Group | Horizontal roll offset. |
| `interference` | float | 25 | 0..100 % | Miscellaneous Group | Interference streak opacity. |
| `mix_with_original` | float | 0 | 0..100 % | Miscellaneous Group | 0 = damaged, 100 = original. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_damaged_tv` | Auto CRT damage with default severity, mild distortion, noise, scanlines, ghosting and gun offsets. |
| `lost_signal` | Weak reception (Signal Strength 20) with heavy tears, edge noise, two ghosts, dense noise and interference. |
| `clean_crt_manual` | Manual, Signal Strength 100, all offsets zero: clean pass-through baseline. |
| `color_fringe` | Auto RGB gun fringe with light ghosting, noise and scanlines. |
| `vertical_roll` | Fast vertical roll with scanlines, noise and moderate interference. |
| `teal_tint` | Auto teal tint degradation with noise, scanlines and edge distortion. |
| `subtle_broadcast` | Manual mild broadcast wear without automatic rolling. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): Auto, seed 1, Signal Strength 85%, Breaking Frequency 20%, Max/Min Signal Threshold 90/35%, Distorted Amount 20%, Noise edge shape, Edge Jaggedness 50%, Degraded Amount 15% to Black and White, tint #7fd6c2, gun offsets Red [-3,0] / Green [0,0] / Blue [3,0] px, Ghost Strength 15%, Ghost Count 1, Ghost Distance 12 px, Noise 12% size 2 px, Line Strength 10% at 0 deg spacing 8 px thickness 1 px, scanline thickness 1 px spacing 4 px smoothness 50% alpha 35%, V/H roll speed 30/8 px/s, offsets 0, Interference 25%, Mix 0%.
- **Ranges** (undocumented officially, chosen here): signal/threshold/jaggedness/degraded/ghost/noise/line/scanline/interference/mix 0..100%, breaking frequency 0..100%, distorted 0..100%, ghost count int 0..2, ghost distance 0..64 px, noise size 0.5..16 px, V/H speeds -200..200 px/s, rolling offsets -512..512 px, line/scanline spacing 2..64 px, thickness 0.25..16 px, line direction -180..180 deg, seed 0..9999, gun offsets clamped -64..64 px per axis (vec2 has no manifest min/max).
- **Approximations:** Ghost Count is capped at 2 (the public table does not list options) so worst-case sampling stays within 5 tap positions. Breaking Frequency is implemented as horizontal tear-band rate/strength (public wording is ambiguous). Signal Strength scales all damage severities together including in Manual. Edge distortion is limited to top/bottom 22% bands. Scanlines are a single banded analytic kernel rather than a recursive blur. Lines Group stripes are additive white brightness with hashed per-line intensity. Interference adds bright red-tinted row streaks. Repeat wrap sampling is used for all displaced taps, so gun offsets and distortion wrap at frame borders. Gun offsets are vec2 [x, y] for all three guns; the public table does not state dimensionality.
- **Not implemented:** separate "both" ghost mode, per-axis ghost count variations beyond 2, Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor, GPU Rendering selector, Continuum factory presets. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** single shader, no passes, no loops over kernels; every tap is nearest repeat sampling. Base cost: 4 source fetches (R, G, B, alpha at red tap) at up to 3 gun positions. Ghosting adds 3 luma fetches per active ghost (ghost count 1 or 2), so worst case is 8 fetch operations across 5 positions (R, G, B, ghost 1, ghost 2). Noise adds 3 `hash3` calls, edge/tear/interference add a few `hash2` calls; all effects early-out when their scaled amount is zero (Signal Strength 100 in Manual reduces to base sampling only). Host budget: `min(2,000,000,000, 200,000,000 + width * height * 1024)`; no CLI renders were run in this wave, so validate fuel at your target frame size, especially at 1080p with ghosting and noise enabled.
- **State / determinism:** stateless and deterministic. Auto is a pure function of frame/time, fps and Seed; Manual is a pure function of Seed. No internal RNG state. Output RGBA8 at source dimensions, 32-bit float math.
