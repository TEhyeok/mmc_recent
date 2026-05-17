# Markerless Gap Filling

## Vicon Analogy

Vicon commonly uses:

- Rigid fill
- Pattern fill
- Cycle fill

The markerless equivalent should operate on confidence-weighted dense anchors, not raw marker labels.

## Markerless Translation

| Vicon idea | Markerless equivalent |
|---|---|
| Rigid fill | Segment-local anchor frame predicts missing anchors |
| Pattern fill | Neighbor anchors and correlated segments predict trajectory |
| Cycle fill | Event-phase or repeated-trial prior, if available |
| Visual check | 3DGS/GART render-back consistency |

## Gap Detector

```text
gap = low visibility
   OR high epipolar error
   OR high reprojection error
   OR high render-back residual
```

## Acceptance Gate

```text
accept = epipolar consistency
       + segment axis stability
       + render-back consistency
       + OpenSim marker RMS
```

