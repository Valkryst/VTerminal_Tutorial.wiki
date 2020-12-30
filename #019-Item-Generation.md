As with section #17, don't be afraid of this section's length, but please take the time to carefully read through and understand the new code. If you run into any issues, or need some help, feel free to open an [issue on GitHub](https://github.com/Valkryst/VTerminal_Tutorial/issues) or message me VIA the [VTerminal discord channel](https://discord.gg/57dx68W).

# Goals

When considering the creation of loot, equipment, and items in a game, there are two clear methods. The first is to generate an item using mathematical formulas and the second is to choose an item from a hand-made set of items. It is my goal to eventually cover both of these methods, but this tutorial section only covers generated items.

In order to come up with the formulas required to generate an item, we must first define the aspects of an item that generation can set. For this tutorial, we're going to generate the name, stats, and description, along with two new aspects known as rarity and material. To determine the stats, or lack thereof, of an item, the generation process will choose an *EquipmentModifier* that specifies a suffix for the item's name as well as zero or more stats that the item can be generated with. [Credit to World of Warcraft for the idea of *EquipmentModifiers*.](https://wow.gamepedia.com/Item_suffix#Animal_suffixes_and_other_Two-stat_suffixes)

> E.g. The *Rhino* modifier allows an item to be generated with both Stamina and Strength and appends the suffix "*of the Rhino*" to the end of the item's name.

Both rarity and material affect the name and stats of an item. Rarity affects the color of an item's name while the material becomes a part of the item's name, so you could have a rare *Bronze Sword* where *Bronze* is the material and the name is colored blue to signify the rarity. Not only is the name affected by rarity and material, but they both act as multipliers for the generated stats. [This spreadsheet defines the formulas for material and rarity generation.](https://docs.google.com/spreadsheets/d/1sorAC0RF0ilO9Kc7lBS8e6IYgjW0WUJhGOoS15gVnmU/edit#gid=1056732873)

> E.g. A rare *Bronze Sword* may have a *2x* damage for being *Bronze* and an additional *4x* damage for being *rare*. This gives a total of *2x * 4x = 8x* damage.

The goals of this tutorial section are as follows:

* Be able to generate an item where the name, stats, description, rarity, and material are chosen by some arbitrary mathematical formulas.
    * Generation must work for levels 1-60.
    * Generation must support both armor and weapons.
    * Generation must have some semblance of balance, though it needn't be perfect.
    * Generated names must be in the form "*Material Name + EquipmentSlot Name + Suffix*".
        * E.g. *Adamantine Armor*
        * E.g. *Bronze Sword of the Tiger*
        * E.g. *Iron Gloves of the Rhino*
* Be able to view the name, stats, description, rarity, and material of an item in the inventory screen.
    * Bonus Objective - Be able to view a visual representation of the item in the inventory screen.
* Be able to view the total stats of the player, combined with the stats of all equipped items, in the inventory screen.

# Code

## Pom

* Updates project to JDK/JRE 11.
    * You don't need to do this, but I'm working on updating all of my projects from JDK/JRE 8 to JDK/JRE 11.
* Updates VTerminal to version 3.6.0.
* Removes VJSON dependency, because it has not yet been used.
* Removes the build section. This would only be necessary if we're building our Jar VIA Maven.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.github.Valkryst</groupId>
    <artifactId>VTerminal_Tutorial</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
+       <maven.compiler.source>11</maven.compiler.source>
+       <maven.compiler.target>11</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    </properties>

    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.4</version>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>com.github.Valkryst</groupId>
            <artifactId>VTerminal</artifactId>
+           <version>3.6.0</version>
        </dependency>
        <dependency>
            <groupId>com.github.Valkryst</groupId>
            <artifactId>VDice</artifactId>
            <version>1.1.2</version>
        </dependency>
-       <dependency>
-           <groupId>com.github.Valkryst</groupId>
-           <artifactId>VJSON</artifactId>
-           <version>d3313e4</version>
-       </dependency>
    </dependencies>
-
-   <build>
-       <sourceDirectory>src</sourceDirectory>
-       <resources>
-           <resource>
-               <directory>res</directory>
-           </resource>
-       </resources>
-       <plugins>
-           <!--- Creates a JAR of the source files in the target directory during build. -->
-           <plugin>
-               <groupId>org.apache.maven.plugins</groupId>
-               <artifactId>maven-source-plugin</artifactId>
-               <version>3.0.1</version>
-               <executions>
-                   <execution>
-                       <id>attach-sources</id>
-                       <goals>
-                           <goal>jar</goal>
-                       </goals>
-                   </execution>
-               </executions>
-           </plugin>
-
-           <!--- Generates JavaDoc files during build. -->
-           <plugin>
-               <groupId>org.apache.maven.plugins</groupId>
-               <artifactId>maven-javadoc-plugin</artifactId>
-               <version>3.0.0</version>
-               <executions>
-                   <execution>
-                       <id>attach-javadocs</id>
-                       <goals>
-                           <goal>jar</goal>
-                       </goals>
-                   </execution>
-               </executions>
-           </plugin>
-
-           <!-- Used, during the test phase of the build, to run the unit tests -->
-           <plugin>
-               <groupId>org.apache.maven.surefire</groupId>
-               <artifactId>surefire</artifactId>
-               <version>2.21.0</version>
-           </plugin>
-       </plugins>
-   </build>
</project>
```

## Color Palettes

Each of these color palettes will be used, further down, when updating the inventory screen to show the rarity of each item.

**Since the creation of this tutorial, the library has undergone a number of changes. This section is no-longer up-to-date and it will not be updated until the rewrite of VTerminal is completed. You can make copies of [Default.json](https://github.com/Valkryst/VTerminal/blob/master/src/main/resources/Palettes/Default.json) and adjust them in a manner similar to the one described in this section. You can then use the `.setPalette(new Java2DPalette("/Path/to/palette.json"), true);` function to apply your new palettes to individual components. - Valkryst, (30/12/2020)**

### ItemDescriptionColorPalette

Used, further down, to fix a visual issue in the inventory.

```java
+package com.valkryst.VTerminal_Tutorial.gui.palette;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import lombok.Getter;
+
+import java.awt.*;
+
+public class ItemDescriptionColorPalette extends ColorPalette {
+   @Getter private final Color textArea_defaultBackground = super.getLabel_defaultBackground();
+   @Getter private final Color textArea_defaultForeground = super.getLabel_defaultForeground+();
+   @Getter private final Color textArea_caretBackground = textArea_defaultBackground;
+   @Getter private final Color textArea_caretForeground = textArea_defaultForeground;
+}
```

### UnknownColorPalette

```java
+package com.valkryst.VTerminal_Tutorial.gui.palette.rarity;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import lombok.Getter;
+
+import java.awt.*;
+
+public class UnknownColorPalette extends ColorPalette {
+       @Getter private final Color radioButton_defaultBackground = new Color(45, 45, 45, 255);
+       @Getter private final Color radioButton_defaultForeground = Color.GRAY;
+       @Getter private final Color radioButton_pressedBackground = radioButton_defaultBackground;
+}
```

### CommonColorPalette

```java
+package com.valkryst.VTerminal_Tutorial.gui.palette.rarity;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import lombok.Getter;
+
+import java.awt.*;
+
+public class CommonColorPalette extends ColorPalette {
+       @Getter private final Color radioButton_defaultBackground = new Color(45, 45, 45, 255);
+       @Getter private final Color radioButton_defaultForeground = new Color(0xFFFFFF);
+       @Getter private final Color radioButton_pressedBackground = radioButton_defaultBackground;
+}
```

### UncommonColorPalette

```java
+package com.valkryst.VTerminal_Tutorial.gui.palette.rarity;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import lombok.Getter;
+
+import java.awt.*;
+
+public class UncommonColorPalette extends ColorPalette {
+       @Getter private final Color radioButton_defaultBackground = new Color(45, 45, 45, 255);
+       @Getter private final Color radioButton_defaultForeground = new Color(0x1EFF00);
+       @Getter private final Color radioButton_pressedBackground = radioButton_defaultBackground;
+}
```

### RareColorPalette

```java
+package com.valkryst.VTerminal_Tutorial.gui.palette.rarity;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import lombok.Getter;
+
+import java.awt.*;
+
+public class RareColorPalette extends ColorPalette {
+       @Getter private final Color radioButton_defaultBackground = new Color(45, 45, 45, 255);
+       @Getter private final Color radioButton_defaultForeground = new Color(0x0070DD);
+       @Getter private final Color radioButton_pressedBackground = radioButton_defaultBackground;
+}
```

### EpicColorPalette

```java
+package com.valkryst.VTerminal_Tutorial.gui.palette.rarity;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import lombok.Getter;
+
+import java.awt.*;
+
+public class EpicColorPalette extends ColorPalette {
+       @Getter private final Color radioButton_defaultBackground = new Color(45, 45, 45, 255);
+       @Getter private final Color radioButton_defaultForeground = new Color(0xA335EE);
+       @Getter private final Color radioButton_pressedBackground = radioButton_defaultBackground;
+}
```

### LegendaryColorPalette

```java
+package com.valkryst.VTerminal_Tutorial.gui.palette.rarity;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import lombok.Getter;
+
+import java.awt.*;
+
+public class LegendaryColorPalette extends ColorPalette {
+       @Getter private final Color radioButton_defaultBackground = new Color(45, 45, 45, 255);
+       @Getter private final Color radioButton_defaultForeground = new Color(0xFF8000);
+       @Getter private final Color radioButton_pressedBackground = radioButton_defaultBackground;
+}
```

### ArtifactColorPalette

```java
+package com.valkryst.VTerminal_Tutorial.gui.palette.rarity;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import lombok.Getter;
+
+import java.awt.*;
+
+public class ArtifactColorPalette extends ColorPalette {
+       @Getter private final Color radioButton_defaultBackground = new Color(45, 45, 45, 255);
+       @Getter private final Color radioButton_defaultForeground = new Color(0xE6CC80);
+       @Getter private final Color radioButton_pressedBackground = radioButton_defaultBackground;
+}
```

## Material

```java
+package com.valkryst.VTerminal_Tutorial.enums;
+
+import lombok.Getter;
+
+public enum Material {
+    COPPER("Copper", 1),
+    BRONZE("Bronze", 2),
+    IRON("Iron", 3),
+    STEEL("Steel", 4),
+    MITHRIL("Mithril", 8),
+    ADAMANTINE("Adamantine", 12);
+
+    /** The name. */
+    @Getter private final String name;
+
+    /** The multiplier value associated with the material. */
+    @Getter private final double multiplier;
+
+    /**
+     * Constructs a new Material.
+     *
+     * @param name
+     *          The name.
+     *
+     * @param multiplier
+     *          The multiplier value associated with the material.
+     */
+    Material(final String name, final double multiplier) {
+        this.name = name;
+        this.multiplier = multiplier;
+    }
+}
```

## Rarity

```java
+package com.valkryst.VTerminal_Tutorial.enums;
+
+import com.valkryst.VTerminal.palette.ColorPalette;
+import com.valkryst.VTerminal_Tutorial.gui.palette.rarity.*;
+import lombok.Getter;
+
+public enum Rarity {
+    COMMON(new CommonColorPalette(), 1),
+    UNCOMMON(new UncommonColorPalette(), 2),
+    RARE(new RareColorPalette(), 3),
+    EPIC(new EpicColorPalette(), 4),
+    LEGENDARY(new LegendaryColorPalette(), 8),
+    ARTIFACT(new ArtifactColorPalette(), 12);
+
+    /** The color palette associated with the rarity. */
+    @Getter private final ColorPalette colorPalette;
+    /** The multiplier value associated with the rarity. */
+    @Getter private final double multiplier;
+
+    /**
+     * Constructs a new Rarity.
+     *
+     * @param colorPalette
+     *          The color palette associated with the rarity.
+     *
+     * @param multiplier
+     *          The multiplier value associated with the rarity.
+     */
+    Rarity(final ColorPalette colorPalette, final double multiplier) {
+        this.colorPalette = colorPalette;
+        this.multiplier = multiplier;
+    }
+}
```

## Stat

Because the name of this new enum conflicts with the existing *Stat* class, we must rename the existing *Stat* and *BoundStat* classes to *Statistic* and *BoundStatistic* respectivley. This is covered further down.

```java
+package com.valkryst.VTerminal_Tutorial.enums;
+
+import lombok.Getter;
+
+public enum Stat {
+    LEVEL("Level"),
+    EXPERIENCE("Experience"),
+    HEALTH("Health"),
+    DAMAGE("Damage"),
+    ARMOR("Armor"),
+    AGILITY("Agility"),
+    STAMINA("Stamina"),
+    STRENGTH("Strength");
+
+    /** The name. */
+    @Getter private final String name;
+
+    /**
+     * Constructs a new Stat.
+     *
+     * @param name
+     *          The name.
+     */
+    Stat(final String name) {
+        this.name = name;
+    }
+}
```

## Stat -> Statistic

Because the new *Stat* enum contains names for each of the variables, we can replace the *name* instance variable in the *Statistic* class with the new *type* instance variable.

```java
package com.valkryst.VTerminal_Tutorial.statistic;

import com.valkryst.VTerminal.builder.LabelBuilder;
import com.valkryst.VTerminal.component.Label;
+import com.valkryst.VTerminal_Tutorial.enums.Stat;
import lombok.Getter;

import java.util.ArrayList;
import java.util.List;

+public class Statistic {
+   /** The type. */
+   @Getter private final Stat type;

    /** The value. */
    @Getter private int value;

    /** The runnable functions to run whenever the value is changed. */
    @Getter private final List<Runnable> runnables = new ArrayList<>();

    /**
     * Constructs a new Stat.
     *
+    * @param type
+    *          The type.
     *
     * @param value
+    *          The value.
     */
+   public Statistic(final Stat type, final int value) {
+       this.type = type;
        this.value = value;
    }

    /**
     * Constructs and returns a label with the stat name and value.
     *
     * The label is formatted as follows.
     *
     * StatName: Value
     *
     * @return
     *          The label.
     */
    public Label getLabel() {
        final LabelBuilder labelBuilder = new LabelBuilder();
+       labelBuilder.setText(type.getName() + ": " + value);

        final Label label = labelBuilder.build();
+       label.setId(type.getName());

        return label;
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

## BoundStat -> BoundStatistic

As the parent *Statistic* class has had it's *name* instance variable replaced with the new *type* instance variable, this subclass of *Statistic* must be updated accordingly.

```java
package com.valkryst.VTerminal_Tutorial.statistic;

import com.valkryst.VTerminal.builder.LabelBuilder;
import com.valkryst.VTerminal.component.Label;
+import com.valkryst.VTerminal_Tutorial.enums.Stat;
import lombok.Getter;

+public class BoundStatistic extends Statistic {
    /** The minimum value. */
    @Getter private int minValue;

    /** The maximum value. */
    @Getter private int maxValue;

    /**
+    * Constructs a new BoundStatistic.
     *
     * If the max value is less than the min value, then it is set to the min value.
     *
+    * @param type
+    *          The type.
     *
     * @param value
+    *          The value.
     *
     * @param minValue
+    *          The minimum value.
     *
     * @param maxValue
+    *          The maximum value.
     */
+   public BoundStatistic(final Stat type, final int value, final int minValue, int maxValue) {
+       super(type, value);

        if (maxValue < minValue) {
            maxValue = minValue;
        }

        this.minValue = minValue;
        this.maxValue = maxValue;
    }

    /**
+    * Constructs a new BoundStatistic.
     *
     * If the max value is less than the min value, then it is set to the min value.
     *
     * The value is automatically set to the maximum value.
     *
+    * @param type
+    *          The type.
     *
     * @param minValue
+    *          The minimum value.
     *
     * @param maxValue
+    *          The maximum value.
     */
+   public BoundStatistic(final Stat type, final int minValue, final int maxValue) {
+       this(type, maxValue, minValue, maxValue);
    }

    /**
     * Constructs and returns a label with the stat name, value, and max value.
     *
     * The label is formatted as follows.
     *
     * StatName: Value/MaxValue
     *
     * @return
     *          The label.
     */
    public Label getBoundLabel() {
        final LabelBuilder labelBuilder = new LabelBuilder();
 +      labelBuilder.setText(super.getType().getName() + ": " + super.getValue() + "/" + maxValue);

        final Label label = labelBuilder.build();
+       label.setId(super.getType().getName());

        return label;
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

## EquipmentModifiers

```java
+package com.valkryst.VTerminal_Tutorial.enums;
+
+import lombok.Getter;
+
+public enum EquipmentModifier {
+    NONE("", new Stat[0]),
+    LEOPARD(" of the Leopard", new Stat[]{Stat.AGILITY, Stat.STAMINA}),
+    TIGER(" of the Tiger", new Stat[]{Stat.AGILITY, Stat.STRENGTH}),
+    RHINO(" of the Rhino", new Stat[]{Stat.STAMINA, Stat.STRENGTH});
+
+    /** The text appended after an item's name, if it uses the modifier. */
+    @Getter private final String suffix;
+    /** The stats associated with the modifier. */
+    @Getter private final Stat[] stats;
+
+    /**
+     *
+     * @param suffix
+     *          The text appended after an item's name, if it uses the modifier.
+     *
+     * @param stats
+     *          The stats associated with the modifier.
+     */
+    EquipmentModifier(final String suffix, final Stat[] stats) {
+        this.suffix = suffix;
+        this.stats = stats;
+    }
+}
```

## WeaponType

In order to support multiple types of weapons in a future tutorial section, and so that the main/off-hand equipment shows up as something other than "Copper Main_Hand" or "Bronze Off_Hand" in the inventory, we'll need to implement a *WeaponType* enum.

```java
+package com.valkryst.VTerminal_Tutorial.enums;
+
+import lombok.Getter;
+
+public enum WeaponType {
+   SWORD("Sword"),
+   SHIELD("Shield");
+
+   /** The name. */
+   @Getter private final String name;
+
+   /**
+    * Constructs a new Stat.
+    *
+    * @param name
+    *          The name.
+    */
+   WeaponType(final String name) {
+       this.name = name;
+   }
+}
```

## Entity

Due to changes in the *Statistic* and *BoundStatistic* classes, the *Entity* class must be updated to make use of the new *Stat* enum.

```java
package com.valkryst.VTerminal_Tutorial.entity;

import com.valkryst.VTerminal.Tile;
import com.valkryst.VTerminal.builder.LabelBuilder;
import com.valkryst.VTerminal.component.Label;
import com.valkryst.VTerminal.component.Layer;
import com.valkryst.VTerminal.printer.RectanglePrinter;
import com.valkryst.VTerminal_Tutorial.LineOfSight;
import com.valkryst.VTerminal_Tutorial.Sprite;
import com.valkryst.VTerminal_Tutorial.action.Action;
import com.valkryst.VTerminal_Tutorial.action.MoveAction;
+import com.valkryst.VTerminal_Tutorial.enums.Stat;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;
import com.valkryst.VTerminal_Tutorial.item.Inventory;
+import com.valkryst.VTerminal_Tutorial.statistic.BoundStatistic;
+import com.valkryst.VTerminal_Tutorial.statistic.Statistic;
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
+   private final HashMap<Stat, Statistic> stats = new HashMap<>();

    /** The inventory. */
    @Getter private Inventory inventory = new Inventory(26);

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
+
-       if (sprite == null) {
-           setSprite(Sprite.UNKNOWN);
-       } else {
-           setSprite(sprite);
-       }

+       setSprite((sprite == null ? Sprite.UNKNOWN : sprite));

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

-       // Set Core Stats
+       final BoundStatistic health = new BoundStatistic(Stat.HEALTH, 0, 100);
+       final BoundStatistic level = new BoundStatistic(Stat.LEVEL, 1, 1, 60);
+       final BoundStatistic experience = new BoundStatistic(Stat.EXPERIENCE, 0, 0, 100);

        addStat(health);
        addStat(level);
        addStat(experience);
    }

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
     *
     * @param inventory
     *          The inventory.
     *
     *          Defaults to an empty inventory if null.
     */
    public Entity(final Sprite sprite, final Point position, final String name, final Inventory inventory) {
        this(sprite, position, name);
        
-       if (inventory == null) {
-           this.inventory = new Inventory(26);
-       } else {
-           this.inventory = inventory;
-       }
+       this.inventory = (inventory == null ? new Inventory(26) : inventory);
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
+   public void addStat(final Statistic stat) {
        if (stat == null) {
            return;
        }

+       stats.putIfAbsent(stat.getType(), stat);
    }

    /**
+    * Removes a stat, by type, from the entity.
     *
+    * @param type
+    *          The type of the stat.
     */
+   public void removeStat(final Stat type) {
+       if (type == null) {
            return;
        }

+       stats.remove(type);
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

        final Tile tile = super.getTileAt(0, 0);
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
+    * Retrieves a stat, by type, from the entity.
     *
+    * @param type
+    *          The type of the stat.
     *
     * @return
     *          The stat.
+    *          If the type is null, then null is returned.
+    *          If the entity has no stat that uses the specified type, then null is returned.
     */
+   public Statistic getStat(final Stat type) {
+       if (type == null) {
            return null;
        }

+       return stats.get(type);
    }

    /**
     * Constructs an information panel, containing a number of important statistics, for the entity.
     *
     * @return
     *          The layer containing all of the information.
     */
    public Layer getInformationPanel() {
        final Layer layer = new Layer(new Dimension(40, 8));

        // Print border
        final RectanglePrinter rectanglePrinter = new RectanglePrinter();
        rectanglePrinter.setWidth(40);
        rectanglePrinter.setHeight(8);
        rectanglePrinter.setTitle(this.getName());
        rectanglePrinter.print(layer.getTiles(), new Point(0, 0));

        // Color name on the border
        final Color color = sprite.getForegroundColor();
        final Tile[] nameTiles = layer.getTiles().getRowSubset(0, 2, name.length());

        for (final Tile tile : nameTiles) {
            tile.setForegroundColor(color);
        }

+       // Retrieve Stat
+       final BoundStatistic health = (BoundStatistic) this.getStat(Stat.HEALTH);
+       final BoundStatistic level = (BoundStatistic) this.getStat(Stat.LEVEL);
+       final BoundStatistic experience = (BoundStatistic) this.getStat(Stat.EXPERIENCE);

        // Create runnable functions, used to add/update labels.
        final Runnable add_level = () -> {
+           layer.getComponentsByID(name + "-" + Stat.LEVEL.getName()).forEach(layer::removeComponent);

            final Label label = level.getLabel();
            label.setId(name + "-" + label.getId());
            label.getTiles().setPosition(1, 1);

            layer.addComponent(label);
        };

        final Runnable add_xp = () -> {
+           layer.getComponentsByID(name + "-" + Stat.EXPERIENCE.getName()).forEach(layer::removeComponent);

            final Label label = experience.getBoundLabel();
            label.setId(name + "-" + label.getId());
            label.getTiles().setPosition(1, 2);

            layer.addComponent(label);
        };

        final Runnable add_health = () -> {
+           layer.getComponentsByID(name + "-" + Stat.HEALTH.getName()).forEach(layer::removeComponent);

            final Label label;

            if (health.getValue() > 0) {
                label = health.getBoundLabel();
                label.getTiles().setPosition(1, 3);
            } else {
                final LabelBuilder builder = new LabelBuilder();
                builder.setText("Health: Deceased");
                builder.setPosition(1, 3);
                label = builder.build();
            }

            label.setId(name + "-" + label.getId());

            layer.addComponent(label);
        };

        // Add runnable functions to their associated stat.
        level.getRunnables().add(add_level);
        experience.getRunnables().add(add_xp);
        health.getRunnables().add(add_health);

        // Run the runnable functions in order to add the labels to the layer.
        add_level.run();
        add_xp.run();
        add_health.run();

        return layer;
    }
}
```

## Item

As with the *Entity* class, this class must also be updated due to the addition of the *Stat* class and the removal of the *sprite* instance variable. 

Because all dropped items show up within Container entities on the map, we no-longer need each Item/Equipment object to have a sprite. So, we're going to remove all of the sprite-related code from these classes.

```java
package com.valkryst.VTerminal_Tutorial.item;

+import com.valkryst.VTerminal.component.Layer;
-import com.valkryst.VTerminal_Tutorial.Sprite;
+import com.valkryst.VTerminal_Tutorial.enums.Stat;
+import com.valkryst.VTerminal_Tutorial.statistic.Statistic;
import lombok.Getter;

+import java.awt.*;
import java.util.HashMap;

public class Item {
-   /** The sprite. */
-   @Getter private final Sprite sprite;
-
    /** The name. */
    @Getter private final String name;

    /** The description. */
    @Getter private final String description;

    /** The stats. */
+   private final HashMap<Stat, Statistic> stats;

    /**
     * Constructs a new Item.
     *
-    * @param sprite
-    *          The sprite.
-    *
     * @param name
     *          The name.
     *
     * @param description
     *          The description.
     *
     * @param stats
     *          The stats.
     */
+   public Item(final String name, final String description, final HashMap<Stat, Statistic> stats) {
-       this.sprite = (sprite == null ? Sprite.UNKNOWN : sprite);
-
        this.name = (name == null || name.isEmpty() ? "Unknown" : name);
-
        this.description = (description == null || description.isEmpty() ? "" : description);
-
        this.stats = (stats == null ? new HashMap<>() : stats);
    }

    /**
     * Adds a stat to the item.
     *
     * @param stat
     *          The stat.
     */
+   public void addStat(final Statistic stat) {
        if (stat != null) {
+           stats.putIfAbsent(stat.getType(), stat);
        }
    }

    /**
     * Removes a stat, by name, from the item.
     *
     * @param name
     *          The name of the stat.
     */
    public void removeStat(final String name) {
        if (name != null) {
            stats.remove(name.toLowerCase());
        }
    }

    /**
+    * Retrieves a stat, by type, from the item.
     *
+    * @param type
+    *          The type of the stat.
     *
     * @return
     *          The stat.
+    *          If the type is null, then null is returned.
+    *          If the item has no stat that uses the specified type, then null is returned.
     */
+   public Statistic getStat(final Stat type) {
+       if (type == null) {
            return null;
        }

+       return stats.get(type);
    }
+
+   /**
+    * Constructs an information panel, containing a number of important statistics, for the item.
+    *
+    * @return
+    *          The layer containing all of the information.
+    */
+   public Layer getInformationPanel() {
+       return new Layer(new Dimension(39, 38));
+   }
}
```

## Equipment

As with the *Item* class, usage of the *sprite* variable in the *Equipment* class must also be removed. A few lines must also be updated to work with the new *Stat* enum.

Instance variables for the Rarity/Material types and EquipmentModifier will be added along with the *getInformationPanel* and *getIcon* functions that will later be used to create the new inventory screen.

```java
package com.valkryst.VTerminal_Tutorial.item;

import com.valkryst.VDice.DiceRoller;
+import com.valkryst.VTerminal.Tile;
+import com.valkryst.VTerminal.TileGrid;
+import com.valkryst.VTerminal.builder.TextAreaBuilder;
+import com.valkryst.VTerminal.component.Label;
+import com.valkryst.VTerminal.component.Layer;
+import com.valkryst.VTerminal.component.TextArea;
+import com.valkryst.VTerminal.printer.ImagePrinter;
+import com.valkryst.VTerminal_Tutorial.enums.EquipmentSlot;
+import com.valkryst.VTerminal_Tutorial.enums.Material;
+import com.valkryst.VTerminal_Tutorial.enums.Rarity;
+import com.valkryst.VTerminal_Tutorial.enums.Stat;
+import com.valkryst.VTerminal_Tutorial.enums.EquipmentModifier;
+import com.valkryst.VTerminal_Tutorial.gui.palette.ItemDescriptionColorPalette;
-import com.valkryst.VTerminal_Tutorial.Sprite;
+import com.valkryst.VTerminal_Tutorial.statistic.BoundStatistic;
+import com.valkryst.VTerminal_Tutorial.statistic.Statistic;
import lombok.Getter;

+import javax.imageio.ImageIO;
+import java.awt.*;
+import java.awt.image.BufferedImage;
+import java.io.IOException;
+import java.io.InputStream;
import java.util.HashMap;

public class Equipment extends Item {
+   /** The rarity. */
+   @Getter private final Rarity rarity;
+
+   /** The material. */
+   @Getter private final Material material;
+
    /** The slot in which this item can be equipped. */
    @Getter private final EquipmentSlot slot;

+   /** The statistic modifiers. */
+   @Getter private final EquipmentModifier modifier;
+
    /**
     * Constructs a new piece of Equipment.
     *
-    *
-    * @param sprite
-    *          The sprite.
     * @param name
     *          The name.
     *
     * @param description
     *          The description.
     *
     * @param stats
     *          The stats.
     *
+    * @param rarity
+    *          The rarity.
+    *
+    * @param material
+    *          The material.
+    *
+    * @param modifier
+    *          The modifier.
+    *
     * @param slot
     *          The slot in which this item can be equipped.
     */
+   public Equipment(final String name, final String description, final HashMap<Stat, Statistic> stats, final Rarity rarity, final Material material, final EquipmentModifier modifier, final EquipmentSlot slot) {
+       super(name + (modifier == null ? "" : modifier.getSuffix()), description, stats);
+       this.rarity = (rarity == null ? Rarity.COMMON : rarity);
+       this.material = (material == null ? Material.COPPER : material);
+       this.modifier = (modifier == null ? EquipmentModifier.NONE : modifier);
+       this.slot = slot;
    }

    /**
     * Uses the damage stat to perform a damage roll. The result is a value between the min and max damage
     * values of the stat.
     *
     * If this piece of equipment doesn't have a damage stat, then 0 is returned.
     *
     * @return
     *          The rolled damage value.
     */
    public int rollDamage() {
+      final BoundStatistic damageStat = (BoundStatistic) super.getStat(Stat.DAMAGE);

        if (damageStat == null) {
            return 0;
        }

        final int minDamage = damageStat.getMinValue();
        final int maxDamage = damageStat.getMaxValue();

        final DiceRoller diceRoller = new DiceRoller();
        diceRoller.addDice(maxDamage - minDamage, 1);

        return diceRoller.roll() + minDamage;
    }

    /**
     * Retrieves the armor value from the armor stat.
     *
     * If this piece of equipment doesn't have an armor stat, then 0 is returned.
     *
     * @return
     *          The armor value of the armor stat.
     */
    public int getArmor() {
+      final Statistic armor = super.getStat(Stat.ARMOR);

        if (armor == null) {
            return 0;
        }

        return armor.getValue();
    }
+
+   @Override
+   public Layer getInformationPanel() {
+       final Layer layer = super.getInformationPanel();
+
+       // Add Icon
+       final Layer iconLayer = loadIcon();
+       iconLayer.getTiles().setPosition(11, 1);
+       layer.addComponent(iconLayer);
+
+       // Display Stats
+       int row = 0;
+
+       Label label = (this.getStat(Stat.DAMAGE) == null ? this.getStat(Stat.ARMOR).getLabel+() : this.getStat(Stat.DAMAGE).getLabel());
+       label.getTiles().setPosition(1, 10);
+       layer.addComponent(label);
+
+       for (; row < modifier.getStats().length ; row++) {
+           final Statistic stat = this.getStat(modifier.getStats()[row]);
+
+           if (stat != null) {
+               label = stat.getLabel();
+
+               final TileGrid tiles = label.getTiles();
+               tiles.setPosition(1, 11 + row);
+               layer.addComponent(label);
+           }
+       }
+
+       // Display Description.
+       row += 11;
+
+       final TextAreaBuilder textAreaBuilder = new TextAreaBuilder();
+       textAreaBuilder.setWidth(layer.getTiles().getWidth() - 2);
+       textAreaBuilder.setEditable(false);
+
+       final TextArea descriptionArea = textAreaBuilder.build();
+       descriptionArea.getTiles().setPosition(1, row + 1);
+       descriptionArea.appendText(super.getDescription());
+       descriptionArea.setColorPalette(new ItemDescriptionColorPalette(), true);
+
+       layer.addComponent(descriptionArea);
+
+       return layer;
+   }
+
+   /**
+    * Loads the icon from within the Jar file, then prints it to a Layer.
+    *
+    * @return
+    *          The layer containing the logo.
+    */
+   private Layer loadIcon() {
+       final Layer layer = new Layer(new Dimension(16, 8), new Point(0, 0));
+
+       final Thread thread = Thread.currentThread();
+       final ClassLoader classLoader = thread.getContextClassLoader();
+
+       try (final InputStream is = classLoader.getResourceAsStream("Icons/" + slot.name() + "/" + material.name() + ".png")) {
+           final BufferedImage image = ImageIO.read(is);
+
+           final ImagePrinter printer = new ImagePrinter(image);
+           printer.printDetailed(layer.getTiles(), new Point(0, 0));
+       } catch (final IOException | IllegalArgumentException e) {
+           // todo Log the error message.
+
+           // If we're unable to load the logo, then we'll set the layer's colors to something that stands out.
+           final TileGrid layerGrid = layer.getTiles();
+
+           for (int y = 0 ; y < layerGrid.getHeight() ; y++) {
+               for (int x = 0 ; x < layerGrid.getWidth() ; x++) {
+                   final Tile tile = layerGrid.getTileAt(x, y);
+                   tile.setCharacter('?');
+                   tile.setForegroundColor(Color.GREEN);
+                   tile.setBackgroundColor(Color.MAGENTA);
+               }
+           }
+       }
+
+       return layer;
+   }
}
```

## AttackAction

Two lines in this class must be updated to work with the new *Stat* enum.

```java
package com.valkryst.VTerminal_Tutorial.action;

import com.valkryst.VDice.DiceRoller;
import com.valkryst.VTerminal_Tutorial.Message;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
+import com.valkryst.VTerminal_Tutorial.enums.Stat;
import com.valkryst.VTerminal_Tutorial.gui.controller.GameController;
import com.valkryst.VTerminal_Tutorial.item.Equipment;
+import com.valkryst.VTerminal_Tutorial.enums.EquipmentSlot;
import com.valkryst.VTerminal_Tutorial.item.Inventory;
+import com.valkryst.VTerminal_Tutorial.statistic.BoundStatistic;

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
            damage = calculateDamage(self, self);

+           final BoundStatistic health = (BoundStatistic) self.getStat(Stat.HEALTH);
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

+       final BoundStatistic health = (BoundStatistic) target.getStat(Stat.HEALTH);

        if (damage > 0) {
            health.setValue(health.getValue() - damage);
            controller.displayMessage(message);
        } else {
            controller.displayMessage(getDodgeMessage(self));
        }

        super.perform(controller, self);

        if (health.getValue() <= health.getMinValue()) {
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
    private int calculateDamage(final Entity self, final Entity target) {
        // Calculate Target Armor
        final Inventory targetInventory = target.getInventory();

        int armor = 0;

        for (final EquipmentSlot slot : EquipmentSlot.values()) {
            final Equipment equipment = targetInventory.getEquipment(slot);
            armor += (equipment == null ? 0 : equipment.getArmor());
        }

        // Calculate Damage
        final Inventory selfInventory = self.getInventory();
        final Equipment mainHand = selfInventory.getEquipment(EquipmentSlot.MAIN_HAND);
        final Equipment offHand = selfInventory.getEquipment(EquipmentSlot.OFF_HAND);

        int damage = 0;
        damage+= (mainHand == null ? 0 : mainHand.rollDamage());
        damage+= (offHand == null ? 0 : offHand.rollDamage());

        // Calculate Result
        final int result = damage - armor;
        return result > 0 ? result : 0;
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
                               .append(" missed and attacked itself for " + damage + " damage.");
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

## EquipmentSlot

The *getName* function is being replaced by a *name* instance variable.

Removing the BACK, SHOULDERS, WAIST, LEGS, and UNKNOWN enums.

```java
package com.valkryst.VTerminal_Tutorial.enums;

import lombok.Getter;

public enum EquipmentSlot {
+   HEAD("Helm"),
+   NECK("Necklace"),
-   BACK,
-   SHOULDERS,
+   CHEST("Armor"),
+   WRISTS("Wristbands"),
+   HANDS("Gloves"),
-   WAIST,
-   LEGS,
+   FEET("Boots"),
+   MAIN_HAND("Main Hand"),
+   OFF_HAND("Off Hand");
-   UNKNOWN;

+   /** The name. */
+   @Getter private final String name;
+
+   /**
+    * Constructs a new EquipmentSlot.
+    *
+    * @param name
+    *          The name.
+    */
+   EquipmentSlot(final String name) {
+       this.name = name;
+   }
-
-   /**
-    * Retrieves the name of the equipment slot.
-    *
-    * The first letter is capitalized and all underscores are converted to spaces.
-    *
-    * @return
-    *         The name of the slot.
-    */
-   public String getName() {
-       String name = this.name();
-       name = name.toLowerCase();
-       name = name.replace('_', ' ');
-       name = name.substring(0, 1).toUpperCase() + name.substring(1);
-       return name;
-   }
}
```

## ItemGenerator

In the future, we may want to generate items other than Equipment, so we're creating an abstract ItemGenerator class to act as a superclass of all our different item generators.

```java
+package com.valkryst.VTerminal_Tutorial.generator;

+import com.valkryst.VTerminal_Tutorial.item.Item;

+public abstract class ItemGenerator {
+   /**
+    * Generates an item.
+    *
+    * @return
+    *          The generated item.
+    */
+   abstract public Item generate();
+}
```

## GameView

Rather than hardcoding the player's items, so we can test out the game, we're going to automatically generate an item for each equipment slot.

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.builder.TextAreaBuilder;
import com.valkryst.VTerminal.component.Layer;
import com.valkryst.VTerminal.component.TextArea;
import com.valkryst.VTerminal.printer.RectanglePrinter;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.Sprite;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.entity.Player;
+import com.valkryst.VTerminal_Tutorial.generator.EquipmentGenerator;
import com.valkryst.VTerminal_Tutorial.gui.model.GameModel;
+import com.valkryst.VTerminal_Tutorial.enums.EquipmentSlot;
import lombok.Getter;

import java.awt.*;

public class GameView extends View {
    /** The area in which messages are displayed. */
    @Getter private TextArea messageBox;

    /** The currently displayed player information. */
    private Layer playerInfoView;

    /** The currently displayed target information. */
    private Layer targetInfoView;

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

        displayPlayerInformation(player);
        displayTargetInformation(null);

        map.getEntities().add(enemy);
        this.addComponent(map);

        this.addComponent(player);
        player.getLineOfSight().showLOSOnMap(map);

        this.addComponent(enemy);

        this.addComponent(messageBox);
-
-       // Add Equipment to Player
-       final Equipment sword = new Equipment("Sword", "A Sword", null, EquipmentSlot.MAIN_HAND);
-       sword.addStat(new BoundStat("Damage", 1, 10));
-       player.getInventory().equip(sword);
-
-       // Add Armor to Target
-       final Equipment shield = new Equipment("Shield", "A Shield", null, EquipmentSlot.OFF_HAND);
-       shield.addStat(new Stat("Armor", 3));
-       enemy.getInventory().equip(shield);
+
+       // Generate Equipment for Player
+       for (final EquipmentSlot slot : EquipmentSlot.values()) {
+           final EquipmentGenerator equipmentGenerator = new EquipmentGenerator(1, slot);
+           player.getInventory().equip(equipmentGenerator.generate());
+       }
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

    /**
     * Displays the information of a player entity.
     *
     * @param player
     *          The player.
     */
    public void displayPlayerInformation(final Player player) {
        // Set the information panel.
        Layer layer = player.getInformationPanel();
        layer.getTiles().setPosition(80, 0);

        if (playerInfoView != null) {
            super.removeComponent(playerInfoView);
        }

        playerInfoView = layer;
        super.addComponent(playerInfoView);
    }

    /**
     * Displays the information of a targeted entity.
     *
     * @param entity
     *          The target.
     */
    public void displayTargetInformation(final Entity entity) {
        final Layer layer;

        if (entity == null) {
            layer = new Layer(new Dimension(40, 8));

            // Print border
            final RectanglePrinter rectanglePrinter = new RectanglePrinter();
            rectanglePrinter.setWidth(40);
            rectanglePrinter.setHeight(8);
            rectanglePrinter.setTitle("No Target");
            rectanglePrinter.print(layer.getTiles(), new Point(0, 0));
        } else {
            layer = entity.getInformationPanel();
        }

        layer.getTiles().setPosition(80, 8);

        if (targetInfoView != null) {
            super.removeComponent(targetInfoView);
        }

        targetInfoView = layer;
        super.addComponent(targetInfoView);
    }
}
```

## EquipmentGenerator

```java
+package com.valkryst.VTerminal_Tutorial.generator;
+
+import com.valkryst.VDice.DiceRoller;
+import com.valkryst.VTerminal_Tutorial.enums.*;
+import com.valkryst.VTerminal_Tutorial.item.Equipment;
+import com.valkryst.VTerminal_Tutorial.statistic.BoundStatistic;
+import com.valkryst.VTerminal_Tutorial.statistic.Statistic;
+
+public class EquipmentGenerator extends ItemGenerator {
+    private final static int MAX_LEVEL = 60;
+    private final static int MIN_LEVEL = 1;
+
+    private final DiceRoller diceRoller = new DiceRoller();
+
+    /** The level to generate the item for. */
+    private final int level;
+
+    /** The slot in which the generated item can be equipped. */
+    private final EquipmentSlot slot;
+
+    /**
+     * The rarity drop chances for every level range.
+     *
+     * Each row's order is: {Common, Uncommon, Rare, Epic, Legendary, Artifact}
+     * Each row corresponds to a level range: 1-10, 11-20, 21-30, 31-40, 41-50, 51-60
+     */
+    private static final int[][] RARITY_DROP_CHANCES = {
+            {94, 5, 1, 0, 0, 0},
+            {80, 18, 2, 0, 0, 0},
+            {70, 25, 4, 1, 0, 0},
+            {55, 35, 7, 2, 1},
+            {40, 40, 14, 3, 2, 1},
+            {20, 40, 28, 6, 4, 2},
+    };
+
+    /**
+     * The material drop chances for every level range.
+     *
+     * Each row's order is: {Copper, Bronze, Iron, Steel, Mithril, Adamantine}
+     * Each row corresponds to a level range: 1-10, 11-20, 21-30, 31-40, 41-50, 51-60
+     */
+    private static final int[][] MATERIAL_DROP_CHANCES = {
+            {85, 10, 5, 0, 0, 0},
+            {70, 20, 7, 3, 0, 0},
+            {55, 25, 14, 5, 1, 0},
+            {40, 30, 20, 7, 2, 1},
+            {20, 30, 30, 15, 3, 2},
+            {10, 30, 30, 20, 6, 4}
+    };
+
+    /**
+     * Constructs a new EquipmentGenerator.
+     *
+     * @param level
+     *          The level to generate the item for.
+     *
+     * @param slot
+     *          The slot in which the generated item can be equipped.
+     */
+    public EquipmentGenerator(final int level, final EquipmentSlot slot) {
+        if (level < MIN_LEVEL) {
+            this.level = MIN_LEVEL;
+        } else if (level > MAX_LEVEL) {
+            this.level = MAX_LEVEL;
+        } else {
+            this.level = level;
+        }
+
+        this.slot = slot;
+    }
+
+    @Override
+    public Equipment generate() {
+        switch (slot) {
+            case HEAD:
+            case NECK:
+            case CHEST:
+            case WRISTS:
+            case HANDS:
+            case FEET: {
+                return generateArmor();
+            }
+            case MAIN_HAND:
+            case OFF_HAND:{
+                return generateWeapon(slot == EquipmentSlot.MAIN_HAND);
+            }
+            default: {
+                return null;
+            }
+        }
+    }
+
+    /**
+     * Pseudorandomly chooses a rarity.
+     *
+     * @return
+     *          A rarity.
+     */
+    private Rarity randomizeRarity() {
+        diceRoller.reset();
+        diceRoller.addDice(100, 1);
+
+        final int roll = diceRoller.roll();
+
+        final int[] dropChances = RARITY_DROP_CHANCES[(int) ((level - 1) / 10.0)];
+        int chance = 100 - dropChances[0];
+
+        if (roll > chance) {
+            return Rarity.COMMON;
+        } else if (roll > (chance -= dropChances[1])) {
+            return Rarity.UNCOMMON;
+        } else if (roll > (chance -= dropChances[2])) {
+            return Rarity.RARE;
+        } else if (roll > (chance -= dropChances[3])) {
+            return Rarity.EPIC;
+        } else if (roll > (chance - dropChances[4])) {
+            return Rarity.LEGENDARY;
+        } else {
+            return Rarity.ARTIFACT;
+        }
+    }
+
+    /**
+     * Pseudorandomly chooses a material.
+     *
+     * @return
+     *          A material.
+     */
+    private Material randomizeMaterial() {
+        diceRoller.reset();
+        diceRoller.addDice(100, 1);
+
+        final int roll = diceRoller.roll();
+
+        final int[] dropChances = MATERIAL_DROP_CHANCES[(int) ((level - 1) / 10.0)];
+        int chance = 100 - dropChances[0];
+
+        if (roll > chance) {
+            return Material.COPPER;
+        } else if (roll > (chance -= dropChances[1])) {
+            return Material.BRONZE;
+        } else if (roll > (chance -= dropChances[2])) {
+            return Material.IRON;
+        } else if (roll > (chance -= dropChances[3])) {
+            return Material.STEEL;
+        } else if (roll > (chance - dropChances[4])) {
+            return Material.MITHRIL;
+        } else {
+            return Material.ADAMANTINE;
+        }
+    }
+
+    /**
+     * Pseudorandomly chooses a modifier.
+     *
+     * @return
+     *          A modifier.
+     */
+    private EquipmentModifier randomizeModifier() {
+        diceRoller.reset();
+        diceRoller.addDice((int) Math.max(((MAX_LEVEL - level) / 10.0), 1), 1);
+
+        // Only a fraction of items should have a modifier, so we do this first roll to determine if a modifier
+        // should be chosen.
+        if (diceRoller.roll() == 1) {
+            diceRoller.reset();
+            diceRoller.addDice(EquipmentModifier.values().length, 1);
+            return EquipmentModifier.values()[diceRoller.roll() - 1];
+        } else {
+            return EquipmentModifier.NONE;
+        }
+    }
+
+    /**
+     * Generates an armor equipment item.
+     *
+     * @return
+     *          The generated piece of equipment.
+     */
+    private Equipment generateArmor() {
+        // Generate Misc
+        final Rarity rarity = randomizeRarity();
+        final Material material = randomizeMaterial();
+        final EquipmentModifier modifier = randomizeModifier();
+
+        // Generate Name
+        final String name = material.getName() + " " + slot.getName();
+
+        // Generate Description
+        final String description = material.getName() + " " + slot.getName().toLowerCase() + ".";
+
+        // Build Item
+        final Equipment item = new Equipment(name, description, null, rarity, material, modifier, slot);
+
+        // Generate Stat
+        diceRoller.reset();
+        diceRoller.addDice(level * 2, 1);
+
+        item.addStat(new Statistic(Stat.ARMOR, diceRoller.roll() + level));
+
+        for (int i = 0 ; i < modifier.getStats().length ; i++) {
+            item.addStat(new Statistic(modifier.getStats()[i], diceRoller.roll() + level));
+        }
+
+        return item;
+    }
+
+    /**
+     * Generates a weapon equipment item.
+     *
+     * @param isMainHand
+     *          Whether the weapon to generate is for the main hand or not.
+     *          If not, then it's for the off hand.
+     *
+     * @return
+     *          The generated piece of equipment.
+     */
+    private Equipment generateWeapon(final boolean isMainHand) {
+        // Generate Misc
+        final Rarity rarity = randomizeRarity();
+        final Material material = randomizeMaterial();
+        final EquipmentModifier modifier = randomizeModifier();
+        final WeaponType weaponType = (isMainHand ? WeaponType.SWORD : WeaponType.SHIELD);
+
+        // Generate Name
+        final String name = material.getName() + " " + weaponType.getName();
+
+        // Generate Description
+        final String description = material.getName() + " " + slot.getName().toLowerCase() + ".";
+
+        // Build Item
+        final Equipment item = new Equipment(name, description, null, rarity, material, modifier, slot);
+
+        // Generate Stat
+        diceRoller.reset();
+
+        if (isMainHand) {
+            diceRoller.addDice(level * 9, 1);
+
+            final int minDmg = diceRoller.roll() + level;
+            final int maxDmg = minDmg * 4;
+            item.addStat(new BoundStatistic(Stat.DAMAGE, minDmg, maxDmg));
+        } else {
+            diceRoller.addDice(level * 2, 1);
+
+            item.addStat(new Statistic(Stat.ARMOR, diceRoller.roll() + level));
+        }
+
+        for (int i = 0 ; i < modifier.getStats().length ; i++) {
+            item.addStat(new Statistic(modifier.getStats()[i], diceRoller.roll() + level));
+        }
+
+        return item;
+    }
+
+    /** Estimates and prints the drop chances of all rarities. */
+    public void estimateRarityDropChances() {
+        final double[] chances = new double[Rarity.values().length];
+
+        for (int i = 0 ; i < 100_000 ; i++) {
+            chances[randomizeRarity().ordinal()]++;
+        }
+
+        System.out.println("Rarity Drop Chances");
+        for (int i = 0 ; i < chances.length ; i++) {
+            chances[i] /= 1000;
+            System.out.println("\t" + Rarity.values()[i] + ": " + chances[i]);
+        }
+    }
+
+    /** Estimates and prints the drop chances of all materials.*/
+    public void estimateMaterialDropChances() {
+        final double[] chances = new double[Material.values().length];
+
+        for (int i = 0 ; i < 100_000 ; i++) {
+            chances[randomizeMaterial().ordinal()]++;
+        }
+
+        System.out.println("Material Drop Chances");
+        for (int i = 0 ; i < chances.length ; i++) {
+            chances[i] /= 1000;
+            System.out.println("\t" + Rarity.values()[i] + ": " + chances[i]);
+        }
+    }
+
+    /** Estimates and prints the drop chances of all modifiers. */
+    public void estimateModifierDropChances() {
+        final double[] chances = new double[EquipmentModifier.values().length];
+
+        for (int i = 0 ; i < 100_000 ; i++) {
+            chances[randomizeModifier().ordinal()]++;
+        }
+
+        System.out.println("Modifier Drop Chances");
+        for (int i = 0 ; i < chances.length ; i++) {
+            chances[i] /= 1000;
+            System.out.println("\t" + EquipmentModifier.values()[i] + ": " + chances[i]);
+        }
+    }
+}
```

## InventoryView

There was a *lot* changed and added to this file, please view the diff [here](https://github.com/Valkryst/VTerminal_Tutorial/commit/a7a0edd0e9376b032cca589094de9ba99fdbc255#diff-b5e464147aea43e1e66ec4fd2235bc1e).

## InventoryController

```java
package com.valkryst.VTerminal_Tutorial.gui.controller;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal_Tutorial.entity.Container;
import com.valkryst.VTerminal_Tutorial.gui.model.GameModel;
import com.valkryst.VTerminal_Tutorial.gui.model.InventoryModel;
import com.valkryst.VTerminal_Tutorial.gui.view.InventoryView;
import com.valkryst.VTerminal_Tutorial.item.Inventory;

import java.awt.event.KeyEvent;
import java.awt.event.KeyListener;

public class InventoryController extends Controller<InventoryView, InventoryModel> {
    /** The controller for the game. */
    private GameController gameController;

    /**
     * Constructs a new InventoryController.
     *
     * @param screen
     *          The screen on which the view is displayed.
     *
     * @param gameController
     *          The controller for the game.
     */
    public InventoryController(final Screen screen, final GameController gameController) {
        super(new InventoryView(screen), new InventoryModel());
        this.gameController = gameController;

        initializeEventHandlers(screen);

        super.view.addModelComponents(gameController.getModel().getPlayer(), model);
    }

    @Override
    public void addToScreen(final Screen screen) {
        if (screen == null) {
            return;
        }

        super.addToScreen(screen);

+       view.refreshEquipmentLayer(gameController.getModel().getPlayer(), model);
+       view.refreshInventoryLayer(gameController.getModel().getPlayer(), model);
+       view.refreshLootLayer(gameController.getModel().getPlayer(), model);
+       view.refreshInspectionLayer(null);
+       view.refreshStatsLayer(gameController.getModel().getPlayer(), model);
    }

    /**
     * Creates any event handlers required by the view.
     *
     * @param screen
     *          The screen on which the view is displayed.
     */
    private void initializeEventHandlers(final Screen screen) {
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
                    case KeyEvent.VK_ESCAPE:
                    case KeyEvent.VK_I: {
                        // If there is anything in the loot inventory, then create a container with the loot and
                        // place it on the map.
                        final Inventory lootInventory = model.getLootInventory();

                        if (lootInventory.getTotalItems() > 0) {
                            final GameModel model = gameController.getModel();

                            final Container container = new Container(model.getPlayer().getPosition(), lootInventory);
                            gameController.addEntityToMap(container);
                        }

                        // Switch to game view.
                        InventoryController.super.removeFromScreen(screen);
                        gameController.addToScreen(screen);
                        break;
                    }
                }
            }
        };

        super.getModel().getEventListeners().add(keyListener);
    }
}

```

# Results

* [Video Preview](https://youtu.be/i5x1RHDMuJw)
* Images - Inventory Screen
    * [Image A](https://i.imgur.com/SIWhWwc.png)
    * [Image B](https://i.imgur.com/ybJNNr0.png)
    * [Image C](https://i.imgur.com/u0ZM0t7.png)
* Images - Equipment
    * For each piece of equipment, there is a uniquely colored variant for each material type.
    * [Steel Helm](https://i.imgur.com/tyFGwwA.png)
    * [Steel Necklace](https://i.imgur.com/rLl7Ii4.png)
    * [Steel Chest/Armor](https://i.imgur.com/Oe5YZtj.png)
    * [Steel Bracers](https://i.imgur.com/ACWP0MN.png)
    * [Steel Gloves](https://i.imgur.com/G6FYg4v.png)
    * [Steel Boots](https://i.imgur.com/c1cBikQ.png)
    * [Steel Sword](https://i.imgur.com/um4tvGi.png)
    * [Steel Shield](https://i.imgur.com/oi8rdAZ.png)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/19_Item_Generation)