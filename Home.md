Welcome to the Shady-Logic wiki!

# About the Project
The inspiration behind the project was to use home automation to conserve energy by allowing natural light into rooms automatically.

## Overview
The approach we took was to automate the pitch control of traditional Venetian blinds with as few hardware modifications as possible. The mechanism inside the blinds that allows the user to manually control the pitch of the blinds was removed and replaced with a stepper motor. The stepper motor allows the software running on the FRDM-K64F development board to either automatically control the pitch via the amount of light sensed or manually through a Bluetooth interface to the end user's Android phone.

## Components
### SW
SW Development Tools:
* MCUXpresso IDE 10.3.0_2200
* MIT App Inventor 2

Embedded OS and drivers:
* Amazon FreeRTOS 10.0.1
* Adc 2.0.0
* Clock 2.1.0
* Common 2.0.1
* Gpio 2.3.1
* Port 2.1.0
* Rtc 2.1.0
* Uart 2.1.6
* Uart_freertos 2.1.6

### HW
* FRDM K64F: https://www.nxp.com/docs/en/data-sheet/K64P144M120SF5.pdf
* HC-06: https://components101.com/sites/default/files/component_datasheet/HC06%20Bluetooth%20Module%20Datasheet.pdf
* Stepper Motor: https://www.sparkfun.com/products/9238
* Stepper Motor Driver: http://www.schmalzhaus.com/EasyDriver/
* Light Sensor: http://wiki.seeedstudio.com/Grove-Digital_Light_Sensor/





