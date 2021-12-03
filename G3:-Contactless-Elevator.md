# Github Repo:

https://github.com/MohamedEl-Naggar/Contactless-Elevator

# Group Members:

* Mohamed El-Naggar
* Mohamed Barakat
* Abdelrahman Anis

# Description:
Most existing elevators use buttons which contact the user's skin directly. So, Elevator buttons accumulate many viruses & bacteria due to frequent contact with different people. We propose a new contactless elevator user interface to minimize the transmission of viruses & bacteria. We will utilize infrared sensors to implement touchless elevator buttons.

# System Diagram:

![](https://github.com/MohamedEl-Naggar/Contactless-Elevator/blob/main/Capture.JPG)

# Components:

## **Hardware**

* STM32L432KC MCU
* 6 LEDs 
* 6 Sensors (Infrared Object Detection Sensors FC-51) 
* Buzzer

## **Software**

* Keil uVision
* Stm32CubeMX
* Teraterm

# Flowchart:
![](https://github.com/MohamedEl-Naggar/Contactless-Elevator/blob/main/Blank%20diagram.png)

# Code Structure:
## **FreeRTOS**
* Real-time System
* Task Synchronization

## **Tasks**
* request_elevator(): Manages the elevator requests at the different floors. (Requests from outside the elevator)
* request_floor(): Manages the floor requests. (Requests from inside the elevator)
* handle_requests(): To handle the different kinds of requests, based on their timing and priority, and decide which floor the elevator should be sent to.

[Prototype Demo](https://drive.google.com/file/d/1RyABBeeg1uxc4MRGbwbXGJ6KJOpXi05q/view?usp=sharing)