# PixelCanvas Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`PixelCanvas` is a rectangular canvas of individually-colorable pixels, each with its own
RGBA color — a pixel with alpha `0` (the default) is fully transparent, so whatever is drawn
behind the canvas shows through it. Useful for per-pixel/procedural rendering: raycasting,
generated images, pixel art, and flood fills.

It has two independent sizes:

* **Resolution** — the pixel grid's width/height (e.g. 32x32). Fixed at construction.
* **Display size** — how many actual screen pixels the canvas occupies. Set independently
  and changeable at any time via `setSize()`.

By default the display is scaled with crisp nearest-neighbor sampling (chunky "pixel art"
look); call `setPixelated(false)` for smooth/blurred bilinear scaling instead.

`setPixel` calls are cheap; the pixel data is only pushed into the renderable image once per
frame, so painting many pixels between frames doesn't cost more than painting one.

## Constructors

### `PixelCanvas(Point position, int resolutionWidth, int resolutionHeight)`
Constructs a canvas whose display size equals its resolution (one screen pixel per canvas pixel).

### `PixelCanvas(Point position, int resolutionWidth, int resolutionHeight, int displayWidth, int displayHeight)`
Constructs a canvas with an explicit display size, independent of its resolution.

### `PixelCanvas(PixelCanvas other)`
Copy constructor. Creates a new, undrawn canvas with the same resolution, display size,
pixel data, and styling as `other`.

## Methods

### Pixel data

| Method | Description |
|---|---|
| `void setPixel(int x, int y, int red, int green, int blue, int alpha)` | Sets one pixel's color. Out-of-bounds coordinates are silently ignored. |
| `void setPixel(int x, int y, Color color)` | Sets one pixel's color from a `Color`. |
| `Color getPixel(int x, int y)` | Gets one pixel's current color, or `null` if out of bounds. |
| `void fill(Color color)` | Sets every pixel to the given color. |
| `void clear()` | Sets every pixel fully transparent. |
| `void drawLine(int x0, int y0, int x1, int y1, Color color)` | Draws a straight line of pixels (Bresenham's algorithm). |
| `void drawRect(int x, int y, int width, int height, Color color, boolean filled)` | Draws a filled or outlined rectangle of pixels. |
| `void drawCircle(int centerX, int centerY, int radius, Color color, boolean filled)` | Draws a filled or outlined circle of pixels. |
| `void drawImage(BufferedImage image, int x, int y)` | Copies a loaded image's pixels directly into the canvas, clipped, no scaling. |
| `void drawImage(BufferedImage image, int x, int y, int width, int height)` | Same, scaled (nearest-neighbor) to fit `width`x`height` first. |
| `void drawImageBlended(BufferedImage image, int x, int y, int width, int height)` | Same, but alpha-composites onto existing pixels instead of overwriting them. |
| `void drawTexturedThickLine(...)` | Draws a texture-filled, rounded-end "capsule" along a line segment (for walls, roads, cables). |
| `void fillTiledRect(BufferedImage texture, int x, int y, int width, int height)` | Fills a rectangle with a texture tiled by absolute canvas position (so adjacent tiles line up seamlessly). |
| `void markCapsuleCoverage(boolean[] coverage, double x1, double y1, double x2, double y2, double thickness)` | Marks pixels covered by a capsule shape into a boolean mask, without touching the canvas. |
| `void strokeMaskBoundary(boolean[] coverage, Color outlineColor, int outlineWidth)` | Strokes the outer silhouette of a coverage mask built by `markCapsuleCoverage` — lets overlapping shapes merge seamlessly. |

### Size / position / appearance

| Method | Description |
|---|---|
| `int getResolutionWidth()` / `getResolutionHeight()` | Returns the fixed pixel grid dimensions. |
| `int getDisplayWidth()` / `getDisplayHeight()` | Returns the current on-screen size. |
| `void setSize(int displayWidth, int displayHeight)` | Resizes the canvas on screen (doesn't touch pixel data). |
| `void scale(double factor)` | Scales the current display size by a factor. |
| `void setAlignment(String alignment)` | One of `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"`, `"center"`. |
| `int[] screenToPixel(double screenX, double screenY)` | Maps a screen position (e.g. the mouse) to `{pixelX, pixelY}`, or `null` if outside the canvas. |
| `void setOutline(Color color)` | Sets the outline color around the canvas's display rectangle. |
| `void setOutlineWidth(int width)` | Sets the outline width. |
| `void setPixelated(boolean pixelated)` | `true` (default) for crisp nearest-neighbor scaling, `false` for smooth bilinear. |
| `boolean isPixelated()` | Returns the current scaling mode. |
| `void move(double dx, double dy)` | Moves the canvas instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves the canvas over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves the canvas using a specific [easing style/direction](Animations). |
| `void draw(GraphWin canvas)` | Draws the pixel canvas on the given window. |
| `void undraw()` | Removes the canvas from its window. |

## Example

```java
PixelCanvas art = new PixelCanvas(new Point(0, 0), 16, 16, 320, 320);
art.setPixelated(true); // crisp pixel-art scaling (the default)

for (int y = 0; y < 16; y++) {
    for (int x = 0; x < 16; x++) {
        art.setPixel(x, y, (x + y) % 2 == 0 ? Color.WHITE : Color.BLACK);
    }
}
art.draw(window);
```

## See Also

* [Image](Image) — for drawing an existing bitmap file rather than generating pixels
