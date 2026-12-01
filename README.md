# Babylon-SO101

A Babylon.js page that shows the SO-101 follower arm in 3D and moves it with sliders.

- Left: dark-mode switch, POSE 1 / 2 / 3 / RESET, gripper switch, one slider per joint (degrees, limits from the URDF).
- Right: the arm. Drag to rotate, wheel to zoom.
- `?pose=1..3` in the URL starts in a pose. `?dump` writes the gripper_link position (URDF frame) into the page for checks.

## Files

- `index.html` - the page (Babylon.js 7.30.0 from jsDelivr).
- `robot.js` - link / joint data, generated from `so101_new_calib.urdf`.
- `assets/*.stl` - the 13 mesh files used by the follower arm.

## Check

The gripper_link position of this page matched MuJoCo (`so101_new_calib.xml`) for the four poses RESET, POSE 1, POSE 2, POSE 3 (differences below 1 mm, except POSE 1 where the elbow slider is limited to 96 degrees).

## Source of the model

STL files and URDF: [TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) (Apache License 2.0). SO-101 is their design.

## Publish

GitHub Pages: Settings > Pages > Deploy from a branch > `main` / `(root)`.
