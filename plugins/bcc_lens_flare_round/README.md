# BCC Lens Flare Round

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_flare_round` - a clean-room remake of the Boris FX Continuum 2027 **BCC Lens Flare Round** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Clean-room two-input dissolve-style transition covered by an automatic, softer-looking round flare built from orbiting discs and hollow rings. Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns nearest `to`, before envelope, grade, core or any loop.
2. **Flash envelope & dissolve.** `Flash Ease In/Mid/Out` shape the bell hump `pow(4u(1-u), 1+FlashEaseMid)`. The underlying dissolve uses `D = clamp(0.5 + (t-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`.
3. **Color Group.** Brightness Peak, Contrast Peak and Saturation Peak (100 = neutral) are gain/contrast/saturation factors interpolated from neutral by the flash envelope and applied to the underlying dissolve.
4. **Discs Group.** `discs_count` (clamped 0..12) soft discs orbit the frame center on a golden-angle spiral whose radius expands with the flash envelope and whose angle advances with `time` and transition progress. Radius is `0.055 * min(w,h) * discs_scale * (0.65+0.6*hash2)`, soft fill over q in 0.58..1, tinted `discs_color`, weighted by `discs_intensity`, envelope and per-disc hashed brightness.
5. **Hollows Group.** `hollows_count` (clamped 0..12) counter-rotating soft rings on an outer golden-angle spiral; radius is `0.050 * min(w,h) * hollows_scale * (0.7+0.55*hash1)`, Gaussian ring around q=0.82, tinted `hollows_color`, weighted by `hollows_intensity`, envelope and hash.
6. **Round central flash.** A soft Gaussian glow centered on the frame (`radius ~ 0.205*min(w,h)`) tinted halfway between Discs Color and Hollows Color, amplitude `(0.10 + 0.24*envelope) * clamp((discs_intensity+hollows_intensity)/2, 0, 2)`. It is added with the discs/hollows light over the graded dissolve; light contributes matching alpha (`0.75 * luma`) on transparent frames.

### Clean-room approximations and limitations

- Official documentation lists 16 controls in 4 groups (Disks, Hollows, Color, Animation Tuning) with no defaults, ranges, formulas, placement controls or presets. This clean-room plugin implements the 15 renderable controls and omits the HUD-only `View Ease Curve`.
- No center, element position, orbit speed or seed controls are documented for this simplified transition, so the frame-centered counter-rotating golden-angle spirals, deterministic per-index hash variation, soft-disc/ring shapes and central glow are original clean-room approximations. Discs/Hollows Color are literal single colors; there is no per-element color variance control.
- The flash is additive only (no documented blend or Mix With Original controls), and Brightness/Contrast/Saturation Peak are gain/contrast/saturation factors relative to 100 rather than absolute maxima. Defaults/ranges are clean-room choices.
- Continuum shared host controls are omitted.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `discs_color` | color | #ffe6b8 | color | Disks Group | Color of the soft circular disc elements. |
| `discs_intensity` | float | 55 | 0..300 percent | Disks Group | Opacity of the soft discs. |
| `discs_scale` | float | 1 | 0.1..4 x | Disks Group | Size of the discs. |
| `discs_count` | int | 5 | 0..12 | Disks Group | Number of discs generated during the flash. |
| `hollows_color` | color | #9fd8ff | color | Hollows Group | Color of the soft hollow ring elements. |
| `hollows_intensity` | float | 45 | 0..300 percent | Hollows Group | Opacity of the hollow rings. |
| `hollows_scale` | float | 1 | 0.1..4 x | Hollows Group | Size of the hollow rings. |
| `hollows_count` | int | 4 | 0..12 | Hollows Group | Number of hollow rings generated during the flash. |
| `brightness_peak` | float | 110 | 0..200 percent | Color Group | Maximum brightness applied to the dissolve at flash peak. |
| `contrast_peak` | float | 110 | 0..200 percent | Color Group | Maximum contrast applied to the dissolve at flash peak. |
| `saturation_peak` | float | 105 | 0..200 percent | Color Group | Maximum saturation applied to the dissolve at flash peak. |
| `flash_ease_in` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the flash envelope ramps in. |
| `flash_ease_mid` | float | 0 | 0..100 percent | The Animation Tuning Group | Shapes the rate of change in the middle of the transition. |
| `flash_ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the flash envelope settles out. |
| `dissolve_duration` | float | 100 | 0..100 percent | The Animation Tuning Group | Timing window of the underlying dissolve relative to the round flare flash. |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip, shot B), declared in `effect.inputs` with role `image`.
- Output `rgba8`, dimensions `same` as source; premultiplied RGBA with RGB clamped to output alpha. Nearest sampling (`filter 0`, clamp wrap).
- Exact 0/1 handling: `completion <= 0` copies source; `completion >= 100` returns nearest `to`.

## Presets

Six presets (`soft_orbits`, `golden_discs`, `hollow_rings`, `subtle_flash`, `rebound_flash`, `full`) cover balanced, dense warm discs, cool hollow rings, subtle low-intensity, punchy rebound and exact 100%.

| Preset | Description | Overrides |
| --- | --- | --- |
| `soft_orbits` | Balanced soft discs and hollow rings with a gentle midpoint glow. | `completion`=50, `discs_intensity`=55, `hollows_intensity`=45 |
| `golden_discs` | Dense warm discs with restrained hollow rings. | `completion`=50, `discs_color`=#ffd27a, `discs_intensity`=90, `discs_scale`=1.3, `discs_count`=8, `hollows_intensity`=25, `hollows_count`=3, `brightness_peak`=118, `contrast_peak`=112 |
| `hollow_rings` | Cool, large hollow rings with faint discs. | `completion`=50, `hollows_color`=#8fd0ff, `hollows_intensity`=90, `hollows_scale`=1.4, `hollows_count`=7, `discs_intensity`=20, `discs_count`=3, `brightness_peak`=112, `contrast_peak`=118 |
| `subtle_flash` | Low-intensity flash with a broad, laid-back dissolve. | `completion`=50, `discs_intensity`=28, `discs_scale`=0.9, `discs_count`=4, `hollows_intensity`=22, `hollows_scale`=0.9, `hollows_count`=3, `flash_ease_in`=20, `flash_ease_out`=30, `dissolve_duration`=100 |
| `rebound_flash` | Out-and-back flash feel with a shorter dissolve window. | `completion`=50, `discs_intensity`=80, `discs_count`=6, `discs_scale`=1.15, `hollows_intensity`=65, `hollows_count`=5, `flash_ease_mid`=25, `dissolve_duration`=75, `brightness_peak`=125, `contrast_peak`=120, `saturation_peak`=115 |
| `full` | Fully on to image. | `completion`=100 |

## Fuel and performance

Single pass, no render buffers, no texture taps beyond the implicit source pixel and one nearest `to` tap. Work is constant plus at most two bounded loops: Discs (`discs_count` clamped 0..12) and Hollows (`hollows_count` clamped 0..12) -> at most 24 element evaluations per active pixel; a loop is skipped when its count is 0 or intensity is 0. Each element uses a few hash1 calls and hypot/exp/trig. No FBM or pass buffers. Endpoints skip all work.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flare_round' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flare_round' --out 'D:\fx\ninocut-fx-test\wave9\bcc_lens_flare_round\plugin.wasm' --no-package --json
```

MIT License.
