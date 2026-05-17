# Current Findings

## Direction Is Correct

The project should continue with 3DGS + epipolar geometry.

Reason:

- Epipolar geometry gives multi-view correspondence confidence.
- Dense anchors give more rotation evidence than sparse joint centers.
- Segment-local axes make rotation measurable.
- 3DGS/GART can re-observe uncertain or occluded anchors.
- OpenSim/Vicon gates keep the result biomechanical.

## Main Risk

Over-smoothing.

In pitching, sharp peaks are not always noise. They often represent the actual biomechanical event.

## Best Current Claim

> Segment-local dense anchors with epipolar and render-back consistency can improve rotation-aware markerless motion capture for high-speed baseball pitching.

## Not Yet Proven

- Superiority over Theia3D.
- Generalization across subjects/trials.
- OpenSim IK improvement for all high-priority variables.
- Robust forearm/hand orientation in occluded high-speed windows.

