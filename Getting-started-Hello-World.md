## Writing "Hello World"

BotBasic is installed on all BotSpine boards. All remaining interactions with the board will be from a Console. This is open source, but you can find a precompiled version [here](../blob/master/Console/Blue%20Basic.zip). Currently only an OSX version is available; Windows, iOS and Android versions will be made available in the future. The console program interacts with your BlueBasic device using the bluetooth radio. There's no need to attach any cables to the device when you need to load a new program, reconfigure, or even upgrade the firmware; it all happens wirelessly.

### Using the Console

Download and unzip the Console program. This will produce a single "Blue Basic" app which you can install wherever you prefer on your machine. Launch the app in the usual way and you should see a screen something like this:

![BlueBasic console](images/console01.png)

The Console is split into three sections: the left column which lists any Bluetooth device in range, the bottom status bar which show the state of the current BlueBasic connection, and the right text window. The right window, when connected to a device, is where you type to interact with the platform. In the picture above we see one device named "(null)"; a bluetooth device which is in range but not publishing any identifiable name. These are no BlueBasic devices. In the following an addition device has appeared:

![BlueBasic console & device](images/console02.png)

The device named **BASIC#A4** is a BlueBasic device. The hexadecimal value after the **#** is part of the device's unique address and helps to distinguish different devices when browsing.

To connect to this device, double click the name. The status bar will change from "Not connected" to "Connecting..." and the to "Connected". Once connected your console should look something like this:

![BlueBasic connected console](images/console03.png)

When you make a connection to a BlueBasic device, it sends over a few lines of introduction. In the image, these lines display the BlueBasic build and major release version, the memory available on the device for your program, and an **OK**. The final line is **OK**, the traditional BASIC prompt indicating it is ready to accept new commands.

### Finally ... Hello World

Finally, we are ready to write our first program. As is tradition, this will be "Hello World". Select the right "console" window by clicking into it and then type the following three lines:

```
NEW
10 print "Hello World"
RUN
```

Hit the enter-key after `RUN` and the program will execute from the first (and only) line, and it will print **Hello World** onto the screen. Success!

![BlueBasic Console, Hello World](images/console04.png)

Let us look at each of these three lines. The first line is just `NEW`. This erases any program and data which may already be on the device and prepared it for an entirely new program. The second line `10 print "Hello World"` is our actual program. In BASIC, all program lines are numbered (if they are not, they will be executed immediately) and are executed in numeric order (unless the program tells it to do otherwise ... but that is for another day). This line creates a program line 10 which will print the message to the console. The third line is `RUN`. This executes the program from the first line.

Feel free to tinker with this, very trivial, example. Add more `PRINT` lines or change the message. There's lots more to do, but this is the beginning.