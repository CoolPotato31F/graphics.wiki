# Text Class

**Package:** `graphics` &nbsp;•&nbsp; **Implements:** [`GraphicsObject`](GraphicsObject)

## Overview

`Text` represents drawable, possibly multi-line text with a configurable font, fill color,
outline, alignment, and an optional background rectangle with its own border.

## Constructors

### `Text(String content, Point position)`
Constructs a text object.

| Parameter | Description |
|---|---|
| `content` | The text string (use `\n` for multiple lines) |
| `position` | The anchor position of the text, per the current alignment |

### `Text(Text other)`
Copy constructor. Creates a new, undrawn text object with the same content and styling as `other`.

## Methods

| Method | Description |
|---|---|
| `void setText(String content)` | Updates the text content shown — handy for live-updating displays (scores, timers) without redrawing a new `Text` object. |
| `String getText()` | Returns the current text content. |
| `void setFont(Font font)` | Sets the font directly. |
| `void setFont(String fontName, int style, int size)` | Sets the font by name, style (`Font.PLAIN`, `Font.BOLD`, ...), and size. Default is Arial, plain, 25. |
| `void setFill(Color color)` | Sets the text's fill color. Default is `Color.BLACK`. |
| `void setBackground(Color color)` | Sets the fill color of the background rectangle. `null` (default) draws no background. |
| `void setBorder(Color color)` | Sets the background rectangle's border color. |
| `void setBorderWidth(int width)` | Sets the background rectangle's border width. `0` (default) draws no border. |
| `void setOutline(Color color)` | Sets the text's own outline color. |
| `void setOutlineWidth(int width)` | Sets the text's outline width. `0` (default) draws no outline. |
| `void setAlignment(String alignment)` | One of `"left"` (default), `"center"`, or `"right"`. |
| `void move(double dx, double dy)` | Moves the text instantly by `(dx, dy)`. |
| `void move(double dx, double dy, double time)` | Smoothly moves the text over `time` seconds (linear easing). |
| `void move(double dx, double dy, double time, EasingStyle style, EasingDirection direction)` | Smoothly moves the text using a specific [easing style/direction](Animations). |
| `void draw(GraphWin canvas)` | Draws the text on the given window. |
| `void undraw()` | Removes the text from its window. |

## Example

```java
Text text = new Text(
    "abcdefghijklmnopqrstuvwxyz\nABCDEFGHIJKLMNOPQRSTUFWXYZ\n1234567890!@#$%^&*()",
    new Point(250, 100)
);
text.setFill(Color.BLUE);
text.setOutlineWidth(4);
text.setOutline(Color.BLACK);
text.setBackground(Color.GREEN);
text.setBorderWidth(2);
text.setBorder(Color.ORANGE);
text.setAlignment("center");
text.setFont("Arial", Font.BOLD, 25);
text.draw(window);
```
