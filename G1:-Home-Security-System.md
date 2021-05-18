# Home Security System 
## Authors:
- Donia Ghazy - https://github.com/doniaGhazy
- Marwan Eid - https://github.com/marwan-eid
- Mohammed Abuelwafa - https://github.com/Osos3006

[GitHub Repo](https://github.com/Osos3006/Home-Security-System)

## Motivation:

Security nowadays is a matter of vital importance especially in homes and local stores for example. There are multiple systems developed for the purpose of security monitoring and protection. Cameras and smart lock systems are implemented in such places to enhance their security and to prevent thefts and heists as well. A home security system protecting one’s family and property and deterring burglars would offer one piece of mind whether s/he is sleeping or away from home.

## Proposed Solution:
- Our project uses a Passive Infrared Radiation (PIR) sensor, a camera, a buzzer, a led , an ESP32 cam module for Wi-Fi connectivity and having a webserver to implement a home security system.
- The PIR sensor detects the change in infrared radiation of warm blooded moving objects in its detection range (7 meters). Such change will be reflected as a digital output generated from the sensor.
- When the system is running and a burglar gets into the detection range of the PIR system, the following happens:
 1.  the camera is triggered and an instant picture of the burglar is sent to the owner (through a web server.)
 2. The buzzer rings imitating an electronic alarm 
 3. the led will be turned ON representing the lightings of the House. 


## System block Diagram:
![diagram](https://i.imgur.com/6Iu2arD.jpg)



## Components:
### Hardware Components:
- STM32l432kc → main MCU 

![stm32](https://www.st.com/bin/ecommerce/api/image.PF263436.en.feature-description-include-personalized-no-cpn-medium.jpg)

* STM32 is an ARM cortex M4 based processor 
* it is used as Our main microcontroller as a central processing unit where it gets the input from the sensor, sends the output signals to the buzzer and the LED, and communicate to the ESP32 cam when to capture the Photos 
 
- Ai-Thinker ESP32-CAM module

![ESP](https://i1.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/03/ESP32-CAM-pinout-1.png?resize=547%2C235&quality=100&strip=all&ssl=1)

* The ESP-32 CAM provides the system with Wi-Fi connectivity 
* The ESP-32 CAM takes the character 'c' from the STM32l432kc through the UART link implemented on GPIO-16 ( UART 2 in ESP32-cam only has an RX which is on GPIO-16), then it takes an image using the OV260 camera module mounted on it, stores the image on the SPI flash file system (SPIFFS)
* The ESP-32 CAM enables the system to have a web-server which provides the backend for the user interface. it basically gets the image from the SPIFFS and display it to the user. Moreover, we added an extra functionality for the user to be able to take a picture whenever he wants and display it even without having the alarm triggered in case he wants to check out his outdoors or heard something suspicious.
- Active Buzzer 


![Buzzer](https://c1.neweggimages.com/ProductImage/AK7R_1_201908101335452878.jpg)

* the buzzer in our system imitates a real electronic alarm in order to produce sound when a burglar is detected.

- LED

![led](https://5.imimg.com/data5/DN/SE/MY-3299289/5mm-led-light-emitting-diode-500x500.jpg)

* The LED in out system imitates a the lightings of a house where they are triggered using the GPIO output ON signal from the stm32l432kc. In real world context and a production level product would have a relay module that takes this output and lights the lightings of the house.
- HC-SR501 → PIR motion detection sensor
- USB-to-TTL Module
### Software Components:
- Keil uVision5
- STM32CubeMX
- Arduino IDE 

## System Design:
![Schematic](https://i.ibb.co/xSNsG41/ES-P1-schematic.png)

### Input:
- Existence of a warm blooded person using the PIR sensor 

### Output:
- GPIO output signal for the LED.
- GPIO output signal for the Buzzer.
- Live footage of the Bulgar using the ESP32 CAM module. 

### Communication:
- UART for the communication between the ESP32 Cam and the STM32.
- Wi-Fi for the communication between the ESP32 Cam and any user Device in order to view the images.

## Limitations:
- The Esp32 Cam should be placed into a specific angle in order to detect people's faces clearly.  
- Esp32 cam is limited to only one client.
- We host the images the SPIFFS meaning that it stores a limited number of images, so in our project we only save one image at a time.
- Images on the server are not automatically refreshed but we need to do it refresh it manually every time to get the latest captured photo.

## Future work:
- To overcome the problem of SPIFFS, we could use the micro SD port in the ESP32 cam and store the images to it. This will give the room to store more images. 
- Instead of using LEDs, we could use a relay module and mounting some real lamps.  
- We could Implement more functionalities in the web server such as adding support to multiple clients using a network of esp32 cams. This will provide coverage to a higher range from different angles.  

## Expected Challenges 


## References
- [Application of MQ-138 Semiconductor Sensor for Breath Acetone Detection](https://www.researchgate.net/publication/329890530_Application_of_MQ-138_Semiconductor_Sensor_for_Breath_Acetone_Detection)
- [Blood Glucose Level Measurement from Breath Analysis](https://publications.waset.org/10009492/blood-glucose-level-measurement-from-breath-analysis)

[Proposal Video](https://drive.google.com/drive/folders/1H34OITt9hodRVB5oyUGctqFtEQAOrgpa?usp=sharing)