# Markerless Gapfill Strategy

## Question

Can Vicon gap filling concepts be applied to markerless motion capture?

## Answer

Yes, if the filled object is a confidence-weighted segment-local anchor, not just a 2D keypoint.

## Strategy

```text
detect gap
-> choose rigid / pattern / cycle prior
-> propose anchor trajectory
-> check epipolar consistency
-> check 3DGS/GART render-back consistency
-> check segment axis stability
-> export OpenSim marker candidate
```

## Role of Neural Rendering

Neural rendering should not be the only loss. It should be a visual re-observation gate used with epipolar and biomechanical constraints.

