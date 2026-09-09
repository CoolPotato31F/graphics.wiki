# GraphicsObject Interface

**Package:** `graphics`

## Overview

`GraphicsObject` is the interface implemented by every drawable shape in the library
([`Point`](Point), [`Line`](Line), [`Circle`](Circle), [`Oval`](Oval),
[`Rectangle`](Rectangle), [`Polygon`](Polygon), [`RotatablePolygon`](RotatablePolygon),
[`Image`](Image), [`SkewedImage`](SkewedImage), [`Text`](Text), and
[`PixelCanvas`](PixelCanvas)). You generally won't implement this yourself unless you're
building a brand-new custom shape, but it's useful to know the three methods every
drawable object shares.

## Methods

| Method | Description |
|---|---|
| `void draw(GraphWin canvas)` | Draws the object on the specified [`GraphWin`](GraphWin). Typically throws if the object is already drawn on a canvas. |
| `void undraw()` | Removes the object from its canvas. |
| `void drawPanel(Graphics2D graphics)` | Renders the object onto a raw `Graphics2D` panel. Called internally by `GraphWin` every frame — you normally don't call this directly. |

## Writing Your Own GraphicsObject

```java
public class Star implements GraphicsObject {
    private Point center;
    private GraphWin canvas;

    public Star(Point center) {
        this.center = center;
    }

    @Override
    public void draw(GraphWin canvas) {
        if (this.canvas != null) {
            throw new IllegalStateException("Object is already drawn");
        }
        this.canvas = canvas;
        canvas.addItem(this);
    }

    @Override
    public void undraw() {
        if (canvas != null) {
            canvas.deleteItem(this);
            this.canvas = null;
        }
    }

    @Override
    public void drawPanel(Graphics2D graphics) {
        // your custom rendering code here
    }
}
```

## See Also

* [GraphWin](GraphWin) — the window a `GraphicsObject` is drawn onto
* [Collision](Collision) — shape-vs-shape collision detection shared by every `GraphicsObject`