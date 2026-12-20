# Dust

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_dust` (catalog `fx-sapphire-dust`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_Dust). Built only from the public Boris FX documentation summary, documented inputs and the documented control table in research/parts/third_sapphire.md. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Creates random specks of dust drifting across the screen. Specks vary in brightness and colour, travel through a pseudo-3D box (Near Plane, Box Depth, Field Of View, Near Plane Fade make near specks larger and faster), drift and swirl through bounded turbulence, flicker at individual rates and soften with Softness and Depth Blur. An optional Matte scales brightness/tints colour, occludes specks, or limits flicker to matte regions. The straight dust specks are screened over the source and re-premultiplied by source alpha; same-size RGBA8 output.

### Algorithm (clean-room)

- **Grid mapping**: Number Of Points is approximated by an aspect-aware cell grid (`cols = round(sqrt(N * width/height))`, `rows = round(N/cols)`, each clamped 1..200, so cols*rows ~ N). Every cell owns at most one speck; each pixel checks its 3x3 neighbour cells and early-outs when the cell's drift-wrapped speck is outside its maximum footprint (radius + turbulence reach).
- **Per-cell hashes**: six `hash2` taps per cell provide sub-cell position, depth, drift angle, brightness/speed variation, saturation/flicker phase and flicker selection. `Seed` offsets all hashes.
- **Drift & depth**: Drift Angle (counterclockwise, 0 = right) with Vary Drift Angle, Drift Speed with Vary Drift Speed and Scale Drift move the speck; per frame the speck's fractional cell position is `fract(0.15 + 0.7*hash - v*time*cells)`, so motion wraps smoothly through neighbouring cells. Depth `z = Near Plane + Box Depth * fract(hash + Drift Z*Scale Drift*time/Box Depth)`, with `zref = Near Plane + 0.35*Box Depth`, `fovFactor = 0.5 + 0.5*tan(Field Of View/2)` and perspective radius `size * 1.15 * fovFactor * (zref / z) * 0.5`. Near Plane Fade fades specks in with `smoothstep(Near Plane, Near Plane + Near Plane Fade, z)`.
- **Turbulence**: a bounded sum of `Turb Octaves` (1..6) decaying sine/cosine harmonics per cell displaces the speck in X and Y (amplitudes from Turbulence X/Y with Vary Turbulence X/Y, scaled by Scale Turbulence, evolving with Turbulence Speed) and optionally in Z (Turbulence Z/Vary Turbulence Z). Sines replace noise lookups to keep the 3x3 cell loop affordable.
- **Speck profile**: Softness widens the Gaussian speck and lowers its peak: `rad = rad0 * (1 + 0.5*softness + 1.5*blur)`, `profile = exp(-d^2/rad^2 * 1.5/(1 + 0.35*softness + blur))` with a compact cutoff at 3 radii. Depth Blur Amount widens and dims specks by `blur = Depth Blur Amount * 0.08 * clamp(|z - focusZ| / max(Box Depth*Depth Of Field, 0.5), 0, 3)` around `focusZ = Near Plane + Box Depth * Focus Depth`.
- **Colour & flicker**: Color is scaled per speck by `1 - Vary Brightness*hash`; Vary Hue rotates hue via a YIQ rotation by `(hash-0.5)*2*Vary Hue`; Vary Saturation scales saturation around luma. When Flicker Amp > 0 and the cell hash is below Coverage Percent, Flicker Octaves (1..6) decaying harmonics at a per-speck rate (Flicker Speed scaled by Flicker Randomness) modulate brightness to `1 - 0.5*Flicker Amp*(1 - fval)`.
- **Matte**: an optional `matte` input is read as Luma, Color or Alpha (straight RGB, optional 5-tap cross Blur Matte at radius `1 + Blur Matte*16` px, optional Invert). Use Matte For: Brightness multiplies speck RGB by the matte (scale/tint), Occlusion hides specks where the matte is white (`1 - matteLuma`), Flicker applies flicker only in bright matte regions.
- **Combine**: all speck contributions are summed and clamped, then screened over the straight source (`src + dust - src*dust`) and re-premultiplied by source alpha, which is copied to the output.

### Fuel, limits and approximations

- **Fuel**: Single shader, no named passes. Per pixel: 9 cells x 6 `hash2` calls, a distance early-out before turbulence/flicker work, and for cells inside the footprint a bounded `Turb Octaves` (1..6, default 2) loop of two cheap trig calls per octave plus a bounded `Flicker Octaves` loop only for specks that pass the proximity test and the Coverage Percent hash. Optional matte costs 1 or 5 bilinear RGB taps per pixel. No loop over Number Of Points exists (cost is independent of N), so typical defaults stay within the 1.8.0 fuel budget at 1080p; Turb Octaves 6 with very large Size (large footprint, fewer early-outs) on 4K frames can reach the cap, so lower Turb Octaves or Size if fuel is exhausted.
- **Approximations**: The vendor's particle simulation, noise basis and exact kernel are unpublished; this clean-room version uses a hashed cell grid (cost independent of Number Of Points), sine-harmonic turbulence instead of noise octaves, analytic Gaussian speck profiles with a 3-radius cutoff, and a clean-room perspective/flicker law. Number Of Points is capped at 1..2000, Turb/Flicker Octaves at 1..6 (documented 1..10), Size at 0..50, Near Plane at 0.1..10000, Box Depth at 0..10000, and turbulence/drift controls at documented-or-smaller ranges for bounded fuel. The specks are screened over the source (no Combine parameter is documented for Dust); output alpha copies source alpha.

## Controls

41 typed parameters, 6 presets, optional inputs `matte` (matte), output rgba8 at the same dimensions (premultiplied). Parameter values outside the listed bounds are clamped internally as documented. Enums and toggles are non-animatable; float/int/color/vec2 controls are animatable.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `number_of_points` | Number Of Points | int | 200 | 1..2000 | Specks | Approximate number of dust specks to render; sets the aspect-aware cell count of the hashed grid so the visible count stays consistent as specks wrap. Integer default 200; clean-room bounded 1..2000 (documented 1 or greater). |
| `size` | Size | float | 3.12 | 0..50 | Specks | Scales the radius of all specks (clamped to the grid cell size so neighbour lookups stay bounded). Default 3.12, range 0..50. |
| `brightness` | Brightness | float | 0.75 | 0..8 | Specks | Scales the brightness of the dust specks. Default 0.75, range 0..8. |
| `color` | Color | color | [0.5, 0.5, 0.5] | — | Specks | Overall colour of the specks of dust. Default rgb [0.5, 0.5, 0.5]. |
| `vary_hue` | Vary Hue | float | 0 | 0..1 | Specks | Randomly varies the hue of each speck around Color; 0 keeps every speck the same hue. Default 0, range 0..1. |
| `vary_saturation` | Vary Saturation | float | 0 | 0..1 | Specks | Randomly varies the saturation of each speck up or down from Color. Default 0, range 0..1. |
| `vary_brightness` | Vary Brightness | float | 0.5 | 0..1 | Specks | Randomly dims individual specks by up to this fraction. Default 0.5, range 0..1. |
| `softness` | Softness | float | 0.1 | 0..8 | Specks | Softens the edges of the specks; higher values widen and feather each speck. Default 0.1, range 0..8. |
| `near_plane` | Near Plane | float | 30 | 0.1..10000 | 3D Space | Minimum distance from the virtual camera where specks can exist; lower values let some specks appear closer and larger. Default 30, range 0.1..10000. |
| `box_depth` | Box Depth | float | 500 | 0..10000 | 3D Space | Depth of the speck volume behind the Near Plane; 0 places all specks at one distance with identical size. Default 500, range 0..10000. |
| `field_of_view` | Field Of View | float | 90 | 0..179 | 3D Space | Simulated camera field of view in degrees; higher values strengthen near/far size differences and parallax of drifting specks. Default 90, range 0..179. |
| `near_plane_fade` | Near Plane Fade | float | 20 | 0..100 | 3D Space | Distance over which specks fade in after the Near Plane; 0 makes specks pop in abruptly at the near plane. Default 20, range 0..100. |
| `seed` | Seed | float | 0.125 | 0..10000 | Specks | Deterministic seed for speck placement, motion, depth, colour and flicker; identical values repeat identically. Default 0.125; clean-room bounded 0..10000. |
| `scale_drift` | Scale Drift | float | 2 | 0..100 | Drift | Scales all drift-related distances/speeds (not angles). Default 2, range 0..100. |
| `drift_speed` | Drift Speed | float | 30 | 0..1000 | Drift | How fast specks move parallel to the screen (in 0.002 frame-size/s per unit); 0 leaves them drifting only through turbulence. Default 30, range 0..1000. |
| `vary_drift_speed` | Vary Drift Speed | float | 10 | 0..1000 | Drift | Per-speck variation of Drift Speed (some specks slower, some faster). Default 10, range 0..1000. |
| `drift_angle` | Drift Angle | float | 0 | 0..360 | Drift | General drift direction parallel to the screen in degrees; 0 (or 360) moves toward the right and the angle increases counterclockwise. Default 0, range 0..360. |
| `vary_drift_angle` | Vary Drift Angle | float | 20 | 0..360 | Drift | Per-speck variation of Drift Angle: 0 makes all specks share Drift Angle, 360 gives completely random directions. Default 20, range 0..360. |
| `drift_z` | Drift Z | float | 0 | -1000..1000 | Drift | Speed of specks moving toward or away from the viewport (depth wraps inside Box Depth); positive moves away. Default 0, range -1000..1000. |
| `vary_drift_z` | Vary Drift Z | float | 0 | 0..1000 | Drift | Per-speck variation of Drift Z. Default 0, range 0..1000. |
| `scale_turbulence` | Scale Turbulence | float | 10 | 0..100 | Turbulence | Scales all turbulence distances (amplitudes) in the bounded sine-based turbulence field. Default 10, range 0..100. |
| `turbulence_speed` | Turbulence Speed | float | 0.2 | -100..100 | Turbulence | How fast the turbulent flow evolves over time; negative values reverse the flow direction. Default 0.2, range -100..100. |
| `turbulence_x` | Turbulence X | float | 25 | 0..100 | Turbulence | Amplitude of turbulent displacement along X. Default 25, range 0..100. |
| `vary_turbulence_x` | Vary Turbulence X | float | 15 | 0..100 | Turbulence | Per-speck variation of Turbulence X amplitude. Default 15, range 0..100. |
| `turbulence_y` | Turbulence Y | float | 25 | 0..100 | Turbulence | Amplitude of turbulent displacement along Y. Default 25, range 0..100. |
| `vary_turbulence_y` | Vary Turbulence Y | float | 15 | 0..100 | Turbulence | Per-speck variation of Turbulence Y amplitude. Default 15, range 0..100. |
| `turbulence_z` | Turbulence Z | float | 0 | 0..100 | Turbulence | Amplitude of turbulent displacement along Z (depth); 0 disables depth turbulence. Default 0, range 0..100. |
| `vary_turbulence_z` | Vary Turbulence Z | float | 5 | 0..100 | Turbulence | Per-speck variation of Turbulence Z amplitude. Default 5, range 0..100. |
| `turb_octaves` | Turb Octaves | int | 2 | 1..6 | Turbulence | Number of harmonic octaves summed in the per-speck turbulence field; more octaves add finer motion detail. Integer default 2; clean-room capped 1..6 (documented 1..10). |
| `flicker_amp` | Flicker Amp | float | 0 | 0..8 | Flicker | Amount of brightness variation for flickering specks; 0 disables flicker. Default 0, range 0..8. |
| `flicker_speed` | Flicker Speed | float | 40 | 0..1000 | Flicker | How fast flickering specks vary in brightness. Default 40, range 0..1000. |
| `flicker_randomness` | Flicker Randomness | float | 0.5 | 0..1 | Flicker | How dissimilar each speck's flicker is from its neighbours: 0 makes all specks flicker in unison, 1 makes each speck independent. Default 0.5, range 0..1. |
| `flicker_octaves` | Flicker Octaves | int | 2 | 1..6 | Flicker | Number of harmonic octaves summed in the flicker waveform. Integer default 2; clean-room capped 1..6 (documented 1..10). |
| `coverage_percent` | Coverage Percent | float | 30 | 0..100 | Flicker | Percentage of specks that flicker; 0 means none flicker and 100 means all flicker. Default 30, range 0..100. |
| `depth_blur_amount` | Depth Blur Amount | float | 0 | 0..100 | Depth Blur | Softens specks by widening and dimming them the farther they are from Focus Depth relative to Depth Of Field; 0 keeps every speck sharp. Default 0, range 0..100. |
| `focus_depth` | Focus Depth | float | 50 | 0..100 | Depth Blur | Depth that stays in focus as a percentage of Box Depth (0 = Near Plane, 100 = far plane). Default 50, range 0..100. |
| `depth_of_field` | Depth Of Field | float | 10 | 0..100 | Depth Blur | Range around Focus Depth (percentage of Box Depth) where specks remain in focus; outside it Depth Blur Amount takes effect. Default 10, range 0..100. |
| `use_matte_for` | Use Matte For | enum | Brightness | Brightness / Occlusion / Flicker | Matte | What the optional Matte input does: Brightness scales speck brightness and tints colour per channel; Occlusion hides specks where the matte is white; Flicker limits flicker to bright matte regions. Default Brightness. |
| `blur_matte` | Blur Matte | float | 0 | 0..100 | Matte | Blurs the Matte input before use (5-tap cross when above 0.05); no effect without a matte input. Default 0, range 0..100. |
| `invert_matte` | Invert Matte | bool | false | — | Matte | Inverts the Matte input so the matte is treated as black where it was white. Default off. |
| `matte_type` | Matte Type | enum | Luma | Luma / Color / Alpha | Matte | How the Matte input is read: Luma uses Rec.709 luminance of straight RGB, Color keeps the RGB colour for Brightness scaling/tinting, Alpha uses matte alpha. Default Luma. |

## Inputs and output

- **`matte`** (role `matte`, optional): Optional Matte clip (--effect-input matte=<png>). Read according to matte_type (Luma, Color or Alpha), optionally blurred by blur_matte and inverted by invert_matte, then applied according to use_matte_for: Brightness scales/tints speck brightness, Occlusion hides specks where the matte is white, Flicker limits flicker to bright matte regions.
- **Output**: formats ["rgba8"], dimensions "same", premultiplied RGBA8.

## Presets

- **`classic_dust`**: Documented Sapphire defaults: 200 grey specks (Size 3.12, Brightness 0.75, Color 0.5), Near Plane 30, Box Depth 500, Field Of View 90, gentle drift and 30% flicker coverage.
- **`golden_motes`**: Warm golden dust motes with hue/saturation variation, stronger flicker and a soft diagonal drift.
- **`snow_storm`**: Many soft cool-white flakes drifting left-down with depth drift and strong turbulent swirl.
- **`bokeh_fireflies`**: Few large, very soft warm specks with strong independent flicker, shallow depth blur and lively turbulence.
- **`slow_ember_ash`**: Slow rising reddish ember specks with depth drift, reverse turbulence and dim individual flicker.
- **`dof_cinematic_dust`**: Cinematic depth-of-field dust: a few large out-of-focus near specks and many sharp distant ones with slow drift.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --frames 0:120 `
  --effect-plugin com.themikudev.mainfx.sapphire_dust --effect-preset classic_dust `
  --effect-params '{"number_of_points": 200}' --session-id <ID> --json
```

Supply optional inputs with repeatable `--effect-input name=path.png` flags.
Presets are applied first and `--effect-params` overrides are layered on top; see SKILL.md for recommended ranges.
