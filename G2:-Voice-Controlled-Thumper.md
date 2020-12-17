# GitHub Link & Authors
[https://github.com/YahiaK98/Embedded_Project2](https://github.com/YahiaK98/Embedded_Project2)

The three members participating in the development of this project are:
* Ahmed Leithy      900160088
* Yahia Khaled      900161331
* Yousef Koura      900160083

# Project Idea and General Flow:
Our idea for the project is to develop a voice controlled thumper that would be able to listen to and recognize the following four simple commands: 
* Go
* Stop
* Right
* Left

to which it would be able to react accordingly. The system would utilize a microphone to receive the input sound samples and convert it to a digital signal (using an ADC) which, after preprocessing, becomes the input of a machine learning model (microspeech) running on the STM Nucleo Board designed to recognize the commands. Based on the command received, the microcontroller sends UART commands to the TReX to move the thumper accordingly (in a similar fashion to lab 4). The following diagrams illustrate this process:

![Flow Diagram](https://drive.google.com/uc?export=view&id=1jRvQCXn6_HD_WzLVS9bavCI5CM7gW_q2)

## Software Used
* µVision IDE - Keil (For the testing of the Sound Detector) 
* STM32 Cube IDE

## Hardware Used
* Microphone ([Sound Detector we used](https://ram-e-shop.com/product/kit-sound-a-d/))
* STM32L432KC
* Dagu Thumper
* Polulu TReX

## Useful Reference Links
* [Microspeech Github Repository](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/lite/micro/examples/micro_speech)
* [Sin Wave Tutorial with Explanation](https://www.digikey.co.uk/en/maker/projects/tinyml-getting-started-with-tensorflow-lite-for-microcontrollers/c0cdd850f5004b098d263400aa294023)
* [Wiki For The Sound Detector Used](https://www.waveshare.com/wiki/Sound_Sensor)

# Development Process

## The Thumper
Programming the Thumper was the most straightforward part of the development process as we were able to use the code that we had written for experiment of the lab. After recreating the connections we had made for the experiment, we proceeded to simply modularize the code such that we would have one function for each of the commands (E.g. A function that turns left). We had previously performed the calculations for such commands in the lab, but we needed to empirically fine-tune them so that they would work well on our specific thumper. 

## Using the Microphone
We needed to test a microphone's ability to produce digital samples in order to be able to integrate them into the rest of the system. These digital signals would later be used to produce spectrograms, which is the input to our microspeech model. To that end, we tested three different microphone modules, and ended up using the last one as it was the one that worked most intuitively and had the best documentation. We tested the microphones by simply connecting them to an STM Nucleo Board (through the on board ADC if necessary), and then displayed the value of the signal on Tera Term by sending it through UART. This meant that a low sampling rate would be needed in order to see the output, and using polling was simply sufficient for this phase of testing (about 1KHz). This is, of course, not nearly enough of a sampling rate to recreate the sound signal as a minimum 8K sampling rate is usually used, and the micro speech sample program itself uses a 16KHz sampling rate; but it was sufficient for testing to see whether the microphones are working as expected. Perhaps it would have been more intuitive, as suggested by Dr. Shalan, to form a kind of wave signal out of the samples for examination; either by using the tools provided by the µVision IDE, or by saving the values to an excel document and then producing a graph out of them.

As previously mentioned, the Sound detector (last microphone) was the one that was most appropriate given the documentation and time constraints, but we will be detailing each of the attempts as well as the issues we faced when attempting to use each of the modules.

### Electret Microphone
The first type of microphone we attempted to use is the electret microphone, which can be easily obtained from any electronics store for a cheap price. For reference, this is what the microphone looks like:

![Electret](https://drive.google.com/uc?export=view&id=1szmyCGpkkFkIWglIzynChra51gl8lMBU)

When trying to use this microphone, we faced several problems which are outlined below. 

1. Capacitor and resistor values: since this is a simple microphone that you can interface with directly using its two pins, we had to use the appropriate resistor and capacitor values to procure the proper functioning circuit. Deciding on these values was an annoyance, as we referred to several sources and experimented with different values. Those sources included circuits found on the internet, and consulting the salesman from the electronics shop we bought the microphone from. None of the combinations seemed to provide reasonable results.

2. The need for an amplifier: after connecting the circuit and outputting the values produced on TeraTerm through UART, we noticed that the value barely changes when we speak into the microphone. This was probably due to the fact that we needed some signal conditioning to amplify the output. 

As it can be seen, using this microphone adds large overheads which could easily be avoided. Utilizing an audio sensing board instead already handles all the aforementioned points, as well as sometimes providing extra functionality such as an on-board ADC. Therefore, we do not recommend using this microphone if any similar project is attempted in the future.

### Digilent Microphone
Our second attempt involved using the microphone provided by the CSCE workshop at AUC: the Digilent Pmod MIC. For reference, the exact version of the microphone that we used is shown below.

![Digilent](https://drive.google.com/uc?export=view&id=1adPNpxQLmxmq_v0dngsXKsSLihDXeSVP)

This board provided a lot of helpful features unlike the previous mic, as it had an on-board adc and a dynamic range compressor. However, after interfacing it with the microcontroller via the SPI protocol and observing the output, we noticed it was very noisy. There also seemed to be a constant DC value present in the signal that was not getting shunted. On top of that, upon inspecting the microphone's datasheet online to try to understand it better, we were met with an extremely brief datasheet that did not provide any useful information. This made it hard as we did not have something to refer back to, and as such, we had no leads to follow. Therefore, we started browsing the internet in hopes of finding a better documented, and better performing microphone. 

Note about problem*

### Sound Detector
Our final attempt and the microphone we ended up going with is ([this one.](https://ram-e-shop.com/product/kit-sound-a-d/)) Although this one was a lot more expensive compared to the electret mics, and there was no on-board ADC, we found this one to be performing a lot better and easier to use. It has an analog output as well as a digital one, which indicates if there is sound present or not. After connecting it with the microcontroller's ADC, we were able to observe the output. The output on TeraTerm was fluctuating around the 1.6V mark, which makes sense since we had it connected to the 3.3V. When speaking into the mic, the values would oscillate in a sine wave. *continue

A recommendation if this were to be reproduced, would be to use the differential mode on the ADC instead of the single-ended mode. This is because it would have been a lot more stable when compared to the single-ended input, since the noise caught up by the mic would cancel out and thus be removed.

### Final Setup: 16 KHz sampling rate when prompted by Noise
 
## Developing the Machine Learning Model

## Integrating The Components Together