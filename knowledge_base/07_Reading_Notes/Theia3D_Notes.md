# Theia3D Notes

## Public Implementation Pattern

Theia3D is publicly described as:

```text
multi-camera video
-> deep 2D landmark detection
-> triangulated 3D landmarks
-> scaled subject-specific skeletal model
-> inverse kinematic fitting
-> segment pose matrices
```

## Key Lesson

Theia3D's public description supports the idea that useful markerless biomechanics needs more than sparse joint centers.

The project should take the same lesson but extend it:

```text
many landmarks / anchors
+ segment pose
+ epipolar confidence
+ 3DGS/GART render-back consistency
+ OpenSim/Vicon pitching validation
```

## Sources

- https://www.theiamarkerless.com/faq/how-does-theia3d-work
- https://docs.theiamarkerless.com/theia3d-documentation/getting-started/theia3d-basics
- https://docs.theiamarkerless.com/theia3d-documentation/theia-model-description
- https://docs.theiamarkerless.com/theia3d-documentation/theia-model-description/model-faqs

