# SkewedImage Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`SkewedImage` maps an image onto an arbitrary quadrilateral, given as four independent
corner [`Point`](Point)s (top-left, top-right, bottom-right, bottom-left). Unlike
[`Image`](Image) — which can only be translated, scaled, or rotated — each corner of a
`SkewedImage` can be dragged anywhere, and the image content stretches/warps to fill
whatever quad the four corners describe.

**Performance note:** when the four corners currently form a parallelogram (including a
plain rectangle, or a shear/rotate of one), rendering takes a cheap, hardware-accelerated
fast path. A true 4-independent-corner warp falls back to a software per-pixel perspective
warp, whose cost scales with the on-screen area of the quad — the result is cached and only
rebuilt when the corners actually move, so a static (or parallelogram-only-animated)
`SkewedImage` is cheap regardless.

Multiple `SkewedImage`s built from the same file path/URL share their decoded pixel data,
so building many instances from the same source image is cheap.

## Constructors

### `SkewedImage(String filePath, Point topLeft, Point topRight, Point bottomRight, Point bottomLeft)`
Constructs a `SkewedImage` from a file path, mapped onto the given four corners.

### `SkewedImage(URL filePath, Point topLeft, Point topRight, Point bottomRight, Point bottomLeft)`
Same, but loads from a resource `URL`.

### `SkewedImage(SkewedImage other)`
Copy constructor. Creates a new instance with the same source image, corners, and styling as `other`.

## Methods

| Method | Description |
|---|---|
| `Point getTopLeft()` / `getTopRight()` / `getBottomRight()` / `getBottomLeft()` | Returns the corresponding corner point. |
| `Point[] getPoints()` | Returns all four corners, in order: top-left, top-right, bottom-right, bottom-left. |
| `void setTopLeft(Point p)` / `setTopRight(Point p)` / `setBottomRight(Point p)` / `setBottomLeft(Point p)` | Replaces the corresponding corner point. |
| `void setPoints(Point topLeft, Point topRight, Point bottomRight, Point bottomLeft)` | Sets all four corners at once. |
| `void setOutline(Color color)` | Sets the outline color drawn around the quad. |
| `void setOutlineWidth(int width)` | Sets the outline width. |
| `void move(double dx, double dy)` | Moves all four corners instantly by the same offset. |
| `void move(double dx, double dy, double time)` | Smoothly moves all four corners over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves all four corners using a specific [easing style/direction](Animations). |
| `void moveTopLeft(double dx, double dy[, double time[, EasingStyle style, EasingDirection direction]])` | Moves only the top-left corner (instantly, or smoothly with optional easing). |
| `void moveTopRight(...)` / `moveBottomRight(...)` / `moveBottomLeft(...)` | Same, for the other three corners individually. |
| `void draw(GraphWin canvas)` | Draws the skewed image on the given window. |
| `void undraw()` | Removes the image from its window (and cancels any in-flight corner animations). |

## Example

```java
Point tl = new Point(50, 50);
Point tr = new Point(300, 30);
Point br = new Point(320, 250);
Point bl = new Point(60, 280);

SkewedImage banner = new SkewedImage("banner.png", tl, tr, br, bl);
banner.setOutline(Color.BLACK);
banner.setOutlineWidth(2);
banner.draw(window);

// Drag just one corner smoothly
banner.moveTopRight(20, -10, 0.5, EasingStyle.SINE, EasingDirection.OUT);
```

## See Also

* [Image](Image) — for the common case of translate/scale/rotate only, cheaper to render
