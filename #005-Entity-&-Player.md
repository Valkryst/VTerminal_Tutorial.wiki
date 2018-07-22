However impressive our one-roomed world is, it needs a bit of life. We will now work on creating a player entity to explore the room with.

# Code Cleanup

In order to allow for more GUI components in the future, let's go ahead and edit the [Driver](https://github.com/Valkryst/VTerminal_Tutorial/blob/04_Rooms/src/com/valkryst/VTerminal_Tutorial/Driver.java) class to set our Screen to use a smaller font size. VTerminal comes with a few different sizes of the [DejaVu Sans Mono](https://github.com/Valkryst/VTerminal/tree/master/res/Fonts/DejaVu%20Sans%20Mono) font, so we'll use the [FontLoader](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/font/FontLoader.java) class to load both the [bitmap image and the data file]() that tells VTerminal how to load the font.

```java
package com.valkryst.VTerminal_Tutorial;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.font.Font;
import com.valkryst.VTerminal.font.FontLoader;
import com.valkryst.VTerminal_Tutorial.entity.Player;

import java.awt.*;
import java.io.IOException;

public class Driver {
    public static void main(String[] args) throws IOException {
        final Font font = FontLoader.loadFontFromJar("Fonts/DejaVu Sans Mono/18pt/bitmap.png", "Fonts/DejaVu Sans Mono/18pt/data.fnt", 1);
        final Screen screen = new Screen(80, 40, font);
        screen.addCanvasToFrame();

        final Map map = new Map();
        screen.addComponent(map);

        final Point position = new Point(10, 10);
        final Dimension dimensions = new Dimension(10, 5);
        final Room room = new Room(position, dimensions);
        room.carve(map);

        screen.draw();
    }
}
```

# Definitions

Before creating a player entity, we must first define what an entity is. There are many ways to approach this problem, starting from a high-level design such as an Entity Component System (ECS) or Class Hierarchy (OOP) to the lower-level decisions as to what data an entity should hold.

For a simple game, such as the one we're building, I personally prefer to work with a class hierarchy over an entity component system as it takes a lot less effort to understand and implement. I encourage you to do your own research on the topic and experiment with the two options when you can.

We can define our Entity class as follows:

* Sprite
    * The visual representation of the entity.
    * E.g. A character with a fore/background color.
* Position
    * The (x, y) coordinates of the entity within a Map.
* Name
    * The name of the entity.
* A function to move the entity from one position to another.
    * This will apply input values to the x/y coordinates of the entity, so we could say to move the entity +1 on the x-axis and -1 on the y-axis rather than explicitly stating the new position.
* A function to move the entity from one position to another.
    * This will explicitly move the entity from it's current position to a new position such as (10x, 10y).
* A function to change the sprite of the entity.

Because we're working with a class hierarchy, we will create a Player class, but it will just extend the Entity class for now. It won't have any additional functions or logic.

# Code

## Entity

```java
package com.valkryst.VTerminal_Tutorial.entity;

import com.valkryst.VTerminal.Tile;
import com.valkryst.VTerminal.component.Layer;
import com.valkryst.VTerminal_Tutorial.Sprite;
import lombok.Getter;
import lombok.Setter;

import java.awt.*;

public class Entity extends Layer {
    /** The sprite. */
    @Getter private Sprite sprite;
    
    /** The name of the entity. */
    @Getter @Setter private String name;

    /**
     * Constructs a new Entity.
     *
     * @param sprite
     *          The sprite.
     *
     *          Defaults to UNKNOWN if the sprite is null.
     *
     * @param position
     *          The position of the entity within a map.
     *
     *          Defaults to (0, 0) if the position is null or if either part of the coordinate is negative.
     *
     * @param name
     *          The name.
     *
     *          Defaults to NoNameSet if the name is null or empty.
     */
    public Entity(final Sprite sprite, final Point position, final String name) {
        super(new Dimension(1, 1));

        if (sprite == null) {
            setSprite(Sprite.UNKNOWN);
        } else {
            setSprite(sprite);
        }

        if (position == null || position.x < 0 || position.y < 0) {
            super.getTiles().setPosition(new Point(0, 0));
        } else {
            super.getTiles().setPosition(position);
        }

        if (name == null || name.isEmpty()) {
            this.name = "NoNameSet";
        } else {
            this.name = name;
        }
    }

    /**
     * Moves the entity to a new position, relative to it's current position.
     *
     * @param dx
     *          The change in x-axis position.
     *
     * @param dy
     *          The change in y-axis position.
     */
    public void move(final int dx, final int dy) {
        final int newX = dx + super.getTiles().getXPosition();
        final int newY = dy + super.getTiles().getYPosition();

        super.getTiles().setXPosition(newX);
        super.getTiles().setYPosition(newY);
    }

    /**
     * Sets a new sprite for the entity.
     *
     * @param sprite
     *          The sprite.
     */
    public void setSprite(Sprite sprite) {
        if (sprite == null) {
            sprite = Sprite.UNKNOWN;
        }

        final Tile tile = super.getTileAt(new Point(0, 0));
        tile.setCharacter(sprite.getCharacter());
        tile.setForegroundColor(sprite.getForegroundColor());
        tile.setBackgroundColor(sprite.getBackgroundColor());
        
        this.sprite = sprite;
    }

    /**
     * Retrieves the entity's position.
     *
     * @return
     *          The entity's position.
     */
    public Point getPosition() {
        return new Point(super.getTiles().getXPosition(), super.getTiles().getYPosition());
    }

    /**
     * Moves the entity to a new position.
     *
     * Ignores null and negative positions.
     *
     * @param position
     *          The new position.
     */
    public void setPosition(final Point position) {
        if (position == null || position.x < 0 || position.y < 0) {
            return;
        }

        super.getTiles().setXPosition(position.x);
        super.getTiles().setYPosition(position.y);
    }
}
```

