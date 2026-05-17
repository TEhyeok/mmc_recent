# Experiment Map

## Completed / Drafted Experiments

| Experiment | Purpose | Status |
|---|---|---|
| Anchor motion energy what-if | Check whether segment-specific smoothing preserves fast motion and reduces jitter | Draft result exists |
| Markerless gap filling strategy | Translate Vicon rigid/pattern/cycle fill into markerless dense-anchor logic | Draft result exists |
| Set002 segment axis gapfill motion v1 | Apply segment-local gap and motion smoothing to real set_002 TRC | First result exists |

## Next Experiment

`set002_segment_axis_gapfill_motion_v2`

Goal:

- Reduce jitter without killing pitching peaks.
- Preserve high-energy forearm/upper-arm/hand speed peaks.
- Use stronger smoothing only for low-energy pelvis/thigh jitter.

Target:

- Peak retention above 97%.
- p95 acceleration reduction of at least 15-20% versus source.
- p95 segment axis jump lower than source.

