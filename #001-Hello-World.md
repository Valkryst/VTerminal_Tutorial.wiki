As with most programming tutorials, we'll begin with a simple "Hello World!" example.

```java
package com.valkryst.VTerminal_Tutorial;

import com.valkryst.VTerminal.Screen;

import java.io.IOException;

public class Driver {
    public static void main(String[] args) throws IOException {
        final Screen screen = new Screen();
        screen.addCanvasToFrame();

        screen.getTileAt(0, 0).setCharacter('H');
        screen.getTileAt(1, 0).setCharacter('e');
        screen.getTileAt(2, 0).setCharacter('l');
        screen.getTileAt(3, 0).setCharacter('l');
        screen.getTileAt(4, 0).setCharacter('o');

        screen.getTileAt(6, 0).setCharacter('W');
        screen.getTileAt(7, 0).setCharacter('o');
        screen.getTileAt(8, 0).setCharacter('r');
        screen.getTileAt(9, 0).setCharacter('l');
        screen.getTileAt(10, 0).setCharacter('d');
        screen.getTileAt(11, 0).setCharacter('!');

        screen.draw();
    }
}
```

There is a faster way of displaying "Hello World!", by using a Label component, but this method shows the one of the most fundamental operations of VTerminal, manual Tile alteration. Each character is displayed on its own [Tile](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/Tile.java) and each Tile is a part of a larger [TileGrid](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/TileGrid.java).

# Code Explanation


## Creating a Screen
```java
final Screen screen = new Screen();
screen.addCanvasToFrame();
```

This constructs a new [Screen](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/Screen.java) object, then the *[addCanvasToFrame()](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/Screen.java#L193)* function creates a JFrame and adds the Screen to it. 

You could create your own JFrame and add one, or more, Screens to it. This is just a quick helper function to ensure the Screen is properly set up.

## Modifying Tiles

```java
screen.getTileAt(0, 0).setCharacter('H');
screen.getTileAt(1, 0).setCharacter('e');
screen.getTileAt(2, 0).setCharacter('l');
screen.getTileAt(3, 0).setCharacter('l');
screen.getTileAt(4, 0).setCharacter('o');

screen.getTileAt(6, 0).setCharacter('W');
screen.getTileAt(7, 0).setCharacter('o');
screen.getTileAt(8, 0).setCharacter('r');
screen.getTileAt(9, 0).setCharacter('l');
screen.getTileAt(10, 0).setCharacter('d');
screen.getTileAt(11, 0).setCharacter('!');
```

The *[getTileAt()](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/Screen.java#L624)* function retrieves the Tile from a specific location on the screen. The first value is the x-axis coordinate and the second is the y-axis coordinate.

After retrieving each Tile, the *[setCharacter()](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/Tile.java#L172)* function is used to alter the character displayed on the Tile.

## Redrawing the Screen

```java
screen.draw();
```

The *[draw()](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/Screen.java#L290)* function tells the Screen to redraw itself, so the changes to the Tiles become visible.

# Result

![](https://i.imgur.com/lWci2aU.png)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/00_Hello_World)
* VTerminal Wiki
    * [Creating a Screen](https://github.com/Valkryst/VTerminal/wiki/%2301-Creating-a-Screen)
    * [Creating a Screen with a custom Font]()
    * [Creating a Screen with custom Dimensions](https://github.com/Valkryst/VTerminal/wiki/%2301.3-Creating-a-Screen-with-a-custom-Font-and-Dimensions)
    * [Creating a Screen with a custom Font and Dimensions](https://github.com/Valkryst/VTerminal/wiki/%2301.4-Creating-a-Screen-and-Enabling-Full-Screen-Exclusive-Mode)