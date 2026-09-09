# Polygon Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`Polygon` represents a shape defined by an arbitrary, ordered list of
[`Point`](Point) vertices, with an optional fill color, outline color, and outline width.

For a polygon that can also be rotated in place, see [`RotatablePolygon`](RotatablePolygon).

## Constructors

### `Polygon(Point[] p)`
Constructs a polygon from an array of vertices, in order.

| Parameter | Description |
|---|---|
| `p` | The vertices of the polygon, in order |

### `Polygon(Polygon other)`
Copy constructor. Creates a new, undrawn polygon with the same vertices and styling as `other`.

## Methods

| Method | Description |
|---|---|
| `Point[] getPoints()` | Returns the polygon's vertices. |
| `int[] getXCords()` | Returns the x-coordinates of all vertices, in order. |
| `int[] getYCords()` | Returns the y-coordinates of all vertices, in order. |
| `void setFill(Color color)` | Fills the polygon with a color. Leave unset for no fill. |
| `void setOutline(Color color)` | Sets the outline color. Default is `Color.BLACK`. |
| `void setWidth(int width)` | Sets the outline width. Default is `1`. |
| `int getWidth()` | Returns the current outline width. |
| `void setSmooth(boolean smooth)` | `true` (default) for rounded corners on the stroke, `false` for sharp/mitered — useful when a tight vertex angle would otherwise spike outward. |
| `boolean isSmooth()` | Returns whether the outline currently uses rounded corners. |
| `void move(double dx, double dy)` | Moves every vertex instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves every vertex over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves every vertex using a specific [easing style/direction](Animations). |
| `void draw(GraphWin canvas)` | Draws the polygon on the given window. |
| `void undraw()` | Removes the polygon from its window. |

## Example

```java
Point[] points = {
    new Point(350, 230),
    new Point(375, 300),
    new Point(245, 385)
};
Polygon poly = new Polygon(points);
poly.setWidth(10);
poly.setFill(Color.MAGENTA);
poly.draw(window);
```

## See Also

* [RotatablePolygon](RotatablePolygon) — a `Polygon` subclass that adds `rotate()`
