---
name: mainfx-vr-plane-to-sphere
description: mainfx-vr-plane-to-sphere usage notes for the NinoCut MainFX suite.
---

# VR Plane to Sphere

Use `com.themikudev.mainfx.vr_plane_to_sphere` to place a 2D element layer (text, logo, graphic with alpha) as a floating card inside a VR equirectangular frame. Output is the equirect VR frame with the card; everything outside the card is transparent, so composite it over VR footage.

- Using it in NinoCut: the effect's source layer is the 2D element; output frame = same pixel size as the element layer (effects cannot resize), so use an element layer at VR frame size or scale/composite accordingly. No background input; layer it over the VR footage.
- Key controls: `frame_layout`, `scale_degrees` (horizontal angular width of the card in degrees, 1..179), `stereo_disparity_degrees` (positive = crossed disparity / pops out; stereo layouts only, ignored in Monoscopic), `feather` (0..100 edge softness), `rotate_source_x/y/z` (tilt/turn/roll the card in 3D; double-sided), `rotate_projection_x/y/z` (move/orbit the card in the sphere: +Y right, +X down, +Z orbit/roll), `horizontal_fov`/`vertical_fov` (360/180 default; 180/180 for VR180).
- Presets: `centered_card`, `tilted_logo`, `left_banner`, `right_poster_rolled`, `stereo_popout_sbs`, `stereo_popout_ou`, `vr180_stereo_ou`, `bottom_caption`.
- Keyframe `stereo_disparity_degrees` for animated 3D pop and `rotate_source_*` for card spin/flip animations; keep `feather` around 8..25 for clean edges.
