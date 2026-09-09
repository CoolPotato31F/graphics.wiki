# Circle Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`Circle` represents a circle defined by a center [`Point`](Point) and a radius, with an
optional fill color, outline color, and outline width.

## Constructors

### `Circle(Point p1, int r)`
Constructs a circle with the given center point and radius.

| Parameter | Description |
|---|---|
| `p1` | The center point of the circle |
| `r` | The radius of the circle |

### `Circle(Circle other)`
Copy constructor. Creates a new, undrawn circle with the same center, radius, and styling as `other`.

## Methods

| Method | Description |
|---|---|
| `Point getCenter()` | Returns the circle's center point. |
| `int getRadius()` | Returns the circle's radius. |
| `void setFill(Color color)` | Fills the circle with a color. Leave unset for no fill. |
| `void setOutline(Color color)` | Sets the outline color. Default is `Color.BLACK`. |
| `void setWidth(int width)` | Sets the outline width. Default is `1`. |
| `void setSmooth(boolean smooth)` | `true` (default) for rounded stroke caps/joins, `false` for sharp/square. |
| `boolean isSmooth()` | Returns whether the outline currently uses rounded caps/joins. |
| `void move(double dx, double dy)` | Moves the circle instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves the circle over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves the circle using a specific [easing style/direction](Animations). |
| `void draw(GraphWin canvas)` | Draws the circle on the given window. |
| `void undraw()` | Removes the circle from its window. |

## Example

```java
Circle circ = new Circle(new Point(245, 180), 55);
circ.setFill(Color.RED);
circ.setWidth(3);
circ.draw(window);
```

## See Also

* [Point](Point) — used as the circle's center
* [Collision](Collision) — general shape-vs-shape collision detection, including `Circle` pairs
