# OpenSim and Vicon Gate Notes

## Why OpenSim/Vicon Gates Matter

Markerless output can look visually plausible while producing wrong biomechanical angles.

Therefore, final validation should include:

- OpenSim marker RMS.
- IK convergence.
- Vicon waveform RMSE.
- Correlation over normalized pitch cycle.
- Event-frame values.

## Current Environment Note

Some local environments may not expose `opensim` or `opensim_python` in the shell. If OpenSim is unavailable, generate TRC and setup XML first, then run IK in an environment with OpenSim installed.

## Reporting Rule

If OpenSim rerun is not available, report pre-IK diagnostics separately from true IK/Vicon results.

