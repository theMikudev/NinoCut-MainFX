# BCC Laser Beam

NinoCut MainFX effect `com.themikudev.mainfx.bcc_laser_beam` - a clean-room remake of the documented Boris FX Continuum 2027 classic effect **BCC Laser Beam** (category BCC Lights), implemented only from public research notes (`research/parts/third_continuum.md`) and the published control list. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Produces one or more glowing, optionally strobing laser beams between a 3D source point (**Position XY / Position Z**) and target point (**Target XY / Target Z**), with tapering **Start Width / End Width**, a hot core, **Outside Glow Amount**, a built-in **Fog** generator, deterministic **Light Strobe** modulation, **Apply Mode / Apply Mix**, **Composite on Source**, **Use Source Alpha** and an optional **fog_map** density matte. The public description states that BCC Laser Beam introduces multiple strobing lights and includes a built-in fog generator for light-sword looks and arrays of beams. Continuum integration with native host composition lights is an Adobe host feature and is not available inside NinoCut; the clean-room plugin always drives its own built-in light rig.

### Documented controls (research basis)

The research notes list 33 controls/notes in 4 groups. Consulted names: **Effect controls** - Composite on Source, Use Source Alpha, Apply Mode, Apply Mix, Camera (Built-In, Comp), Select Lights (On, Off, All), Name Starts With (Anything, A through I, Light); **Comp Light Group** - Start Width, End Width, Color, Outside Glow Amount, Length; **Light Strobe Group** - Light Strobe On, Amount, Speed, Random, Random Seed; **Built-In Light Group** - Lights Source On, Color, Intensity, Position XY, Position Z, Target XY, Target Z, Start Width, End Width, Outside Glow Amount, Length, Light Strobe On, Use Target Layer, Target Layer Map. Ranges, defaults and formulas are not published in the consulted notes; every numeric default, range, curve and preset below is an explicit clean-room choice. The Comp Light Group / Select Lights / Name Starts With / Use Target Layer fields belong to host composition-light integration and are not implemented; `camera` is a parity-only selector.

### Clean-room formulas and defaults

