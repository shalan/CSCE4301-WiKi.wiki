# Group Members
Dina Marei\
Omar Ali\
Osama Wahsh

# Project Idea
Health care industry new comers and legacy players alike are vying to contribute to the growing market of Remote Patient monitoring Systems(RPM) especially after the pandemic. RPM services leverage technology to offer healthcare delivery by gathering patient’s data outside of traditional healthcare settings; a technology that proves extremely useful in line with social distancing requirements that limit people’s physical visits to their healthcare providers. 
We aim to provide a low-cost alternative to existing RPM services that caters for two basic needs a) The need to detect patient’s vital signals and medication doses timely and b) The need to notify caregivers in due time in case of life-threatening situations.

# System Features
The system is comprised of four main features:

**1. Monitoring vital signals**
Report heart rate, oxygen level and blood pressure in real-time to the caregiver and alert in case data exceeds pre-defined thresholds

**2. 24-hour location tracking**
Use GPS and GSM module in phone to track exact location of the patient and in case of emergencies( person moving out of a pre-set zone), alert the caregiver by sending their location. 

**3. Scheduled Voice-Notifications medication reminders.**
Remind patients of pre-set medication times with a specified pre-configured voice message for each medication

**4. SOS buttons for emergencies**
Special SOS button is to be used by the patient in case of discomfort or when facing any adverse situation to send their location to their caregiver to be able to intervene immediately

# System Design 
![](https://github.com/Dinamarei/RPM/blob/main/diagram.png?raw=true)
## Hardware Components 
* ESP32 WROM
* STM32L432KC
* HC05 TTL Module
* Heart-rate + SpiO2 sensor
* Push buttons
* Buzzer/ MP3 module 
* GPS module

## Project Phases:
We have decided to phase our project according to the following:\
Phase 1: Finalize System Design and Components\
Phase 2: Implement Client-Side on STM32\
This includes implementing the four main features: Monitoring Vitals, GPS Tracking, SOS Button and Medication reminders.\
Phase 3: Implement Server side on ESP32\
This includes cloud integration and the control mechanism.\
Phase 4: Integration and Testing

## Progress 1 Update: 
- Phase 1 is done. Final design is the one shown above in this page.
- Phase 2 - Medication reminders feature has been implemented with the use of Real-Time-Clock to 
fire an alarm for the interval set by the user. 
- Phase 3- The system can now connect over Wi-fi to the Cayenne Cloud System.

## Progress 2 Update:
- Phase 2- Support for max30102 has been added, as well as supporting an SOS button that sends an alarm and display an SOS message on the terminal.\


## Project Repo updated code
Link to project repo: [https://github.com/Dinamarei/RPM](https://github.com/Dinamarei/RPM)






