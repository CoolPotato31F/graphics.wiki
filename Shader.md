# Shader Interface

**Package:** `graphics` &nbsp;•&nbsp; **Functional interface**

## Overview

`Shader` processes the fully-rendered frame of a [`GraphWin`](GraphWin) before it's
displayed on screen — a "post-processing" or "screen-space" effect applied to the whole
scene at once, rather than to any single [`GraphicsObject`](GraphicsObject).

A `GraphWin` can have any number of shaders registered via `GraphWin.addShader(Shader)`;
they run once per frame, in the order they were added, each receiving the output of the
previous one. If no shaders are registered, `GraphWin` skips the offscreen buffer entirely
and draws objects straight to the screen, so there's no performance cost for programs that
don't use this feature.

Because this is a plain functional interface, a shader can be written as a lambda for quick
one-off effects, or as a named class when the effect takes parameters or keeps state.

## Method

### `BufferedImage apply(BufferedImage frame, double time)`

Processes one frame.

| Parameter | Description |
|---|---|
| `frame` | The frame as rendered so far this update (the raw scene, or the previous shader's output) |
| `time` | Seconds elapsed since the `GraphWin` was created ([`GraphWin.getElapsedTime()`](GraphWin)) |

**Returns:** the processed frame to hand to the next shader, or to display if this is the
last one. Implementations may mutate `frame` in place and return it, or allocate a new
`BufferedImage` (e.g. for an effect that needs to read pixels at their original positions
while writing to different ones, like a warp effect).

This runs synchronously as part of every repaint, so it should avoid unnecessarily slow work.

## Example: Invert Colors

```java
window.addShader((frame, time) -> {
    int w = frame.getWidth(), h = frame.getHeight();
    int[] px = frame.getRGB(0, 0, w, h, null, 0, w);
    for (int i = 0; i < px.length; i++) {
        int a = px[i] & 0xFF000000;
        int r = 255 - ((px[i] >> 16) & 0xFF);
        int g = 255 - ((px[i] >> 8) & 0xFF);
        int b = 255 - (px[i] & 0xFF);
        px[i] = a | (r << 16) | (g << 8) | b;
    }
    frame.setRGB(0, 0, w, h, px, 0, w);
    return frame;
});
```

## Example: A Named, Reusable Shader

```java
public class ChromaticAberration implements Shader {
    private final int offset;

    public ChromaticAberration(int offset) {
        this.offset = offset;
    }

    @Override
    public BufferedImage apply(BufferedImage frame, double time) {
        // shift the red/blue channels apart for a lens-fringe effect
        // ...
        return frame;
    }
}

window.addShader(new ChromaticAberration(3));
```

## See Also

* [GraphWin](GraphWin) — `addShader`, `removeShader`, `clearShaders`, `getShaders`
