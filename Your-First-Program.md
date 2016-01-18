In the [Getting Started Hello World](./Getting-started-Hello-World) example, we directly told BotSpine to display "Hello World". We didn't write a program.

##A One Line Program
If you type:

    10 OLED "Hello World" 

and hit [Go], nothing happens.

That's because you have written a program but haven't told BotSpine to execute it yet. When a line starts with a line number, BotSpine saves that line in its memory and does not execute it immediately. Once you type

    RUN

BotSpine executes the program one line at a time, starting with the lowest number. In this case, we only have one line (10) and executing it displays 

'Hello World' on the OLED display.

Congratulations, you have now written a program and executed it. 

## A Multi Line Program

Type

    NEW

to erase your previous program from BotSpine's memory. Then type: 

    10 OLED "Hello"
    20 DELAY 1000
    30 OLED CLEAR
    40 OLED "World"
    50 DELAY 1000
    60 OLED CLEAR
    70 GOTO 10
    RUN
This will display 'Hello' for 1 second, then display 'World' for 1 second, then 'Hello' again, etc.

BotBasic programs run on the BotSpine board, not on the phone. So, you can shut off your phone and the above program will keep running.

## Imagine the Possibilities!



