# Line Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`Line` represents a straight segment between two [`Point`](Point)s, with a configurable
width, color, and line style (solid, dotted, or dashed).

## Constructors

### `Line(Point p1, Point p2)`
Constructs a line between two points.

| Parameter | Description |
|---|---|
| `p1` | The starting point of the line |
| `p2` | The ending point of the line |

### `Line(Line other)`
Copy constructor. Creates a new, undrawn line with the same endpoints and styling as `other`.

## Methods

| Method | Description |
|---|---|
| `Point getP1()` | Returns the first (start) point. |
| `Point getP2()` | Returns the second (end) point. |
| `void setP1(Point point)` | Replaces the first point. |
| `void setP2(Point point)` | Replaces the second point. |
| `int getWidth()` | Returns the current line thickness. |
| `void setWidth(int width)` | Sets the line thickness. Default is `1`. |
| `void setOutline(Color color)` | Sets the line's color. Default is `Color.BLACK`. |
| `void setType(String type)` | Sets the line style: `"solid"`, `"dotted"`, or `"dashed"`. Throws `IllegalArgumentException` for any other value. |
| `double getLength()` | Returns the distance between the two endpoints. |
| `void move(double dx, double dy)` | Moves both endpoints instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves both endpoints over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves both endpoints using a specific [easing style/direction](Animations). |
| `void draw(GraphWin canvas)` | Draws the line on the given window. |
| `void undraw()` | Removes the line from its window. |

## Example

```java
Line line = new Line(new Point(450, 123), new Point(350, 150));
line.setWidth(4);
line.setType("dashed");
line.setOutline(Color.BLUE);
line.draw(window);
```

## See Also

* [Point](Point) — the endpoints a `Line` connects