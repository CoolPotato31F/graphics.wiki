# Collision Class

**Package:** `graphics` &nbsp;•&nbsp; **Utility class (not instantiable)**

## Overview

`Collision` is a centralized collision-detection utility shared by every
[`GraphicsObject`](GraphicsObject) shape, in the same spirit as
[`Easing`](Animations) and `Animator`: a stateless class with no instances, so collision
math lives in exactly one place instead of being copy-pasted (or reinvented slightly
differently) wherever a program needs it.

There are two layers:

* **Broad phase** — `getBounds()` computes a cheap axis-aligned bounding box (`Bounds`) for
  a shape, and `Bounds.intersects()` is a cheap box-vs-box overlap test. `intersects(a, b)`
  always runs this first so it can bail out immediately for pairs that obviously aren't
  touching.
* **Narrow phase** — exact shape-vs-shape routines (`circleCircle`, `circleRectangle`,
  `rectangleRectangle`, `pointInRectangle`, `pointInPolygon`, `circlePolygon`,
  `polygonPolygon`, `rectanglePolygon`, and a full set of [`Oval`](Oval) routines) that only
  run once the broad phase says the boxes overlap.

`intersects(GraphicsObject, GraphicsObject)` dispatches to the right narrow-phase routine
automatically based on the runtime types of the two objects passed in — this also covers
[`RotatablePolygon`](RotatablePolygon), since it extends [`Polygon`](Polygon). Any pair with
no exact routine (currently: anything involving a [`Line`](Line)) falls back to the
already-computed bounding-box overlap as an approximation.

This class answers "are these two things touching" (detection), not "what should happen
because they are." `resolve()` goes one step further and computes a minimum-translation
vector for simple "push apart" / "stop at the wall" responses, but bouncing, sliding,
damage, scoring, etc. are all up to the caller.

## `Collision.Bounds`

A simple axis-aligned bounding box — the smallest upright rectangle that fully contains a shape.

### Constructor

`Bounds(double x1, double y1, double x2, double y2)` — constructs a box from two corner
coordinates, given in either order.

### Fields & Methods

| Member | Description |
|---|---|
| `double minX, minY, maxX, maxY` | The box's edges. |
| `double getWidth()` | Returns the box's width. |
| `double getHeight()` | Returns the box's height. |
| `boolean intersects(Bounds other)` | `true` if this box and `other` overlap (touching edges count). |
| `boolean contains(double x, double y)` | `true` if the point `(x, y)` falls within this box. |

## Static Methods

### Bounds computation

| Method | Description |
|---|---|
| `static Bounds getBounds(GraphicsObject object)` | Computes the axis-aligned bounding box of a shape. Supports `Point`, `Circle`, `Rectangle`, `Oval`, `Line`, and `Polygon`/`RotatablePolygon`. Throws `UnsupportedOperationException` for `Image`, `SkewedImage`, `PixelCanvas`, and `Text` — build a `Bounds` by hand from their position/size getters instead. |

### Broad-phase / generic dispatch

| Method | Description |
|---|---|
| `static boolean intersects(GraphicsObject a, GraphicsObject b)` | `true` if two objects overlap. Runs the bounding-box check first, then dispatches to an exact routine based on the objects' runtime types. Throws `UnsupportedOperationException` if either type has no bounds defined. |

### Exact narrow-phase routines

| Method | Description |
|---|---|
| `static boolean circleCircle(Circle a, Circle b)` | `true` if two circles overlap. |
| `static boolean circleRectangle(Circle circle, Rectangle rect)` | `true` if a circle and rectangle overlap. |
| `static boolean rectangleRectangle(Rectangle a, Rectangle b)` | `true` if two rectangles overlap. |
| `static boolean pointInRectangle(Point point, Rectangle rect)` | `true` if a point falls within (or on the edge of) a rectangle. |
| `static boolean pointInPolygon(Point point, Polygon polygon)` | Ray-casting point-in-polygon test; works for any simple polygon, convex or concave. |
| `static boolean circlePolygon(Circle circle, Polygon polygon)` | `true` if a circle overlaps a convex polygon. |
| `static boolean rectanglePolygon(Rectangle rect, Polygon polygon)` | `true` if a rectangle overlaps a convex polygon (via SAT). |
| `static boolean polygonPolygon(Polygon a, Polygon b)` | Separating Axis Theorem test for two convex polygons. |
| `static boolean pointInOval(Point point, Oval oval)` | `true` if a point falls within an oval (treated as an actual ellipse). |
| `static boolean circleOval(Circle circle, Oval oval)` | `true` if a circle and an oval overlap. |
| `static boolean ovalOval(Oval a, Oval b)` | `true` if two ovals overlap. |
| `static boolean ovalRectangle(Oval oval, Rectangle rect)` | `true` if an oval and a rectangle overlap. |
| `static boolean ovalPolygon(Oval oval, Polygon polygon)` | `true` if an oval and a convex polygon overlap. |

> **Note:** Polygon-vs-polygon and rectangle-vs-polygon tests use the Separating Axis
> Theorem, which assumes both polygons are convex.

## Collision Response

### `Collision.Resolution`

The result of resolving a collision between two bounding boxes.

| Field | Description |
|---|---|
| `boolean collided` | Whether the two boxes were actually overlapping. |
| `double normalX, normalY` | The direction `a` should move to separate from `b`. |
| `double depth` | How far along `(normalX, normalY)` to move `a` to just clear `b`. |

### Methods

| Method | Description |
|---|---|
| `static Resolution resolve(Bounds a, Bounds b)` | Resolves a collision between two bounding boxes directly. |
| `static Resolution resolve(GraphicsObject a, GraphicsObject b)` | Convenience overload — resolves via each object's `getBounds()`. |

This is deliberately simple (box-vs-box, one axis at a time), meant for "stop at the wall" /
"push apart" behavior rather than a full physics response.

## Example

```java
Circle player = new Circle(new Point(100, 100), 20);
Rectangle wall = new Rectangle(new Point(150, 50), new Point(170, 200));

if (Collision.intersects(player, wall)) {
    Collision.Resolution res = Collision.resolve(player, wall);
    if (res.collided) {
        player.move(res.normalX * res.depth, res.normalY * res.depth);
    }
}
```

## See Also

* [GraphicsObject](GraphicsObject) — the interface every collidable shape implements
* [Circle](Circle), [Rectangle](Rectangle), [Oval](Oval), [Polygon](Polygon) — shapes with exact narrow-phase routines
