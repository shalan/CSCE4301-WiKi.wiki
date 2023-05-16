# Smart Dustbin Management System

## Submitted By

| Name |  Github |
| :---: | :---: |
| Ahmed Fetyan  | [Ahmed Fetyan](https://github.com/MidoMigo1)
| Haggar Mito  | [Haggar Mito]()
| Mohammed Ebrahim  | [Mohammed Ebrahim]()
| Mayada Shoman  | [Mayada Shoman]()



## The proposal 
Our proposed project is a smart dustbin management system that aims to improve waste management and promote a cleaner environment. The system will use ultrasonic sensors placed in the dustbin to detect the level of waste. The data is then sent to a module that alerts those in charge that it's time for disposal through an SMS message and in addition, A LED light will be used to reflect that the dustbin has reached its peak level and the trash needs to be emptied. The project can be further improved later on for bigger waste containers using more or better sensors.

## How the system works: 
The system is designed to operate with any dustbin equipped with a mechanical opener and utilizes a sensor to determine the distance between the sensor and the depth of the bin, enabling the system to determine the bin's empty depth. If the distance is 0.2% or less for two consecutive readings, the system will change the flag to 1 and send an alert to the user notifying them that the bin is full and requires emptying. When the distance is greater that 0.2 if the bin’s height it turns the flag to 0, so the LED turns off. 

## Next Milestone
* Send a message to the user once the trash is emptied. 
* Connect the sensor to a power source. 
* Connect an external LED. 
* Connect the GSM model. 



## The initial design
   ![diagram1](https://i.pinimg.com/564x/4e/67/4f/4e674ff97c1e38e1898657dce12691d4.jpg)

## Identified Components
| Component | Image | Link |
| :---: | :---: | :---: |
|Nucleo STM32 board for the MCU| ![STM32](https://uge-one.com/image/cache/catalog/catalog/nucleo-f401re-stm32-nucleo-64-development-board-with-stm32f401re-mcu-1100x1100w.webp) | [click here](https://store.fut-electronics.com/products/nucleo-l432kc-stm32-arm-cortex-processing-board?_pos=3&_sid=48ed8e505&_ss=r)|
|ultrasonic sensors| ![ultrasonic sensors](https://www.ampere-electronics.com/wp-content/uploads/2021/02/HC-SR04-Ultrasonic-Sensor-Module.jpg.webp)| [click here](https://www.ampere-electronics.com/product/hc-sr04-ultrasonic-sensor-module-3/)|
|LEDs| ![LEDs](https://cdn.shopify.com/s/files/1/0672/9409/products/LED-Green-5mm.jpg?v=1625532218) | [click here](https://store.fut-electronics.com/products/green-round-led-diode-5-mm?_pos=6&_sid=a07cdfe6a&_ss=r)|
|GSM A6 Module| ![GSM](https://img.joomcdn.net/b8b891cd9bf05ad29f3bed25bb0a312b1f5d9df2_original.jpeg) | [click here](https://www.joom.com/en/products/6023b6aaf2760d010681017d?variant_id=6023b6aaf2760d000681017f)|
Send a message to the user once the trash is emptied. 
Connect the sensor to a power source. 
Connect an external LED. 
Connect the GSM model. 

## link for the code and demo on drive
https://drive.google.com/drive/u/1/folders/1UjGRkwK7j5Lc7K5G9Njl28aMKsLREUUy

# Second Milestone
This milestone only implements the internal LED and terratirm simulation for the gsm module           
Link to repo: https://github.com/MidoMigo1/Smart-Dustbin-System

## The initial design
   ![diagram1](https://i.pinimg.com/564x/4e/67/4f/4e674ff97c1e38e1898657dce12691d4.jpg)

## Identified Components
| Component | Image | Link |
| :---: | :---: | :---: |
|Nucleo STM32 board for the MCU| ![STM32](https://uge-one.com/image/cache/catalog/catalog/nucleo-f401re-stm32-nucleo-64-development-board-with-stm32f401re-mcu-1100x1100w.webp) | [click here](https://store.fut-electronics.com/products/nucleo-l432kc-stm32-arm-cortex-processing-board?_pos=3&_sid=48ed8e505&_ss=r)|
|ultrasonic sensors| ![ultrasonic sensors](https://www.ampere-electronics.com/wp-content/uploads/2021/02/HC-SR04-Ultrasonic-Sensor-Module.jpg.webp)| [click here](https://www.ampere-electronics.com/product/hc-sr04-ultrasonic-sensor-module-3/)|
|LEDs| ![LEDs](https://cdn.shopify.com/s/files/1/0672/9409/products/LED-Green-5mm.jpg?v=1625532218) | [click here](https://store.fut-electronics.com/products/green-round-led-diode-5-mm?_pos=6&_sid=a07cdfe6a&_ss=r)|
|GSM A6 Module| ![GSM](https://img.joomcdn.net/b8b891cd9bf05ad29f3bed25bb0a312b1f5d9df2_original.jpeg) | [click here](https://www.joom.com/en/products/6023b6aaf2760d010681017d?variant_id=6023b6aaf2760d000681017f)|````