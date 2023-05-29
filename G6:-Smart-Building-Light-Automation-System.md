# Smart Building Light Automation System


## Table of Contents
- [Proposal](#Proposal)
- [Team Members](#team-members)
- [System Overview](#system-overview)
  - [Hardware Components](#hardware-components)
  - [Software Components](#software-components)
- [Implementation](#implementation)
- [Future Enhancements](#future-enhancements)

## Project idea 

This embedded systems project aims to develop an intelligent light automation solution for modern buildings. By utilizing advanced motion sensors and microcontroller technology, the system will automatically control the lights, turning them on only when people are detected in the area. This innovative approach not only enhances energy efficiency and sustainability but also reduces operational costs for building owners.

## Team Members

| Name              | Github           |
|-------------------|------------------|
| Salma Abdellatif  | [Salma Abdellatif](https://github.com/salmaabdellatif) |
| Linah Rashed      | [Linah Rashed](https://github.com/LinahRashed)       |
| Alaa Al Kady      | [Alaa Al Kady](https://github.com/alaakady)       |
| Ahmed Shalaby     | [Ahmed Shalaby](https://github.com/JimmyShalaby)     |

## System Overview
### Hardware Components
- STM32 Nucleo-32: STM32L432KC<br>
<img src="https://m.media-amazon.com/images/I/41FNParLXSL._AC_.jpg" alt="STM32 Nucleo-32" width="200">

- Photo-Resistor (LDR) Sensor<br>
<img src="https://microohm-eg.com/wp-content/uploads/2021/12/5b42c599-photo-resistor-ldr-light-sensor-module-light-dependent-resistor-fun4u-1703-30-liyanazainurin96@16.jpg" alt="LDR Sensor" width="200">

- LEDs<br>
<img src="https://res.cloudinary.com/rsc/image/upload/b_rgb:FFFFFF,c_pad,dpr_1.0,f_auto,h_758,q_auto,w_1350/c_pad,h_758,w_1350/F7088035-01?pgw=1&pgwact=1" alt="LEDs" width="200">

- PIR Obstacle Avoidance Sensor<br>
<img src="https://m.media-amazon.com/images/I/6147cjH0XxL._AC_SL1500_.jpg" alt="PIR Sensor" width="200">

- Relay module <br>
<img src="https://cdn.shopify.com/s/files/1/0672/9409/products/New-2-Channel-5V-Relay-Module-Shield-Relay-Expansion-Board-for-Arduino-Uno-R3-ARM-PIC.jpg_640x640_b3db4c5a-1514-468d-9ae5-b049c2c3baa5.jpg?v=1575473648" alt="Relay Module" width="200">

### Software Components
- Keil uVision 5
- STM32CubeMX

## Initial design

The implementation of the Intelligent Light Automation System consists of the following steps:

1. Initialize the microcontroller peripherals and sensors.
2. Configure the LDR sensor to measure the ambient light levels.
3. Configure the PIR Sensor to detect the presence of people in the area.
4. Use the microcontroller to process the sensor data and control the LEDs accordingly.
5. Continuously monitor the area for changes in light levels and people's presence.

## Block Diagram 
<img src="https://drive.google.com/file/d/1nYYWzluSiDqytlC1bfm1dBCHMpaMMBgI/view?usp=share_link" alt="Block Diagram" width="200">

## Phase 1 Update

Simple implementation of the real life light automation system in a manner that automates an LED toggle. The LED lights up as a result of a condition composed of two parts: one relevant to the PIR sensor, and the other relevant to the LDR, essentially turning on the light when there is movement and it is dark. 

- Demo 1 Video:
https://drive.google.com/drive/u/0/folders/1jv1T3uHI30qkoAYL3z8aHjcQyWNJcZRz

![image](https://github.com/Linahrashed/Configs/blob/main/IMG_5075.png)
![image](https://github.com/Linahrashed/Configs/blob/main/IMG_5076.png)
![image](https://github.com/Linahrashed/Configs/blob/main/IMG_5077.png)

## Final Demo

We added the relay module to our light system to control higher voltage, such as light bulbs, using the low-voltage signals from the MCU.We also added it so our project would be more realistic and practical. 

![image](https://github.com/Linahrashed/Configs/blob/main/Finalconfig.jpeg)

-Final Demo Video: 
https://drive.google.com/file/d/1zEdDNZGR8XqcXJ0ApIbPRaDf4va2asxm/view?usp=sharing 





## Github Repo

https://github.com/JimmyShalaby/Embedded

## Future Enhancements that could be implemented to our system

- Integration with other building systems, such as HVAC and security.
- Implementation of a user interface for advanced control and monitoring.
- Addition of energy consumption statistics and reporting features.

## Slides
https://drive.google.com/file/d/1z9amilIo6DMCRoao7mdbq33RLse6ktqu/view?usp=sharing
