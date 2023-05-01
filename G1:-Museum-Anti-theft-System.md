# Museum Anti-theft System

## Submitted By

| Name | ID | Github |
| :---: | :---: | :---: |
| Mariam Elsaqa | 900193220 | [mariamelsaqa](https://github.com/mariamelsaqa)
| Mariam Ali | 900191779 | [mariamramadan1](https://github.com/mariamramadan1)
| Mohamed Ali | 900192994 | [Mohamedakhalil](https://github.com/Mohamedakhalil)
| Kirolos Mikhail | 900191250 | [KirolosAssaad](https://github.com/KirolosAssaad)



## The proposal 
The proposal is to create a system that can be used in museums to prevent theft of works of art. The system will be composed of a camera that will be responsible for capturing the images of a thief when change in the pressure of the floor is detected, which shall also trigger an alarm. Admins will be able to see the images captured by the camera in real time through a web application. To turn of the alarm the admin will have to enter the correct password through a numberpad.

## The initial design
    

## Identified Components
| Component | Image | Link |
| :---: | :---: | :---: |
|Nucleo STM32 board for the MCU|![stmm-removebg-preview](https://user-images.githubusercontent.com/66432580/235498240-d0b9f7ff-8f5e-4902-9673-d2206655ca1c.png) | [click here](https://store.fut-electronics.com/products/nucleo-l432kc-stm32-arm-cortex-processing-board?_pos=3&_sid=48ed8e505&_ss=r)|
|Force Sensitive Resistor Sensor|![unnamed (1)](https://user-images.githubusercontent.com/66432580/235498678-790a640d-87bb-4b89-8be8-7b13213f1b23.png)| [click here](https://store.fut-electronics.com/collections/force-pressure-flex-1/products/force-sensitive-resistor-square)|
|ESP32-Cam|![2-4-removebg-preview](https://user-images.githubusercontent.com/66432580/235498482-5766401c-70d7-4645-93e0-ec59ab4ba62f.png) | [click here](https://store.fut-electronics.com/collections/camera/products/esp32-cam-development-board-with-camera)|
|Buzzer|![buzzer-removebg-preview](https://user-images.githubusercontent.com/66432580/235498269-09e48796-bdba-410b-a129-3aeb8cc4b2e5.png)| [click here](https://store.fut-electronics.com/products/buzzer-3-v?_pos=2&_sid=4215a7f5f&_ss=r)|
|Keypad|![keypad-removebg-preview](https://user-images.githubusercontent.com/66432580/235498527-e2eb3870-e72a-4c74-b240-61768cda4a80.png) | [click here](https://store.fut-electronics.com/products/membrane-keypad-16-key-matrix-4x4?_pos=1&_sid=356c3914d&_ss=r)|
|LEDs|![led-removebg-preview](https://user-images.githubusercontent.com/66432580/235498306-92520710-b18b-4a42-8361-eaa7795d7972.png) | [click here](https://store.fut-electronics.com/products/led-kit-5-colors-10-pieces?_pos=3&_sid=959c6e323&_ss=r)|

## Architecture
The following diagrams show the architecture of the system from both hardware and software perspectives.
### Block Diagram

![System Block Diagram](https://user-images.githubusercontent.com/62829528/235503016-08fe6ce9-6109-4684-b46e-85d20e0851f4.jpeg)\
This diagram shows the main hardware components of our system and how they are integrated together. First and foremost, the STM32 Nucleo MCU is driven by a power supply to operate it remotely. It supplies the Vdd for the buzzer, LEDs, and the voltage divider circuit which will be discussed shortly. The buzzer and LEDs serve as our alarm system. This Alarm system can be controlled by the user via the keypad in order to authorize themselves. The voltage divider circuit is the one responsible for measuring changes that may happen to museum artifacts. The voltage is dropped across the resistor and force-sensitive resistor. As the weight of the artifact decreases, the resistance increases which decreases the voltage input at the Analog to Digital Converter pin at the STM.

### Flowchart
![Flowchart](https://user-images.githubusercontent.com/62829528/235503126-fd9825af-dace-4419-9d73-28d38619eaa8.jpg)

![System Flowchart]()