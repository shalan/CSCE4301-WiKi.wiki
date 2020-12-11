## Authors:
* Ahmed Abdelrahman 900161054 <br/>
* Nouran Flaifel 900160793 <br/>
* Zeyad Zaki 900160268 <br/>

## Github Repo:
https://github.com/ZeyadZaki/Car-Obstacle-Detection-and-Rerouting <br/>

## Project Description: 
In this project, we are designing and implementing a smart car that detects obstacles and reroutes. The car will be moving in a specific track to reach a final destination. It should be able to detect any obstacles that it faces and be able to reroute in order to avoid them while still aiming to reach the destination.    

## Software Requirements:
* Keil uvision <br/>
* Stm32 CubeMx <br/>

## Hardware Requirements:
* Stm32 Microcontroller <br/>
* Dagu Wild Thumper 4WD Chassis <br/>
* Pololu TReX DC Motor Controller <br/>
* 3 HC-SR04 ultrasonic randing module <br/>

## Implementation:
### Obstacle Detection:
3 ultrasonic sensors are used for the obstacle detection where one is placed in the front and one on each side of the car. <br/>
_**What is implemented so far:**_ <br/>
 * Front obstacle detection. Whenever the calculated distance using the front ultrasonic sensor is less than 50 cm the car automatically turns to the right. This is just a primary phase for implementation and we will later adjust it to reroute depending on the target destination. 50 cm was selected since we needed to account for 10 cm protruding from the front of the car while the other 40 cm are space for the car to detect, stop ,and reroute. <br/>