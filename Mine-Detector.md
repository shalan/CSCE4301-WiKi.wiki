# Mine Detector (Final Status 5/5/2021)

## Project Description:
The aim of this project is to use a robot that would traverse a field and while traversing it would detect if there are any mines in that field in the range of 40 cm. After detecting the existence of a mine, it will send the current location to a mobile phone; thus marking that location as unsafe. Afterwards, it would continue traversing the rest of the field until it is done. This mine detector can be utilized in areas where lots of mines were planted during a time of war, but were never taken out until our day. 
### How it works:
We will be using the LOOMO Robot in order to traverse the field. We will have a metal detector sensor connected to a lower area of the robot to make it closest to the ground. When the metal detector senses a metal, it will send a signal to the microcontroller. The Microcontroller will then get the current location from the GPS module and send it to the designated mobile phone using a Bluetooth module. In addition, the Microcontroller will sound a buzzer for further warning of a mine. The LOOMO robot is controlled via voice commands that are hardcoded into the robot using Android Studio and moves according to the coordinate system.  
## Software Requirements:
1. CubeMX
2. Keil uVision
3. Android Application called Serial Bluetooth Terminal
4. Android Studio
## Hardware Requirements:
1. Microcontroller (STM32L432KCU6)
2. Metal Detector sensor: Works by a magnetic field being created around the coil. Whenever the magnetic field is interrupted by a metal, a signal is sent back indicating a metal is detected. 
![](https://cdn.shopify.com/s/files/1/0672/9409/products/metal_sensor_large_8ee7dd0e-3bfc-4587-8c52-1ca3972a393e.jpg?v=1429096423)
3. GPS Module (RXM-SG GPS Module w/Ext Antenna (#28505): Uses the external antenna to acquire and lock 3 or more satellites to provide the current position.
<br> ![](http://www.innovativeelectronics.com/images/img_prod/prod_242/rxm_sg_gps.jpg)
4. Speaker
5. Wires
6. Breadboard
7. Android Phone
9. Bluetooth module (UART to Bluetooth Bridge): Used to send the coordinates of of the metal detected to the mobile phone by the use of an application (Serial Bluetooth Terminal) which connects the mobile phone to the module. We used the HM-10 module in our implementation.
<br> ![](https://nettigo.eu/system/images/2944/original.JPG?1532525047)
10. Power Bank
11. Battery

## Initial Design (1st prototype):
For the first prototype, we were not able to operate the LOOMO Robot in order to traverse the field, however, we hope to operate it by the time of the final submission. Our implementation for this prototype has a metal detector sensor connected to a 12 V battery. A signal is taken from this sensor ( 1 or 0) indicating the presence of a metal or not and it is connected to a GPIO Input Pin on the STM32 microcontroller. When the metal detector senses a metal, a buzzer is triggered and a signal to the microcontroller. Based on this signal, the Microcontroller will then get the current location from the GPS module and its antenna which uses 3 or more satellites to acquire the location and sends it to the designated mobile phone using a Bluetooth module. We downloaded an Android application called Serial Bluetooth Terminal in order to be able to see the location on the phone. This is done by connecting the GPS module to UART1 in order to receive the location and UART2 to transmit the location to the mobile phone. 

### CubeMX Configurations: <br>
USART1_RX and USART1_TX are used for receiving the coordinates from the GPS module. <br>
USART2_RX and USART2_TX are used to transmit the coordinates to the mobile phone using the Bluetooth module. <br>
GPIO_Input is used to get a value from the metal sensor to check whether a metal is detected or not (1 - metal detected, 0 - no metal). <br>
RCC set to Crystal/Ceramic Resonator. <br>
SYS set to Serial Wire. <br>
Picture of the configuration: https://drive.google.com/file/d/1steU1Vv7ZO_chwA7Wr9h4wtD2ooD69ww/view?usp=sharing


## Technical challenges
### GPS Module
We initially planned on using the Ublox NEO-6m GPS Module, however, after several testings and trials, we found out that the GPS module that we bought was defective so we had to get another GPS module from the lab. <br>
### Metal sensor power source
Our metal sensor works best when it's connected to a power source that's between 9 V and 12V and we could not find a single power source that gives such voltage (even though there are 9V batteries but we found out after testing that the sensor works best at 12V). Thus, we welded together a 9V battery and two 1.5V batteries in series. <br>
### LOOMO
Finally, we had trouble connecting and controlling the LOOMO via the application so we will try to deploy code on the robot by making it operate in developer mode; thus, automatically traversing the field. 

## Block Diagram:
https://drive.google.com/file/d/1L8RX38MQEqVZyCdHmSMh2jF81ZyUehWg/view?usp=sharing 

## Project Prototype Video:
https://drive.google.com/file/d/1qWX9UHMXGOloJEWX9RHMugyQMy2w_mY2/view?resourcekey

