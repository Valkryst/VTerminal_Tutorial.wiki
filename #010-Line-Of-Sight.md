# Definitions

With the groundwork setup, we can now implement a Line Of Sight algorithm for our entities. There are many [different algorithms](http://www.roguebasin.com/index.php?title=Field_of_Vision) which can be used, but we're going to go with one of the easiest ones to program. However, there is a tradeoff for using such an easy solution, the algorithm isn't perfect and you will see errors in the LOS.

The algorithm used to calculate the points within the LOS is as follows:

1. Use the position of an Entity as the center of an [ellipse](https://en.wikipedia.org/wiki/Ellipse).

2. Use the [getEllipse()](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/misc/ShapeAlgorithms.java#L25) function, of VTerminal's ShapeAlgorithm class, to calculate the circumference points of our ellipse.

3. For each point around the circumference of the ellipse, use the [getLine()](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/misc/ShapeAlgorithms.java#L121) function to calculate a line from the circumference point to the center point and save the line of points.

4. After each circumference point has been processed and each line created, then we know every position of every point within the LOS.

When we want to determine what an entity can actually see, we first have to iterate over each of the lines. For each line, we begin with the center point of the LOS and gradually move outwards along the line's points. Every point that represents a non-solid MapTile is set to visible and visited, so the player can view tiles within it's current LOS and see darkened areas of where it has previously been. As soon as we hit a solid tile, we set it to visible and visited, but then we stop processing any more points on the current line because the player cannot see through solid objects.

We'll wrap all of this functionality into a LineOfSight class which is defined as follows:

* A list of the lines of points within the LOS.
* A function to move the LOS.
    * Rather than wasting CPU cycles to recompute the LOS, we just move all of the LOS points whenever an Entity moves. This is why you'll see alterations in the MoveAction class.
    * This functionality is also why we're keeping track of the individual lines, rather than just keeping track of the points within the LOS. We need to be able to re-follow the lines in order to correctly determine which tiles are/aren't visible.
    * E.g. The player's position changes by (+5x, 0y), so we also change the LOS' position by (+5x, 0y).
* A function to show the LOS of an Entity on the Map.
* A function to hide the LOS of an Entity on the Map.
* A function to check if a point is within the LOS.

# Code

## LineOfSight

```java
package com.valkryst.VTerminal_Tutorial;

import com.valkryst.VTerminal.misc.ShapeAlgorithms;
import lombok.NonNull;

import java.awt.*;
import java.util.ArrayList;
import java.util.List;

public class LineOfSight {
    /** The visible points within the line of sight. */
    private final List<List<Point>> visibleLines = new ArrayList<>();

    /**
     * Constructs a new LineOfSight.
     *
     * @param radius
     *          The radius of the line of sight's ellipse.
     *
     * @param centerPoint
     *          The center point of the line of sight.
     */
    public LineOfSight(int radius, final @NonNull Point centerPoint) {
        if (radius < 1) {
            radius = 1;
        }

        /*
         * Retrieve the circumference points, then calculate the line of points that leads from the center
         * point to each edge point. These are the visible points of the LOS.
         */
        final List<Point> circumferencePoints = ShapeAlgorithms.getEllipse(centerPoint, new Dimension(radius, radius)) ;

        for (final Point point : circumferencePoints) {
            visibleLines.add(ShapeAlgorithms.getLine(centerPoint.x, centerPoint.y, point.x, point.y));
        }
    }

    /**
     * Moves the line of sight, relative to it's current position.
     *
     * @param dx
     *          The change in x-axis position.
     *
     * @param dy
     *          The change in y-axis position.
     */
    public void move(final int dx, final int dy) {
        visibleLines.forEach(list -> list.forEach(point -> {
            point.x += dx;
            point.y += dy;
        }));
    }

    /**
     * Hides the LOS on the map.
     *
     * @param map
     *          The map.
     */
    public void hideLOSOnMap(final Map map) {
        if (map == null) {
            return;
        }

        final MapTile[][] tiles = map.getMapTiles();

        for (final List<Point> line : visibleLines) {
            for (final Point point : line) {
                tiles[point.y][point.x].setVisible(false);
            }
        }
    }

    /**
     * Shows the LOS on the map.
     *
     * @param map
     *          The map.
     */
    public void showLOSOnMap(final Map map) {
        if (map == null) {
            return;
        }

        final MapTile[][] tiles = map.getMapTiles();

        for (final List<Point> line : visibleLines) {
            for (final Point point : line) {
                final MapTile tile = tiles[point.y][point.x];
                tile.setVisible(true);
                tile.setVisited(true);

                // If we hit a solid tile, then the rest of the line cannot be visible.
                if (tile.isSolid()) {
                    break;
                }
            }
        }
    }

    /**
     * Determines if a point is within the LOS.
     *
     * @param point
     *          The point.
     *
     * @return
     *          Whether the point is within the LOS.
     */
    public boolean isInLOS(final Point point) {
        for (final List<Point> line : visibleLines) {
            if (line.contains(point)) {
                return true;
            }
        }

        return false;
    }
}
```

## Entity

```java
public class Entity extends Layer {
    /** The line of sight. */
    @Getter @Setter private LineOfSight lineOfSight;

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

        lineOfSight = new LineOfSight(4, position);

        // Set Core Stats
        final BoundStat health = new BoundStat("Health", 0, 00);
        final BoundStat level = new BoundStat("Level", 1, 1, 60);
        final BoundStat experience = new BoundStat("Experience", 0, 0, 100);

        addStat(health);
        addStat(level);
        addStat(experience);
    }
}
```

Only portions of the code that have been altered or added are shown here. For the full code, [click here](https://github.com/Valkryst/VTerminal_Tutorial/blob/10_Line_Of_Sight/src/com/valkryst/VTerminal_Tutorial/entity/Entity.java).

## MoveAction

```java
package com.valkryst.VTerminal_Tutorial.action;

import com.valkryst.VTerminal_Tutorial.LineOfSight;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.entity.Player;

import java.awt.*;

public class MoveAction extends Action {
    /** The original position of the entity being moved. */
    private final Point originalPosition;
    /** The position being moved to. */
    private final Point newPosition;

    /** The change applied to the original x-axis position. */
    private final int dx;
    /** The change applied to the original y-axis position. */
    private final int dy;

    /**
     * Constructs a new MoveAction.
     *
     * @param position
     *        The current position of the entity to move.
     *
     * @param dx
     *        The change to apply to the x-axis position.
     *
     * @param dy
     *        The change to apply to the y-axis position.
     */
    public MoveAction(final Point position, final int dx, final int dy) {
        originalPosition = position;
        newPosition = new Point(dx + position.x, dy + position.y);
        this.dx = dx;
        this.dy = dy;
    }

    @Override
    public void perform(final Map map, final Entity entity) {
        if (map == null || entity == null) {
            return;
        }

        if (map.isPositionFree(newPosition)) {
            super.perform(map, entity);
            entity.getTiles().setPosition(newPosition);

            if (entity instanceof Player) {
                final LineOfSight los = entity.getLineOfSight();
                los.hideLOSOnMap(map);
                los.move(dx, dy);
                los.showLOSOnMap(map);
            } else {
                entity.getLineOfSight().move(dx, dy);
            }
        }
    }
}
```

## GameController

```java
/**
 * Constructs a new GameController.
 *
 * @param screen
 *          The screen on which the view is displayed.
 *
 * @throws NullPointerException
 *          If the screen is null.
 */
public GameController(final @NonNull Screen screen) {
    super(new GameView(screen), new GameModel(screen));
    initializeEventHandlers();

    /*
     * Add the Map & Player to the View.
     *
     * Because of a quirk in VTerminal's rendering, we need to add the player after the map is first
     * rendered, so that the map appears below the player. We use 1ms as the delay, because the first
     * render (see the game-loop timer below) occurs right away.
     */
    view.addComponent(super.model.getMap());

    final Timer tempTimer = new Timer(1, e-> {
        final Player player = super.model.getPlayer();
        final Map map = super.model.getMap();

        /*
         * Again, due to the initial rendering quirk, we need to perform the following steps to correctly
         * render the player with its LOS on the map when the game first starts.
         */
        player.getLineOfSight().showLOSOnMap(map);
        map.updateLayerTiles();
        screen.draw();

        view.addComponent(player);
    });
    tempTimer.setRepeats(false);
    tempTimer.start();

    // Create and start the game-loop timer.
    timer = new Timer(16, e -> {
        final Map map = super.model.getMap();

        for (final Entity entity : map.getEntities()) {
            entity.performActions(map);
        }

        map.updateLayerTiles();

        screen.draw();
    });
    timer.setInitialDelay(0);
    timer.start();
}
```

Only portions of the code that have been altered or added are shown here. For the full code, [click here](https://github.com/Valkryst/VTerminal_Tutorial/blob/10_Line_Of_Sight/src/com/valkryst/VTerminal_Tutorial/gui/controller/GameController.java).

## Map

```java
/** Updates the Map's Layer, so that any changes made to the Map's tiles are displayed on the Layer. */
public void updateLayerTiles() {
    for (int y = 0 ; y < getViewHeight() ; y++) {
        for (int x = 0 ; x < getViewWidth() ; x++) {
            final MapTile mapTile = mapTiles[y][x];
            final Sprite mapTileSprite = mapTile.getSprite();

            final Tile layerTile = super.tiles.getTileAt(x, y);
            layerTile.setCharacter(mapTileSprite.getCharacter());

            if (mapTile.isVisible()) {
                layerTile.setBackgroundColor(mapTileSprite.getBackgroundColor());
                layerTile.setForegroundColor(mapTileSprite.getForegroundColor());
            } else if (mapTile.isVisited()) {
                layerTile.setBackgroundColor(mapTileSprite.getDarkBackgroundColor());
                layerTile.setForegroundColor(mapTileSprite.getDarkForegroundColor());
            } else {
                layerTile.setBackgroundColor(Sprite.DARKNESS.getBackgroundColor());
                layerTile.setForegroundColor(Sprite.DARKNESS.getForegroundColor());
            }
        }
    }
}
```

Only portions of the code that have been altered or added are shown here. For the full code, [click here](https://github.com/Valkryst/VTerminal_Tutorial/blob/10_Line_Of_Sight/src/com/valkryst/VTerminal_Tutorial/Map.java).

# Result

![](https://i.imgur.com/qQddb97.gif)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/10_Line_Of_Sight)