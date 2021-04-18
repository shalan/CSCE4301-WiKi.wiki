## Project Description
In this project, a fitness band is going to be implemented using the Nucleo STM32L432KC micro-controller and a group of sensors. The fitness band is going to collect the following information: 
* Heart Rate
* Temperature
* Humidity
* Number of steps
The collected information is going to be displayed on the LCD monitor. There is going to be a threshold for the heart rate, if this threshold is exceeded, there is going to be an alarming sound produced to warn the user. 

GitHub Repo: https://github.com/TareKhalifa/ES-Project-2
## Components Needed
### Hardware Components
* Heart Rate Monitoring: MAX30100 EGC Oximeter sensor – Heart Rate Sensor (I2C)
* Temperature Sensor: AM2320(I2C) or DS3231(I2C)
* Accelerometer: ADXL 335(I2C) or GPS: Ublox NEO-6m GPS Module
* LCD Monitor: QC1602 v2.0 (I2C)
* Nucleo STM32L432KC
* Buzzer 
### Software Components
* CubeMX
* Keil uVision
## Initial System Design
![alt text](https://i.ibb.co/BtBYT0H/175027894-287605846166429-7134057404359335240-n.png)
### Input:
* EGC Oximeter to measure the pulse of the user.
* Accelerometer to measure the steps the user is walking.
* Temperature and Humidity Sensor to measure the ambient temperature and the humidity of the air to provide the user with weather details.
### Processing:
* The ADC of the microcontroller will convert the received analog values from the sensors to digital values to be processed by the microcontroller.
* When the values of the heart rate monitor exceed a certain threshold, the microcontroller will trigger the buzzer to alarm the user.
* The microntroller will send the values to the LCD monitor so they can be displayed to the user.
### Output:
* LCD Monitor
* Buzzer
### Communication:
* The three sensors will transmit data to the microcontroller using I2C protocol.
* The microcontroller will send data to the LCD Monitor using I2C protocol.
## Initial Presentation Video
Link to Video: https://drive.google.com/file/d/1NLI5KUsdD9AfIiT6ZDZ2axOaACTywNjs/view?usp=sharing
