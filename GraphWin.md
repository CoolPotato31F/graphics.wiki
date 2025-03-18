# GraphWin: A Java Graphics Window Library

## Overview
GraphWin is a graphical window library written in Java that provides a framework for rendering and interacting with graphical objects. It supports basic shapes, images, text rendering, mouse input, and keyboard events. The library is useful for building interactive applications with simple rendering needs.

### Features
- **Basic shape rendering** (e.g., points, lines, and polygons)
- **Image rendering with scaling**
- **Keyboard and mouse input handling**
- **Customizable background colors**
- **Frame update handling with delta time calculations**
- **Object addition and removal at runtime**

## Installation
### Prerequisites
Ensure you have Java installed. The minimum required version is Java 8.

### Usage
To use GraphWin in your Java project:
1. Copy the `GraphWin.java` file into your project.
2. Compile and run your Java program including the `graphics` package.

```java
javac graphics/GraphWin.java
java graphics.GraphWin
```

## Class: `GraphWin`
### Constructor
```java
public GraphWin(String Name, int w, int h, boolean Autoflush)
```
- **Name**: The title of the window.
- **w**: Width of the window.
- **h**: Height of the window.
- **Autoflush**: If `true`, the window will automatically repaint after updates.

### Example Usage
```java
GraphWin window = new GraphWin("My Window", 500, 500, false);
```

## Methods
### Rendering Methods
#### `update()`
```java
public void update()
```
Forces a repaint of the window and calculates the time elapsed since the last update.

#### `setBackground(Color clr)`
```java
public void setBackground(Color clr)
```
Sets the background color of the window.

### Input Handling
#### `getKey()`
```java
public int getKey()
```
Blocks execution until a key is pressed and returns its key code.

#### `checkKeys()`
```java
public ArrayList<Integer> checkKeys()
```
Returns a list of currently pressed keys.

#### `getMouse()`
```java
public Point getMouse()
```
Blocks execution until the mouse is clicked and returns its position.

#### `checkMouse()`
```java
public Point checkMouse()
```
Returns the current position of the mouse without blocking.

### Object Management

This isn't necessary for most programs but if you are creating your own shape you must use it for the object to be drawn.

#### `addItem(GraphicsObject object)`
```java
public void addItem(GraphicsObject object)
```
Adds a graphical object to the window.

#### `deleteItem(GraphicsObject object)`
```java
public void deleteItem(GraphicsObject object)
```
Removes a graphical object from the window.

### Utility Methods
#### `getColorAtPoint(int x, int y)`
```java
public Color getColorAtPoint(int x, int y)
```
Returns the color at a specific point in the window.

#### `getDeltaTime()`
```java
public double getDeltaTime()
```
Returns the time difference between the last update and the current update in seconds.

## Example Application
```java
public class Example {
    public static void main(String[] args) throws InterruptedException {
        GraphWin window = new GraphWin("Example Window", 500, 500, false);

        Point point = new Point(100, 100);
        point.draw(window);

        Line line = new Line(new Point(450, 123), new Point(350, 150));
        line.setWidth(4);
        line.setType("dashed");
        line.draw(window);

        window.update();

        while (window.isVisible()) {
            System.out.println(window.getKey());
        }
        window.dispose();
    }
}
```

## Version History
### Version 0.0.2
- Added `RotatablePolygon` class to support rotating polygons.

### Version 0.0.1
- Initial implementation with basic shape rendering and input handling.

## License
GraphWin is released under the MIT License.

