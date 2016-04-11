# Syntax  
`PWM PX(Y) <enable|disable> [frequency]`   


# Description  

PWM can only be implemented at the following 7 pins: P1(0), P1(1), P1(3), P1(4), P1(6), P1(7), P2(0). The frequency is optional to enter. The default frequency is 4000Hz. 

When PWM is enabled, BotSpine will run into high-power mode where BotSpine won't get into sleep mode and never terminate outputting PWM signals. On the other hand, when disabling PWM, BotSpine will run into power-saving mode again. 