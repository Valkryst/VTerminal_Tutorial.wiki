# Definitions

In order to update the [combat system](https://github.com/Valkryst/VTerminal_Tutorial/wiki/%23012-Combat-&-Enemies) to make use of the attacker's weapons and the target's armor, both entities must have an inventory in which their equipment resides. For the inventory, we want entities to be able to equip one item for each of the [EquipmentSlots](https://github.com/Valkryst/VTerminal_Tutorial/blob/13_Items_%26_Equipment/src/com/valkryst/VTerminal_Tutorial/item/EquipmentSlot.java) and to hold a number of non-equipped items.

The Inventory class is defined as follows:

* A hashmap of equipped items.
    * The Key of each entry will be the EquipmentSlot.
        * This ensures that only one item of each slot type can be equipped at a time.
    * The Value of each entry will be the [Equipment](https://github.com/Valkryst/VTerminal_Tutorial/blob/13_Items_%26_Equipment/src/com/valkryst/VTerminal_Tutorial/item/Equipment.java) item.
* An array of non-equipped [Items](https://github.com/Valkryst/VTerminal_Tutorial/blob/13_Items_%26_Equipment/src/com/valkryst/VTerminal_Tutorial/item/Item.java).
    * Traditionally, this is the inventory. 
    * In our case, the equipped items and the traditional inventory are combined to create the inventory.
* A function to equip an item.
* A function to unequip an item.
* A function to put an item in the inventory.
* A function to remove an item from the inventory.
* A function to clear the inventory of all items and equipment.
* A function to get the item equipped in a specific slot.
* A function to get a non-equipped item from a specific index of the item array.
* A function to get the size of the item array.

After adding the new Inventory class, we have to add an Inventory object to the Entity class, add *rollDamage* and *getArmor* functions to the Equipment class, and update the *AttackAction* class to make use of equipped items.

# Code

## Inventory

```java
package com.valkryst.VTerminal_Tutorial.item;

import java.util.Arrays;
import java.util.HashMap;

public class Inventory {
    /** The equipped items. */
    private final HashMap<EquipmentSlot, Equipment> equipment = new HashMap<>();

    /** The non-equipped items. */
    private final Item[] items;

    /**
     * Constructs a new Inventory.
     *
     * @param size
     *          The number of items that can be held in the inventory, not including equipped items.
     */
    public Inventory(final int size) {
        items = new Item[size];
    }

    /**
     * Equips an item.
     *
     * If another item is equipped in the same slot that the new item is being equipped to, then the currently
     * equipped item is removed and placed in the inventory before the new item is equipped.
     *
     * If there is no room in the inventory, then nothing happens.
     *
     * @param item
     *          The item to equip.
     */
    public void equip(final Equipment item) {
        if (item == null) {
            return;
        }

        final EquipmentSlot slot = item.getSlot();

        if (put(equipment.get(slot))) {
            equipment.put(slot, item);
        }
    }

    /**
     * Unequips an item and places it in the inventory.
     *
     * If there is no room in the inventory, then nothing happens.
     *
     * @param slot
     *          The slot of the item to unequip.
     */
    public void unequip(final EquipmentSlot slot) {
        if (put(equipment.get(slot))) {
            equipment.remove(slot);
        }
    }

    /**
     * Places an item in the first available inventory slot.
     *
     * If there is no room in the inventory, then nothing happens.
     *
     * @param item
     *          The item.
     *
     * @return
     *          Whether the item was placed in the inventory.
     */
    public boolean put(final Item item) {
        if (item == null) {
            return true;
        }

        for (int i = 0 ; i < items.length ; i++) {
            if (items[i] == null) {
                items[i] = item;
                return true;
            }
        }

        return false;
    }

    /**
     * Removes an item from the inventory.
     *
     * If multiple matching items exist in the inventory, then only the first is removed.
     *
     * @param item
     *          The item.
     */
    public void remove(final Item item) {
        if (item == null) {
            return;
        }

        for (int i = 0 ; i < items.length ; i++) {
            if (items[i].equals(item)) {
                items[i] = null;
            }
        }
    }

    /**
     * Removes an item at a specific index.
     *
     * @param index
     *          The index.
     */
    public void remove(final int index) {
        if (index < 0 || index >= items.length) {
            return;
        }

        items[index] = null;
    }

    /** Removes all equipment and items from the inventory. */
    public void clear() {
        equipment.clear();
        Arrays.fill(items, null);
    }

    /**
     * Retrieves the item equipped in a specific slot.
     *
     * @param slot
     *          The slot.
     *
     * @return
     *          The item.
     *          Null if no item is equipped to the slot.
     */
    public Equipment getEquipment(final EquipmentSlot slot) {
        return equipment.get(slot);
    }

    /**
     * Retrieves the item at a specific index.
     *
     * @param index
     *          The index.
     *
     * @return
     *          The item.
     *          Null if the index is outside of the inventory's bounds.
     *          Null if there is no item at the index.
     */
    public Item getItem(final int index) {
        if (index < 0 || index >= items.length) {
            return null;
        }

        return items[index];
    }

    /**
     * Retrieves the size of the inventory, excluding equipment slots.
     *
     * @return
     *          The number of items that can be held in the inventory, not including equipped items.
     */
    public int getSize() {
        return items.length;
    }
}
```

## Equipment

```java
package com.valkryst.VTerminal_Tutorial.item;

import com.valkryst.VDice.DiceRoller;
import com.valkryst.VTerminal_Tutorial.Sprite;
import com.valkryst.VTerminal_Tutorial.statistic.BoundStat;
import com.valkryst.VTerminal_Tutorial.statistic.Stat;
import lombok.Getter;

import java.util.HashMap;

public class Equipment extends Item {
    /** The slot in which this item can be equipped. */
    @Getter private final EquipmentSlot slot;

    /**
     * Constructs a new piece of Equipment.
     *
     * @param sprite
     *          The sprite.
     *
     * @param name
     *          The name.
     *
     * @param description
     *          The description.
     *
     * @param stats
     *          The stats.
     *
     * @param slot
     *          The slot in which this item can be equipped.
     */
    public Equipment(final Sprite sprite, final String name, final String description, final HashMap<String, Stat> stats, final EquipmentSlot slot) {
        super(sprite, name, description, stats);
        this.slot = (slot == null ? EquipmentSlot.UNKNOWN : slot);
    }
+
+    /**
+     * Uses the damage stat to perform a damage roll. The result is a value between the min and max damage
+     * values of the stat.
+     *
+     * If this piece of equipment doesn't have a damage stat, then 0 is returned.
+     *
+     * @return
+     *          The rolled damage value.
+     */
+    public int rollDamage() {
+        final BoundStat damageStat = (BoundStat) super.getStat("Damage");
+
+        if (damageStat == null) {
+            return 0;
+        }
+
+        final int minDamage = damageStat.getMinValue();
+        final int maxDamage = damageStat.getMaxValue();
+
+        final DiceRoller diceRoller = new DiceRoller();
+        diceRoller.addDice(maxDamage - minDamage, 1);
+
+        return diceRoller.roll() + minDamage;
+    }
+
+    /**
+     * Retrieves the armor value from the armor stat.
+     *
+     * If this piece of equipment doesn't have an armor stat, then 0 is returned.
+     *
+     * @return
+     *          The armor value of the armor stat.
+     */
+    public int getArmor() {
+        final Stat armor = super.getStat("Armor");
+
+        if (armor == null) {
+            return 0;
+        }
+
+        return armor.getValue();
+    }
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

+    /** The inventory. */
+    @Getter private final Inventory inventory = new Inventory(26);
+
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
}
```

## AttackAction

The *getDamageDealt* function has been renamed to *calculateDamage*.

```java
package com.valkryst.VTerminal_Tutorial.action;

import com.valkryst.VDice.DiceRoller;
import com.valkryst.VTerminal_Tutorial.Message;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;
import com.valkryst.VTerminal_Tutorial.item.Equipment;
import com.valkryst.VTerminal_Tutorial.item.EquipmentSlot;
import com.valkryst.VTerminal_Tutorial.item.Inventory;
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
+            damage = calculateDamage(self, self);
+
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
+            damage = calculateDamage(self, target);
            message = getAttackMessage(self, damage);
        }

        // Double Attack
        if (actionRoll > 16 && actionRoll < 20) {
+            damage = calculateDamage(self, target) * 2;
            message = getDoubleAttackMessage(self, damage);
        }

        // Critical Attack
        if (actionRoll == 20) {
+            damage = calculateDamage(self, target) * 3;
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
+    private int calculateDamage(final Entity self, final Entity target) {
+        // Calculate Target Armor
+        final Inventory targetInventory = target.getInventory();
+
+        int armor = 0;
+
+        for (final EquipmentSlot slot : EquipmentSlot.values()) {
+            armor += targetInventory.getEquipment(slot).getArmor();
+        }
+
+        // Calculate Damage
+        final Inventory selfInventory = self.getInventory();
+        final Equipment mainHand = selfInventory.getEquipment(EquipmentSlot.MAIN_HAND);
+        final Equipment offHand = selfInventory.getEquipment(EquipmentSlot.OFF_HAND);
+
+        final int damage = mainHand.rollDamage() + offHand.rollDamage();
+
+        // Calculate Result
+        final int result = damage - armor;
+        return result > 0 ? result : 0;
+    }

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
+                              .append(" missed and attacked itself for " + damage + " damage.");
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

# Results

## Combat #1

This GIF shows combat where the player has no weapons and the target has no armor.

![](https://i.imgur.com/bzOfljL.gif)

## Combat #2

This GIF shows combat where the player has a weapon and the target has no armor.

![](https://i.imgur.com/4WZ1HYr.gif)

To replicate this behaviour, rewrite your *GameView* class as follows:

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
import com.valkryst.VTerminal_Tutorial.item.Equipment;
import com.valkryst.VTerminal_Tutorial.item.EquipmentSlot;
import com.valkryst.VTerminal_Tutorial.statistic.BoundStat;
import com.valkryst.VTerminal_Tutorial.statistic.Stat;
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
        final Entity enemy = new Entity(Sprite.ENEMY, new Point(15, 12), "Gary");

        map.getEntities().add(enemy);
        this.addComponent(map);
+
+        // Add Equipment to Player
+        final Equipment sword = new Equipment(Sprite.UNKNOWN, "Sword", "A Sword", null, EquipmentSlot.MAIN_HAND);
+        sword.addStat(new BoundStat("Damage", 1, 10));
+        player.getInventory().equip(sword);

        this.addComponent(player);
        player.getLineOfSight().showLOSOnMap(map);

        this.addComponent(enemy);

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

# Combat #3

This GIF shows combat where the player has a weapon and the target has a shield with armor. Notice how it takes much longer to kill the target because the damage is slightly mitigated by the shield's armor.

![](https://i.imgur.com/iFuU6XW.gif)

To replicate this behaviour, rewrite your *GameView* class as follows:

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
import com.valkryst.VTerminal_Tutorial.item.Equipment;
import com.valkryst.VTerminal_Tutorial.item.EquipmentSlot;
import com.valkryst.VTerminal_Tutorial.statistic.BoundStat;
import com.valkryst.VTerminal_Tutorial.statistic.Stat;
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
        final Entity enemy = new Entity(Sprite.ENEMY, new Point(15, 12), "Gary");

        map.getEntities().add(enemy);
        this.addComponent(map);
+
+        // Add Equipment to Player
+        final Equipment sword = new Equipment(Sprite.UNKNOWN, "Sword", "A Sword", null, EquipmentSlot.MAIN_HAND);
+        sword.addStat(new BoundStat("Damage", 1, 10));
+        player.getInventory().equip(sword);
+
+        // Add Armor to Target
+        final Equipment shield = new Equipment(Sprite.UNKNOWN, "Shield", "A Shield", null, EquipmentSlot.OFF_HAND);
+        shield.addStat(new Stat("Armor", 3));
+        enemy.getInventory().equip(shield);

        this.addComponent(player);
        player.getLineOfSight().showLOSOnMap(map);

        this.addComponent(enemy);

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

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/14_Inventory)