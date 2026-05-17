# Theia3D Public Implementation Reference

## What Is Publicly Known

Public Theia3D documents describe this high-level structure:

```text
synchronized multi-camera video
-> 2D landmark detection with deep learning
-> multi-view triangulation
-> subject-specific skeletal model scaling
-> inverse kinematic model fitting
-> 17 rigid segment pose estimates
```

Newer public documentation describes 124 body keypoints in Theia3D Axiom v2024 onward. Earlier papers often describe 51 salient features.

## Why This Matters

Theia3D is not just sparse joint detection. It uses enough landmarks and a segment model to estimate segment position and orientation.

This supports the current research direction:

```text
joint center prior
+ surface/anatomical/technical landmarks
+ segment pose fitting
```

## Project Takeaway

For this project, OpenPose/MediaPipe/Sapiens-style joint centers should be treated as initialization, not final biomechanical output.

The final output should be segment-aware and validated through OpenSim/Vicon.

## Sources

- https://www.theiamarkerless.com/faq/how-does-theia3d-work
- https://docs.theiamarkerless.com/theia3d-documentation/getting-started/theia3d-basics
- https://docs.theiamarkerless.com/theia3d-documentation/theia-model-description
- https://docs.theiamarkerless.com/theia3d-documentation/theia-model-description/model-faqs

