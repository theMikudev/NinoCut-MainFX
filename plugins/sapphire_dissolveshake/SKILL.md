---
name: mainfx-sapphire-dissolveshake
description: mainfx-sapphire-dissolveshake usage notes for the NinoCut MainFX suite.
---

# DissolveShake

Use `com.themikudev.mainfx.sapphire_dissolveshake` for a two-input dissolve with repeatable shake. Required image input: `--effect-input to=<image>` (source is outgoing, `to` is incoming).

- `progress` 0..1 (Sapphire Dissolve Percent; NOT 0..100); exact 0 returns source, exact 1 returns `to`. `transition_dir` reverses; `auto_trans=true` ramps by layer frame position.
- `dissolve_speed` (3, 1..10) shortens the clip cross-fade around the midpoint; a `sin(pi*progress)` envelope drives shaking across the full transition. `amplitude` (3, 0..10), `frequency` (10), `seed` (0); X/Y random+wave controls (X Rand 0.2, Y Rand 0.1, waves 0), Z zoom and Tilt rotation (default 0), phases.
- Channels: `red_amplitude`/`green_amplitude`/`blue_amplitude` (1/1/1), `red_phase`/`green_phase`/`blue_phase` (0), `rgb_randomness` (0), `rgb_frequency` (2).
- `motion_blur` (on) averages 3 time taps over `mo_blur_length` (0.5 frames); off = 1 tap. `wrap_x`/`wrap_y` = Reflect (default) | Tile | No. `opacity` = Normal (default) | All Opaque | As Premult. `flip_shake_vertically` negates Y motion.
- Presets: start, quarter, half_defaults, half_no_blur, half_wave, half_rgb_fringe, half_no_wrap, three_quarter, reverse_half, full.
- Limits: direct single pass, max 3 taps and 24 nearest channel reads/pixel, zero lookups at exact endpoints; clean-room value-noise/sine shake, translation = 1% min(w,h) px per unit, zoom = 1% per Z unit, tilt = 1 deg per unit (all x Amplitude * envelope); shared Sapphire framework controls are not exposed. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveshake --effect-preset half_rgb_fringe --effect-input to=shot2.png`.
