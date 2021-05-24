## Authors:
* [Eman Negm](https://github.com/emannegm9)
* [Ramy ElGendi](https://github.com/ramyelgendi)
* [Salma Wafa](https://github.com/salmawafa)

## Proposed Idea and Flow
SmartHallway is the future for smart buildings. Our project idea revolves around the need to save energy and electricity. Since hallway lights are an ever-lasting reason for energy loss, we have decided to solve this problem. The idea of the SmartHallway is a hallway that has detectors to be able to tell whether people are passing or not and where they are. Based on that, it lights up an appropriate number of ceiling lights to help them see in the parts of the hallway they are passing through at any given moment in time. Otherwise, the lights are off. The hallway is monitored through a web server that shows the amount of energy consumption, how many lights are on, and how much that costs. Also, the number of people in the hallway is constantly calculated and compared to the appropriate number according to the social-distancing restrictions. If the number of people exceeds that limit, a buzzer is turned on. 

## Components
### Software
* STM32CubeMX
* Keil µVision
* Arduino IDE

### Hardware
* 3x STM32L432KC MicroController Unit
* 3x LEDs
* 1x Buzzer
* 3x IR Sensors
* 4x 1K Ohm Resistors
* 4x4 Keypad
* 3x ESP WROOM-32 Chips

## System Architecture

![System-Architecture](https://i.imgur.com/W02nOae.png)

### PIR Sensors:
The passive infrared sensor (PIR sensor) is responsible for detecting any motion detection. Whenever any object passes by it, it sends a signal to the microcontroller that a moving object was detected. It is active high, which means that the output signal is low unless there is motion. In this setup, each PIR sensor has a corresponding LED. When a person moves, the PIR sensor produces an output signal and therefore action is taken by the MCU to produce the corresponding output signals to turn on the specified number of LEDs ahead of the moving person in the hallway. The LEDs are then turned off after a fixed amount of time after the person passes them.

Click [Here](https://cdn-learn.adafruit.com/downloads/pdf/pir-passive-infrared-proximity-motion-sensor.pdf) for Datasheet.

### ESP WROOM-32:

The programmable chip is used to connect the nodes (which are the STM boards used on different computers) using Wifi. The Chip was programmed on Arduino IDE just to send and receive data. No computation was done on this board, they were all done on the STM32.

![ESP-32Chip](https://i.imgur.com/StXU5RU.jpg)


### Microcontrollers:
In this project, we will use two STM32 Nucleo boards because the number of pins needed exceeds the output pins available in one board. To begin with, there are 8 output pins for each LED to light up the hallway. Also, there are 8 pins for the 4x4 keypad used by the user to initialize the project settings. There are also 8 input pins reserved for each photodiode. Also, there are pins to be used for the UART protocols. Therefore, one microcontroller will be responsible for taking the user input and the LCD, and the other board will be connected to the LEDs and the photodiodes. 


### UART:
The Universal Asynchronous Receiver/Transmitter protocol (UART) is used to communicate between the two microcontrollers. The board connected to the keypad will transform the user input to the other board. Also, the information regarding the energy consumption and its costs is sent to the board connected to the LCD.

Going into more detail, we have three central nodes: the server node, the entrance/exit node and the lights node. The entrance/exit node is responsible for counting the number of passengers in the hallway. This node is repeated at the ends of the hallway. Another main node is the lights node. This node is responsible for lighting up the LEDs for the passenger(s). The main node is called the server node. This node receives the number of passengers from the entrance/exit node and the number of LEDs turned on from the lights node. This node is also responsible for taking the user input (the max number of passengers in the hallway) and for activating the buzzer when the number of passengers exceed the threshold entered according to COVID-19 restrictions. Each node is connected to an ESP chip and they are all connected to the same network so that data can be sent/received between the nodes. The ESP chips are programmed using Arduino IDE.

## Circuit Design

![Circuit-Design](https://i.imgur.com/ngX2gVb.png)

## Technical Challenges

### Solved:
* We were not able to use IR transmitters and receivers LEDs(needed a lens to direct the IR rays uniformly), is we used the IR Sensor Module
* We used the PIR sensor (motion detector) which had unfamiliar aspects that we needed to setup such as sensitivity and delay
* We used a 4x4 keypad which requires not so simple connections, so we developed a class for it to detect the GPIO pins connected to the rows and columns and outputs the corresponding key pressed in an array.
* We used ESP32 to send and receive via ESP-Now protocol, which works on WiFi.

### Future Work:
* Fix delay between ESP32 sending and receiving
* Upload data on web server instead of displaying over terra-term

## Current Status:

- We changed our web server chip from ESP8266 to ESP32 and we will use Arduino IDE to set up the web server, but all computations and other components will be linked to the stm32. We are currently working on the flow and will update the wiki page once we finish.

# Demo Videos First Milestone:

-  Control unit: https://youtu.be/_R8E__G3rLY
-  Hallway unit: https://drive.google.com/file/d/1LbL7LdtcYgN_8OKbb80ukJCqRX-63Dz0/view?usp=sharing

# Demo Videos Final Milestone:

-  

## Github repo:
https://github.com/ramyelgendi/ES-Project2

## References:
https://randomnerdtutorials.com/esp32-esp-now-wi-fi-web-server/
https://circuits4you.com/2018/12/31/esp32-hardware-serial2-example/
https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/uart.html
https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf

## Thank you!
