# Dagu Thumper Controller using ESP32 Web Server

## Project Idea 

The idea behind our project is to implement a Dagu Thumper controller using a Web Server. What we essentially want to accomplish is to control the Dagu Thumper from a mobile device through WiFi. Not to mention, that we hope to also add some form of could control as well where the Thumper can be controlled from a cloud service dashboard. 

Moreover, The Dagu Thumper is also going to be interfaced with an Ultrasonic Sensor that is constantly monitoring the front of the Dagu Thumper where it reads the distance between it and any obstacles in its way. This prevents any potential collisions of the Dagu Thumper and any obstacles around it such as walls, ground elements or any other hurdles.

## Initial Design 

### Full System Flow

In this diagram, we detail how the full system will function. The flow starts with the User Interface on a mobile device or web browser. The Dagu Thumper is connected to the internet via the ESP32. Once the ESP32 establishes a connection with the internet, it obtains its own IP address. From there, the user has two methods in order to connect to the ESP. The first method will be by connecting to the ESP directly (locally from the same network) by inputting the ESP32 IP address in the browser URL to which they are going to be met with a web page hosted by the ESP in which they can control the Thumper. The other method will be by accessing the ESP through the cloud. This will be done by accessing the chosen cloud service's dashboard and issuing commands to the Thumper from there. 

All commands will be handled by the ESP and sent to the Nucleo Microcontroller that is interfaced with the Dagu Thumper. The Nucleo board is also interfaced with an ultrasonic sensor that is fitted at the forefront of the Thumper in order to detect any obstacles it might collide into. If the sensor detects any hurdles it will bring the Thumper to a complete stop.

![System Flow](https://github.com/TheRealStraits/CSCE4301-Project-2/blob/main/Diagrams/Application%20Flow.JPG?raw=true)

### Hardware Interfacing

The way in which we are going to be interfacing our hardware is pretty straightforward. We have two processing elements that need to be connected to each other; the ESP32 & the STM32 Nucleo. While both elements are considered microcontrollers, the main processing unit will be the STM32. Essentially, the ESP is only set up as a Web Server which retrieves any information coming to it and relays it to the Nucleo board for processing. Both of these components will be interfaced to each other using asynchronous communication via UART2. 

As for the rest of the components; the ultrasonic sensor and the Thumper, they will be interfaced exclusively with the Nucleo board. Any information coming to the Nucleo from the ESP32 will be processed and relayed as movement commands to the Dagu Thumper. Moreover, the ultrasonic sensor will be interface with Nucleo through regular GPIO input and output pins. The ultrasonic sensor's echo pin will be connected to a Timer channel pin on the STM32 set in input capture mode. This aids us in capturing when the Echo pin was triggered and when it was disabled. The ultrasonic sensor will be sending distance measurements to the Nucleo board every 500ms.

![System Flow](https://github.com/TheRealStraits/CSCE4301-Project-2/blob/main/Diagrams/Hardware%20Interface.JPG?raw=true)

## System Inputs & Outputs

### Inputs

- Movement commands from the cloud in the form of JSON Objects
- Movement commands from the Web Server

### Processing 

1. Data incoming from the server or the cloud are processed and converted into characters
2. The characters are sent via the UART from the ESP32 to the Nucleo board
3. The Nucleo board takes the character input and issues the proper movement commands to the Dagu Thumper using the UART
4. The ultrasonic takes distance readings every 500 ms and stops the Thumper in case any obstacles are detected at a certain distance

### Outputs

- Dagu Thumper movement in the desired direction
- Dagu Thumper avoiding collisions with any obstacles

## Project Milestones

#### MS1 - Full Hardware Interfacing (Ultrasonic Sensor & Dagu Thumper) 
The Thumper and Ultrasonic sensor will have been interfaced with the Nucleo board and collision detection will be implemented
#### MS2 - Web Server Setup and ESP Interfacing
The ESP32 will be fully set up as a Web Server and will be able to send commands to the STM32 Nucleo board
#### MS3 - Full System Integration & Cloud Integration
The entire system will be integrated together and we will have implemented and set up the cloud control in the ESP32

## System Features

- Thumper control via a Web Server using the ESP32
- Thumper control via a Cloud Server using an IoT cloud service
- Thumper monitoring via a Web Server using the ESP32
- Thumper collision avoidance using the ultrasonic sensor

## Required Components

### Hardware:
 
* STM32 Nucleo Board (L432KC)
* ESP32 Node
* HC-SR04 Ultrasonic Sensor 
* Dagu Thumper
* Pololu TReX Motor Controller

### Software:
 
* CubeMX
* Keil uVision
* Arduino IDE

## Resources & References

### Resources

- Github Repository : https://github.com/TheRealStraits/CSCE4301-Project-2
- Project Proposal Video : https://drive.google.com/file/d/1jW4KzDAYhKMScj7hfQAD8ujCGsgFxqV4/view?usp=sharing
- Project Proposal Presentation: https://docs.google.com/presentation/d/1I3anrDK2ykZDB3A3sIEO6Q_jjPMRf2CL5wisl5256LE/edit?usp=sharing

### References

There are no references that have been used at this time.

## Project Authors:
 
* Ashraf Ibrahim         900152964 
* Nourhan Mokbel         900162020
* Saif El Din Abbas      900161322


#### Extra Notes 

This project is part of the CSCE 4301 Embedded Systems course in the American University under the supervision of Dr. Mohamad Shalan.