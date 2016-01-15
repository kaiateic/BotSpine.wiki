# Introduction

BotBasic is a BASIC interpreter designed to run on the BotSpine board. It is based on [BlueBasic](https://github.com/aanon4/BlueBasic/wiki). This wiki is a copy of the [BlueBasic](https://github.com/aanon4/BlueBasic/wiki) wiki and will be edited as appropriate and as time permits. 

# Motivation

We needed a way for BotSpine to run both in tethered mode and in stand-alone mode. The BASIC interpreter allows you to run programs and allows you to run one command at a time, as it is sent from the phone. 

# Back to BASIC

BASIC is an easy language to learn, and particular good for direct, on device development, where we want to reduce the "edit, compile, upload, and run" sequence into "edit and run". One line of BASIC code usually corresponds to one discrete action. BASIC is therefore ideally suited for a device that is tethered to a phone and the phone sends one instruction at a time. Yet, BASIC is powerful enough to handle most stand-alone microprocessor based programming tasks. 

# Bluetooth and other Hardware


[BlueBasic](https://github.com/aanon4/BlueBasic/wiki) provided easy access to the Bluetooth stack and access to all the other hardware the CC254X chips have (e.g. digital I/O, ADCs, interrupts, timers, power management, SPI, UART, USB, etc.) These additions follow the conventions popularized by the Arduino platform. So, for example, to enable pin P0(0) for input, you would use the BASIC command "PINMODE P(0) INPUT" which is similar to the Arduino syntax "pinMode(A0, INPUT)". Bluetooth keywords are modeled after the Services and Characteristics used in the Bluetooth LE profile and are design to make it simple to create a service, and connect it to other hardware.

A simple service might look like this:

    10 ADVERT GENERAL
    20 ADVERT "25FB9E91-1616-448D-B5A3-F70A64BDA73A"
    30 ADVERT END
    40 GATT SERVICE "25FB9E91-1616-448D-B5A3-F70A64BDA73A"
    50 GATT CHARACTERISTIC "D8ABBBE7-F10B-4EC3-B781-DBCBD2334400" "On/Off"
    60 GATT READ WRITE A ONWRITE GOSUB 200
    70 GATT END
    80 PINMODE P0(0) OUTPUT
    90 GOSUB 200
    100 END
    200 P0(0) = A
    210 RETURN

This creates and advertises a simple service with one control "On/Off" which, when written to, turns on and off a single output. 

For BotBasic, we have added functionality specific to our hardware, mainly the OLED display.
