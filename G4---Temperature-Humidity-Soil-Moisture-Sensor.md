Github Repo/Source code: https://github.com/marlanader/Project2
## Project Idea
This project is IoT oriented coded in C language. Our goal is to measure the temperature and humidity in the corridors of the department as well as the Soil moisture level in the plants and display them on the department’s screens.

## Hardware Components
* STM32L432KC
* ESP-WROOM-32
* DS18B20 Sunfounder Temperature Sensor
* DHT11 Sunfounder Humiture Sensor
* Soil Moisture Sensor AB054
* Jumper Wires
* 10K Resistors
* Power Supply (USB to Laptop)
* Breadboard 

## Software Used
* Keil uVision: This is where the main code runs on the microcontroller
* Stm32CubeMX: Used for the microcontroller configurations
* TeraTerm: Used for debugging purposes to make sure the data sent from the microcontroller is correct
* Arduino IDE: Used to connect the ESP32 with the Webserver where data coming from the microcontroller is displayed

## Limitations
* Shortage of Raspberry Pi to display the data on Screen, as a result we were not able to display the data on the screen instead we displayed them on Webserver 
* We didn't have any soil/plant to test its moisture level, instead we used a cup of water that should give max Moisture level (100%)
* The Soil Moisture Sensor is inaccurate, it gives inaccurate and inconsistent results for the soil moisture level
* Shortage of jumper wires Temperature and Humidity Data integrated together while Soil moisture is displayed separately
