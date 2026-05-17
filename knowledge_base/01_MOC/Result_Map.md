# Result Map

## Current Set002 Summary

| Candidate | p95 acceleration | p95 axis jump | speed peak retention |
|---|---:|---:|---:|
| Source | 35.09 mm/frame^2 | 6.43 deg | 100.0% |
| Temporal gate | 34.55 mm/frame^2 | 6.39 deg | 99.4% |
| Axis + gap + motion energy v1 | 24.28 mm/frame^2 | 5.82 deg | 92.5% |

## Interpretation

The v1 candidate is directionally useful because it reduces acceleration spikes and axis jumps.

However, peak retention drops to 92.5%. For baseball pitching this is too aggressive. High-speed peaks are biomechanical signal, not just noise.

## Current Decision

Do not declare v1 a final winner. Treat it as evidence that segment-aware filtering works, then run v2 with weaker smoothing in high-energy regions.

