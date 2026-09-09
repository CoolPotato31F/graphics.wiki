# Oval Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`Oval` represents an ellipse inscribed in a bounding box defined by two corner
[`Point`](Point)s, with an optional fill color, outline color, and outline width.

## Constructors

### `Oval(Point p1, Point p2)`
Constructs an oval inscribed in the bounding box defined by two corner points. The points
may be given in any order — they're normalized internally so `p1` is always the top-left
corner and `p2` the bottom-right.

| Parameter | Description |
|---|---|
| `p1` | One corner of the bounding box |
| `p2` | The opposite corner of the bounding box |

### `Oval(Oval other)`
Copy constructor. Creates a new, undrawn oval with the same bounding box and styling as `other`.

## Methods

| Method | Description |
|---|---|
| `Point getP1()` | Returns the top-left corner of the bounding box. |
| `Point getP2()` | Returns the bottom-right corner of the bounding box. |
| `Point getCenter()` | Returns the oval's center, computed fresh each call. |
| `Point getSize()` | Returns the bounding box's width/height packed into a `Point` (x = width, y = height). |
| `void setFill(Color color)` | Fills the oval with a color. Leave unset for no fill. |
| `void setOutline(Color color)` | Sets the outline color. Default is `Color.BLACK`. |
| `void setWidth(int width)` | Sets the outline width. Default is `1`. |
| `int getWidth()` | Returns the current outline width. |
| `void setSmooth(boolean smooth)` | `true` (default) for rounded stroke caps/joins, `false` for sharp/square. |
| `boolean isSmooth()` | Returns whether the outline currently uses rounded caps/joins. |
| `void move(double dx, double dy)` | Moves the oval instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves the oval over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves the oval using a specific [easing style/direction](Animations). |
| `void draw(GraphWin canvas)` | Draws the oval on the given window. |
| `void undraw()` | Removes the oval from its window. |

## Example

```java
Oval oval = new Oval(new Point(30, 350), new Point(180, 450));
oval.setFill(Color.YELLOW);
oval.setWidth(10);
oval.setOutline(Color.BLUE);
oval.draw(window);
```

## See Also

* [Rectangle](Rectangle) — the same bounding-box idea, drawn as a rectangle instead
