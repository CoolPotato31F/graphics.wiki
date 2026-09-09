# GraphWin Class

**Package:** `graphics` &nbsp;•&nbsp; **Extends:** `javax.swing.JFrame`

## Overview

`GraphWin` is the graphical window everything else in this library is drawn into. It owns
the list of drawn [`GraphicsObject`](GraphicsObject)s, draw-order layering, registered
[`Shader`](Shader)s, and mouse/keyboard input.

## Constructors

### `GraphWin(String Name, int w, int h, boolean Autoflush)`
Constructs a window with a title, width, height, and autoflush setting.

| Parameter | Description |
|---|---|
| `Name` | The window's title |
| `w` | The window's width |
| `h` | The window's height |
| `Autoflush` | Whether the window automatically repaints whenever an item is added, removed, or the background changes |

### `GraphWin(String Name, int w, int h)`
Same as above, with `Autoflush` defaulting to `true`.

## Fields

| Field | Description |
|---|---|
| `static final Color[] STANDARD_COLORS` | A convenience set of common colors. |
| `boolean autoflush` | Whether the window repaints automatically on changes. |

## Methods

### Drawing loop

| Method | Description |
|---|---|
| `void update()` | Repaints the window immediately and updates `getDeltaTime()`/`getElapsedTime()`. Call this once per frame in a game loop even with `autoflush` off. |
| `double getDeltaTime()` | Returns the time (in seconds) since the last `update()` call. |
| `double getElapsedTime()` | Returns the total time (in seconds) since the window was created — the same clock passed to every `Shader`. |

### Items

| Method | Description |
|---|---|
| `void addItem(GraphicsObject object)` | Adds an object to the window. Normally called by an object's own `draw()`, not directly. |
| `void deleteItem(GraphicsObject object)` | Removes an object from the window. Normally called by an object's own `undraw()`. |
| `ArrayList<GraphicsObject> getItems()` | Returns a copy of every object currently drawn. |
| `void clearItems()` | Removes every drawn object in one call — use this (not `getItems().clear()`) when rebuilding a whole scene each frame. |
| `void setLayer(GraphicsObject object, int layer)` | Assigns a draw layer: higher layers always draw on top of lower ones, regardless of add order. Unassigned objects default to layer `0`. |

### Window / display

| Method | Description |
|---|---|
| `int getWidth()` / `int getHeight()` | Returns the window's current size. |
| `void setBackground(Color clr)` | Sets the window's background color. |
| `Color getColorAtPoint(int x, int y)` | Returns the color of the AWT component at a screen point, or `null`. |
| `boolean isFullscreen()` | Returns whether the window is currently in borderless fullscreen. |
| `void setFullscreen(boolean enable)` | Switches between a normal window and borderless fullscreen, restoring the previous windowed bounds when toggled off. |
| `void toggleFullscreen()` | Flips fullscreen on/off — handy bound to a key like F11. |
| `void dispose()` | Releases all of the native screen resources used by this GraphWin, its subcomponents, and all of its owned children.|

### Shaders (post-processing)

See [Shader](Shader) for details on writing one.

| Method | Description |
|---|---|
| `void addShader(Shader shader)` | Registers a post-processing shader, run once per frame after every object is drawn. |
| `void removeShader(Shader shader)` | Removes a previously-added shader. |
| `void clearShaders()` | Removes every registered shader. |
| `ArrayList<Shader> getShaders()` | Returns a copy of the currently registered shaders, in run order. |

### Mouse input

| Method | Description |
|---|---|
| `boolean getMouse()` | Blocks until the mouse is clicked, then returns `true`. |
| `boolean checkMouse()` | Returns `true` if the left mouse button is currently held down (non-blocking). |
| `Point getCurrentMousePosition()` | Returns the mouse's current position within the window. |

### Keyboard input

See [Key](Key) for the named key-string constants used here.

| Method | Description |
|---|---|
| `String getKey()` | Blocks until a key is pressed, then returns its name (e.g. `"Escape"`, `"A"`). |
| `String[] checkKeys()` | Returns the names of every key currently held down (non-blocking). |
| `boolean isKeyPressed(String key)` | Returns `true` if the named key is currently held (case-insensitive, matches `Key` constants). |
| `boolean isKeyPressed(int keyCode)` | Same, using a raw `KeyEvent.VK_*` code — more reliable for symbol/punctuation keys. |

### Misc

| Method | Description |
|---|---|
| `void help()` | Opens the library's wiki documentation in the default web browser. |

## Example: A Basic Game Loop

```java
GraphWin window = new GraphWin("My Game", 500, 500, false); // autoflush off

Circle player = new Circle(new Point(250, 250), 20);
player.setFill(Color.BLUE);
player.draw(window);

while (true) {
    if (window.isKeyPressed(Key.LEFT))  player.move(-3, 0);
    if (window.isKeyPressed(Key.RIGHT)) player.move(3, 0);
    if (window.isKeyPressed(Key.UP))    player.move(0, -3);
    if (window.isKeyPressed(Key.DOWN))  player.move(0, 3);

    if (window.isKeyPressed(Key.ESCAPE)) {
        window.dispose();
        break;
    }

    window.update();
}
window.dispose();
```

## See Also

* [GraphicsObject](GraphicsObject) — the interface every object drawn on a `GraphWin` implements
* [Shader](Shader) — whole-frame post-processing effects
* [Key](Key) — named constants for key names
* [Animations](Animations) — the timed `move()` pattern shared by every shape
