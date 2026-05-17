# Set002 V2 Plan

## Problem From V1

V1 reduced trajectory roughness but over-smoothed high-speed motion.

Key issue:

```text
speed peak retention = 92.5%
```

For pitching, this is too low.

## Goal

Build `set002_segment_axis_gapfill_motion_v2`.

## V2 Rule

```text
high motion energy -> alpha closer to raw/source
low motion energy  -> alpha closer to smoothed/predicted
```

## Suggested Segment Policy

| Segment | Policy |
|---|---|
| Upper arm | Preserve peaks near MER-BR |
| Forearm | Preserve peaks most aggressively |
| Hand | Preserve orientation and speed peaks |
| Pelvis | Smooth low-energy jitter |
| Thigh/shank | Smooth unless event timing is affected |

## Target Metrics

- Peak retention: 97% or higher.
- p95 acceleration reduction: 15-20% or better versus source.
- p95 segment axis jump lower than source.
- Segment length CV no worse than source.
- OpenSim/Vicon waveform not worse than temporal gate.

## Deliverables

- TRC.
- CSV summary.
- JSON summary.
- HTML report.
- Clear pass/fail table.

