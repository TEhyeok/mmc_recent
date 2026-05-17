# Pipeline Map

## Current Pipeline Skeleton

```text
7-camera 240 Hz pitching video
-> segmentation / pitcher crop
-> SAM3D or MHR surface/keypoint estimate
-> dense surface anchor extraction
-> per-view 2D anchor projection
-> epipolar correspondence and confidence
-> 3D anchor triangulation
-> segment-local axis construction
-> motion-energy-aware smoothing
-> markerless gap filling
-> virtual OpenSim markers
-> OpenSim IK
-> Vicon waveform comparison
```

## Important Gate Order

1. Multi-view visibility and epipolar residual.
2. Reprojection residual.
3. Segment length and axis stability.
4. Motion peak retention.
5. OpenSim marker RMS.
6. Vicon/OpenSim waveform RMSE and correlation.

## Why Gate Order Matters

Early geometry gates can reject impossible observations. They cannot prove biomechanical correctness. Final success must be checked downstream with OpenSim/Vicon metrics.