As with the [Map](https://github.com/Valkryst/VTerminal_Tutorial/blob/03_Maps_%26_Map_Tiles/src/com/valkryst/VTerminal_Tutorial/Map.java) class, you'll notice that the Entity class extends VTerminal's Layer component class. This has been done for the following reasons:

1. If the Entity is displayed on a Layer, which is then added to a Map, it will be rendered ontop of the Map's VTerminal Tiles. By declaring the Player and Creature sprites in the [Sprite](https://github.com/Valkryst/VTerminal_Tutorial/blob/04_Rooms/src/com/valkryst/VTerminal_Tutorial/Sprite.java) class with a transparent background, we're able to render the Entity in a way that lets us layer one sprite ontop of another. For example, this lets us display a player sprite ontop of a dirt sprite which gives our game more detailed graphics while retaining a classic look.

2. The Layer class contains a position variable which tells VTerminal where to display it within it's parent Layer or Screen. Because our Map is a fixed-size Layer which displays the entire play-area at all times, we can use the position of the Entity's Layer to store the Entity's position. This allows us to save a small amount of RAM and write some slightly simpler code.

## Player

```java
package com.valkryst.VTerminal_Tutorial.entity;

import com.valkryst.VTerminal_Tutorial.Sprite;

import java.awt.*;

public class Player extends Entity {
    /**
     * Constructs a new Player.
     *
     * @param position
     *          The position of the entity within a map.
     *
     *          Defaults to (0, 0) if the position is null or if either part of the coordinate is negative.
     *
     * @param name
     *          The name.
     */
    public Player(final Point position, final String name) {
        super(Sprite.PLAYER, position, name);
    }
}
```

## Driver

```java
package com.valkryst.VTerminal_Tutorial;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.font.Font;
import com.valkryst.VTerminal.font.FontLoader;
import com.valkryst.VTerminal_Tutorial.entity.Player;

import java.awt.*;
import java.io.IOException;

public class Driver {
    public static void main(String[] args) throws IOException {
        final Font font = FontLoader.loadFontFromJar("Fonts/DejaVu Sans Mono/18pt/bitmap.png", "Fonts/DejaVu Sans Mono/18pt/data.fnt", 1);
        final Screen screen = new Screen(80, 40, font);
        screen.addCanvasToFrame();

        final Map map = new Map();
        screen.addComponent(map);

        final Point position = new Point(10, 10);
        final Dimension dimensions = new Dimension(10, 5);
        final Room room = new Room(position, dimensions);
        room.carve(map);
        
        final Player player = new Player(new Point(12, 12), "Gygax");
        map.addComponent(player);

        screen.draw();
    }
}
```

When running the code above, you'll notice that the player's sprite is [rendered with a grey background](https://i.imgur.com/7adcKSR.png) rather than being rendered ontop of the dirt tile that the player is positioned above. This is due to a rendering quirk.

In this specific case, we need to render the map once before adding the player. If you ever encounter this issue in the future, it can be resolved by redrawing the screen. By running the following code, you'll see that the issue is resolved.

```java
package com.valkryst.VTerminal_Tutorial;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.font.Font;
import com.valkryst.VTerminal.font.FontLoader;
import com.valkryst.VTerminal_Tutorial.entity.Player;

import java.awt.*;
import java.io.IOException;

public class Driver {
    public static void main(String[] args) throws IOException {
        final Font font = FontLoader.loadFontFromJar("Fonts/DejaVu Sans Mono/18pt/bitmap.png", "Fonts/DejaVu Sans Mono/18pt/data.fnt", 1);
        final Screen screen = new Screen(80, 40, font);
        screen.addCanvasToFrame();

        final Map map = new Map();
        screen.addComponent(map);

        final Point position = new Point(10, 10);
        final Dimension dimensions = new Dimension(10, 5);
        final Room room = new Room(position, dimensions);
        room.carve(map);

        screen.draw();
        
        final Player player = new Player(new Point(12, 12), "Gygax");
        map.addComponent(player);

        screen.draw();
    }
}
```

# Result

![](https://i.imgur.com/jaiocVu.png)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/05_Entity_&_Player)