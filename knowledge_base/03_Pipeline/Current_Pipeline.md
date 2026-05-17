# Current Pipeline

## System View

```text
7-view 240 Hz RGB
-> segmentation and crop
-> SAM3D/MHR mesh and landmarks
-> dense surface anchors
-> per-view 2D observations
-> epipolar confidence
-> triangulated 3D anchors
-> segment-local axes
-> markerless gap fill
-> motion-energy adaptive smoothing
-> virtual OpenSim markers
-> TRC
-> OpenSim IK
-> Vicon waveform validation
```

## Data Priority

1. Multi-view video and calibration.
2. Dense anchors and epipolar confidence.
3. OpenSim-compatible virtual marker trajectories.
4. Vicon/OpenSim reference signals.

## Design Principle

Every visual or geometry module must eventually improve a downstream biomechanical metric.

