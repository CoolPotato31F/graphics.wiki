# Animations

## Overview

Every movable shape in this library — [`Point`](Point), [`Line`](Line), [`Circle`](Circle),
[`Oval`](Oval), [`Rectangle`](Rectangle), [`Polygon`](Polygon),
[`RotatablePolygon`](RotatablePolygon), [`Image`](Image), [`SkewedImage`](SkewedImage),
[`Text`](Text), and [`PixelCanvas`](PixelCanvas) — shares the same three `move()` overloads:

| Overload | Behavior |
|---|---|
| `move(double dx, double dy)` | Moves instantly by `(dx, dy)`. |
| `move(double dx, double dy, double time)` | Smoothly moves by `(dx, dy)` over `time` seconds, using linear easing. |
| `move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves by `(dx, dy)` over `time` seconds, using the given easing curve. |

Timed moves are non-blocking — calling `move(dx, dy, time, ...)` starts the animation and
returns immediately; your program keeps running (and should keep calling
`GraphWin.update()` in its loop) while the object animates in the background. Calling
`move()` again on the same object before a previous animation finishes replaces it rather
than fighting it.

## Easing

An easing curve controls *how* an animation accelerates/decelerates over its duration,
rather than moving at a constant speed. It's made of two parts:

* **[`EasingStyle`](EasingStyle)** — the shape of the curve: `LINEAR`, `SINE`, `QUAD`,
  `CUBIC`, `QUART`, `QUINT`, `EXPONENTIAL`, `CIRCULAR`, `BACK`, `ELASTIC`, or `BOUNCE`.
* **[`EasingDirection`](EasingDirection)** — which end of the animation the curve applies
  to: `IN` (starts slow), `OUT` (ends slow), or `INOUT` (both).

## Example

```java
Circle ball = new Circle(new Point(250, 50), 25);
ball.setFill(Color.RED);
ball.draw(window);

// Fall and bounce to a stop over 1.5 seconds
ball.move(0, 300, 1.5, EasingStyle.BOUNCE, EasingDirection.OUT);

while (true) {
    window.update(); // keeps the window responsive while the ball animates
}
```

## See Also

* [EasingStyle](EasingStyle) — the full list of curve shapes
* [EasingDirection](EasingDirection) — `IN` / `OUT` / `INOUT`
* [GraphWin](GraphWin) — `update()` must be called regularly for animations to advance
