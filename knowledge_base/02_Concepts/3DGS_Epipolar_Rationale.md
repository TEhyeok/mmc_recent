# 3DGS + Epipolar Rationale

## Core Idea

Epipolar geometry answers:

> Is this anchor observation geometrically consistent across views?

3DGS/GART answers:

> If this 3D body/surface state is true, does it render back to the observed multi-view images?

These two signals are complementary.

## Why Combine Them

Epipolar matching is strong for multi-view correspondence, but it can fail under:

- Occlusion
- Similar local appearance
- Motion blur
- Limb crossing
- Wrong segment assignment

3DGS/GART can provide render-back consistency:

```text
RGB residual
+ mask residual
+ edge residual
+ optional depth residual
-> anchor confidence update
```

## Correct Role of 3DGS

3DGS is not the final research output. It is a correction and validation tool inside a biomechanical pipeline.

Correct:

```text
3DGS render consistency -> better marker trajectory -> OpenSim/Vicon validation
```

Incorrect:

```text
good-looking 3D avatar -> success claim
```

