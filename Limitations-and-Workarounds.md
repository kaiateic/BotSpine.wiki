The microprocessor has limitations and performing tasks through an interpreter is very easy for the user but is not a very efficient way of using resources. Performance limitations may arise.

1) Speed
 
If we try to count pulses using the following code we will start losing pulses above ~ 200 Hz.

    1120 M = 0   // initialize pulse counter
    1130 interrupt attach P0(6) rising gosub 1500  // start pulse counting
    1150 delay Y   // count for Y ms
    1170 OLED M
    ...
    1500 M = M + 1   //increment pulse counter
    1510 RETURN 

Instead, use a dedicated [counter](Counters):

    1120 M = 0
    1130 COUNTER 0 ENABLE
    1150 delay Y
    1160 READ #0, M
    1170 OLED M

2) Completing Tasks

In most cases, BotBasic will complete one task, before doing anything else. However, this is not always the case. (If we didn't allow long processes to be interrupted, we would lose Bluetooth connection.) For example:

    10 OLED "Hello"
    20 OLED clear

prints nothing. OLED "Hello" will start calculating the bitmap for "Hello" but the CLEAR command will clear the buffer before it gets sent to the OLED. Instead use:

    10 OLED "Hello"
    15 DELAY 20
    20 OLED clear

This gives the OLED "Hello" command 20 ms to execute before the buffer is cleared. "Hello" will be displayed on the OLED.

**The DELAY command is your best friend** in BotBasic. If your program is behaving unexpectedly or drops Bluetooth connection, just put some DELAY lines in and it will fix it 99% of the time.

3) Too Much on One Line

Don't combine too many tasks on one line of code. For example, line 1087 in the following example tries to read the state of 2 pins and do arithmetic on the result, all in one line, and the program throws an error.

    5 PINMODE P0(0) INPUT PULLUP 
    6 PINMODE P0(1) INPUT PULLUP 
    1087 Q=Q+T*(P0(0)-P0(1)) 

Instead, read the pins first and then do arithmetic on the results:

    5 PINMODE P0(0) INPUT PULLUP 
    6 PINMODE P0(1) INPUT PULLUP 
    1085 F = P0(1)
    1086 G = P0(0)
    1087 Q=Q+T*(G-F) 

4) Other Limitations

BotBasic has limited memory, only 26 global variables etc.

If this is a problem, you can connect 2 BotSpine boards together through serial communication and divide tasks between them. 

Also, remember that the original concept of BotSpine was mainly to run tethered to a phone. So, if you really have to do a computationally intensive task, just tether to a smartphone and let the phone handle it. 
