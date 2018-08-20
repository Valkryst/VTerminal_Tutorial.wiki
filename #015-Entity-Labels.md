# Code Cleanup

## Pom

While writing this section, I found and resolved an issue with the removal of nested components within a Layer. This issue is resolved in the latest version of VTermial.

```xml
<dependency>
    <groupId>com.github.Valkryst</groupId>
    <artifactId>VTerminal</artifactId>
    <version>3.4.6</version>
</dependency>
```

You may notice that I have the version set to [*d732381* in the branch](https://github.com/Valkryst/VTerminal_Tutorial/blob/15_Entity_Labels/pom.xml#L35) for this section. This value is equivalent to the *3.4.6* release, but I had to use the commit hash due to a local import issue on my end.

## AttackAction

At the bottom of the *perform* function, you'll need to change *health.getValue() == health.getMinValue()* to *health.getValue() <= health.getMinValue()*. 

This change fixes an issue where entities weren't running their [DeathAction](https://github.com/Valkryst/VTerminal_Tutorial/blob/15_Entity_Labels/src/com/valkryst/VTerminal_Tutorial/action/DeathAction.java) at the correct time.

```java
    @Override
    public void perform(final GameController controller, final Entity self) {
        if (controller == null || self == null || target == null) {
            return;
        }

        int damage = 0;
        Message message = new Message();

        // Critical Miss
        if (actionRoll == 1) {
            damage = calculateDamage(self, self);

            final BoundStat health = (BoundStat) self.getStat("Health");
            health.setValue(health.getValue() - damage);

            controller.displayMessage(getCriticalMissMessage(self, damage));
            super.perform(controller, self);

            if (health.getValue() == health.getMinValue()) {
                new DeathAction().perform(controller, self);
            }

            return;
        }

        // Miss
        if (actionRoll > 1 && actionRoll < 5) {
            message = getAttackMissMessage(self);
        }

        // Normal Attack
        if (actionRoll >= 5 && actionRoll <= 16) {
            damage = calculateDamage(self, target);
            message = getAttackMessage(self, damage);
        }

        // Double Attack
        if (actionRoll > 16 && actionRoll < 20) {
            damage = calculateDamage(self, target) * 2;
            message = getDoubleAttackMessage(self, damage);
        }

        // Critical Attack
        if (actionRoll == 20) {
            damage = calculateDamage(self, target) * 3;
            message = getCriticalAttackMessage(self, damage);
        }

        final BoundStat health = (BoundStat) target.getStat("Health");

        if (damage > 0) {
            health.setValue(health.getValue() - damage);
            controller.displayMessage(message);
        } else {
            controller.displayMessage(getDodgeMessage(self));
        }

        super.perform(controller, self);

+       if (health.getValue() <= health.getMinValue()) {
            new DeathAction().perform(controller, target);
        }
    }
```

# Definitions

Now that we have a working combat system, it would be beneficial to see the status of the player and it's combat target.

Though there are many ways to tackle this portion of the UI, I've opted for what I consider to be a simple approach. We're going to create information layers for both the player and it's target using  [Layer](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/component/Layer.java) & [Label](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/component/Label.java) components. Each of the information layers will contain a number of self-updating labels for the level, experience, and health stats. 

The changes to the Stat, BoundStat, Entity, and GameView classes are as follows:

* Stat
    * A function to create and return a Label containing the name and value of the stat.
        * The Label will display "StatName: Value".
* BoundStat
    * A function to create and return a Label containing the name, value, and max value of the stat.
        * The Label will display "StatName: Value/MaxValue"
* Entity
    * A function to create a Layer containing the name and stats of an Entity.
* GameView
    * An instance variable to keep track of the currently displayed player Layer.
    * An instance variable to keep track of the currently displayed target Layer.
    * A function to display the information of the player.
    * A function to display the information of the player's target.
    * Modify the *addModelComponents()* function to display the player/target layers and add a weapon to the player and a shield to the target.

# Code

## Stat

```java
package com.valkryst.VTerminal_Tutorial.statistic;

+ import com.valkryst.VTerminal.builder.LabelBuilder;
+ import com.valkryst.VTerminal.component.Label;
import lombok.Getter;

import java.util.ArrayList;
import java.util.List;

public class Stat {
    /** The name. */
    @Getter private final String name;

    /** The value. */
    @Getter private int value;

    /** The runnable functions to run whenever the value is changed. */
    @Getter private final List<Runnable> runnables = new ArrayList<>();

    /**
     * Constructs a new Stat.
     *
     * @param name
     *        The name.
     *
     * @param value
     *        The value.
     */
    public Stat(String name, final int value) {
        if (name.isEmpty()) {
            name = "Undefined";
        }

        this.name = name;
        this.value = value;
    }

+   /**
+    * Constructs and returns a label with the stat name and value.
+    *
+    * The label is formatted as follows.
+    *
+    * StatName: Value
+    *
+    * @return
+    *          The label.
+    */
+   public Label getLabel() {
+       final LabelBuilder labelBuilder = new LabelBuilder();
+       labelBuilder.setText(name + ": " + value);
+
+       final Label label = labelBuilder.build();
+       label.setId(name);
+
+       return label;
+   }

    /**
     * Sets a new value.
     *
     * @param value
     *        The new value.
     */
    public void setValue(final int value) {
        this.value = value;

        for (final Runnable runnable : runnables) {
            runnable.run();
        }
    }
}
```

You might be wondering why we set the ID of the label. When we want to remove a component from a Layer or Screen, we can remove it by specifying an ID. In the case of the Entity class, further below, you'll see how this becomes useful.

## BoundStat

```java
package com.valkryst.VTerminal_Tutorial.statistic;

+ import com.valkryst.VTerminal.builder.LabelBuilder;
+ import com.valkryst.VTerminal.component.Label;
import lombok.Getter;

public class BoundStat extends Stat {
    /** The minimum value. */
    @Getter private int minValue;

    /** The maximum value. */
    @Getter private int maxValue;

    /**
     * Constructs a new BoundStat.
     *
     * If the max value is less than the min value, then it is set to the min value.
     *
     * @param name
     *        The name.
     *
     * @param value
     *        The value.
     *
     * @param minValue
     *        The minimum value.
     *
     * @param maxValue
     *        The maximum value.
     */
    public BoundStat(final String name, final int value, final int minValue, int maxValue) {
        super(name, value);

        if (maxValue < minValue) {
            maxValue = minValue;
        }

        this.minValue = minValue;
        this.maxValue = maxValue;
    }

    /**
     * Constructs a new BoundStat.
     *
     * If the max value is less than the min value, then it is set to the min value.
     *
     * The value is automatically set to the maximum value.
     *
     * @param name
     *        The name.
     *
     * @param minValue
     *        The minimum value.
     *
     * @param maxValue
     *        The maximum value.
     */
    public BoundStat(final String name, final int minValue, final int maxValue) {
        this(name, maxValue, minValue, maxValue);
    }

+   /**
+    * Constructs and returns a label with the stat name, value, and max value.
+    *
+    * The label is formatted as follows.
+    *
+    * StatName: Value/MaxValue
+    *
+    * @return
+    *          The label.
+    */
+   public Label getBoundLabel() {
+       final LabelBuilder labelBuilder = new LabelBuilder();
+       labelBuilder.setText(super.getName() + ": " + super.getValue() + "/" + maxValue);
+
+       final Label label = labelBuilder.build();
+       label.setId(super.getName());
+
+       return label;
+   }

    @Override
    public void setValue(final int value) {
        if (super.getValue() > maxValue) {
            super.setValue(maxValue);
            return;
        }

        if (super.getValue() < minValue) {
            super.setValue(minValue);
            return;
        }

        super.setValue(value);
    }

    /**
     * Sets a new minimum value.
     *
     * If the new min value is greater than the max value, then no change occurs.
     *
     * If the value is less than the new min value, then the value is set to the min value.
     *
     * @param minValue
     *          The new min value.
     */
    public void setMinValue(final int minValue) {
       if (minValue < maxValue) {
           this.minValue = minValue;

           if (super.getValue() < minValue) {
               super.setValue(minValue);
           }
       }
    }

    /**
     * Sets a new maximum value.
     *
     * If the new max value is less than the min value, then no change occurs.
     *
     * If the value is greater than the new max value, then the value is set to the max value.
     *
     * @param maxValue
     *          The new max value.
     */
    public void setMaxValue(final int maxValue) {
        if (maxValue > minValue) {
            this.maxValue = maxValue;

            if (super.getValue() > maxValue) {
                super.setValue(maxValue);
            }
        }
    }
}
```

## Entity

```java
package com.valkryst.VTerminal_Tutorial.entity;

import com.valkryst.VTerminal.Tile;
+ import com.valkryst.VTerminal.builder.LabelBuilder;
+ import com.valkryst.VTerminal.component.Label;
import com.valkryst.VTerminal.component.Layer;
+ import com.valkryst.VTerminal.printer.RectanglePrinter;
import com.valkryst.VTerminal_Tutorial.LineOfSight;
import com.valkryst.VTerminal_Tutorial.Sprite;
import com.valkryst.VTerminal_Tutorial.action.Action;
import com.valkryst.VTerminal_Tutorial.action.MoveAction;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;
import com.valkryst.VTerminal_Tutorial.item.Inventory;
import com.valkryst.VTerminal_Tutorial.statistic.BoundStat;
import com.valkryst.VTerminal_Tutorial.statistic.Stat;
import lombok.Getter;
import lombok.Setter;

import java.awt.*;
import java.util.HashMap;
import java.util.Queue;
import java.util.concurrent.ConcurrentLinkedQueue;

public class Entity extends Layer {
    /** The sprite. */
    @Getter private Sprite sprite;

    /** The name. */
    @Getter @Setter private String name;

    /** The stats. */
    private final HashMap<String, Stat> stats = new HashMap<>();

    /** The inventory. */
    @Getter private final Inventory inventory = new Inventory(26);

    /** The actions to perform. */
    private final Queue<Action> actions = new ConcurrentLinkedQueue<>();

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
        final BoundStat health = new BoundStat("Health", 0, 100);
        final BoundStat level = new BoundStat("Level", 1, 1, 60);
        final BoundStat experience = new BoundStat("Experience", 0, 0, 100);

        addStat(health);
        addStat(level);
        addStat(experience);
    }

    /**
     * Performs all of the entity's actions.
     *
     * @param controller
     *          The game controller.
     */
    public void performActions(final GameController controller) {
        for (final Action action : actions) {
            action.perform(controller, this);
        }

        actions.clear();
    }

    /**
     * Adds an action to the entity.
     *
     * @param action
     *        The action.
     */
    public void addAction(final Action action) {
        if (action == null) {
            return;
        }

        actions.add(action);
    }

    /**
     * Adds a stat to the entity.
     *
     * @param stat
     *          The stat.
     */
    public void addStat(final Stat stat) {
        if (stat == null) {
            return;
        }

        stats.putIfAbsent(stat.getName().toLowerCase(), stat);
    }

    /**
     * Removes a stat, by name, from the entity.
     *
     * @param name
     *          The name of the stat.
     */
    public void removeStat(final String name) {
        if (name == null) {
            return;
        }

        stats.remove(name.toLowerCase());
    }

    /**
     * Adds a move action to the entity, to move it to a new position relative to it's current position.
     *
     * @param dx
     *          The change in x-axis position.
     *
     * @param dy
     *          The change in y-axis position.
     */
    public void move(final int dx, final int dy) {
        actions.add(new MoveAction(this.getPosition(), dx, dy));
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
     * Adds a move action to the entity, to move it to a new position.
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

        final Point currentPosition = this.getPosition();
        final int xDifference = position.x - currentPosition.x;
        final int yDifference = position.y - currentPosition.y;

        actions.add(new MoveAction(currentPosition, xDifference, yDifference));
    }

    /**
     * Retrieves a stat, by name, from the entity.
     *
     * @param name
     *          The name of the stat.
     *
     * @return
     *          The stat.
     *          If the name is null, then null is returned.
     *          If the entity has no stat that uses the specified name, then null is returned.
     */
    public Stat getStat(final String name) {
        if (name == null) {
            return null;
        }

        return stats.get(name.toLowerCase());
    }
+
+   /**
+    * Constructs an information panel, containing a number of important statistics, for an entity.
+    *
+    * @param entity
+    *          The entity.
+    *
+    * @return
+    *          The layer containing all of the information.
+    */
+   public static Layer getInformationPanel(final Entity entity) {
+       final Layer layer = new Layer(new Dimension(40, 8));
+
+       // Print border
+       final RectanglePrinter rectanglePrinter = new RectanglePrinter();
+       rectanglePrinter.setWidth(40);
+       rectanglePrinter.setHeight(8);
+       rectanglePrinter.setTitle(entity.getName());
+       rectanglePrinter.print(layer.getTiles(), new Point(0, 0));
+
+       // Color name on the border
+       final Color color = entity.getSprite().getForegroundColor();
+       final Tile[] nameTiles = layer.getTiles().getRowSubset(0, 2, entity.getName().length());
+
+       for (final Tile tile : nameTiles) {
+           tile.setForegroundColor(color);
+       }
+
+       // Retrieve Stats
+       final BoundStat health = (BoundStat) entity.getStat("Health");
+       final BoundStat level = (BoundStat) entity.getStat("Level");
+       final BoundStat experience = (BoundStat) entity.getStat("Experience");
+
+       // Create runnable functions, used to add/update labels.
+       final Runnable add_level = () -> {
+           layer.getComponentsByID(entity.getName() + "-" + level.getName()).forEach(layer::removeComponent);
+
+           final Label label = level.getLabel();
+           label.setId(entity.getName() + "-" + label.getId());
+           label.getTiles().setPosition(1, 1);
+
+           layer.addComponent(label);
+       };
+
+       final Runnable add_xp = () -> {
+           layer.getComponentsByID(entity.getName() + "-" + experience.getName()).forEach(layer::removeComponent);
+
+           final Label label = experience.getBoundLabel();
+           label.setId(entity.getName() + "-" + label.getId());
+           label.getTiles().setPosition(1, 2);
+
+           layer.addComponent(label);
+       };
+
+       final Runnable add_health = () -> {
+           layer.getComponentsByID(entity.getName() + "-" + health.getName()).forEach(layer::removeComponent);
+
+           final Label label;
+
+           if (health.getValue() > 0) {
+               label = health.getBoundLabel();
+               label.getTiles().setPosition(1, 3);
+           } else {
+               final LabelBuilder builder = new LabelBuilder();
+               builder.setText("Health: Deceased");
+               builder.setPosition(1, 3);
+               label = builder.build();
+           }
+
+           label.setId(entity.getName() + "-" + label.getId());
+
+           layer.addComponent(label);
+       };
+
+       // Add runnable functions to their associated stat.
+       level.getRunnables().add(add_level);
+       experience.getRunnables().add(add_xp);
+       health.getRunnables().add(add_health);
+
+       // Run the runnable functions in order to add the labels to the layer.
+       add_level.run();
+       add_xp.run();
+       add_health.run();
+
+       return layer;
+   }
}
```

Some of the code within the *getInformationPanel()* function is a little complicated, so I've included short explanations of two of the code sections below.

### RectanglePrinter Explanation

```java
// Print border
final RectanglePrinter rectanglePrinter = new RectanglePrinter();
rectanglePrinter.setWidth(40);
rectanglePrinter.setHeight(8);
rectanglePrinter.setTitle(entity.getName());
rectanglePrinter.print(layer.getTiles(), new Point(0, 0));

// Color name on the border
final Color color = entity.getSprite().getForegroundColor();
final Tile[] nameTiles = layer.getTiles().getRowSubset(0, 2, entity.getName().length());

for (final Tile tile : nameTiles) {
    tile.setForegroundColor(color);
}
```

As you may know from the [RectanglePrinter documentation](https://github.com/Valkryst/VTerminal/wiki/%2303-Drawing-a-Rectangle), this draws a 40x8 tile rectangle within a layer and displays the entity's name at the top of the rectangle. The second portion of the code grabs the tiles of the entity's name and adjusts their foreground color.

![](https://i.imgur.com/KJJ3evO.png)

### Runnable Function Expanation

```java
final Runnable add_level = () -> {
    layer.getComponentsByID(entity.getName() + "-" + level.getName()).forEach(layer::removeComponent);

    final Label label = level.getLabel();
    label.setId(entity.getName() + "-" + label.getId());
    label.getTiles().setPosition(1, 1);

    layer.addComponent(label);
};
```

In this portion of the code, we remove the existing level label, create a new level label, and add the new label to the layer. 

As you will see further down in the function, where it says *level.getRunnables().add(add_level)*, we're adding the runnable function to the level statistic. When the level statistic's value changes, it runs the runnable function, and the label is updated to show new new value.

## GameView

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.builder.TextAreaBuilder;
+ import com.valkryst.VTerminal.component.Layer;
import com.valkryst.VTerminal.component.TextArea;
+ import com.valkryst.VTerminal.printer.RectanglePrinter;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.Sprite;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.entity.Player;
import com.valkryst.VTerminal_Tutorial.gui.model.GameModel;
import com.valkryst.VTerminal_Tutorial.item.Equipment;
+ import com.valkryst.VTerminal_Tutorial.item.EquipmentSlot;
+ import com.valkryst.VTerminal_Tutorial.statistic.BoundStat;
+ import com.valkryst.VTerminal_Tutorial.statistic.Stat;
import lombok.Getter;

import java.awt.*;

public class GameView extends View {
    /** The area in which messages are displayed. */
    @Getter private TextArea messageBox;

+    /** The currently displayed player information. */
+    private Layer playerInfoView;
+
+    /** The currently displayed target information. */
+    private Layer targetInfoView;

    /**
     * Constructs a new GameView.
     *
     * @param screen
     *          The screen on which the view is displayed.
     */
    public GameView(final Screen screen) {
        super(screen);
    }

    /**
     * Adds any components, defined in the model, to the view.
     *
     * @param model
     *          The model.
     */
    public void addModelComponents(final GameModel model) {
        initializeComponents();

        final Map map = model.getMap();
        final Player player = model.getPlayer();
        final Entity enemy = new Entity(Sprite.ENEMY, new Point(15, 12), "Gary");

+       displayPlayerInformation(player);
+       displayTargetInformation(enemy);

        map.getEntities().add(enemy);
        this.addComponent(map);

        this.addComponent(player);
        player.getLineOfSight().showLOSOnMap(map);

        this.addComponent(enemy);

        this.addComponent(messageBox);
+
+       // Add Equipment to Player
+       final Equipment sword = new Equipment(Sprite.UNKNOWN, "Sword", "A Sword", null, EquipmentSlot.MAIN_HAND);
+       sword.addStat(new BoundStat("Damage", 1, 10));
+       player.getInventory().equip(sword);
+
+       // Add Armor to Target
+       final Equipment shield = new Equipment(Sprite.UNKNOWN, "Shield", "A Shield", null, EquipmentSlot.OFF_HAND);
+       shield.addStat(new Stat("Armor", 3));
+       enemy.getInventory().equip(shield);
    }

    /** Initializes the components. */
    private void initializeComponents() {
        // Message Box
        final TextAreaBuilder builder = new TextAreaBuilder();
        builder.setPosition(0, 40);
        builder.setWidth(80);
        builder.setHeight(5);

        builder.setEditable(false);

        messageBox = builder.build();
    }
+
+   /**
+    * Displays the information of a player entity.
+    *
+    * @param player
+    *          The player.
+    */
+   public void displayPlayerInformation(final Player player) {
+       // Set the information panel.
+       Layer layer = Entity.getInformationPanel(player);
+       layer.getTiles().setPosition(80, 0);
+
+       if (playerInfoView != null) {
+           super.removeComponent(playerInfoView);
+       }
+
+       playerInfoView = layer;
+       super.addComponent(playerInfoView);
+   }
+
+   /**
+    * Displays the information of a targeted entity.
+    *
+    * @param entity
+    *          The target.
+    */
+   public void displayTargetInformation(final Entity entity) {
+       final Layer layer;
+
+       if (entity == null) {
+           layer = new Layer(new Dimension(40, 8));
+
+           // Print border
+           final RectanglePrinter rectanglePrinter = new RectanglePrinter();
+           rectanglePrinter.setWidth(40);
+           rectanglePrinter.setHeight(8);
+           rectanglePrinter.setTitle("No Target");
+           rectanglePrinter.print(layer.getTiles(), new Point(0, 0));
+       } else {
+           layer = Entity.getInformationPanel(entity);
+       }
+
+       layer.getTiles().setPosition(80, 8);
+
+       if (targetInfoView != null) {
+           super.removeComponent(targetInfoView);
+       }
+
+       targetInfoView = layer;
+       super.addComponent(targetInfoView);
+   }
}
```

# Results

![](https://i.imgur.com/jGaIN4V.gif)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/15_Entity_Labels)