# Smart Building Light Automation System


## Table of Contents
- [Proposal](#Proposal)
- [Team Members](#team-members)
- [System Overview](#system-overview)
  - [Hardware Components](#hardware-components)
  - [Software Components](#software-components)
- [Implementation](#implementation)
- [Future Enhancements](#future-enhancements)

## Proposal

This embedded systems project aims to develop an intelligent light automation solution for modern buildings. By utilizing advanced motion sensors and microcontroller technology, the system will automatically control the lights, turning them on only when people are detected in the area. This innovative approach not only enhances energy efficiency and sustainability but also reduces operational costs for building owners.

## Team Members

| Name              | Github           |
|-------------------|------------------|
| Salma Abdellatif  | [Salma Abdellatif](https://github.com/salmaabdellatif) |
| Linah Rashed      | [Linah Rashed](https://github.com/LinahRashed)       |
| Alaa El Kady      | [Alaa El Kady](https://github.com/alaakady)       |
| Ahmed Shalaby     | [Ahmed Shalaby](https://github.com/JimmyShalaby)     |

## System Overview
### Hardware Components
- STM32 Nucleo-32: STM32L432KC<br>
<img src="https://m.media-amazon.com/images/I/41FNParLXSL._AC_.jpg" alt="STM32 Nucleo-32" width="200">

- Light Dependent Resistor (LDR) Sensor<br>
<img src="https://cdn.shopify.com/s/files/1/0672/9409/products/ldr_large_large_404ef181-2db8-42e1-ac3d-1e370603240c_1024x1024.jpg?v=1429039924" alt="LDR Sensor" width="200">

- LEDs<br>
<img src="https://res.cloudinary.com/rsc/image/upload/b_rgb:FFFFFF,c_pad,dpr_1.0,f_auto,h_758,q_auto,w_1350/c_pad,h_758,w_1350/F7088035-01?pgw=1&pgwact=1" alt="LEDs" width="200">

- PIR Obstacle Avoidance Sensor<br>
<img src="https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.electronicwings.com%2Fsensors-modules%2Fpir-sensor&psig=AOvVaw0V2t_Y_fr-u2CawovwoPJI&ust=1684269237083000&source=images&cd=vfe&ved=0CBQQ3YkBahcKEwio4e-Alvj-AhUAAAAAHQAAAAAQAw" alt="PIR Sensor" width="200">

### Software Components
- Keil uVision 5
- STM32CubeMX

## Initial design

The implementation of the Intelligent Light Automation System consists of the following steps:

1. Initialize the microcontroller peripherals and sensors.
2. Configure the LDR sensor to measure the ambient light levels.
3. Configure the IR Obstacle Avoidance Sensor to detect the presence of people in the area.
4. Use the microcontroller to process the sensor data and control the LEDs accordingly.
5. Continuously monitor the area for changes in light levels and people's presence.

## Phase 1 Update

- Demo 1 Video:
https://drive.google.com/drive/u/0/folders/1jv1T3uHI30qkoAYL3z8aHjcQyWNJcZRz

![image](https://github.com/Linahrashed/Configs/blob/main/IMG_5075.png)
![image](https://github.com/Linahrashed/Configs/blob/main/IMG_5076.png)
![image](https://github.com/Linahrashed/Configs/blob/main/IMG_5077.png)

## Github Repo

https://github.com/JimmyShalaby/Embedded

## Future Enhancements

- Integration with other building systems, such as HVAC and security.
- Implementation of a user interface for advanced control and monitoring.
- Addition of energy consumption statistics and reporting features.
