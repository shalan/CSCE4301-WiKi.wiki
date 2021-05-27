# Password Based Door Lock System
***

## Contributors:
- Ahmed Ali 900171421
- Zaki Elsayed 900171230

***
## Github Repo:
https://github.com/a9aly/Door-Lock-System

## Project Description:
With the increased demand for smart systems that provides more flexibility and security, people started looking for alternatives to replace their old downgraded systems. In Our project we aim to provide one of these smart solutions that provide more security, which is a password based door locking system circuit designed using STM32l432kc microcontroller. A secure password will act as a door unlocking system instead of keys. Our project will be an integration of mechanical and electronic devices and it will consist of electronic control assembly, which controls the output load through a password and this output load is the Servo Motor.

***

## Hardware Components:
* STM32l432kc Microcontroller
* 16*2 LCD Display
* Active Buzzer
* Mobile Phone "Supports Bluetooth"
* Servo Motor
* HC05 or HC06 module
* Ultrasonic Sensor HC-SR04
* Optional:

  USB to TTL Serial Converter "Replaces Mobile Phone"

## Software Components
* Keil uVision
* CubeMX
* Bluetooth Terminal on Mobile Phone
* Optional:
 
  Tera Term "In USB to TTL Serial Converter Case"
***

## System Design
![Method Draw Image](https://user-images.githubusercontent.com/74613419/119763103-2b4db800-beaf-11eb-8b1e-adfdb3cf60c3.png)

## Input
* Entering Password Via Mobile Phone Keypad "Only numbers 0-9 are acceptable".
* Distance between the door and surroundings for auto-lock technique.

## Output
* LCD Display providing user interface.
* Buzzer produce an alarm in case of wrong password entry for many times.
* Servo Motor locks and unlocks the door.
* Duration remaining for the door until it locks again.
***
## Communication:
* LCD display instructions to user.
* User will interface with the STM32l432kc via mobile keypad.
* STM32l432kc analyzes and computes user input to produce output. 
* Servo Motor acts as door lock/unlock.

## How it works:
1 - The user is asked whether he wants to enter pin to unlock the door or reset pin "which is by default it's 1,1,1,1".

2 - User enters his choice through mobile keypad.

3 - In case the user wants to unlock the door: if pins match, PWM signal is generated with certain PWM to rotate the servo motor.

4 - if pins does not match the user has 2 more chances to re-enter pin before an alarm starts buzzing.

5 - To stop the buzzer the user has to enter the correct password.

6 - In case the user wants to reset the pin: he is asked to enter the old pin.

7 - If pins match, user is asked to enter the new password.

8 - If pins does not match, the user has only 2 more chances to re-enter pin before an alarm starts buzzing with the same stopping condition mentioned above.

9 - While the door is open and with the aid of ultrasonic sensor, the distance between the door and any passing object is calculated.

10 - If calculated distance is more than ~ 100cm (1m) "No one is passing", the LCD display time remaining until the door is locked and door is locked after 10 seconds.

11 - If calculated distance is less than ~ 100cm (1m) "Someone is passing", the period of 10 seconds starts over.
***

## Challenges:
* LCD communications.
* Servo Motor application.
* Integrating all components and using parallel timers for different purposes.
* Surely Wiring.

***
## Flow Chart

![Flowchart](https://user-images.githubusercontent.com/74613419/117281535-0b087b80-ae64-11eb-9a3a-283398b631b5.jpg)

## Connections

![Project Final](https://user-images.githubusercontent.com/74613419/119765494-a7e29580-beb3-11eb-9f1a-e1f986071c76.jpg)
![image](https://user-images.githubusercontent.com/74613419/119776545-5e02ab00-bec5-11eb-9aa1-4e893a4e61e5.png)

## Milestones

### Milestone 1: Delivered Project Idea, initial design and needed components.

Link for presentation:
https://drive.google.com/file/d/1_QvPrNRB5fkZt5riAR7BM_xWUSAOQpFg/view?usp=sharing

### Milestone 2: Presenting current progress, issues and proposed solutions.

Link for presentation:
https://drive.google.com/file/d/1gNHlCwkZpUsNdF1QvZrVAzDLdOZh-J1j/view?usp=sharing

### Milestone 3: Finalized project.
Final Demo
https://drive.google.com/file/d/1GTTRV4BRQ5Ibrempgn3UVgtp5dj9P2ku/view?usp=sharing

Demo goes as following:

1 - First, I choose to unlock the door and I input the correct pin numbers, so the servo motor rotates "representing unlocking the door".

2 - Distances readings are taken and time remaining is updated every 2 seconds for 10 seconds period. I pass my hand in front of the sensor and the period starts over again. After the end of the period the lock locks itself. 

3 - Then I test resetting the password, I enter the right pin and I am allowed to set a new pin, otherwise I see a message that I entered a wrong pin and am not allowed to change the current pin.

4 - After 3 wrong pin entry trials, the buzzer goes on and produce a tone that never goes silent unless I put the right pin.   

Pictures showing some LCD outputs:

![WhatsApp Image 2021-05-27 at 8 20 50 AM (3)](https://user-images.githubusercontent.com/74613419/119776071-c43afe00-bec4-11eb-9536-c7e3011c1eaa.jpeg)

![WhatsApp Image 2021-05-27 at 8 20 50 AM (2)](https://user-images.githubusercontent.com/74613419/119776122-d7e66480-bec4-11eb-9191-0a9a7e12233b.jpeg)

![WhatsApp Image 2021-05-27 at 8 20 50 AM (1)](https://user-images.githubusercontent.com/74613419/119776159-e0d73600-bec4-11eb-8a4a-e8917a3b2019.jpeg)

![WhatsApp Image 2021-05-27 at 8 25 40 AM](https://user-images.githubusercontent.com/74613419/119776402-2eec3980-bec5-11eb-95fa-fa45f0e146a8.jpeg)

![WhatsApp Image 2021-05-27 at 8 20 50 AM](https://user-images.githubusercontent.com/74613419/119776197-eaf93480-bec4-11eb-8556-1cd121251cdc.jpeg)


### 

### References
1- http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf

2- https://learn-eu-central-1-prod-fleet01-xythos.learn.cloudflare.blackboardcdn.com/5f15839720bc3/1676470?X-Blackboard-Expiration=1622116800000&X-Blackboard-Signature=5i1nG5ljC1ShXi1%2F6NgJJLDQ7SgUZD910sPzSc%2Fbtms%3D&X-Blackboard-Client-Id=300501&response-cache-control=private%2C%20max-age%3D21600&response-content-disposition=inline%3B%20filename%2A%3DUTF-8%27%27PWM%2520output%2520%2526%2520input%2520capture%2520-%2520ultrasonic%2520Sensor%2520with%2520STM32.pdf&response-content-type=application%2Fpdf&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20210527T060000Z&X-Amz-SignedHeaders=host&X-Amz-Expires=21600&X-Amz-Credential=AKIAZH6WM4PL5M5HI5WH%2F20210527%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Signature=ba7463a72c11d7b91380f10b3095a158d95071713f42bc27d05dcdc198ca3cb3

3- https://learn-eu-central-1-prod-fleet01-xythos.learn.cloudflare.blackboardcdn.com/5f15839720bc3/1676475?X-Blackboard-Expiration=1622116800000&X-Blackboard-Signature=3oWh%2BfznfYA5CHlhnY2EIgwS%2FpPIoHlIN1Z%2B9nGf0G8%3D&X-Blackboard-Client-Id=300501&response-cache-control=private%2C%20max-age%3D21600&response-content-disposition=inline%3B%20filename%2A%3DUTF-8%27%27HC-SR04%2520User%2520Guide.pdf&response-content-type=application%2Fpdf&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20210527T060000Z&X-Amz-SignedHeaders=host&X-Amz-Expires=21600&X-Amz-Credential=AKIAZH6WM4PL5M5HI5WH%2F20210527%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Signature=25600f22a9d357309767257157db93c775f0acf952fcf9e0d56a91bcdf0ff781

4- 
