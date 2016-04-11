# Syntax  
`COUNTER <0|1> <ENABLE|DISABLE|CLEAR>`  
`READ #COUNTER <0|1>, <variable>`  


# Description  
Counters implements interrupt fast counting. Using `INTERRUPT` command, the highest frequency can only go up to a few hundred Herz. But when counting high frequency interrupts, such as a few thousand Herz radiation detection, `COUNTER` command is good to use up to a maximum 3kHz. 


There are two counters available for BotSpine, `COUNTER 0` and `COUNTER 1`. They are set up to two fixed pins. Counter#0 is set up to P0(6) and Counter#1 is set up to P1(2). 


Counters star counting as soon as enabling the counters and stop counting once they are disabled. `CLEAR` resets the counts. Counts can be read in variables. 
