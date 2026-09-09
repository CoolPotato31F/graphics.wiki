# Rectangle Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`Rectangle` represents an axis-aligned rectangle defined by two opposite corner
[`Point`](Point)s, with an optional fill color, outline color, and outline width.

## Constructors

### `Rectangle(Point p1, Point p2)`
Constructs a rectangle from two opposite corner points. The points may be given in any
order — they're normalized internally so `p1` is always the top-left corner and `p2` the
bottom-right.

| Parameter | Description |
|---|---|
| `p1` | One corner of the rectangle |
| `p2` | The opposite corner of the rectangle |

### `Rectangle(Rectangle other)`
Copy constructor. Creates a new, undrawn rectangle with the same corners and styling as `other`.

## Methods

| Method | Description |
|---|---|
| `Point getP1()` | Returns the top-left corner. |
| `Point getP2()` | Returns the bottom-right corner. |
| `Point getCenter()` | Returns the rectangle's center, computed fresh each call. |
| `Point getSize()` | Returns the rectangle's width/height packed into a `Point` (x = width, y = height). |
| `void setFill(Color color)` | Fills the rectangle with a color. Leave unset for no fill. |
| `void setOutline(Color color)` | Sets the outline color. Default is `Color.BLACK`. |
| `void setWidth(int width)` | Sets the outline width. Default is `1`. |
| `int getWidth()` | Returns the current outline width. |
| `void setSmooth(boolean smooth)` | `true` (default) for rounded corners on the stroke, `false` for sharp/mitered. Purely cosmetic. |
| `boolean isSmooth()` | Returns whether the outline currently uses rounded corners. |
| `void move(double dx, double dy)` | Moves the rectangle instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves the rectangle over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves the rectangle using a specific [easing style/direction](Animations). |
| `void draw(GraphWin canvas)` | Draws the rectangle on the given window. |
| `void undraw()` | Removes the rectangle from its window. |

## Example

```java
Rectangle rect = new Rectangle(new Point(50, 50), new Point(200, 150));
rect.setFill(Color.CYAN);
rect.setOutline(Color.BLACK);
rect.setWidth(2);
rect.draw(window);
```

## See Also

* [Oval](Oval) — the same bounding-box idea, drawn as an ellipse instead
* [Polygon](Polygon) — for shapes with more than 4 corners
