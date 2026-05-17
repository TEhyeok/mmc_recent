# Segment-Local Axes

## Problem

Joint centers provide positions, but rotations around a segment's long axis can remain ambiguous.

This is critical in pitching:

- Shoulder external rotation
- Humerus axial rotation
- Forearm pronation/supination
- Wrist/hand orientation

## Segment Axis Definition

Each segment should carry a local frame:

```text
long axis       = proximal-to-distal anatomical direction
short axis      = surface/landmark direction that prevents flipping
principal axis  = PCA or anchor-derived orientation cue
```

## Why It Helps

Dense anchors on a segment surface provide enough spatial distribution to observe orientation changes that sparse joint centers cannot.

## Relationship To Theia3D

Theia3D publicly describes many landmarks and 17 rigid segments with 4x4 pose matrices. This supports the same conceptual direction: segment pose is richer than joint center position.

