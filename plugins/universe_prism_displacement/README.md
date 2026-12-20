# Prism Displacement

NinoCut MainFX effect `com.themikudev.mainfx.universe_prism_displacement` — a clean-room remake of Maxon/Red Giant **Universe — Prism Displacement** (catalog `fx-rg-universe-prism-displacement`, category Distortions), implemented only from public documentation notes in `research/parts/redgiant_u02.md`. No Red Giant source code, binaries or presets were used.

## Behavior

Displaces image pixels with a prism-like, chromatic refraction driven by a displacement guide (optional `displacement_map` input, or the layer itself when no map is connected). 50% gray is neutral.

### Clean-room model

1. **Guide sampling** — the guide is read from the optional `displacement_map` input if connected, otherwise from the source. `Stretch Map to Fit` (default on) maps source-normalized coordinates onto the input dimensions; when off, the map is sampled 1:1 in source pixel coordinates. `Bicubic Sampling` selects Catmull-Rom bicubic (filter 2) instead of nearest (filter 0). `Wrap Mode` maps to Border (transparent black outside, factor 0), Repeat (wrap 1), Mirror (wrap 2), Clamp (wrap 0).
2. **Source interpretation** — `Luminance map`: Rec.709 luma of the guide RGB (premultiplied channels, transparent = 0). `Alpha (premultiplied with gray)`: `0.5 + 0.5 * alpha` (matte composited over 50% gray, transparent = neutral 0.5, opaque = 1). `Alpha (premultiplied with black)`: `alpha` directly (transparent = 0, opaque = 1).
3. **Soften Displacement Map** — before Levels, the raw map is averaged with a 5-tap cross (center weight 0.4, four taps at ±Softening px weight 0.15) when softening > 0.
4. **Displacement Map Levels** — `clamp((m - Black) / max(White - Black, 1e-4), 0, 1) ^ Gamma`; defaults (0, 1, 1) leave the map unchanged.
5. **Map gradient** — central differences on the leveled/softened map at ±e px, where `e = max(1, round(min(W,H)/540))`.
6. **Refraction** — `k = GlassRefraction * RefractiveIndex`. Modern model: `(dx, dy) = (-gx, -gy) * k * 5.0 * H`, i.e. gradient-driven glass bending scaled so the relative displacement is resolution independent; displacement magnitude is capped at 0.35 * min(W,H). Legacy Mode: `(dx, dy) = (m - 0.5) * 2 * k * 0.06 * H` (both axes; direct value-driven diagonal slide) and no lighting. Each channel samples the source at `(x + dx * RefractionRed|Green|Blue, y + dy * RefractionRed|Green|Blue)`; alpha comes from the green-channel sample. Output RGB is clamped to be premultiplied (`rgb <= a`).
7. **Lighting** — modern model only: normal `N = normalize(-gx * H * 0.9, -gy * H * 0.9, 1)`, light `L = normalize(LightX, LightY, LightZ)`, `shade = 0.55 + 0.45 * max(dot(N,L), 0)`; displaced RGB is multiplied by `shade * DiffuseColor`. With the default light (0,0,1) flat map areas shade to 1.0.
8. **Early-outs / diagnostic** — `View Displacement Map` outputs the map in use (after softening and Levels) as opaque grayscale and skips refraction. If `k <= 0.00001` the source is copied unchanged.

Output is premultiplied RGBA8 at source dimensions.

## Parameters

19 parameters across Map / Refraction / Refraction Settings / Displacement Map Levels / Lighting / Sampling / Diagnostic: `source`, `glass_refraction`, `refractive_index`, `soften_displacement_map`, `legacy_mode`, `refraction_red`, `refraction_green`, `refraction_blue`, `map_black`, `map_white`, `map_gamma`, `light_x`, `light_y`, `light_z`, `light_color`, `stretch_map_to_fit`, `bicubic_sampling`, `wrap_mode`, `view_displacement_map`. Plus optional input `displacement_map` (role map). See `marketplace.json` for types, defaults, ranges and descriptions.

## Presets

`default`, `minor_refraction`, `major_refraction`, `reverse_color`, `prism_glass`, `oily_opalescent`, `lit_glass`, `legacy_dislocation`, `softened_map_view`.

## Clean-room approximations and limitations

- Documentation describes the controls and documented names (Minor Refraction, Major Refraction, Reverse Color, Default among 8 ECP presets), Glass Refraction examples 1/3/6, Source options, Levels (Black/White/Gamma), Lighting (X/Y/Z position + diffuse color), Stretch Map to Fit (default on), Bicubic Sampling, Wrap Mode list and View Displacement Map, but gives no formulas, numeric ranges or defaults for most controls. The glass-gradient model, legacy model, lighting equation, ranges, defaults and 9 presets are clean-room choices.
- The documented ECP "Preset (ECP)" menu is represented by NinoCut `effect.presets` (the default preset plus eight clean-room looks); there is no in-parameter preset picker.
- "Displacement Source" layer picker is represented by the optional `displacement_map` input: connected = that layer, not connected = the layer itself.
- Per-channel refraction labels are not published; `Refraction Red/Green/Blue` are 0..2 multipliers with default 1.0. Equal multipliers give no chromatic separation.
- Alpha in "premultiplied with gray/black" modes is interpreted as a matte composited over 50% gray (0.5 + 0.5*alpha) or over black (alpha); this is a clean-room interpretation.
- Softening is a 5-tap cross blur of the scalar map, not a full Gaussian; Levels are applied after softening.
- Default sampling is nearest (filter 0) unless Bicubic Sampling is enabled; there is no bilinear option. View Displacement Map always outputs opaque grayscale.

## Build

Built with NinoCut Plugin SDK 1.8.0: `Build.exe --dir plugins/universe_prism_displacement --check --json` and `--out <path>/plugin.wasm --no-package --json`.
