# Motion Energy Smoothing What-if

## Question

If motion energy is computed from anchors and smoothing differs by segment, what happens to the graph?

## Expected Behavior

High-energy segments should follow raw signal more closely:

- Forearm
- Upper arm
- Hand

Low-energy segments can be smoothed more aggressively:

- Pelvis
- Thigh
- Torso in stable windows

## Observed Direction

Forearm and upper-arm preserve peaks better with higher adaptive alpha. Pelvis-like low-energy segments can tolerate stronger smoothing.

## Warning

The adaptive rule must be event-aware. High-energy windows near MER-BR should be protected.

