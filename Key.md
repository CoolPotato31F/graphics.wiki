# Key Class

**Package:** `graphics` &nbsp;•&nbsp; **Utility class (not instantiable)**

## Overview

`Key` provides named `String` constants for the typeable key names returned by
[`GraphWin.getKey()`](GraphWin), [`GraphWin.checkKeys()`](GraphWin), and accepted by
[`GraphWin.isKeyPressed(String)`](GraphWin).

Those `GraphWin` methods all report keys using human-readable, typeable names (e.g.
`"Escape"`, `"Enter"`, `"A"`) rather than a raw or symbolic character. `Key` just gives
names to those strings so you don't have to hardcode or guess them:

```java
String pressed = window.getKey();
if (pressed.equals(Key.ESCAPE)) {
    // ...
}

if (window.isKeyPressed(Key.SPACE)) {
    // ...
}
```

Not every possible key is listed (keyboards vary), but every value listed is exactly what
`GraphWin` reports for that key on a standard US keyboard layout, so it's always safe to
compare directly.

## Constants

| Category | Examples |
|---|---|
| Letters | `Key.A` ... `Key.Z` |
| Digits (main row) | `Key.DIGIT_0` ... `Key.DIGIT_9` |
| Numpad | `Key.NUMPAD_0` ... `Key.NUMPAD_9` |
| Whitespace / editing | `Key.SPACE`, `Key.ENTER`, `Key.TAB`, `Key.BACKSPACE`, `Key.DELETE`, `Key.ESCAPE`, `Key.INSERT` |
| Navigation | `Key.UP`, `Key.DOWN`, `Key.LEFT`, `Key.RIGHT`, `Key.HOME`, `Key.END`, `Key.PAGE_UP`, `Key.PAGE_DOWN` |
| Modifiers | `Key.SHIFT`, `Key.CONTROL`, `Key.ALT`, `Key.ALT_GRAPH`, `Key.META`, `Key.CAPS_LOCK` |
| Function keys | `Key.F1` ... `Key.F12` |
| Punctuation (US layout) | `Key.MINUS`, `Key.EQUALS`, `Key.COMMA`, `Key.PERIOD`, `Key.SLASH`, `Key.BACK_SLASH`, `Key.SEMICOLON`, `Key.QUOTE`, `Key.OPEN_BRACKET`, `Key.CLOSE_BRACKET`, `Key.BACK_QUOTE` |

## Example

```java
while (true) {
    if (window.isKeyPressed(Key.LEFT))  player.move(-3, 0);
    if (window.isKeyPressed(Key.RIGHT)) player.move(3, 0);

    if (window.isKeyPressed(Key.ESCAPE)) {
        window.dispose();
        break;
    }
    window.update();
}
```

## See Also

* [GraphWin](GraphWin) — `getKey()`, `checkKeys()`, `isKeyPressed(String)`
