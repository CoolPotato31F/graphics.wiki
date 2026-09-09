# EasingStyle Enum

**Package:** `graphics`

## Overview

`EasingStyle` selects the shape of the acceleration curve used by a timed
[`move(dx, dy, time, style, direction)`](Animations) call — how an animation speeds up or
slows down over its duration, rather than moving at a constant rate.

## Values

| Value | Description |
|---|---|
| `LINEAR` | Constant speed throughout — no easing. |
| `SINE` | Gentle acceleration, based on a sine curve. |
| `QUAD` | Accelerates roughly with the square of progress. |
| `CUBIC` | Stronger acceleration than `QUAD` (cubed progress). |
| `QUART` | Stronger still (progress to the 4th power). |
| `QUINT` | The strongest polynomial curve (progress to the 5th power). |
| `EXPONENTIAL` | Very slow start, then a sharp, exponential ramp-up. |
| `CIRCULAR` | Follows a quarter-circle arc. |
| `BACK` | Slightly overshoots past the target before/after settling, for a "wind-up" feel. |
| `ELASTIC` | Springs past the target and oscillates before settling, like a rubber band. |
| `BOUNCE` | Bounces to a stop, like a dropped ball. |

Used together with [`EasingDirection`](EasingDirection) to control which end of the
animation the curve applies to.

## Example

```java
circle.move(0, 200, 1.0, EasingStyle.ELASTIC, EasingDirection.OUT);
```

## See Also

* [Animations](Animations) — overview of the timed `move()` pattern
* [EasingDirection](EasingDirection) — `IN` / `OUT` / `INOUT`
