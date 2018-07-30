As a quick break from the somewhat longer tutorial sections, we're going to create a logo and add it to the main menu. Thanks to the [ImagePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/ImagePrinter.java) class, supplied by VTerminal, we won't need to define any new classes or complicated code in this section.

We're going to make use of the detailed image printing algorithm of the ImagePrinter class. There is an example showing how to use over at the [VTerminal wiki](https://github.com/Valkryst/VTerminal/wiki/%2306.1-Drawing-a-Detailed-Image).

In short, our logo is broken down into squares of 2x2 pixels. Each of these squares can use *only two* colors because of how the detailed printing algorithm works. Each pixel is normally mapped to a single tile, so we would be limited to say 40x16 pixels for our logo. Thanks to the detailed algorithm, we can create a logo of up to 80x32 pixels.

You might be wondering where the 40x16 value is coming from. This is the amount of space above the *New* button on the main menu. We divide the width in half, from 80x16 to 40x16, because the normal printing algorithm doubles the image width before printing in order to keep the proper aspect ratio.

When you finish creating your logo, you'll need to create a *res* folder for your project and place the logo within it. In IntelliJ, you'll want to right-click on the folder and mark it as your root resources folder to ensure that the files are available to the compiled code.

# Logo

I highly suggest that you keep your logo as simple as possible. The more colors and details that you add, the tougher it will be to ensure that each 2x2 square contains *only two* colors. The following logo took me roughly ~10 minutes to create and over an hour to check every 2x2 square and make the necessary alterations. It's not perfect, but it looks good enough for now.

You can make fairly detailed logos, but it does take time.

![](https://i.imgur.com/G57K0CN.png)

Above is the original image, which we'll use in our game. Below is an upscaled version of the image, so you can see it a bit more easily.

![](https://i.imgur.com/v2K6TvM.png)

# Code Cleanup

Due to a bug, discovered while writing this tutorial section, you will need to update the *pom.xml* file to use the latest version of VTerminal. If you are reading this section after *2018/July/30*, then your pom file should already be using the latest version.

```xml
<dependency>
    <groupId>com.github.Valkryst</groupId>
    <artifactId>VTerminal</artifactId>
    <version>3.4.3</version>
</dependency>
```

# Code

## MainMenuView

```java
package com.valkryst.VTerminal_Tutorial.gui.view;

import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.Tile;
import com.valkryst.VTerminal.TileGrid;
import com.valkryst.VTerminal.builder.ButtonBuilder;
import com.valkryst.VTerminal.component.Button;
import com.valkryst.VTerminal.component.Layer;
import com.valkryst.VTerminal.printer.ImagePrinter;
import lombok.Getter;

import javax.imageio.ImageIO;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.IOException;
import java.io.InputStream;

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

        this.addComponent(loadLogo());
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

    /**
     * Loads the logo from within the Jar file, then prints it to a Layer.
     *
     * @return
     *          The layer containing the logo.
     */
    private Layer loadLogo() {
        final Layer layer = new Layer(new Dimension(80, 16), new Point(0, 0));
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
}
```

Rather than printing the image directly to the view, we're printing it to a separate layer and adding that to the view. This allows the transparent pixels of the logo to show whatever is beneath them.

# Result

![](https://i.imgur.com/C6iFuWy.png)

# Useful Resources

* [Code for this tutorial section.](https://github.com/Valkryst/VTerminal_Tutorial/tree/08_Main_Menu_Logo)
