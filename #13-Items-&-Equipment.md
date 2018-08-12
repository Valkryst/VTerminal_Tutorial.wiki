# Definitions

Although our combat system works for the moment, it's missing the weapons and armor that make things more interesting and give the player a choice as to how they would like to do combat. At the moment, every entity deals a [hard-coded amount of damage](https://github.com/Valkryst/VTerminal_Tutorial/blob/12_Combat_%26_Enemies/src/com/valkryst/VTerminal_Tutorial/action/AttackAction.java#L93) which is [slightly altered depending on the attack roll](https://github.com/Valkryst/VTerminal_Tutorial/blob/12_Combat_%26_Enemies/src/com/valkryst/VTerminal_Tutorial/action/AttackAction.java#L39).

We must define an Item class, an Equipment subclass of the Item class, and an EquipmentSlot enum to determine the slot in which a piece of Equipment can be equipped to. Each of the definitions are as follows:

### Item

* A sprite.
    * The visual representation of the entity.
    * E.g. A character with a fore/background color.
* A name.
    * The name of the item.
    * E.g. Excalibur 
* A description.
    * The description of the item.
    * E.g. A gilded long sword.
* A hashmap of stats.
    * The Key of each entry will be the stat name.
    * The Value of each entry will be the [Stat](https://github.com/Valkryst/VTerminal_Tutorial/blob/12_Combat_%26_Enemies/src/com/valkryst/VTerminal_Tutorial/statistic/Stat.java) or [BoundStat](https://github.com/Valkryst/VTerminal_Tutorial/blob/12_Combat_%26_Enemies/src/com/valkryst/VTerminal_Tutorial/statistic/BoundStat.java) object.
* A function to add a stat to the hash map.
* A function to remove a stat, by name, from the hash map.
* A function to retrieve a stat, by name, from the hash map.

### EquipmentSlot

* Enum values for a variety of equipment slots.
    * E.g. Head, Neck, Back, and Shoulders.
* A function to retrieve the name of the slot.

### Equipment

* An equipment slot.
    * Defines the slot in which the equipment item can be equipped.
    * E.g. Head, Neck, Back, and Shoulders.

# Code

## Item

```java
package com.valkryst.VTerminal_Tutorial.item;

import com.valkryst.VTerminal_Tutorial.Sprite;
import com.valkryst.VTerminal_Tutorial.statistic.Stat;
import lombok.Getter;

import java.util.HashMap;

public class Item {
    /** The sprite. */
    @Getter private final Sprite sprite;

    /** The name. */
    @Getter private final String name;

    /** The description. */
    @Getter private final String description;

    /** The stats. */
    private final HashMap<String, Stat> stats;

    /**
     * Constructs a new Item.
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
     */
    public Item(final Sprite sprite, final String name, final String description, final HashMap<String, Stat> stats) {
        this.sprite = (sprite == null ? Sprite.UNKNOWN : sprite);

        this.name = (name == null || name.isEmpty() ? "Unknown" : name);

        this.description = (description == null || description.isEmpty() ? "" : description);

        this.stats = (stats == null ? new HashMap<>() : stats);
    }

    /**
     * Adds a stat to the item.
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
     * Removes a stat, by name, from the item.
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
     * Retrieves a stat, by name, from the item.
     *
     * @param name
     *          The name of the stat.
     *
     * @return
     *          The stat.
     *          If the name is null, then null is returned.
     *          If the item has no stat that uses the specified name, then null is returned.
     */
    public Stat getStat(final String name) {
        if (name == null) {
            return null;
        }

        return stats.get(name.toLowerCase());
    }
}
```

Just in-case you haven't encountered it before, the constructor is using the [ternary operator](https://stackoverflow.com/a/25164343).

## EquipmentSlot

```java
package com.valkryst.VTerminal_Tutorial.item.equipment;

public enum EquipmentSlot {
    HEAD,
    NECK,
    BACK,
    SHOULDERS,
    CHEST,
    WRISTS,
    HANDS,
    WAIST,
    LEGS,
    FEET,
    MAIN_HAND,
    OFF_HAND;

    /**
     * Retrieves the name of the equipment slot.
     *
     * The first letter is capitalized and all underscores are converted to spaces.
     *
     * @return
     *         The name of the slot.
     */
    public String getName() {
        String name = this.name();
        name = name.toLowerCase();
        name = name.replace('_', ' ');
        name = name.substring(0, 1).toUpperCase() + name.substring(1);
        return name;
    }
}
```

## Equipment

```java
package com.valkryst.VTerminal_Tutorial.item;

import com.valkryst.VTerminal_Tutorial.Sprite;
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
}
```

You may notice that we're not using builders for the Item and Equipment classes, even though they're using quite a few constructor parameters. This decision was made in order to keep the code simple and concise. Normally, I would suggest using the builder pattern in this case, but we can avoid that for now. If either of these classes require more constructor parameters, then builders will be introduced into the tutorial code.

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/13_Items_&_Equipment)