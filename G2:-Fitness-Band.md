## Project Description
In this project, a fitness band is going to be implemented using the Nucleo STM32L432KC micro-controller and a group of sensors. The fitness band is going to collect the following information: 
* Heart Rate
* Temperature
* Humidity
* Number of steps
The collected information is going to be displayed on the LCD monitor. There is going to be a threshold for the heart rate, if this threshold is exceeded, there is going to be an alarming sound produced to warn the user. 

## Components Needed
### Hardware Components
* Heart Rate Monitoring: 
    * MAX30100
    * MAX30102
    * AD8232
* Temperature Sensor and RTC: DS3231(I2C)
* Humidity: DHT11 sensor 
* Accelerometer: ADXL 345 (I2C) 
* LCD Monitor: 0.96 OLED Display
* Nucleo STM32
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
## Current Circuit
![alt text](https://i.ibb.co/4dTQwJk/current.png)
## What has been achieved so far?
* Measuring the number of steps
* Measuring the temperature
* RTC
* Displaying those 3 values on the OLED screen
## Demo Video:
https://drive.google.com/file/d/1Rvp0v-eiQUCg7r-bVMzAHm0exDvMAFfP/view?usp=sharing
## Technical Challenges:
So now, we are going to discuss our main technical challenges. The main technical challenge we faced was in the MAX30100 sensor, which should be used for measuring the heart rate. We tried working with the sensor on our microcontroller(STM32L432KC). In order to prove that the problem was not with our code or connections, but with the sensor, we tried using the sensor with the Arduino Uno which has a much simpler IDE and has libraries for the sensor. We also tried to use the sensor with Raspberry PI 4, however, those trials were not successful. After doing some research we discovered that the main problem was with the I2C. The I2C in the MAX30100 sensor is designed for a 1.8 high voltage. That is incompatible with our microcontroller since the I2C has a logic at 5V. 

![alt text](https://i.ibb.co/8gmcHkK/circ.png)

MAX30100 Sensor I2C Design Problem: Proposed Solution
In order to solve this problem, some blogs suggested removing the 3 resistors that were highlighted in the diagram and connect the SDA, SCL and the INT lines to 5V with 4.7K Ohm pull up resistors. That will be our first trial to solve the problem. If the problem is not solved, we are going to try to use the MAX30102 sensor, which is from the same family of sensors, however, we couldn’t find online sources that point out the same design problem in the sensor. 

![alt text](https://i.ibb.co/xHPW3mw/circ.png)

Accelerometer: calculating no. of steps:
We had another challenge with the pedometer. The pedometer measures the acceleration in X, Y and Z directions. Maximum and minimum values for each axis are measured. Theoretically, the step is defined happening if there is a negative slope of the acceleration plot. The average sample is calculated for each 2 consecutive samples, if it is above a certain threshold, this is declared as a new step.

## Next Steps
After discussing the technical challenges, those are the steps we will work on. First, we will work on measuring the heart rate. In the worst case scenario, we will use the AD8232 sensor to measure the heart rate. Also, we are going to measure the humidity using the DHT11 sensor. Then, we are going to use the buzzer to make an alarming sound if the heart rate exceeded a certain threshold. 
