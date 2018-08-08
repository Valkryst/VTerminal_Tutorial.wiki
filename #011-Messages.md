# Code Cleanup

## Pom

The rendering algorithm of VTerminal has been rewritten. Because of this, you will need to update the *pom.xml* file to use the latest version of VTerminal. If you are reading this section after *2018/August/9*, then your pom file should already be using the latest version.

```xml
<dependency>
    <groupId>com.github.Valkryst</groupId>
    <artifactId>VTerminal</artifactId>
    <version>b5c595b</version>
</dependency>
```

Please note that this is the first experimental build using the new rendering algorithm. There may be render issues under certain circumstances. This pom-file section will be updated to use the latest release when possible.

## GameController

Thanks to the new render code, we can rewrite the code within the [GameController](https://github.com/Valkryst/VTerminal_Tutorial/blob/10_Line_Of_Sight/src/com/valkryst/VTerminal_Tutorial/gui/controller/GameController.java) and [GameView](https://github.com/Valkryst/VTerminal_Tutorial/blob/10_Line_Of_Sight/src/com/valkryst/VTerminal_Tutorial/gui/view/GameView.java) classes to get rid of all the boilerplate code and make things a bit neater.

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

    super.view.addModelComponents(model);

    // Create and start the game-loop timer.
    final Map map = model.getMap();
    
    timer = new Timer(16, e -> {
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

Only portions of the code that have been altered or added are shown here. For the full code, [click here](https://github.com/Valkryst/VTerminal_Tutorial/blob/11_Messages/src/com/valkryst/VTerminal_Tutorial/gui/controller/GameController.java).

## GameView

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.entity.Player;
import com.valkryst.VTerminal_Tutorial.gui.model.GameModel;

public class GameView extends View {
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
        final Map map = model.getMap();
        final Player player = model.getPlayer();

        this.addComponent(map);

        this.addComponent(player);
        player.getLineOfSight().showLOSOnMap(map);
    }
}
```

# Definitions

Before working on the messages, we need to enlarge the game's window in order to make room for a message box and future UI features. We also need to create an enlarged version of the [game's logo](https://github.com/Valkryst/VTerminal_Tutorial/blob/10_Line_Of_Sight/res/Logo.png) to fill the expanded 120 tile width of the main menu. To change the window size, and use the new logo image, we'll need to alter the size of the window in the [Driver](https://github.com/Valkryst/VTerminal_Tutorial/blob/10_Line_Of_Sight/src/com/valkryst/VTerminal_Tutorial/Driver.java#L13) class and the size of the image in the [*loadLogo()* function of the MainMenuView class](https://github.com/Valkryst/VTerminal_Tutorial/blob/10_Line_Of_Sight/src/com/valkryst/VTerminal_Tutorial/gui/view/MainMenuView.java#L55).

![](https://i.imgur.com/i8MFee6.png)

Above is the original image, which we'll use in our game. Below is an upscaled version of the image, so you can see it a bit more easily. I've added an extra 20 pixels to either side of the logo.

![](https://i.imgur.com/vDzkZSV.png)

Aside from the superficial changes tn the main menu view, we need to implement a message box on the game view for all of our descriptions and flavour text. Along with the addition of a [TextArea](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/component/TextArea.java) component to the GameView class and the addition of a function to display messages in the GameController class, we need to define a Message class to make it easier for us to create and display messages.

The Message class is defined as follows:

* An array of [Tile](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/Tile.java) objects that represent each character of the message.
* A static function to create an array of Tile objects to use when creating a new message.
* A static function to create an array of Tile objects, from a String, to use when creating a new message.
* A function to append a String to the message.
* A function to append an array of Tiles to the message.

# Code

## Driver

```java
final Screen screen = new Screen(120, 45, font);
```

Only portions of the code that have been altered or added are shown here. For the full code, [click here](https://github.com/Valkryst/VTerminal_Tutorial/blob/11_Messages/src/com/valkryst/VTerminal_Tutorial/Driver.java).

## MainMenuView

```java
/** Initializes the components. */
private void initializeComponents() {
    final ButtonBuilder buttonBuilder = new ButtonBuilder();
    buttonBuilder.setText("New Game");
    buttonBuilder.setPosition(54, 22);
    button_new = buttonBuilder.build();

    buttonBuilder.setText("Exit");
    buttonBuilder.setPosition(56, 24);
    button_exit = buttonBuilder.build();
}


/**
 * Loads the logo from within the Jar file, then prints it to a Layer.
 *
 * @return
 *          The layer containing the logo.
 */
private Layer loadLogo() {
    final Layer layer = new Layer(new Dimension(120, 16), new Point(0, 0));
    this.addComponent(layer);


    final Thread thread = Thread.currentThread();
    final ClassLoader classLoader = thread.getContextClassLoader();

    try (final InputStream is = classLoader.getResourceAsStream("Logo.png")) {
        final BufferedImage image = ImageIO.read(is);

        final ImagePrinter printer = new ImagePrinter(image);
        printer.printDetailed(layer.getTiles(), new Point(0, 0));
    } catch (final IOException | IllegalArgumentException e) {
        // todo Log the error message.

        // If we're unable to load the logo, then we'll set the layer's colors to something that stands out.
        final TileGrid layerGrid = layer.getTiles();

        for (int y = 0 ; y < layerGrid.getHeight() ; y++) {
            for (int x = 0 ; x < layerGrid.getWidth() ; x++) {
                final Tile tile = layerGrid.getTileAt(x, y);
                tile.setCharacter('?');
                tile.setForegroundColor(Color.GREEN);
                tile.setBackgroundColor(Color.MAGENTA);
            }
        }
    }

    return layer;
}
```

Only portions of the code that have been altered or added are shown here. For the full code, [click here](https://github.com/Valkryst/VTerminal_Tutorial/blob/11_Messages/src/com/valkryst/VTerminal_Tutorial/gui/view/MainMenuView.java).

Not only are we resizing the Layer that the logo is displayed on, but we're also re-centering the *New Game* and *Exit* buttons.

## GameView

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.builder.TextAreaBuilder;
import com.valkryst.VTerminal.component.TextArea;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.entity.Player;
import com.valkryst.VTerminal_Tutorial.gui.model.GameModel;
import lombok.Getter;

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

        this.addComponent(map);

        this.addComponent(player);
        player.getLineOfSight().showLOSOnMap(map);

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

Only portions of the code that have been altered or added are shown here. For the full code, [click here](https://github.com/Valkryst/VTerminal_Tutorial/blob/11_Messages/src/com/valkryst/VTerminal_Tutorial/gui/controller/GameController.java).

## GameController

```java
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
```

## Message

```java
package com.valkryst.VTerminal_Tutorial;

import com.valkryst.VTerminal.Tile;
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
}
```

Only portions of the code that have been altered or added are shown here. For the full code, [click here](https://github.com/Valkryst/VTerminal_Tutorial/blob/11_Messages/src/com/valkryst/VTerminal_Tutorial/gui/view/MainModelView.java).

# Result

![](https://i.imgur.com/yKwT3iy.png)

## Message Test

If we edit the constructor of the GameController class as follows, then we can see messages displayed within the TextArea of the GameView class.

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

    super.view.addModelComponents(model);

    // Create and start the game-loop timer.
    final Map map = model.getMap();

    timer = new Timer(16, e -> {
        for (final Entity entity : map.getEntities()) {
            entity.performActions(map);
        }

        map.updateLayerTiles();

        screen.draw();
    });
    timer.setInitialDelay(0);
    timer.start();

    displayMessage(new Message("Testing #1 - Apples"));
    displayMessage(new Message("Testing #2 - Bananas"));
    displayMessage(new Message("Testing #3 - Coconuts"));
    displayMessage(new Message("Testing #4 - Durians"));
    displayMessage(new Message("Testing #5 - Eggplants"));
}
```

Only portions of the code that have been altered or added are shown here.

![](https://i.imgur.com/FKZJrLi.png)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/11_Messages)