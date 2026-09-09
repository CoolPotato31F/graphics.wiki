# Java Graphics

Welcome to the **Java Graphics** wiki! Java Graphics is a lightweight, dependency-free
framework (built on top of `javax.swing` / `java.awt`) for creating a window and drawing
and animating 2D shapes, text, and images in it — great for teaching, quick visualizations,
small games, and generative/pixel-art projects.

Every drawable object shares the same basic pattern:

```java
GraphWin window = new GraphWin("My Window", 500, 500);

Circle circ = new Circle(new Point(250, 250), 50);
circ.setFill(Color.RED);
circ.draw(window);
```

Construct an object, style it with its setters, then call `.draw(window)` to add it to a
`GraphWin`. Most objects can also be moved instantly (`move(dx, dy)`) or smoothly animated
over time (`move(dx, dy, time)`), and removed again with `.undraw()`.

## Getting Started

New to the library? Start here:

* **[Installing](Tutorial#java-graphics-package-installation-guide)** — add the package to your project
* **[Updating](Tutorial#java-graphics-package-update-guide)** — pull in the latest version
* **[GraphWin](GraphWin)** — the window everything is drawn into
* **[GraphicsObject](GraphicsObject)** — the interface every drawable object implements

## Full Table of Contents

See **[Table of Contents](Table-of-Contents)** for the complete list of pages, or use the
sidebar to jump directly to any class.

### Quick reference

| Category | Classes |
|---|---|
| Basic shapes | [Point](Point), [Line](Line), [Circle](Circle), [Oval](Oval), [Rectangle](Rectangle), [Polygon](Polygon), [RotatablePolygon](RotatablePolygon) |
| Advanced shapes | [Image](Image), [SkewedImage](SkewedImage), [Text](Text), [PixelCanvas](PixelCanvas) |
| Components | [GraphicsObject](GraphicsObject), [GraphWin](GraphWin), [Collision](Collision) |
| Rendering | [Shader](Shader) |
| Animation | [Animations](Animations), [EasingStyle](EasingStyle), [EasingDirection](EasingDirection) |
| Input | [Key](Key) |

## A Larger Example

```java
import graphics.*;
import java.awt.Color;
import java.awt.Font;

public class Demo {
    public static void main(String[] args) {
        GraphWin window = new GraphWin("Demo", 500, 500);

        Rectangle floor = new Rectangle(new Point(0, 400), new Point(500, 500));
        floor.setFill(Color.DARK_GRAY);
        floor.draw(window);

        Circle ball = new Circle(new Point(250, 100), 25);
        ball.setFill(Color.RED);
        ball.draw(window);

        Text label = new Text("Bounce!", new Point(250, 60));
        label.setAlignment("center");
        label.setFont("Arial", Font.BOLD, 28);
        label.draw(window);

        // Smoothly animate the ball falling toward the floor over 1.2 seconds
        ball.move(0, 275, 1.2, EasingStyle.BOUNCE, EasingDirection.OUT);

        while (true) {
            String key = window.checkKeys().length > 0 ? window.checkKeys()[0] : null;
            if (Key.ESCAPE.equals(key)) {
                window.dispose();
                break;
            }
            window.update();
        }
    }
}
```

## Links

* [GitHub Repository](https://github.com/CoolPotato31F/Java-Graphics)
* [Report an Issue](https://github.com/CoolPotato31F/Java-Graphics/issues)
