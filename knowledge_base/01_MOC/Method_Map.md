# Method Map

## Main Method

```text
3DGS / GART / neural rendering
+ epipolar multi-view geometry
+ dense surface anchors
+ segment-local axes
+ gap-aware temporal filtering
-> OpenSim-compatible marker trajectory
-> IK and Vicon waveform validation
```

## Why This Is Not Just Pose Estimation

Joint estimators such as OpenPose, MediaPipe, and Sapiens are useful as position priors. They are not enough for high-speed pitching because the clinically important signals are often rotational:

- Shoulder external rotation
- Forearm pronation/supination
- Hand orientation
- Trunk rotation
- Pelvis rotation
- Lead knee timing and stability

## Research Hypothesis

Dense anchors attached to segment-local coordinate frames can provide stronger rotation evidence than sparse joint centers.

## 3DGS Role

3DGS/GART should be used as a re-observation module:

```text
anchor candidate
-> render from each camera
-> compare RGB / mask / edge / optional depth
-> update anchor confidence
-> accept, reject, or gap-fill
```

The target is not photorealistic rendering. The target is better biomechanical trajectory.

