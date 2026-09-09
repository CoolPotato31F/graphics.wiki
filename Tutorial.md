# Tutorial

This page covers getting the **Java Graphics** package into your project, and keeping it
up to date afterward. The library ships as plain `.java` source files (package `graphics`)
rather than a prebuilt `.jar`, so "installing" it just means getting those source files into
your project and "updating" means re-syncing them with the latest version on GitHub.

## Java Graphics Package Installation Guide

### Requirements

* A Java Development Kit (JDK) — Java 8 or newer.
* The library depends only on `javax.swing` and `java.awt`, both part of the standard JDK,
  so there's nothing extra to install.

### Option A — Download the source (simplest)

1. Go to the [repository](https://github.com/CoolPotato31F/Java-Graphics) and click
   **Code → Download ZIP** (or clone it: `git clone https://github.com/CoolPotato31F/Java-Graphics.git`).
2. Copy every `.java` file from the downloaded `graphics` package folder into your own
   project, keeping them together in a folder named `graphics` (matching the
   `package graphics;` declaration at the top of each file).
3. In your own code, import what you need:

   ```java
   import graphics.*;
   ```
4. Build/run as normal for your setup (see below).

### Option B — Add it as a git submodule

If your own project is already a git repository, you can track the library as a submodule
so `git pull`-ing it later is a one-line command:

```bash
git submodule add https://github.com/CoolPotato31F/Java-Graphics.git src/graphics
git submodule update --init --recursive
```

### Setting it up in your IDE

**Eclipse**
1. Right-click your project → **New → Package**, name it `graphics`.
2. Drag the downloaded `.java` files into that package in the Package Explorer.
3. Eclipse compiles automatically; fix any import statements if prompted.

**IntelliJ IDEA**
1. Right-click your `src` folder → **New → Package**, name it `graphics`.
2. Copy the `.java` files into that folder (or use **File → Open** to add them, then move
   them into the package).
3. IntelliJ will pick them up and compile automatically.

**VS Code (with the Java Extension Pack)**
1. Create a `graphics` folder inside your project's source root (e.g. `src/graphics`).
2. Copy the `.java` files into it.
3. The Java extension will detect and compile them automatically.

**Command line**
```bash
javac -d out src/graphics/*.java src/YourMainClass.java
java -cp out YourMainClass
```

### Verifying it worked

```java
import graphics.*;

public class Test {
    public static void main(String[] args) {
        GraphWin window = new GraphWin("It works!", 300, 300);
        Circle circ = new Circle(new Point(150, 150), 50);
        circ.setFill(java.awt.Color.GREEN);
        circ.draw(window);
    }
}
```

If a window opens with a green circle in it, you're all set — head to the
[Table of Contents](Table-of-Contents) to explore the available classes.

---

## Java Graphics Package Update Guide

Because the library is plain source rather than a versioned dependency, "updating" means
pulling the latest `.java` files from GitHub and replacing your local copies.

### If you downloaded the ZIP (Option A above)

1. Download the latest ZIP from the
   [repository](https://github.com/CoolPotato31F/Java-Graphics) again.
2. Overwrite your project's `graphics` folder with the new files.
3. Check the [changelog in the README](https://github.com/CoolPotato31F/Java-Graphics#changelog)
   for any breaking changes before rebuilding.
4. Recompile/rerun your project.

### If you used a git submodule (Option B above)

```bash
cd src/graphics
git pull origin main
cd ../..
git add src/graphics
git commit -m "Update Java Graphics library"
```

### If you cloned it directly into your own repo (not as a submodule)

```bash
git pull
```

If you've made local modifications to the library files themselves and hit a conflict on
pull, either stash your changes first (`git stash`) or resolve the conflicting hunks
manually, then re-add and commit as usual.

### Checking what changed

The current version and a full changelog are documented at the top of `GraphWin.java` (see
its class-level Javadoc comment) and in the project's
[README](https://github.com/CoolPotato31F/Java-Graphics#changelog) — worth a skim after any
update in case a method signature changed.

## See Also

* [Home](Home) — quick start and full class overview
* [Table of Contents](Table-of-Contents) — every page in this wiki
