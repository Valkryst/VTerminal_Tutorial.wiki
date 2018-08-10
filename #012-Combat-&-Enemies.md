I'm trying a different format for the *Code* portion of this section. In code blocks where existing code is altered, you will see '+' symbols for new/altered lines of code and '-' symbols for removed lines.

# Code Cleanup

## Pom

With the help of Unisyco, from the [Discord channel](https://discord.gg/57dx68W), a long-standing render issue with the 12/14pt fonts was resolved. If you are reading this section after *2018/August/11*, then your pom file should already be using the latest version.

```xml
<dependency>
    <groupId>com.github.Valkryst</groupId>
    <artifactId>VTerminal</artifactId>
    <version>f5aba4f</version>
</dependency>
```

Please note that this is an experimental build using the new rendering algorithm. There may be render issues under certain circumstances. This pom-file section will be updated to use the latest release when possible.

## Entity

An error was made when we originally wrote the Entity class, the health value was set to 0. In the constructor of the Entity class, you will need to change the health stat delcaration to the following.

```java
final BoundStat health = new BoundStat("Health", 0, 100);
```

# Definitions

With the groundwork laid-out, we can now move onto the creation of a combat system. For the moment, we're going to consider any non-player entity as an enemy, so we don't need to create a new Enemy subclass of the [Entity](https://github.com/Valkryst/VTerminal_Tutorial/blob/11_Messages/src/com/valkryst/VTerminal_Tutorial/entity/Entity.java) class.

For our combat system, we want entities to be able to perform an attack action and a death action. The attack action will implement the combat mechanics laid out in the table and diagram below.

| Action          | Effect                                      | Occurrence Percent | Occurrence Range (1-20) |
|:-----------------|---------------------------------------------|:--------------------:|:-------------------------:|
| Critical Miss   | Attacker deals 1x damage to self.           | 5%       | 1                       |
| Normal Miss     | Target dodges the attack. | 15%      | 2-4                     |
| Normal Attack   | Attacker deals 1x damage to target.         | 60%     | 5-16                    |
| Double Attack   | Attacker deals 2x damage to target.         | 15%      | 17-19                   |
| Critical Attack | Attacker deals 3x damage to target.         | 5%       | 20                      |

![](https://i.imgur.com/N6iXPCk.png)

Although the diagram mentions running the target's combat AI, implementation of the AI is not a part of this section. It will be covered in the future.

Aside from minor changes and additions to the Action, Entity, GameController, GameView, Message, and MoveAction classes, we have to define both the AttackAction and DeathAction classes. The AttackAction class is defined as follows:

* An instance variable to hold the target entity.
* An instance variable to hold the roll (1-20) which determines if the attack is a miss, hit, crit, etc...
* An overridden *perform* function which handles the core mechanics of the combat system.
* A function to calculate the damage dealt.
* A number of helper functions, used to create messages specific to each type of attack.

The DeathAction class is defined as follows:

* An overridden *perform* function which removes the dying entity from the map, view, and displays a death message.

# Code

## Pom

We're going to be using the VDice library for random rolls, so add it as a dependency in the *Pom.xml* file.

```xml
<dependency>
    <groupId>com.github.Valkryst</groupId>
    <artifactId>VDice</artifactId>
    <version>1.1.2</version>
</dependency>
```

The following example uses the VDice library to roll a 1d20. The result of this roll is a value from 1 to 20, so the results 1, 2, 10, 15, 18, and 20 are all possible results of the roll.

```java
final DiceRoller diceRoller = new DiceRoller();
 diceRoller.addDice(20, 1);
final int result = diceRoller.roll();
```

## Action

Because we want to display combat messages, we need to rewrite the *perform* function of the Action and MoveAction classes to use the GameController class as an input variable. Along with changes to these action classes, we also need to update the Entity and GameController classes to reflect changes in the action calsses.

```java
package com.valkryst.VTerminal_Tutorial.action;

import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;

import java.util.ArrayList;
import java.util.List;

public class Action {
    /** The runnable functions to run when the action is performed. */
    private final List<Runnable> runnables = new ArrayList<>();

    /**
     * Performs the action and runs all of the runnable functions.
     *
     * Does nothing if the map or entity are null.
     *
+    * @param controller
+    *          The game controller.
     *
     * @param entity
     *          The entity performing the action.
     */
+   public void perform(final GameController controller, final Entity entity) {
+       if (controller.getModel().getMap() == null || entity == null) {
            return;
        }

        runnables.forEach(Runnable::run);
    }

    /**
     * Adds a runnable function to the action.
     *
     * @param runnable
     *          The runnable function.
     */
    public void addRunnable(final Runnable runnable) {
        if (runnable == null) {
            return;
        }

        runnables.add(runnable);
    }

    /**
     * Removes a runnable function from the action.
     *
     * @param runnable
     *          The runnable function.
     */
    public void removeRunnable(final Runnable runnable) {
        if (runnable == null) {
            return;
        }

        runnables.remove(runnable);
    }

    /** Removes all runnable functions from the action. */
    public void removeAllRunnables() {
        runnables.clear();
    }
}
```

## MoveAction

```java
package com.valkryst.VTerminal_Tutorial.action;

import com.valkryst.VTerminal_Tutorial.LineOfSight;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.entity.Player;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;

import java.awt.*;
import java.util.List;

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
+   public void perform(final GameController controller, final Entity self) {
+       final Map map = controller.getModel().getMap();
+
        if (map == null || self == null) {
            return;
        }

+       // Attack any enemies at new location:
+       for (final Entity target : map.getEntities()) {
+           if (target.getPosition().equals(newPosition)) {
+               // If the Entity being moved is the player, then we attack non-player entities.
+               // Else if the Entity being moved isn't the player, then we attack player entities.
+               if (self instanceof Player) {
+                   if (target instanceof Player == false) {
+                       new AttackAction(target).perform(controller, self);
+                       return;
+                   }
+               } else {
+                   if (target instanceof Player) {
+                       new AttackAction(target).perform(controller, self);
+                       return;
+                   }
+               }
+           }
+       }
+
+       // Move to the new location:
        if (map.isPositionFree(newPosition)) {
            super.perform(controller, self);
            self.getTiles().setPosition(newPosition);

            if (self instanceof Player) {
                final LineOfSight los = self.getLineOfSight();
                los.hideLOSOnMap(map);
                los.move(dx, dy);
                los.showLOSOnMap(map);
            } else {
                self.getLineOfSight().move(dx, dy);
            }
        }
    }
}
```

## Entity

```java
package com.valkryst.VTerminal_Tutorial.entity;

import com.valkryst.VTerminal.Tile;
import com.valkryst.VTerminal.component.Layer;
import com.valkryst.VTerminal_Tutorial.LineOfSight;
import com.valkryst.VTerminal_Tutorial.Sprite;
import com.valkryst.VTerminal_Tutorial.action.Action;
import com.valkryst.VTerminal_Tutorial.action.MoveAction;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;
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
        final BoundStat health = new BoundStat("Health", 0, 00);
        final BoundStat level = new BoundStat("Level", 1, 1, 60);
        final BoundStat experience = new BoundStat("Experience", 0, 0, 100);

        addStat(health);
        addStat(level);
        addStat(experience);
    }

    /**
     * Performs all of the entity's actions.
     *
+    * @param controller
+    *          The game controller.
     */
+    public void performActions(final GameController controller) {
        for (final Action action : actions) {
+            action.perform(controller, this);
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
}
```

## GameController

```java
package com.valkryst.VTerminal_Tutorial.gui.controller;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.Message;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.entity.Player;
import com.valkryst.VTerminal_Tutorial.gui.model.GameModel;
import com.valkryst.VTerminal_Tutorial.gui.view.GameView;
import lombok.Getter;
import lombok.NonNull;

import javax.swing.*;
import java.awt.*;
import java.awt.event.KeyEvent;
import java.awt.event.KeyListener;

public class GameController extends Controller<GameView, GameModel> {
    /** The timer which runs the game loop. */
    @Getter private final Timer timer;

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

        super.view.addModelComponents(model);

        // Create and start the game-loop timer.
        final Map map = model.getMap();

        timer = new Timer(16, e -> {
            for (final Entity entity : map.getEntities()) {
+               entity.performActions(this);
            }

            map.updateLayerTiles();

            screen.draw();
        });
        timer.setInitialDelay(0);
        timer.start();
    }

    /** Creates any event handlers required by the view. */
    private void initializeEventHandlers() {
        final Player player = super.model.getPlayer();

        final KeyListener keyListener = new KeyListener() {
            @Override
            public void keyTyped(final KeyEvent e) {
            }

            @Override
            public void keyPressed(final KeyEvent e) {
            }

            @Override
            public void keyReleased(final KeyEvent e) {
                switch (e.getKeyCode()) {
                    case KeyEvent.VK_W:
                    case KeyEvent.VK_UP: {
                        player.move(0, -1);
                        break;
                    }

                    case KeyEvent.VK_S:
                    case KeyEvent.VK_DOWN: {
                        player.move(0, 1);
                        break;
                    }

                    case KeyEvent.VK_A:
                    case KeyEvent.VK_LEFT: {
                        player.move(-1, 0);
                        break;
                    }

                    case KeyEvent.VK_D:
                    case KeyEvent.VK_RIGHT: {
                        player.move(1, 0);
                        break;
                    }
                }
            }
        };

        super.getModel().getEventListeners().add(keyListener);
    }

    /**
     * Adds a message to the message box.
     *
     * @param message
     *          The message.
     */
    public void displayMessage(final Message message) {
        if (message != null) {
            view.getMessageBox().appendText(message.getMessage());
        }
    }
}
```

## Message

In order to simplify message creation, we add the *appendEntityName()* function to the Message class.

```java
package com.valkryst.VTerminal_Tutorial;

import com.valkryst.VTerminal.Tile;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import lombok.Getter;

import java.awt.*;

public class Message {
    /** The default background color of all messages. */
    private final static Color DEFAULT_BACKGROUND_COLOR = new Color(0xFF8E999E);
    /** The default foreground color of all messages. */
    private final static Color DEFAULT_FOREGROUND_COLOR = new Color(0xFF68D0FF);

    /** The message. */
    @Getter private Tile[] message;

    /** Constructs a new message. */
    public Message() {
        this.message = prepareString(0);
    }

    /**
     * Constructs a new message.
     *
     * @param message
     *          The message.
     */
    public Message(final String message) {
        if (message == null) {
            this.message = prepareString(0);
        } else {
            this.message = prepareString(message);
        }
    }


    /**
     * Prepares an array of tiles with the default message box colors.
     *
     * @param length
     *          The length of the array.
     *
     * @return
     *          The array.
     */
    public static Tile[] prepareString(final int length) {
        final Tile[] tiles = new Tile[length];

        for (int i = 0 ; i < tiles.length ; i++) {
            tiles[i] = new Tile(' ');
            tiles[i].setBackgroundColor(DEFAULT_BACKGROUND_COLOR);
            tiles[i].setForegroundColor(DEFAULT_FOREGROUND_COLOR);
        }

        return tiles;
    }

    /**
     * Prepares a string with the default message box colors.
     *
     * @param text
     *          The text of the AsciiString,
     *
     * @return
     *          The tiles.
     */
    public static Tile[] prepareString(final String text) {
        if (text == null) {
            return new Tile[0];
        }

        final Tile[] tiles = new Tile[text.length()];

        for (int i = 0 ; i < text.length() ; i++) {
            tiles[i] = new Tile(text.charAt(i));
            tiles[i].setCharacter(text.charAt(i));
            tiles[i].setBackgroundColor(DEFAULT_BACKGROUND_COLOR);
            tiles[i].setForegroundColor(DEFAULT_FOREGROUND_COLOR);
        }

        return tiles;
    }

    /**
     * Appends a string to the message.
     *
     * @param text
     *          The text.
     *
     * @return
     *          This.
     */
    public Message append(final String text) {
        if (text != null) {
            append(prepareString(text));
        }

        return this;
    }

    /**
     * Appends an array of tiles to the message.
     *
     * @param text
     *           The text.
     *
     * @return
     *          This.
     */
    public Message append(final Tile[] text) {
        if (text == null) {
            return this;
        }

        final Tile[] newMessage = new Tile[message.length + text.length];

        for (int i = 0 ; i < message.length ; i++) {
            newMessage[i] = new Tile(' ');
            newMessage[i].copy(message[i]);
        }

        for (int i = message.length ; i < newMessage.length ; i++) {
            newMessage[i] = new Tile(' ');
            newMessage[i].copy(text[i - message.length]);
        }

        message = newMessage;

        return this;
    }

+   /**
+    * Appends the name of an entity to the message.
+    *
+    * The entity's name uses the foreground color of it's sprite.
+    *
+    * @param entity
+    *          The entity.
+    *
+    * @return
+    *          This.
+    */
+   public Message appendEntityName(final Entity entity) {
+       final String name;
+       final Color color;
+
+       if (entity == null) {
+           name = "Null";
+           color = Color.MAGENTA;
+       } else {
+           name = entity.getName();
+           color = entity.getSprite().getForegroundColor();
+       }
+
+       final Tile[] selfName = Message.prepareString(name);
+
+       for (final Tile tile : selfName) {
+           tile.setForegroundColor(color);
+       }
+
+       append(selfName);
+
+       return this;
+   }
}
```

## DeathAction

```java
package com.valkryst.VTerminal_Tutorial.action;

import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.Message;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;

public class DeathAction extends Action {
    @Override
    public void perform(final GameController controller, final Entity self) {
        super.perform(controller, self);

        if (controller == null || self == null) {
            return;
        }

        final Map map = controller.getModel().getMap();

        if (map != null) {
            map.getEntities().remove(self);
            controller.getView().removeComponent(self);
            controller.displayMessage(new Message().appendEntityName(self).append(" has died."));
        }
    }
}
```

## AttackAction

```java
package com.valkryst.VTerminal_Tutorial.action;

import com.valkryst.VDice.DiceRoller;
import com.valkryst.VTerminal_Tutorial.Message;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;
import com.valkryst.VTerminal_Tutorial.statistic.BoundStat;

public class AttackAction extends Action {
    /** The target. */
    private final Entity target;

    /** The result of the roll which determines the type of attack to perform. */
    private final int actionRoll;

    /**
     * Constructs a new AttackAction.
     *
     * @param target
     *          The target.
     */
    public AttackAction(final Entity target) {
        this.target = target;

        final DiceRoller diceRoller = new DiceRoller();
        diceRoller.addDice(20, 1);
        actionRoll = diceRoller.roll();
    }

    @Override
    public void perform(final GameController controller, final Entity self) {
        if (controller == null || self == null || target == null) {
            return;
        }

        int damage = 0;
        Message message = new Message();

        // Critical Miss
        if (actionRoll == 1) {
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
            damage = getDamageDealt(self, target);
            message = getAttackMessage(self, damage);
        }

        // Double Attack
        if (actionRoll > 16 && actionRoll < 20) {
            damage = getDamageDealt(self, target) * 2;
            message = getDoubleAttackMessage(self, damage);
        }

        // Critical Attack
        if (actionRoll == 20) {
            damage = getDamageDealt(self, target) * 3;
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

        if (health.getValue() == health.getMinValue()) {
            new DeathAction().perform(controller, target);
        }
    }

    /**
     * Calculates the damage to deal.
     *
     * @param self
     *        The attacking creature.
     *
     * @param target
     *        The creature being attacked.
     *
     * @return
     *        The damage dealt.
     */
    private static int getDamageDealt(final Entity self, final Entity target) {
        // todo Change this to something other than a static value in the future.
        return 10;
    }

    /**
     * Constructs a critical miss message.
     *
     * @param self
     *          The creature that missed.
     *
     * @param damage
     *          The damage dealt.
     *
     * @return
     *          The message.
     */
    private Message getCriticalMissMessage(final Entity self, final int damage) {
        return new Message().appendEntityName(self)
                               .append(" missed and attacked itself for" + damage + " damage.");
    }

    /**
     * Constructs an attack missed message.
     *
     * @param self
     *          The attacking creature.
     *
     * @return
     *          The message.
     */
    private Message getAttackMissMessage(final Entity self) {
        return new Message().appendEntityName(self).append(" missed it's target.");
    }

    /**
     * Constructs a no-damage message.
     *
     * @param self
     *          The attacking creature.
     *
     * @return
     *          The message.
     */
    private Message getDodgeMessage(final Entity self) {
        return new Message().appendEntityName(target)
                .append(" dodged ")
                .appendEntityName(self)
                .append("'s attack.");
    }

    /**
     * Constructs an attack message.
     *
     * @param self
     *          The attacking creature.
     *
     * @param damage
     *          The damage dealt.
     *
     * @return
     *          The message.
     */
    private Message getAttackMessage(final Entity self, final int damage) {
        return new Message().appendEntityName(self)
                               .append(" attacked ")
                               .appendEntityName(target)
                               .append(" for " + damage + " damage.");
    }

    /**
     * Constructs a double-attack message.
     *
     * @param self
     *          The attacking creature.
     *
     * @param damage
     *          The damage dealt.
     *
     * @return
     *          The message.
     */
    private Message getDoubleAttackMessage(final Entity self, final int damage) {
        return new Message().appendEntityName(self)
                               .append(" landed a heavy attack against ")
                               .appendEntityName(target)
                               .append(" for " + damage + " damage.");
    }

    /**
     * Constructs a critical attack message.
     *
     * @param self
     *          The attacking creature.
     *
     * @param damage
     *          The damage dealt.
     *
     * @return
     *          The message.
     */
    private Message getCriticalAttackMessage(final Entity self, final int damage) {
        return new Message().appendEntityName(self)
                               .append(" landed a critical attack against ")
                               .appendEntityName(target)
                               .append(" for " + damage + " damage.");
    }
}
```

## GameView

In order to test the new combat system, we have to update the GameView to add an enemy entity to the map.

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.builder.TextAreaBuilder;
import com.valkryst.VTerminal.component.TextArea;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.Sprite;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.entity.Player;
import com.valkryst.VTerminal_Tutorial.gui.model.GameModel;
import lombok.Getter;

import java.awt.*;

public class GameView extends View {
    /** The area in which messages are displayed. */
    @Getter private TextArea messageBox;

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
+       final Entity enemy = new Entity(Sprite.ENEMY, new Point(15, 12), "Gary");

+       map.getEntities().add(enemy);
        this.addComponent(map);

        this.addComponent(player);
        player.getLineOfSight().showLOSOnMap(map);

+       this.addComponent(enemy);

        this.addComponent(messageBox);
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
}
```

# Result

![](https://i.imgur.com/76Rp1kq.gif)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/12_Combat_&_Enemies)