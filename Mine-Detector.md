# Mine Detector

## Project Description:
The aim of this project is to use a robot that would traverse a field and while traversing it would detect if there are any mines in that field in the range of 40 cm. After detecting the existence of a mine, it will send the current location to a mobile phone; thus marking that location as unsafe. Afterwards, it would continue traversing the rest of the field until it is done. This mine detector can be utilized in areas where lots of mines were planted during a time of war, but were never taken out until our day. 
### How it works:
We will be using the LOOMO Robot in order to traverse the field. We will have a metal detector sensor connected to a lower area of the robot to make it closest to the ground. When the metal detector senses a metal, it will send a signal to the microcontroller. The Microcontroller will then get the current location from the GPS module and send it to the designated mobile phone using a Bluetooth module. In addition, the Microcontroller will sound a buzzer for further warning of a mine. The LOOMO robot will be manually controlled by another mobile phone. 
## Software Requirements:
1. CubeMX
2. Keil uVision
## Hardware Requirements:
1. Microcontroller (STM32L432KCU6)
2. Metal Detector sensor
3. GPS Module
4. Robot/Car
5. Buzzer
6. Wires
7. Breadboard
8. Phone
9. Bluetooth module (UART to Bluetooth Bridge)



## Initial Design:
A LOOMO Robot will be used to navigate a  piece of land to detect metals and the robot will be controlled by a mobile phone. The LOOMO Robot will have a breadboard attached under it which will have several components connected to it. The metal detector, which is a different circuit will have a wire coming out of it which is the indicator of whether there is a metal detected or not (the wire will have a logic of either 1 (metal detected) or 0 (no metal detected). The wire will be connected to the Nucleo board to read whether there is a metal detected or not. The Nucleo board will then use this information to do two things, it will turn on a buzzer to indicate a metal is found. The next step is getting the current location of the detected metal using the GPS module then the Nucleo Board will send the coordinates to the mobile phone using the UART to Bluetooth bridge. 
## Block Diagram:
![Block Diagram (1)](https://user-images.githubusercontent.com/58788527/115162028-528bbb00-a0a1-11eb-8afc-6e03ed5800e4.png)

## Project Description Video:
https://drive.google.com/file/d/17FALKoZjGOPYIMrTXOBjxfTtTVREsEOV/view?usp=sharing

## Initial Prototype Video
https://drive.google.com/file/d/1qWX9UHMXGOloJEWX9RHMugyQMy2w_mY2/view?usp=sharing
