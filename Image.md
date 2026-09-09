# Image Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`Image` represents a bitmap loaded from a file or URL that can be positioned, scaled,
rotated, aligned, and outlined. Rotation is by default around the bounding-box center, but
`setCenter()` can pin a custom pivot (e.g. a character sprite that should spin around its
head rather than the middle of its bounding box).

## Constructors

### `Image(Point position, String filePath)`
Loads an image from a file path (absolute path, classpath resource, or a path relative to
the working directory) and positions it at `position`.

### `Image(Point position, URL filePath)`
Same as above, but loads from a resource `URL`.

### `Image(Image other)`
Copy constructor. Creates a new, undrawn image with the same bitmap, position, and styling
(including rotation and any custom pivot) as `other`.

## Methods

| Method | Description |
|---|---|
| `void setOutline(Color color)` | Sets the outline color drawn around the image's bounding box. |
| `void setOutlineWidth(int width)` | Sets the outline width. |
| `void setSize(int width, int height)` | Stretches the already-rotated bitmap to an exact display size. |
| `void setScale(double scaleFactor)` | Scales the source bitmap uniformly (e.g. `2.0` doubles it, `0.5` halves it). Uses nearest-neighbor sampling to keep pixel art crisp. |
| `void setWidth(int targetWidth)` | Scales the source bitmap so its width becomes exactly `targetWidth`, preserving aspect ratio. |
| `void setHeight(int targetHeight)` | Scales the source bitmap so its height becomes exactly `targetHeight`, preserving aspect ratio. |
| `void stretchSource(int targetWidth, int targetHeight)` | Stretches the source bitmap's width/height independently (unlike `setScale`). |
| `int getSourceWidth()` | Returns the current source bitmap's width in pixels (before rotation expands the bounding box). |
| `int getSourceHeight()` | Returns the current source bitmap's height in pixels. |
| `void setCenter(double x, double y)` | Sets the pivot point (in source-image pixel coordinates) that `rotate()` rotates around and that `position` refers to. |
| `void setAlignment(String alignment)` | One of `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"`, `"center"` (default). Ignored once a custom center is set. |
| `void rotate(double angle)` | Rotates the image by `angle` degrees relative to its current rotation. |
| `void setRotation(double angle)` | Sets the image's absolute rotation in degrees. |
| `double getRotation()` | Returns the image's current absolute rotation in degrees. |
| `void move(double dx, double dy)` | Moves the image instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves the image over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves the image using a specific [easing style/direction](Animations). |
| `void draw(GraphWin canvas)` | Draws the image on the given window. |
| `void undraw()` | Removes the image from its window. |

## Example

```java
Image sprite = new Image(new Point(200, 200), "sprite.png");
sprite.setScale(2.0);
sprite.setCenter(12, 5);      // pivot near the sprite's "head"
sprite.setOutline(Color.BLACK);
sprite.setOutlineWidth(2);
sprite.draw(window);

sprite.rotate(15); // spin 15 degrees around the custom pivot
```

## See Also

* [SkewedImage](SkewedImage) — for warping an image onto an arbitrary quadrilateral instead of just rotating/scaling it
