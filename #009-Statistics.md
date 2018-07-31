# Definitions

When creating an entity such as a player or a creature, we need to define a set of statistics to describe the strengths and weaknesses of the entity. Thinking back to any computer, console, or table-top games that you may have played, you might notice that there are two main types of stats. There are stats which have no bounds (minimum and maximum values) as well as stats which do have bounds.

For our game, we're going to define both a Stat and a BoundStat class as follows:

* Stat
    * Value
        * The value of a stat. E.g. -3, -2, -1, 0, 1, 2, 3.
        * We're going to stay away from fractional values in order to keep our calculations simple.
    * List of runnable functions.
        * Each of these functions is run when the stat is changed.
        * E.g. A lambda function such as *() -> System.out.println("Your health has decreased.")* is a lambda function that can be run when the stat is changed.
    * Functions to get and set the value.
* BoundStat
    * Minimum Value
        * The minimum value that the stat's value can reach.
        * E.g. If health goes from 0-100, then the minimum value is 0.
    * Maximum Value
        * The maximum value that the stat's value can reach.
        * E.g. If health goes from 0-100, then the maximum value is 100.
    * Functions to get and set the minimum and maximum values.

With our Stat and BoundStat classes defined, we need to think of what basic stats to give all of our entities. Three of the most fundamental stats for an RPG are health, level, and experience. Health allows an entity to be killed, level is a rough indicator of the difficulty of an entity, and experience allows an entity to increase their level. We can now define the additions to our Entity class as follows:

* A hash map of stats.
    * The Key of each entry will be the stat name.
    * The Value of each entry will be the Stat or BoundStat object.
* A function to add a stat to the hash map.
* A function to remove a stat, by name, from the hash map.
* A function to retrieve a stat, by name, from the hash map.

# Code

## Stat

```java
package com.valkryst.VTerminal_Tutorial.statistic;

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

## BoundStat

```java
package com.valkryst.VTerminal_Tutorial.statistic;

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
public class Entity extends Layer {
    /** The stats. */
    private final HashMap<String, Stat> stats = new HashMap<>();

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

        // Set Core Stats
        final BoundStat health = new BoundStat("Health", 0, 00);
        final BoundStat level = new BoundStat("Level", 1, 1, 60);
        final BoundStat experience = new BoundStat("Experience", 0, 0, 100);
        
        addStat(health);
        addStat(level);
        addStat(experience);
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

The code above, for the Entity class, only shows the variable and functions described in our definitions. For the full code, view the updated [Entity class here](https://github.com/Valkryst/VTerminal_Tutorial/blob/09_Statistics/src/com/valkryst/VTerminal_Tutorial/entity/Entity.java).

Along with the additions from the definitions section, we've also created and added the health, level, and experience stats in the constructor.

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/09_Statistics)