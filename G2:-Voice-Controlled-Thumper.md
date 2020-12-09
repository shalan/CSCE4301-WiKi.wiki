# GitHub Link
[https://github.com/YahiaK98/Embedded_Project2](https://github.com/YahiaK98/Embedded_Project2)

# Project Idea and General Flow:
Our idea for the project is to develop a voice controlled thumper that would be able to list to and recognize the following four simple commands: 
* Go
* Stop
* Right
* Left

to which it would be able to react accordingly. The system would utilize a microphone to receive the input sound samples and convert it to a digital signal (using an ADC) which, after preprocessing, becomes the input of a machine learning model running on the STM Nucleo Board designed to recognize the commands. Based on the command received, the microcontroller ends UART commands to move the thumper accordingly (in a similar to lab 4). The following diagrams illustrate this process:
