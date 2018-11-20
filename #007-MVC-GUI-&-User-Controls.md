This section is somewhat long as there are a few new classes and code changes to make. By the end of it, you will have a main menu and the player entity will be able to move around the room.

# Code Cleanup

## Pom

Due to a bug, discovered while writing this tutorial section, you will need to update the *pom.xml* file to use the lastest version of VTerminal. If you are reading this section after *2018/July/28*, then your pom file should already be using the latest version.

```xml
<dependency>
    <groupId>com.github.Valkryst</groupId>
    <artifactId>VTerminal</artifactId>
    <version>3.4.2</version>
</dependency>
```

## MoveAction

In the MoveAction class, there was an error within the perform function which would prevent the entity from visually moving on-screen. Rewrite the function as follows.

```java
@Override
public void perform(final Map map, final Entity entity) {
    if (map == null || entity == null) {
        return;
    }

     if (map.isPositionFree(newPosition)) {
        super.perform(map, entity);
        entity.getTiles().setPosition(newPosition);
    }
}
```

# Definitions

As with previous sections, there are many different solutions to the problem of handling user control and GUI screens. For example, we want to a have main, settings, and game screen. We also want to be able to detect when the user presses certain keys, so we can move the player around the room.

To solve these problems, we're going to use the MVC (Model, View, and Controller) design pattern. In this pattern, we have three classes which each handle one portion of our GUI code. 

1. The Model holds any data that the Controller or View need.
2. The View contructs/defines the GUI and what it looks like.
3. The Controller constructs & holds reference to the Model and View. It also handles user input.

Each screen will have its own Model, View, and Controller class. This allows us to keep our code neat and tidy, to some extent.

We can define all of our new classes as follows:

* Model
    * A list of event [listeners](https://docs.oracle.com/javase/tutorial/uiswing/events/intro.html).
        * E.g. Any KeyListener that we use to detect user input will be added to this list.
* View
    * The View class contains only a constructor. Like the [MapTile](https://github.com/Valkryst/VTerminal_Tutorial/blob/06_Actions/src/com/valkryst/VTerminal_Tutorial/MapTile.java) and [Entity](https://github.com/Valkryst/VTerminal_Tutorial/blob/06_Actions/src/com/valkryst/VTerminal_Tutorial/entity/Entity.java) classes, it also extends the [Layer](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/component/Layer.java) class.
* Controller
    * The View.
    * The Model.
    * A function to add the view to a screen.
    * A function to remove the view from a screen.
* MainMenuModel
    * This class is empty because our main menu doesn't require any data for now.
* MainMenuView
    * A *New* button.
    * An *Exit* button.
    * A function to initialize the components.
* MainMenuController
    * The MainMenuView.
    * The MainMenuModel.
    * A function to initialize the listeners (on run functions) of the *New* and *Exit* buttons.
* GameModel
    * A [Map](https://github.com/Valkryst/VTerminal_Tutorial/blob/06_Actions/src/com/valkryst/VTerminal_Tutorial/Map.java).
    * A [Player](https://github.com/Valkryst/VTerminal_Tutorial/blob/06_Actions/src/com/valkryst/VTerminal_Tutorial/entity/Player.java) entity.
* GameView
    * This class is empty, except for the required constructor. We don't have a GUI to create or add yet.
* GameController
    * A function to initialize the listener required to capture the user's key presses.

We will also need to update the [Driver](https://github.com/Valkryst/VTerminal_Tutorial/blob/06_Actions/src/com/valkryst/VTerminal_Tutorial/Driver.java) in order to move all of our test code into the new GameModel class and to make use of the new MVC GUI classes.

Along with the update to the Driver class, we're also going to add a *performActions* function to the *Entity* class. This will allow us to perform all of the actions of every entity during the game loop.

# Code

## Model

```java
package com.valkryst.VTerminal_Tutorial.gui.model;

import lombok.Getter;

import java.util.ArrayList;
import java.util.EventListener;
import java.util.List;

public class Model {
    /** All listeners that are not a part of the view's components. */
    @Getter protected final List<EventListener> eventListeners = new ArrayList<>(0);
}
```

## View

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.component.Layer;
import lombok.NonNull;

import java.awt.*;

public class View extends Layer {
    /**
     * Constructs a new View that fills the entire screen.
     *
     * @param screen
     *          The screen on which the view is displayed.
     *
     * @throws NullPointerException
     *          If the screen is null.
     */
    public View(final @NonNull Screen screen) {
        super(new Dimension(screen.getWidth(), screen.getHeight()));
    }
}
```

## Controller

```java
package com.valkryst.VTerminal_Tutorial.gui.controller;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal_Tutorial.gui.model.Model;
import com.valkryst.VTerminal_Tutorial.gui.view.View;
import lombok.Getter;
import lombok.NonNull;

import java.util.EventListener;

public class Controller<V extends View, M extends Model> {
    /** The view. */
    @Getter protected final V view;

    /** The model. */
    @Getter protected final M model;

    /**
     * Constructs a new Controller.
     *
     * @param view
     *          The view.
     *
     * @param model
     *          The model.
     *
     * @throws NullPointerException
     *          If the view or model are null.
     */
    public Controller(final @NonNull V view, final @NonNull M model) {
        this.view = view;
        this.model = model;
    }

    /**
     * Adds the view to a screen after removing all other components from the screen.
     *
     * @param screen
     *          The screen on which the view is displayed.
     */
    public void addToScreen(final Screen screen) {
        if (screen == null) {
            return;
        }

        screen.addComponent(view);

        for (final EventListener listener : model.getEventListeners()) {
            screen.addListener(listener);
        }
    }

    /**
     * Removes the view from a screen.
     *
     * @param screen
     *          The screen on which the view is displayed.
     */
    public void removeFromScreen(final Screen screen) {
        if (screen == null) {
            return;
        }

        screen.removeComponent(view);

        for (final EventListener listener : model.getEventListeners()) {
            screen.removeListener(listener);
        }
    }
}
```

Because of the way VTerminal works, we don't need to deal with any of the EventListeners used by VTerminal components. We only need to handle adding/removing the listeners that our game uses for user input, such as key presses. This is why we're storing EventListeners in the *Model* class and why we manually add/remove the listeners to/from the screen in the *addToScreen* and *removeFromScreen* functions.

We're also making use of generics to ensure that, for example, the *MainMenuModel* and *MainMenuView* classes can only be used with the *MainMenuController* class.

## MainMenuModel

```java
package com.valkryst.VTerminal_Tutorial.gui.model;

public class MainMenuModel extends Model {
}
```

## MainMenuView

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.builder.ButtonBuilder;
import com.valkryst.VTerminal.component.Button;
import lombok.Getter;

public class MainMenuView extends View {
    @Getter private Button button_new;
    @Getter private Button button_exit;

    /**
     * Constructs a new MainMenuView.
     *
     * @param screen
     *          The screen on which the view is displayed.
     */
    public MainMenuView(final Screen screen) {
        super(screen);
        initializeComponents();

        this.addComponent(button_new);
        this.addComponent(button_exit);
    }

    /** Initializes the components. */
    private void initializeComponents() {
        final ButtonBuilder buttonBuilder = new ButtonBuilder();
        buttonBuilder.setText("New Game");
        buttonBuilder.setPosition(34, 16);
        button_new = buttonBuilder.build();

        buttonBuilder.setText("Exit");
        buttonBuilder.setPosition(36, 18);
        button_exit = buttonBuilder.build();
    }
}
```

The [ButtonBuilder](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/builder/ButtonBuilder.java) is used to create the *New* and *Exit* buttons that will be displayed on the view. You can learn more about its use on the [VTerminal wiki](https://github.com/Valkryst/VTerminal/wiki/%2308.1-Button).

## MainMenuController

```java
package com.valkryst.VTerminal_Tutorial.gui.controller;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal_Tutorial.gui.model.MainMenuModel;
import com.valkryst.VTerminal_Tutorial.gui.view.MainMenuView;
import lombok.NonNull;

public class MainMenuController extends Controller<MainMenuView, MainMenuModel> {
    /**
     * Constructs a new MainMenuController.
     *
     * @param screen
     *          The screen on which the view is displayed.
     *
     * @throws NullPointerException
     *          If the screen is null.
     */
    public MainMenuController(final @NonNull Screen screen) {
        super(new MainMenuView(screen), new MainMenuModel());
        initializeEventHandlers(screen);
        screen.addComponent(super.getView());
        screen.draw();
    }

    /**
     * Creates any event handlers required by the view.
     *
     * @param screen
     *          The screen on which the view is displayed.
     */
    public void initializeEventHandlers(final Screen screen) {
        super.view.getButton_new().setOnClickFunction(() -> {
            // Remove this view from the screen.
            super.removeFromScreen(screen);

            // Add the new view to the screen.
            final GameController controller = new GameController(screen);
            controller.addToScreen(screen);
        });

        super.view.getButton_exit().setOnClickFunction(() -> {
            System.exit(0);
        });
    }
}
```

Although the *New* and *Exit* buttons don't expose their event handlers directly, we're still using them by setting the on-click function of each button. This is why the code is written within the *initializeEventHandlers()* function.

## GameModel

```java
package com.valkryst.VTerminal_Tutorial.gui.model;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.Room;
import com.valkryst.VTerminal_Tutorial.entity.Player;
import lombok.Data;

import java.awt.*;

@Data
public class GameModel extends Model {
    /** The map. */
    private final Map map = new Map();

    /** The player. */
    private final Player player;

    /**
     * Constructs a new GameModel.
     *
     * @param screen
     *          The screen on which the view is displayed.
     */
    public GameModel(final Screen screen) {
        // Add Room to Map
        final Point position = new Point(10, 10);
        final Dimension dimensions = new Dimension(10, 5);
        final Room room = new Room(position, dimensions);
        room.carve(map);

        // Create Player
        player = new Player(new Point(12, 12), "Gygax");
        map.getEntities().add(player);
    }
}
```

## GameView

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;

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
}
```

## GameController

```java
package com.valkryst.VTerminal_Tutorial.gui.controller;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal_Tutorial.Map;
import com.valkryst.VTerminal_Tutorial.entity.Entity;
import com.valkryst.VTerminal_Tutorial.entity.Player;
import com.valkryst.VTerminal_Tutorial.gui.model.GameModel;
import com.valkryst.VTerminal_Tutorial.gui.view.GameView;
import lombok.Getter;
import lombok.NonNull;

import javax.swing.*;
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

        /*
         * Add the Map & Player to the View.
         *
         * Because of a quirk in VTerminal's rendering, we need to add the player after the map is first
         * rendered, so that the map appears below the player. We use 1ms as the delay, because the first
         * render (see the game-loop timer below) occurs right away.
         */
        view.addComponent(model.getMap());

        final Timer tempTimer = new Timer(1, e-> {
            view.addComponent(model.getPlayer());
        });
        tempTimer.setRepeats(false);
        tempTimer.start();

        // Create and start the game-loop timer.
        timer = new Timer(16, e -> {
            final Map map = super.model.getMap();

            for (final Entity entity : map.getEntities()) {
                entity.performActions(map);
            }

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
}
```

In most games, you'll find a game loop which constly runs to update and render the game. Because everything in our game is text based and doesn't require a guarenteed update every 16ms, we can get away with using a [Swing Timer](https://docs.oracle.com/javase/7/docs/api/javax/swing/Timer.html) to control our game loop. This timer runs a function every ~16ms.

When creating a custom [EventListener](https://docs.oracle.com/javase/tutorial/uiswing/events/intro.html), you must add it to the screen and add it to the model's list of EventListeners. EventListeners must be added to the screen so that they run, they must also be added to the model's list so that they are correctly added/removed when the view is changed (E.g. When we move from the main menu to the game.).

There has been a report of a race condition, between the `controller.addToScreen(screen);` call from within the MainMenuController's *initializeEventHandlers* function and the first redraw of the *timer* from the constructor of this class. If you run into any graphical issues, try setting the `timer.setInitialDelay(0);` to `timer.setInitialDelay(16);` and increasing as necessary to eliminate your issue.

## Entity

```java
/**
 * Performs all of the entity's actions.
 *
 * @param map
 *          The map on which the entity exists.
 */
public void performActions(final Map map) {
    for (final Action action : actions) {
        action.perform(map, this);
    }

    actions.clear();
}
```

## Driver

```java
package com.valkryst.VTerminal_Tutorial;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.font.Font;
import com.valkryst.VTerminal.font.FontLoader;
import com.valkryst.VTerminal_Tutorial.gui.controller.MainMenuController;

import java.io.IOException;

public class Driver {
    public static void main(String[] args) throws IOException {
        final Font font = FontLoader.loadFontFromJar("Fonts/DejaVu Sans Mono/18pt/bitmap.png", "Fonts/DejaVu Sans Mono/18pt/data.fnt", 1);
        final Screen screen = new Screen(80, 40, font);
        screen.addCanvasToFrame();

        final MainMenuController controller = new MainMenuController(screen);
        controller.addToScreen(screen);
    }
}
```

# Result

## Main Menu

![](https://i.imgur.com/ZsyQvUK.png)

# Game

![](https://i.imgur.com/jaiocVu.png)

## Main Menu & Player Movement

Click the following image to be redirected to a video showing all of the new features.

[![Video of Main Menu & Player Movement](https://img.youtube.com/vi/SqL6ZU4KziY/0.jpg)](https://www.youtube.com/watch?v=SqL6ZU4KziY)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/07_MVC_GUI_&_User_Controls)