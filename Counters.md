# Syntax  
`COUNTER <0|1> <ENABLE|DISABLE|CLEAR>`  
`READ #COUNTER <0|1>, <variable>`  


# Description  
Counters implements fast counting interrupts. Using `INTERRUPT` command, counter works accurately up to 30 kHz and even higher frequency on OLED or phone application UI display.  


There are two counters available for BotSpine, `COUNTER 0` and `COUNTER 1`. They are set up to two fixed pins. Counter#0 is set up to P0(6) and Counter#1 is set up to P1(2). 


Counters star counting as soon as enabling the counters and stop counting once they are disabled. `CLEAR` resets the values of counts to zero, but not the settings. Counts value can be read in variables. 
