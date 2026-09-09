# RotatablePolygon Class

**Package:** `graphics` &nbsp;•&nbsp; **Extends:** [`Polygon`](Polygon)

## Overview

`RotatablePolygon` is a [`Polygon`](Polygon) that additionally supports rotation around its
centroid. It's castable to a plain `Polygon`, which just means treating it as a normal
polygon with no ability to rotate. Rotation always applies to the polygon's original,
un-rotated vertex positions, so repeated calls to `rotate()` set an absolute cumulative
angle rather than compounding floating-point drift.

Inherits `setFill`, `setOutline`, `setWidth`, `getWidth`, `setSmooth`, `isSmooth`,
`getXCords`, `getYCords`, `draw`, and `undraw` from [`Polygon`](Polygon).

## Constructors

### `RotatablePolygon(Point[] p)`
Constructs a rotatable polygon from an array of vertices. The centroid of these points
becomes the pivot for future `rotate()` calls.

| Parameter | Description |
|---|---|
| `p` | The vertices of the polygon, in order |

### `RotatablePolygon(RotatablePolygon other)`
Copy constructor. Creates a new, undrawn polygon with the same current vertices, original
(un-rotated) vertices, center, and rotation angle as `other`.

## Methods

| Method | Description |
|---|---|
| `Point getCenter()` | Returns the pivot point rotation is applied around. |
| `void rotate(double degree)` | Rotates the polygon to an absolute angle that is `degree` degrees further than its current cumulative rotation, pivoting around the center. |
| `Point[] getOriginalPoints()` | Returns the polygon's vertices in their original, un-rotated positions. |
| `Point[] getPoints()` | *(inherited)* Returns the polygon's current (possibly rotated) vertices. |
| `void move(double dx, double dy)` | Moves the polygon (and its rotation pivot) instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves the polygon over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves the polygon using a specific [easing style/direction](Animations). |

## Example

```java
Point[] points = {
    new Point(200, 150),
    new Point(250, 200),
    new Point(200, 250),
    new Point(150, 200)
};
RotatablePolygon diamond = new RotatablePolygon(points);
diamond.setFill(Color.ORANGE);
diamond.draw(window);

// Spin it a little more every frame
diamond.rotate(2);
```

## See Also

* [Polygon](Polygon) — the base class, without rotation support
