# Babylon-SO101

A Babylon.js page that shows the SO-101 follower arm in 3D and moves it with sliders.

- Left: dark-mode switch (dark by default), POSE 1 / 2 / 3 / RESET, gripper switch, one slider per joint (degrees, limits from the URDF).
- Right: the arm. Drag to rotate, wheel to zoom.
- `?pose=1..3` in the URL starts in a pose. `?dump` writes the gripper_link position (URDF frame) into the page for checks.

## Files

- `index.html` - the page (Babylon.js 7.30.0 from jsDelivr).
- `robot.js` - link / joint data, generated from `so101_new_calib.urdf`.
- `assets/*.stl` - the 13 mesh files used by the follower arm.

## Check

(1) The gripper_link position matched MuJoCo (`so101_new_calib.xml`) for RESET, POSE 1, POSE 2, POSE 3 (below 1 mm, except POSE 1: the elbow slider stops at 96 degrees). (2) The picture was compared with a MuJoCo render from the same view (RESET and POSE 3). Babylon's STL loader swaps Y and Z (and mirrors the part); `unswapYZ()` in `index.html` undoes it. Colors are the MuJoCo colors (parts yellow, STS3215 motors dark gray).

## Source of the model

STL files and URDF: [TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) (Apache License 2.0). SO-101 is their design.

## Publish

GitHub Pages: Settings > Pages > Deploy from a branch > `main` / `(root)`.
