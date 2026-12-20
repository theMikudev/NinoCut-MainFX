---
name: mainfx-sapphire_laserbeam
description: mainfx-sapphire_laserbeam usage notes for the NinoCut MainFX suite.
---

# LaserBeam

Use `com.themikudev.mainfx.sapphire_laserbeam` (LaserBeam) to draw a glowing sci-fi laser beam across the current layer (which acts as the background).

- Path: `start` vec2 [-0.444,-0.287], `stop` vec2 [0.111,0.33], `shift` vec2 [0,0] in normalized frame coords (x in [-1,1] across width, 0 = center). `position` 0..2 (default 0.5; 0/1 = nothing drawn) or `use_time=true` with `start_time` (0) and `duration` frames (10). `length` 0.001..4 (0.5), `width` 0.001..1 frame-width diameter (0.01), `perspective` -1..1 (0).
- Look: `laser_shape` = Smooth | Spear | Forward (default) | Backward; `core_color` #ffff00, `edge_color` #ff0000, `color_balance` 0..1 (0.5), `brightness` 0..8 (1), `softness` 0..8 (1), `fade_back`/`fade_front` 0..8 (0), `smooth` 0..4 (0).
- Texture: `breakup` 0..1 (0.05, skips noise at 0); `atmosphere_amp` 0..4 (0), `atmosphere_freq` 0.1..20 (4), `atmosphere_detail` 0..1 (0.8), `atmosphere_seed` 0..1000 (0.123), `atmosphere_speed` -20..20 (1).
- Output: `combine` = Screen (default) | Add | Beam Only; `affect_alpha` 0..4 (1); `opacity` = All Opaque | Normal (default) | As Premult. Optional `mask` input (Luma default / Alpha, `invert_mask`); `blur_mask` and show_* toggles are parity-only.
- Presets: default_red_beam, green_smooth, blue_spear_add, plasma_bolt, time_flight, beam_only, thick_saber.
- Limits: single pass, closed-form beam (no spatial tap loops), nearest single-pixel background read, 1 Breakup noise sample + 2 Atmosphere noise samples only when active. Clean-room approximations: 2D capsule beam with analytic halo (no 3D ray perspective or blur bloom), Perspective = position remap + radius scale.
