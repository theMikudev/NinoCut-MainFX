---
name: mainfx-vr-converter
description: mainfx-vr-converter usage notes for the NinoCut MainFX suite.
---

# VR Converter (native After Effects effect)

Use `com.themikudev.mainfx.vr_converter` (catalog `fx-native-vr-converter`) to convert VR footage between VR layouts and re-orient the camera view. It is a custom-output plugin: the output frame size and bounds origin are recomputed from the selected `output_format` and the source frame, and PNG/JPEG/WebP renders are written at the new dimensions.

- Parameters: `input_format` (9 documented formats, default "Equirectangular 2:1"), `output_format` (6 documented formats, default "Equirectangular 2:1"), `tilt_x`, `pan_y`, `roll_z` (-180..180 degrees, default 0, all keyframeable).
- Custom output size from `h = max(1, round(min(sourceW, sourceH) / 2))`, `k = max(1, round(2h / 9))`: Equirectangular 2:1 = 4h x 2h, Equirectangular 16:9 = 16k x 9k, cube-map 3:2 (Facebook/Pano2VR) = 3h x 2h, GearVR 6:1 = 6h x h, Fisheye (FullDome) = 2h x 2h. Bounds origin = round((sourceW - outW)/2), round((sourceH - outH)/2): output frame centered on the source frame.
- Layout definitions: equirect = full 360x180 sphere; cube-map face order GearVR 6:1 [right,left,up,down,front,back], Facebook 3:2 [right,left,up / down,front,back], Pano2VR 3:2 [left,up,right / down,front,back], 4:3 input cross (up at (1,0), left/front/right/back at row 1, down at (1,2)); Fisheye (FullDome) = 180-degree forward hemisphere equidistant disk in a square; 2D Source = 90x90 degree forward gnomonic card; Sphere-map = mirror-ball disk (+Z center, -Z rim). Outside dome/2D regions or back hemisphere is transparent.
- Orientation: sampling ray = Rz(-roll) * Rx(-tilt) * Ry(-pan) * d_out (content rotation Ry(pan) * Rx(tilt) * Rz(roll)); +Pan turns content right, +Tilt brings content from above into view, +Roll rotates the view.
- Presets: equirect_2to1, equirect_2to1_to_16x9, equirect_16x9_to_cube_facebook, cube_facebook_3x2, cube_pano2vr_3x2_tilt, facebook_to_pano2vr, gearvr_strip_6x1, pano2vr_to_gearvr, fisheye_fulldome_tilt, fisheye_to_equirect_roll, cube43_to_equirect, sphere_map_to_fisheye, two_d_source_to_equirect.
- Keyframe `tilt_x`/`pan_y`/`roll_z` for camera pans, tilts and rolls; choose `output_format` for the delivery layout (e.g. GearVR 6:1 strip or FullDome fisheye) and let the plugin resize the canvas. Single shader, at most one bilinear sample per pixel.
