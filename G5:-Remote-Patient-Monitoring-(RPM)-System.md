# Group Members
**Link to project repo: [https://github.com/Dinamarei/RPM](https://github.com/Dinamarei/RPM)**

Dina Marei\
Omar Ali\
Osama Wahsh

# Project Idea
Health care industry new comers and legacy players alike are vying to contribute to the growing market of Remote Patient monitoring Systems(RPM) especially after the pandemic. RPM services leverage technology to offer healthcare delivery by gathering patient’s data outside of traditional healthcare settings; a technology that proves extremely useful in line with social distancing requirements that limit people’s physical visits to their healthcare providers. 
We aim to provide a low-cost alternative to existing RPM services that caters for two basic needs\ 
a) The need to detect patient’s vital signals and medication doses timely\
b) The need to notify caregivers in due time in case of life-threatening situations.

# System Design 
![](https://github.com/Dinamarei/RPM/blob/main/images/Holtar%20ECG%20(6).png)
## Hardware Components 
* STM32L432KC Microcontroller
* HC05 TTL Module
* MAX30102 Pulse Oximeter and heart rate sensor
* Push button
* Buzzer
* GPS module


# System Features
The system is comprised of four main features:

**1. Monitoring vital signals**
**How does the sensor work?**\
In the systolic process of the human heart, the heart pumps blood that increases the volume of oxygenated blood and decreases the volume of deoxygenated blood. Alternatively during the diastolic process which is the relaxation of the heart muscle, the volume of deoxygenated blood increases and the volume of oxygenated blood increases. 
**It has been observed that: **
* Oxygenated Blood - absorbs more infrared light and passes more red light.
* Deoxygenated Blood - absorbs red light and passes more infrared light. 
The Max30102 is used to measure the rates above and send them to the Microcontroller over I2C Communication.
![https://github.com/Dinamarei/RPM/blob/main/images/Holtar%20ECG%20(2).png](https://github.com/Dinamarei/RPM/blob/main/images/Holtar%20ECG%20(2).png)
**How do we process the samples?**\
* In order to calculate the BPM, we need to calculate the number of spikes in a curve corresponding to a beat. MAX30102 takes 25 samples/sec, which is less than the person's heartbeat that typically ranges between 60-100 BPM.We extend this to take 100 samples over 4 seconds to get 5 peaks to be averaged.\
* Applying a triangular peak finding algorithm, we get the maximum peak (provided that its neighboring elements are less). Peaks that are too close to each other are removed. Afterwards, We calculate the inter-arrival time IAT of the samples, and average this time.\
* We plug this average into the equation **(60*samplingrate/avg-inter-arrival)**, where the sampling rate is that of the sensor (25 samples/sec) converted to minutes and the average inter-arrival time is the amount of samples in one beat.



**2. 24-hour location tracking**
Our system design has been altered to accommodate for cases when the caregiver is not able to connect to Wifi that would have previously been on another Microcontroller. The new design choice actually saves cost by relieving the need to use a GPS module, and using the built-in GPS capability of the phone. By creating a simple processing sketch and running it, we have our GPS coordinates ready to be sent to the cloud.
![https://github.com/Dinamarei/RPM/blob/main/images/phone.png](https://github.com/Dinamarei/RPM/blob/main/images/phone.png)

**3. Medication Reminders.**
Remind patients of pre-set medication times with a specified pre-configured voice message for each medication
This functionality is realized through the use of Real-Time Clock that tracks the current time, and increments an alarm buffer with the pre-configured value (eg: every 5 hours ). A buzzer is triggered during the time of the alarm to alert the patient to take their medication. The functionality of this feature could be extended by having different frequencies generated for different medications to be able to differentiate between them.


**4. SOS buttons for emergencies**
Special SOS button is to be used by the patient in case of discomfort or when facing any adverse situation to send their location to their caregiver to be able to intervene immediately.\
The SOS button feature is realized with the use of a push button that when pressed, triggers an alarm buzzer to indicate error, and sends a value over UART to be later sent to the cloud as a notification for the caregiver to take immediate action.

# Demo 1
For the first prototype of our project we were able to successfully implement the following functionalities:
* Measuring the heart rate of the patient using MAX30102
* Offloading the GPS coordinates using Processing on Android Phone
* Pushing all data to the cloud and creating the caregiver's interface
* Generate medication reminders based on pre-set values, trigger a buzzer and demonstrate on UART
* Introduce SOS button functionality by triggering a buzzer and demonstrating on UART

# Circuit design
![](https://github.com/Dinamarei/RPM/blob/main/prog2/cubemex.png?raw=true)
![](https://github.com/Dinamarei/RPM/blob/main/images/circ.PNG?raw=true)


Video: https://drive.google.com/file/d/1aRTBfHZ8EV59fFIUoyj9mDxI8jzyWQOM/view?usp=sharing 


# Next Steps 
* For the next steps to include in our final project we should:\
* Send sensor data from Microcontroller to phone using Bluetooth.
* Send this collected sensor data along with GPS over cloud.
* Restructure code into concurrent tasks using FreeRTOS.









