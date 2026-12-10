# Facial Landmark Coordinate Normalization & Head-Pose Correction Notes

Raw 2D pixel coordinates returned by face-mesh detectors vary dramatically with camera focal length, subject distance, and slight head roll or yaw. Measuring consistent facial proportions requires transforming landmarks into a scale- and rotation-invariant coordinate frame first.

## 1. Interpupillary Distance (IPD) as a Scale-Invariant Baseline

In computational [facial recognition](https://en.wikipedia.org/wiki/Facial_recognition_system) and [anthropometry](https://en.wikipedia.org/wiki/Anthropometry), dividing Euclidean landmark distances by the interpupillary baseline removes zoom and resolution variance:

1. **Roll alignment:** Compute the angle `theta = atan2(rightEye.y - leftEye.y, rightEye.x - leftEye.x)` and rotate all landmarks by `-theta` around the midpoint between the pupils.
2. **Yaw & pitch gating:** Reject or flag measurements whenever estimated head yaw exceeds `±12°` or pitch exceeds `±10°`, because 2D foreshortening skews cheek-to-jaw ratios and horizontal thirds.
3. **Focal-length awareness:** Wide-angle smartphone front cameras held under `35 cm` exaggerate central nose projection relative to ear and temple width.

### Measurement Stability Checklist

| Capture Factor | Safe Tolerance | Effect When Violated |
| :--- | :--- | :--- |
| Camera distance | `>= 1.0 m` (50mm+ equiv.) | Barrel distortion inflates mid-face width |
| Head roll / yaw | `<= ±5°` roll, `<= ±10°` yaw | False asymmetry between left/right hemi-faces |
| Expression state | Neutral relaxed jaw | Smiling elevates malar landmarks & widens mouth ratio |

## 2. Research Background & Methodology Reference

For an accessible overview of academic facial-proportion literature, symmetry metrics, and what objective measurements can and cannot capture, see the [Facetrix facial proportion research guide](https://facetrix.org/guides/attractiveness-research).
