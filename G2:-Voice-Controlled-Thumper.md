# GitHub Link & Authors
[https://github.com/YahiaK98/Embedded_Project2](https://github.com/YahiaK98/Embedded_Project2)

The three members participating in the development of this project are:
* Ahmed Leithy      900160088
* Yahia Khaled      900161331
* Yousef Koura      900160083

# Project Idea and General Flow:
Our idea for the project is to develop a voice controlled thumper that would be able to list to and recognize the following four simple commands: 
* Go
* Stop
* Right
* Left

to which it would be able to react accordingly. The system would utilize a microphone to receive the input sound samples and convert it to a digital signal (using an ADC) which, after preprocessing, becomes the input of a machine learning model (microspeech) running on the STM Nucleo Board designed to recognize the commands. Based on the command received, the microcontroller ends UART commands to the TReX to move the thumper accordingly (in a similar to lab 4). The following diagrams illustrate this process:

![Flow Diagram](https://drive.google.com/uc?export=view&id=1jRvQCXn6_HD_WzLVS9bavCI5CM7gW_q2)

## Software Used
* µVision IDE - Keil (For the testing the Sound Detector) 
* STM32 Cube IDE

## Hardware Used
* Microphone ([Sound Detector we used](https://ram-e-shop.com/product/kit-sound-a-d/))
* STM32L432KC
* Dagu Thumper
* Pololu TReX

## Useful Reference Links
* [Microspeech Github Repository](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/lite/micro/examples/micro_speech)
* [Sin Wave Tutorial with Explaination](https://www.digikey.co.uk/en/maker/projects/tinyml-getting-started-with-tensorflow-lite-for-microcontrollers/c0cdd850f5004b098d263400aa294023)
* [Wiki For The Sound Detector Used](https://www.waveshare.com/wiki/Sound_Sensor)

# Development Process

## The Thumper
Programming the Thumper was the most straightforward part of the development process as we were able to use the code that we had written for experiment of the lab. After recreating the connections we had made for the experiment, we proceeded to simply modularize the code such that we would have one function for each of the commands (E.g. A function that turns left). We had previously performed the calculations for such commands in the lab, but we needed to empirically fine-tune them so that they would work well on our specific thumper. 

## Using the Microphone

## Developing the Machine Learning Model