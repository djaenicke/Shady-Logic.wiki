Welcome to the Shady-Logic wiki!

# About the Project
The inspiration behind the project was to use home automation to conserve energy by allowing natural light into rooms automatically.

## Overview
The approach we took was to automate the pitch control of traditional Venetian blinds with as few hardware modifications as possible. The mechanism inside the blinds that allows the user to manually control the pitch of the blinds was removed and replaced with a stepper motor. The stepper motor allows the software running on the FRDM-K64F development board to either automatically control the pitch via the amount of light sensed or manually through a Bluetooth interface to the end user's Android phone.

## Detailed Design
The system initializes into the position learning mode. In position learning mode the user must teach the software what stepper motor positions correspond to fully open and fully closed positions of the blinds. The procedures is as follows:

1. Connect the OpenSDAv2 micro USB port of the K64F to a PC
2. Open a serial terminal with baud set to 115200
3. Press SW3 on the K64F
4. Manually force the blinds into the fully closed position and press SW3 again
5. Repeatedly press SW3 until the blinds are fully open (each SW3 press will rotate the stepper motor 30 degrees)
6. Press SW2 to finish the procedure

After the learning procedure is complete, the user can establish a Bluetooth connection with their Android device to manually control the blinds. In manual control, the blinds state is boolean. i.e. fully open or fully closed. If automatic control is desired, the user must enter manual control mode via the Android app. In this mode, the blind's position is proportional to the amount of light being sensed by the light sensor.

## Demos
* [Hardware Overview](https://drive.google.com/file/d/1Pl5ZU0QXA5TwYhonyju3YVoB7ffx8Qdl/view?usp=sharing)
* [Operation Overview](https://drive.google.com/file/d/1FMXgsRELoRkwYGSkt0EKgP6UiWhwcKRR/view?usp=sharing)
* [Automatic Mode](https://drive.google.com/file/d/1XrRoAgiS_-PVie2GY3Nx-rIvN5KJTFst/view?usp=sharing)
* [Bye-bye!](https://drive.google.com/file/d/1iSltVXq4n4zcCnJFg8u7Fc5BQ7wagvSc/view?usp=sharing)

## Components
### SW
SW Development Tools:
* MCUXpresso IDE 10.3.0_2200
* MIT App Inventor 2
* [Android App](https://github.com/djaenicke/Shady-Logic/tree/master/android_app)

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
