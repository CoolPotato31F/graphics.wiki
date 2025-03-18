# Circle

The `Circle` class is part of the `graphics` package and implements the [`[GraphicsObject](https://chatgpt.com/c/67d9bae0-588c-8012-9148-0d1fe7936341#graphicsobject-class)`](#graphicsobject-class) interface. It represents a drawable circle that can be drawn, moved, and styled with colors and stroke widths.

## Class Declaration
```java
public class Circle implements GraphicsObject
```

## Constructor
### `Circle(Point p1, int r)`
Creates a new circle with a given center point and radius.

#### Parameters:
- `p1` - A [`[Point](https://chatgpt.com/c/67d9bae0-588c-8012-9148-0d1fe7936341#point-class)`](#point-class) object representing the center of the circle.
- `r` - An integer representing the radius of the circle.

## Methods

### `void draw([GraphWin](https://chatgpt.com/c/67d9bae0-588c-8012-9148-0d1fe7936341#graphwin-class) canvas)`
Draws the circle on a [`GraphWin`](#graphwin-class) canvas.

#### Parameters:
- `canvas` - The `GraphWin` object on which the circle will be drawn.

#### Exceptions:
- Throws an `Error` if the circle is already drawn.

---

### `void undraw()`
Removes the circle from the canvas.

---

### `void setFill(Color color)`
Sets the fill color of the circle.

#### Parameters:
- `color` - The `Color` object used to fill the circle.

---

### `void setOutline(Color color)`
Sets the outline color of the circle.

#### Parameters:
- `color` - The `Color` object used for the outline.

---

### `void setWidth(int width)`
Sets the outline width of the circle.

#### Parameters:
- `width` - The width of the circle's outline.

---

### `void drawPanel(Graphics2D graphics)`
Draws the circle onto a `Graphics2D` panel.

#### Parameters:
- `graphics` - The `Graphics2D` object used for rendering.

This method supports both filling and outlining the circle.

---

### `void move(double dx, double dy)`
Moves the circle by a specified amount in the x and y directions.

#### Parameters:
- `dx` - The amount to move along the x-axis.
- `dy` - The amount to move along the y-axis.

---

### `[Point](https://chatgpt.com/c/67d9bae0-588c-8012-9148-0d1fe7936341#point-class) getCenter()`
Returns the center of the circle as a [`Point`](#point-class) object.

#### Returns:
- The center `Point` of the circle.

---

### `int getRadius()`
Returns the radius of the circle.

#### Returns:
- An integer representing the radius.

---

## Related Classes
- [`[Point](https://chatgpt.com/c/67d9bae0-588c-8012-9148-0d1fe7936341#point-class)`](#point-class) - Represents a point in 2D space, used to define the circle's center.
- [`[GraphWin](https://chatgpt.com/c/67d9bae0-588c-8012-9148-0d1fe7936341#graphwin-class)`](#graphwin-class) - A graphical window where the circle can be drawn.
- [`[GraphicsObject](https://chatgpt.com/c/67d9bae0-588c-8012-9148-0d1fe7936341#graphicsobject-class)`](#graphicsobject-class) - Interface implemented by `Circle` for graphical rendering.