BotBasic is installed on all BotSpine boards. All interactions with the board is from a [Console](Consoles). The console program interacts with your BlueBasic device using the bluetooth radio. There's no need to attach any cables to the device when you need to load a new program or reconfigure; it all happens wirelessly.

The following instructions are for the Android app. The other consoles are similar.

## Power up BotSpine

Connect a ~ 3V power supply to BotSpine. **The maximum voltage BotSpine can tolerate is 3.9V.** If you exceed this voltage, you can fry the board! If the voltage falls below ~2.7V, the OLED display will no longer work and if it falls below 2.2V, nothing works.

## Run the App

Install and run the [Android app for BotSpine](https://play.google.com/store/apps/details?id=com.ble.eic.botspine2&hl=en) on your Android phone.

## Connect

The app will display all BotSpine boards within range. Tap on the one to which you want to connect.

When you have connected, BotSpine will send some diagnostics (version number, free memory...) to the app and that information is displayed on the console. The last line it sends back should be **OK**. That means BotSpine is ready to receive commands. So, let's give it a command:

## Displaying "Hello World"

Type:

OLED "Hello World" and click [Go]

and "Hello World" will be displayed on the OLED display. Now, **isn't that the easiest "Hello World" on a microprocessor - ever?**

To clear the OLED, use: OLED OFF

OLED CLEAR clears the OLED buffer but does not update the display

If you type:

PRINT "Hello World" 

Hello World is sent to the app via BLE and the app displays it on the screen. (You may have to scroll down.)
