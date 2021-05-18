# Home Security System 
## Authors:
- Donia Ghazy - https://github.com/doniaGhazy
- Marwan Eid - https://github.com/marwan-eid
- Mohammed Abuelwafa - https://github.com/Osos3006

[GitHub Repo] (https://github.com/Osos3006/Home-Security-System)
## Motivation:

Security nowadays is a matter of vital importance especially in homes and local stores for example. There are multiple systems developed for the purpose of security monitoring and protection. Cameras and smart lock systems are implemented in such places to enhance their security and to prevent thefts and heists as well. A home security system protecting one’s family and property and deterring burglars would offer one piece of mind whether s/he is sleeping or away from home.

## Proposed Solution:
- Our project uses a Passive Infrared Radiation (PIR) sensor, a camera, a buzzer, a led , an ESP32 cam module for wifi connectivity and having a webserver to implement a home security system.
- The PIR sensor detects the change in infrared radiation of warm blooded moving objects in its detection range (7 meters). Such change will be reflected as a digital output generated from the sensor.
- When the system is running and a burglar gets into the detection range of the PIR system, the following happens:
1.  the camera is triggered and an instant picture of the burglar is sent to the owner (through a web server.)
2. The buzzer rings imitating an electronic alarm 
3. the led will be turned ON representing the lightings of the House. 






## Components:
### Hardware Components:
- STM32l432kc → main MCU
- HC-05 Bluetooth Module
- Mq138 →  VOC gas sensor
- Insulin pump
- Glucose pump
- USB-to-TTL Module
### Software Components:
- Keil uVision5
- STM32CubeMX

## System Design:
![Schematic](https://i.ibb.co/xSNsG41/ES-P1-schematic.png)

### Input:
- Human breath using the Mq138 sensor.

### Output:
- Blood glucose level reading on the BLE terminal application.
- GPIO output signal for the insulin pump.
- GPIO output signal for the glucose pump.

### Communication:
- UART for the HC-05 Bluetooth module.
- SPI for the Mq138 sensor.

## Expected Challenges 
- Mechanical mechanism for the implementation of the glucose/Insulin pumps using electric signals; we have a linear actuator and a normal medical injection as an initial solution in mind for now.)

## References
- [Application of MQ-138 Semiconductor Sensor for Breath Acetone Detection](https://www.researchgate.net/publication/329890530_Application_of_MQ-138_Semiconductor_Sensor_for_Breath_Acetone_Detection)
- [Blood Glucose Level Measurement from Breath Analysis](https://publications.waset.org/10009492/blood-glucose-level-measurement-from-breath-analysis)

[Proposal Video](https://drive.google.com/drive/folders/1H34OITt9hodRVB5oyUGctqFtEQAOrgpa?usp=sharing)