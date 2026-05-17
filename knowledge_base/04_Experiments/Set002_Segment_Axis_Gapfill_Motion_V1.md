# Set002 Segment Axis Gapfill Motion V1

## Purpose

Test whether segment-local rigid/pattern prediction, epipolar gap risk, and anchor motion energy can stabilize markerless trajectories.

## Result Summary

| Candidate | p95 acceleration | p95 axis jump | speed peak retention |
|---|---:|---:|---:|
| Source | 35.09 mm/frame^2 | 6.43 deg | 100.0% |
| Temporal gate | 34.55 mm/frame^2 | 6.39 deg | 99.4% |
| Proposed v1 | 24.28 mm/frame^2 | 5.82 deg | 92.5% |

## Positive Finding

V1 reduced p95 acceleration by about 30.8% versus source and reduced segment axis jump.

## Negative Finding

V1 over-smoothed important high-speed peaks.

## Decision

Use v1 as proof of direction, not as a final candidate.

