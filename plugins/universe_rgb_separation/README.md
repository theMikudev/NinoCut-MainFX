# RGB Separation (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_rgb_separation`, a clean-room remake of the Maxon / Red Giant **Universe** Distortions effect RGB Separation (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Distortions_rgb-separation.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used.

## Behavior

- **Offset:** `mag = Radius * 0.1 * height/540` px. With Linear on, `dx = mag, dy = 0` (horizontal only, Angle ignored). With Linear off, `dx = mag*cos(Angle), dy = mag*sin(Angle)`.
- **Channel mapping:** green is sampled on the optical axis; red is sampled at `(wx + dx, wy + dy)` so it appears shifted toward `-(dx,dy)`; blue at `(wx - dx, wy - dy)` so it appears shifted toward `+(dx,dy)`. Thus positive Radius moves red left and blue right; negative Radius reverses the split.
- **Distortion:** a shared radial warp around the frame center scales the base sample coordinate by `f = max(1 - 0.35*(Distortion/100)*r^2, 0.05)` where `r^2 = ((x-cx)/(W/2))^2 + ((y-cy)/(H/2))^2`. Positive Distortion stretches edges outward and compresses the center, matching the vendor description (compared at 0 and 70).
- **Early-out:** `|Radius| <= 0.00001` and `Distortion <= 0.00001` copies the source exactly.
- All four samples use nearest-neighbour filtering (`filter 0`) with clamped borders.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| radius | float | 60 | -500..500 | RGB Separation | Primary channel-offset amount. Positive values move red left and blue right of the centered green channel; negative values move red right and blue left; 0 keeps channels aligned. Offset px = Radius * 0.1 * height/540. |
| angle | float | 0 | -180..180 deg | RGB Separation | Direction of the channel offset around the centered green channel when Linear is off; 0 is horizontal, 90 vertical, 45 diagonal. |
| distortion | float | 0 | 0..100 | RGB Separation | Radial warp of the separated channels. Higher values stretch image edges outward while pushing the center slightly away from the viewer (warp factor 1 - 0.35*(Distortion/100)*r^2). |
| linear | bool | true | bool | RGB Separation | On (default): Radius moves channels only on the horizontal axis and Angle is ignored. Off: Radius moves channels along the Angle direction. |

## Inputs and output

No extra inputs; the effect is applied to the source layer.

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| classic_red_blue | Balanced horizontal split: red left, blue right of green. | radius=80, angle=0, distortion=0, linear=true |
| reverse_blue_left | Negative Radius flips the split so red moves right and blue left. | radius=-140, angle=0, distortion=0, linear=true |
| diagonal_prism | Diagonal prism-like separation with mild radial warp. | radius=150, angle=45, distortion=25, linear=false |
| lens_distortion | Distortion pushed to 70 like the vendor comparison with small color fringes. | radius=60, angle=30, distortion=70, linear=false |
| wide_linear_warp | Wide linear separation combined with strong edge stretch. | radius=320, angle=0, distortion=100, linear=true |
| subtle_fringe | Subtle diagonal fringe for live-action footage. | radius=35, angle=-35, distortion=10, linear=false |

## Notes and approximations

- Clean-room from the public help-page description only. The vendor gives no numeric defaults or full ranges except Radius -500..500 (research comparison Distortion 70); the defaults here (Radius 60, Angle 0, Distortion 0, Linear on) and the Distortion 0..100 range are clean-room choices, and the radial warp formula is an approximation of the described look.
- How Angle interacts with Linear is not documented in detail; here Linear on fixes the offset to the horizontal axis and Angle only applies when Linear is off. Alpha follows the green/warped coordinate.
- Fuel: 4 nearest samples per pixel (no loops); very cheap at HD sizes.
