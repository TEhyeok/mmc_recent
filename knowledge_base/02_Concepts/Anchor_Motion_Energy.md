# Anchor Motion Energy

## Definition

Anchor motion energy summarizes how much a segment's anchors move frame to frame.

Simple proxy:

```text
energy[t] = normalized_velocity[t] + normalized_acceleration[t]
```

## Intended Use

Motion energy controls smoothing strength.

```text
high energy -> preserve raw peak more
low energy  -> smooth jitter more
```

## Important Rule

High motion energy should weaken smoothing, not strengthen it.

This is especially important around pitching events such as FC, MER, and BR.

## V1 Lesson

The v1 candidate reduced jitter strongly but preserved only 92.5% of speed peaks. For pitching, this is too aggressive.

