# Password Based Door Lock System
***

## Contributors:
- Ahmed Ali 900171421
- Zaki Elsayed 900171230

***
## Github Repo:
https://github.com/a9aly/Door-Lock-System

## Project Description:
This is a password based door locking system circuit designed using STM32l432kc microcontroller, where a secure password will act as a door unlocking system. This project is an integration of mechanical and electronic devices and are highly intelligent. An automatic lock system consists of electronic control assembly, which controls the output load through a password and this output load is the Servo Motor

***

## Hardware Components:
* STM32l432kc microcontroller
* 16*2 LCD Display
* Alarm or Buzzer
* Key Pad
* Servo Motor

## Software Components
* Keil uVision
* CubeMX

***

## Initial System Design
![](https://user-images.githubusercontent.com/82115784/115173576-e07a9c80-a0c7-11eb-9cb1-2ac7dc950910.png)

## Input
* Entering Password on Keypad

## Output
* LCD Display will produce correct password or incorrect password
* Alarm will produce sound
* Servo Motor will work If password is correct

***
## Communication:
* User will enter password on Keypad
* Keypad will send password to the STM32l432kc Microcontroller
* STM32l432kc Microcontroller will send to the LCD Display correct or incorrect
* Servo Motor will work if correct

## How it works:
This system demonstrates a Password based Door Lock System using STM32l432kc Microcontroller, if the correct code or password is entered, the door is opened and the concerned person is allowed access to the secured area. Again, if another person arrives, it will ask to enter the password. If the password is wrong, then door would remain closed, denying access to the person.


***

## Expected Challenges:
* Receiving data from user as we will try to enable the user to create password at the beginning.
* Sending signal to allow the Servo Motor to work

***
## Flow Chart

![Flowchart](https://user-images.githubusercontent.com/74613419/117281535-0b087b80-ae64-11eb-9a3a-283398b631b5.jpg)

## Connections

![182284661_4626591174024365_6132463707628377762_n](https://user-images.githubusercontent.com/74613419/117281726-3d19dd80-ae64-11eb-992f-4900c0deaff1.jpg)

![image](https://user-images.githubusercontent.com/74613419/117281904-6dfa1280-ae64-11eb-9d6a-785e86078d2d.png)


## Current Challenges

#### Inconsistent readings from the keypad?
Code optimization or Using pull-up resistors on each row to avoid intermediate voltage.
#### LCD Display connections need improvement?
Solder header pins.

## Next Milestones

Providing user interface to set and insert password and activating buzzer as an alarm for wrong password entery. 

Auto-locking the door when there is no one in a certain range from the door for 10 seconds using “Ultrasonic Sensor”.

Using mobile phone to pass password to the system and unlock the door.

### Link for short presentation
https://drive.google.com/file/d/1_QvPrNRB5fkZt5riAR7BM_xWUSAOQpFg/view?usp=sharing