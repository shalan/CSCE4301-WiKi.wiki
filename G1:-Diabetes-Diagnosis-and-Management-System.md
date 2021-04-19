# Diabetes Diagnosis and Management
## Authors:
- Donia Ghazy - 900172124
- Marwan Eid - 900171885
- Mohammed Abuelwafa - 900172603

[GitHub Repo](https://github.com/doniaGhazy/Project2)
## Motivation:
Type 1 diabetes mellitus (DM1) is usually detected using blood or urine analysis by detecting the level of glucose in the blood. After which, the patient spends a lot of time measuring the blood glucose level around 5 times a day. This method is painful and inconvenient. Hence,  our project aims to detect blood glucose level by making use of ketones levels in the breath which represents a less painful method. 

## Theory behind the measurement:
![Theory](https://www.ncbi.nlm.nih.gov/corecgi/tileshop/tileshop.fcgi?p=PMC3&id=555254&s=73&r=1&c=1)\

The chemical decomposition analysis of organic compounds in the breath can provide an indication of glucose level. With the help of a suitable VOC sensor connected to STM32 and some data processing, the composition of ketone bodies, ethanol, methanol and other exogenous compounds can be analyzed. The monitoring of the ketone bodies provides an efficient means of monitoring diabetic level for its convenience and non-invasive diagnosis. Here the VOC data after its acquisition and processing using STM32 has been transmitted to a mobile phone via Bluetooth communication and the result has been analyzed and displayed using a BLE terminal software. This is the theory behind the diagnosis and glucose measurement part. However, we can extend the system using a negative feedback loop to take actions based on the glucose readings. For example, we can make an insulin/glucose pump mechanism that can be triggered using an output signal from a GPIO pin based on the glucose reading to implement an ON-OFF control algorithm given the glucose normal blood thresholds (< 140 mg/dl). We intend to simulate the pump mechanism in software. However, we are not sure regarding the implementation yet.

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
- [Blood Glucose Level Measurement from Breath Analysis](https://publications.waset.org/10009492/blood-glucose-level-measurement-from-breath-analysis)\

[Proposal Video](https://drive.google.com/drive/folders/1H34OITt9hodRVB5oyUGctqFtEQAOrgpa?usp=sharing)