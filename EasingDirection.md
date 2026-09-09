# EasingDirection Enum

**Package:** `graphics`

## Overview

`EasingDirection` selects which end of an animation an [`EasingStyle`](EasingStyle)'s curve
applies to, for a timed [`move(dx, dy, time, style, direction)`](Animations) call.

## Values

| Value | Description |
|---|---|
| `IN` | The curve applies at the **start** of the animation — it begins slow and speeds up. |
| `OUT` | The curve applies at the **end** of the animation — it starts fast and eases to a stop. |
| `INOUT` | The curve applies at **both** ends — slow start, fast middle, slow finish. |

## Example

```java
// Starts fast, eases gently into its final position
circle.move(0, 200, 1.0, EasingStyle.CUBIC, EasingDirection.OUT);

// Slow start and slow finish, fast in the middle
circle.move(0, 200, 1.0, EasingStyle.CUBIC, EasingDirection.INOUT);
```

## See Also

* [Animations](Animations) — overview of the timed `move()` pattern
* [EasingStyle](EasingStyle) — the full list of curve shapes
