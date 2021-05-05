### Project 2 proposal

## Authors: 
- Marwan Abbas
- Omar Abu Gabal

## Repo link:
https://github.com/marwaneltoukhy/embed_proj2/tree/main
## Problem Description: 

Our project proposal is using STM32 Nucleo board and esp32. we are building an application using those 2 microcontrollers to automate the process of collecting the finger print for indoor localization. Indoor localization interest have been on the rise lately and researchers are trying to create an app like GPS that can be used anywhere in any kind of building to estimate the user location to help him/her navigate inside a huge building or to help in the discovery of close by services. but the overhead of collecting the fingerprint manually reduce the efficiency of the system because researcher don't collect a lot of data and by that they are not certain if their technique can be generalized or not. so we are planning on building an application which will automate this process for the researchers so that they can concentrate more on the techniques they are developing rather than the collection of data.

until now The application  have only 1 starting point, and the map is being hardcoded in the micro-controller 

## Architecture:

![](https://github.com/marwaneltoukhy/embed_proj2/blob/main/proto_desing_1.PNG)



## Challenges:

- To control the dagu to stop at certain points to collect the finger prints
- Creating a feedback loob between the esp32 and stm32 to stop and start the movement of the car when we are not collecting the fingerprint.

We believe that this project would be beneficial for not only university students trying to navigate through their massive campus, like in the AUC. But we also this this project could be used in shopping malls, to navigate people to their desired location, for example the user can go to Loomo and say “Take me to Zara” and Loomo will navigate the user to Zara. Also, it is scalable, developers can build on this application to get Loomo more intelligent, for example enhance the obstacle detection, or detect where the elevators are. We are going to make the paths and directions static, so you have a limited amount of end points, but a developer willing to extend on our application might make Loomo’s end points dynamic and the user can change them easily. 


## Presentation Link
https://docs.google.com/presentation/d/1u3IaCTZgwSQuIqUljbGZ0EYZxk7S4TBtium53y9VgLg/edit?usp=sharing
