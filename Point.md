# Point Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`Point` represents a single 2D coordinate. It's the building block for every other shape
(a `Circle`'s center, a `Line`'s endpoints, a `Polygon`'s vertices, etc.), but it's also a
drawable object on its own — a small filled square at its coordinates.

## Constructors

### `Point(double x1, double y1)`
Constructs a point at the given coordinates.

| Parameter | Description |
|---|---|
| `x1` | The x-coordinate of the point |
| `y1` | The y-coordinate of the point |

### `Point(Point other)`
Copy constructor. Creates a new, undrawn point with the same coordinates and styling as `other`.

## Methods

| Method | Description |
|---|---|
| `double getX()` | Returns the x position of the point. |
| `double getY()` | Returns the y position of the point. |
| `void move(double dx, double dy)` | Moves the point instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves the point by `(dx, dy)` over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves the point using a specific [easing style/direction](Animations). |
| `void moveTo(double x, double y)` | Instantly moves the point to an absolute position. |
| `void moveTo(Point p)` | Instantly moves the point to the position of another point. |
| `void setWidth(int width)` | Sets the size (in pixels) of the square drawn for this point. Default is `2`. |
| `void setOutline(Color color)` | Sets the point's fill color. Default is `Color.BLACK`. |
| `Point clone()` | Returns a new `Point` with the same coordinates (not drawn). |
| `void draw(GraphWin canvas)` | Draws the point on the given window. |
| `void undraw()` | Removes the point from its window. |
| `static boolean checkCollisionPointXCircle(Point point, Circle circle)` | Returns `true` if `point` lies inside `circle`. |

## Example

```java
GraphWin window = new GraphWin("Point Demo", 400, 400);

Point p = new Point(100, 100);
p.setWidth(6);
p.setOutline(Color.BLUE);
p.draw(window);

// Move it instantly
p.move(50, 0);

// Then animate it smoothly over 1 second
p.move(0, 100, 1.0, EasingStyle.QUAD, EasingDirection.OUT);
```

## See Also

* [Line](Line) — connects two `Point`s
* [Animations](Animations) — details on the timed `move()` overloads
