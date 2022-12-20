#RFID-Based Class Attendance Logging
## Group Members
1. Adham Meligy - 900181762
2. Ahmad Shaaban - 900171600
3. Amr Abdalla - 900172775
4. Mohamed Mansour - 900172822

##Motivation
Traditional methods of attendance logging (roll call, pen and paper, etc) are cumbersome. They take away time from lecturing, can be easily tampered with. In addition, traditional logging methods require additional bookkeeping to be compiled into meaningful data which reflects trends such as student attendance/absence ratios. In this project, we suggest and prototype a solution which utilizes cheaply and readily available NFC Student ID cards to automate the process of attendance logging.
##Solution
Using cheap and widely available components, we create a logging system which:
*automatically logs students
*is capable of sending notifications students regarding where they stand in terms of absences
*saves time on the cumbersome pen-and-paper logging process

##Software
![software tools used](https://user-images.githubusercontent.com/31044841/208577703-c33f1c8a-0d87-4d8b-84b8-126a758e1836.jpg)
*Arduino IDE
*Svelte (using TypeScript and JavaScript)

##Hardware
###1. ESP32 MCU
![ESP32-Development-Board](https://user-images.githubusercontent.com/31044841/208579117-1ac8206f-05c0-4ceb-a322-57f230baf20e.jpg)
###2. RC522 RFID Reader
![RC522 RFID Reader](https://user-images.githubusercontent.com/31044841/208579474-8c36ec8e-1081-4034-a4b4-1ad955450482.jpg)

x
# RFID-Based Class Attendance Logging
[GitHub Repo](https://github.com/nyuriumuri/RFIDAttendanceLogger)
## Group Members
1. Adham Meligy - 900181762
2. Ahmad Shaaban - 900171600
3. Amr Abdalla - 900172775
4. Mohamed Mansour - 900172822

## Project Description 

Attendance roll calls often take excess lecture time, especially for classes with a large number of students. Our proposal is to automate the roll call process by using RFID Scanners to scan Student IDs as they enter class. The microcontroller hosts a webserver which broadcasts scanned Student IDs to connected clients. 

The project comes in two parts:
1) The hardware circuit responsible for scanning and broadcasting IDs
2) The web client which displays attendance 

## Circuit Design
![Circuit](https://github.com/nyuriumuri/RFIDAttendanceLogger/blob/master/AttendanceLogger.drawio.png?raw=true)

## First Prototype

- [x] Interfaced RC522 with ESP32 Micro Controller
- [x] ESP32 broadcast RFIDs over websocket
- [x] Implemented minimal client to display attendance
- [ ] Add buzzer and LEDs to indicate circuit status
- [ ] Persistent storage for attendance data
- [ ] Battery power source
- [ ] Change ESP32's wifi credentials without re-uploading the program

## Used libraries & references
- [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer.git)
- [Arduino MFRC522 v2](https://github.com/OSSLibraries/Arduino_MFRC522v2.git)