1. **3D rig.** Normalized source `S=(position_xy)` and target `T=(target_xy)` are projected about the image centre with focal length 1000: `f(z) = 1000 / (1000 + clamp(z, -800, 4000))`, `S_px = centre + (S*size - centre)*f(position_z)`, likewise for T. Unit axis `u = normalize(T_px - S_px)`, perpendicular `n = (-u.y, u.x)`. Extended beam length `L = max(|T_px - S_px| * length/100, 1)`; Length below 100 stops short of Target and above 100 passes it.
2. **Width taper and caps.** Half-widths `w0 = max(start_width, 0.25)*0.5*f(z0)`, `w1 = max(end_width, 0.25)*0.5*f(z1)`. For a pixel, `s = p.u`, `d = p.n`, `t = clamp(s/L, 0, 1)`, `half(t) = max(mix(w0, w1, t), 0.35)`. Axial caps use `smoothstep(0, cap, s) * smoothstep(0, cap, L - s)` with `cap = max(1.25*half, 1.5)` px, so beams begin and end in rounded soft caps.
3. **Beam profile.** Core `exp(-0.5 * (|d|/half)^4)` (super-Gaussian, flat top with a soft edge); outside glow `exp(-0.5 * (d/(2.8*half + 4))^2) * OutsideGlow/100 * 0.75`; hot core lift `mix(beamColor, white, 0.55 * exp(-0.5*(d/max(0.32*half, 0.45))^2))`. Fog `Fog/100 * exp(-0.5*(d/(4.5*half + 18))^2) * (0.45 + 0.75*noise2(x*0.012 + k*13.7 + time*0.35, y*0.012, 29)) * fogMapFactor * 0.85`; the noise lookup is skipped when Fog = 0.
4. **Beam array.** Clean-room helper `beam_count` (1..5) draws parallel copies offset along `n` by `(k - (count-1)/2) * beam_spread` px; `beam_spread` has no effect at count 1.
5. **Strobe.** When Light Strobe On is enabled: `speed` in Hz, phase `time*speed*2pi + seed*1.37`; steady `0.5 + 0.5*sin(phase)`; random `0.45*noise1(time*speed*0.73 + seed*3.1, seed+1) + 0.55*noise1(time*speed*2.17 + seed*5.7, seed+7)`; pattern `mix(steady, random, Random/100)`; gain `1 - Amount/100 * (1 - pattern)`. At Amount 100 the light can turn fully off. Strobing is deterministic per frame/time.
6. **Emission.** Sum over beams of `axial * (core + glowTerm + fogTerm) * hotLiftedColor`, multiplied by `Intensity/100 * strobeGain * (use_source_alpha ? sourceAlpha : 1) * (lights_source_on ? 1 : 0)`.
7. **Fog map (optional input).** With Use Fog Map on and `fog_map` available, density `D = clamp(Rec.709 straight luma * alpha, 0, 1)` sampled bilinearly at `(x, y)`; `fogMapFactor = mix(1, D, FogMapAmount/100)`. Without the input or when disabled the factor is 1.
8. **Composite on Source = on.** Filtered result `F = clamp(srcStraight + emission, 0, 1)`. Apply Mode compares F with the unlit base: Normal = F, Multiply = base*F, Screen, Overlay, Add = base+F, Soft Light. Apply Mix blends F toward `ApplyMode(F, base)`. Alpha is the source alpha and RGB is re-premultiplied.
9. **Composite on Source = off.** Outputs the isolated beam layer: RGB = clamped emission channels and alpha = strongest emitted channel, satisfying premultiplied RGBA.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| composite_on_source | bool | true | bool | Effect controls |
| use_source_alpha | bool | false | bool | Effect controls |
| apply_mode | enum | Normal | Normal, Multiply, Screen, Overlay, Add, Soft Light | Effect controls |
| apply_mix | float | 100 | 0..100 (%) | Effect controls |
| camera | enum | Built-In | Built-In, Comp | Effect controls |
| lights_source_on | bool | true | bool | Built-In Light |
| light_color | color | #ff2947 | color | Built-In Light |
| intensity | float | 100 | 0..500 (%) | Built-In Light |
| position_xy | vec2 | [0.12, 0.76] | normalized | Built-In Light |
| position_z | float | 0 | -800..4000 | Built-In Light |
| target_xy | vec2 | [0.88, 0.26] | normalized | Built-In Light |
| target_z | float | 0 | -800..4000 | Built-In Light |
| start_width | float | 12 | 0.5..200 (px) | Built-In Light |
| end_width | float | 5 | 0.5..200 (px) | Built-In Light |
| outside_glow_amount | float | 80 | 0..300 (%) | Built-In Light |
| length | float | 100 | 10..200 (%) | Built-In Light |
| fog | float | 35 | 0..100 (%) | Built-In Light |
| beam_count | int | 1 | 1..5 | Built-In Light |
| beam_spread | float | 28 | 0..400 (px) | Built-In Light |
| use_fog_map | bool | false | bool | Built-In Light |
| fog_map_amount | float | 100 | 0..100 (%) | Built-In Light |
| strobe_on | bool | false | bool | Light Strobe |
| strobe_amount | float | 100 | 0..100 (%) | Light Strobe |
| strobe_speed | float | 3 | 0.05..20 (Hz) | Light Strobe |
| strobe_random | float | 30 | 0..100 (%) | Light Strobe |
| strobe_seed | float | 1 | 0..1000 | Light Strobe |

Optional input: `fog_map` (role matte) - density matte for the built-in fog haze.

## Presets

`red_sword`, `beam_array`, `green_lightsaber`, `strobe_club`, `white_core_blade`, `fog_map_cut`, `layer_only`.

## Alpha

Output is premultiplied RGBA8 at source dimensions. With Composite on Source the source alpha is preserved and the beam result is premultiplied; Use Source Alpha gates emission on partially/fully transparent source pixels. With Composite on Source off the beam layer carries alpha equal to its strongest emitted channel.

## Fuel and limits

Single shader pass, zero image taps for the beam itself. Optional fog adds one `noise2` lookup per beam; optional fog_map adds four bilinear plane samples (one per output channel) only when enabled and available. Loop count is bounded to 1..5 beams; when intensity/strobe/light is zero or Use Source Alpha hits a transparent pixel the beam loop is skipped. No passes, buffers, state or temporal dependencies beyond deterministic time/frame strobing and drifting haze. Designed for the SDK 1.8.0 fuel budget `min(2,000,000,000, 200,000,000 + pixels*1024)`. Build-only validation was used; no CLI renders were run.

## Approximations

- The 3D Z-perspective, super-Gaussian core, axial caps, fog noise, beam array and strobe formulas are clean-room models; the BCC kernel is undocumented and output is not pixel-identical to Boris FX Continuum.
- Comp-light groups, Use Target Layer/Target Layer Map, Select Lights and Name Starts With are host integration features that are not implemented; only the Built-In Light rig is active. `camera` is parity-only.
- Apply Mode operates on the additive filtered result vs. unlit source in the same clean-room convention as other BCC lights in this suite; `Apply Mix From` is interpreted as the direct additive result.

## Build

`Build.exe --dir plugins\bcc_laser_beam --check --json` then `Build.exe --dir plugins\bcc_laser_beam --out D:\fx\ninocut-fx-test\wave9\bcc_laser_beam\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
