Unlike previous sections, there is no visual result for this section. Further work must be completed before we can combine the combat and loot systems together.

# Definitions

Without the chance of a beneficial material reward, players might avoid combat and make a bee-line towards the end goal of the game. In order for slain enemies to drop items on death, we must create a loot system. In this system we will have loot tables and loot entries. Loot tables contain loot entries and each entry contains a single item with a drop chance. Each enemy can have a loot table which is capable of generating a list of items to drop when the enemy is slain.

With this in mind, we can define the LootTable and LootEntry classes as follows:

### LootTable

* A list containing all of the loot entries.
* A function to generate a list of loot for an entity to drop on death.
* Functions to add/remove loot entries.
    * Imagine if the game included quests. You might want to add a quest item to the loot table of a specific enemy, then remove it when the player acquires the item.

### LootEntry

* An item to drop.
    * E.g. Nægling, Sword of Beowulf.
* A drop chance.
    * E.g. A value of 5 represents a 5% chance for the item to drop.
* A function to determine if the item should be dropped.

# Code

## LootEntry

```java
package com.valkryst.VTerminal_Tutorial.item.loot;

import com.valkryst.VDice.DiceRoller;
import com.valkryst.VTerminal_Tutorial.item.Item;
import lombok.Getter;

public class LootEntry {
    /** The item to drop. */
    @Getter private final Item item;

    /** The drop chance. */
    @Getter private final int dropChance;

    /**
     * Constructs a new LootEntry.
     *
     * @param item
     *          The item to drop.
     *
     * @param dropChance
     *          The drop chance.
     */
    public LootEntry(final Item item, final int dropChance) {
        this.item = item;

        if (dropChance > 100) {
            this.dropChance = 100;
        } else if (dropChance < 0) {
            this.dropChance = 0;
        } else {
            this.dropChance = dropChance;
        }
    }

    /**
     * Determines whether or not the loot is dropped.
     *
     * @return
     *          Whether or not the loot is dropped.
     */
    public boolean drop() {
        if (dropChance == 0) {
            return false;
        } else {
            final DiceRoller diceRoller = new DiceRoller();
            diceRoller.addDice(100, 1);

            return diceRoller.roll() <= dropChance;
        }
    }
}
```

For the *drop()* function, we generate a random value from 1-100 and compare it to the drop chance. If the generated value is less than, or equal to, the drop chance, then the item drops. The following table shows a few examples of how the algorithm works.

| Drop Chance 	| Generated Value 	| Item Dropped 	|
|-------------	|-----------------	|--------------	|
| 5           	| 100             	| No           	|
| 5           	| 6               	| No           	|
| 5           	| 5               	| Yes          	|
| 5           	| 4               	| Yes          	|
| 5           	| 1               	| Yes          	|
| 100         	| 50              	| Yes          	|
| 65          	| 70              	| No           	|
| 32          	| 11              	| Yes          	|

As you can see, the drop chance is the percent chance of the item dropping. If the drop chance is 5, then there's a 5% chance that the item will drop.

## LootTable

```java
package com.valkryst.VTerminal_Tutorial.item.loot;

import com.valkryst.VTerminal_Tutorial.item.Item;

import java.util.ArrayList;
import java.util.List;

public class LootTable {
    /** The set of items that can be dropped. */
    private final List<LootEntry> entries;

    /** Constructs a new empty LootTable. */
    public LootTable() {
        entries = new ArrayList<>();
    }

    /**
     * Constructs a new LootTable.
     *
     * @param lootEntries
     *          The set of items that can be dropped.
     */
    public LootTable(final List<LootEntry> lootEntries) {
        if (lootEntries == null) {
            this.entries = new ArrayList<>();
        } else {
            this.entries = lootEntries;
        }
    }

    /**
     * Generates a set of loot from the loot table.
     *
     * @return
     *        The loot.
     */
    public List<Item> loot() {
        final List<Item> loot = new ArrayList<>();

        entries.forEach(entry -> {
            if (entry.drop() && (entry.getItem() != null)) {
                loot.add(entry.getItem());
            }
        });

        return loot;
    }

    /**
     * Adds a loot entry to the table.
     *
     * @param entry
     *          The entry.
     */
    public void addEntry(final LootEntry entry) {
        if (entry != null && (entry.getItem() != null)) {
            entries.add(entry);
        }
    }

    /**
     * Removes a loot entry from the table.
     *
     * @param entry
     *          The entry.
     */
    public void removeEntry(final LootEntry entry) {
        if (entry != null) {
            entries.remove(entry);
        }
    }
}
```

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/16_Loot)