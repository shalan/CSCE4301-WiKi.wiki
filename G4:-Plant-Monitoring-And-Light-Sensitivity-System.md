# G4: Plant Monitoring and Light Sensitivity System
##  Authors

| Name | Github |
-------|-------------
| Mariam Taha | [MariamMTaha](https://github.com/MariamMTaha) |
| Mostafa Sharkawy | [mshark17](https://github.com/mshark17)|
| Yara Ali |  [YaraYahia17](https://github.com/YaraYahia17) |
| Youssef Abouelenin | [youssefamr56](https://github.com/youssefamr56) |

## Project Proposal
We looked through the previous projects list and felt that we could add new features and improve on the Plant Monitoring system. Plant home owners often do not know how to care for their plants, either overwatering or underwatering them, or placing them in unsuitable light conditions. We aim to create a plant monitoring system to achieve optimal conditions for plants to grow. We hope to expand on previous semesters' work by adding a water sprayer, to solve overwatering and to regulate the plants temperature. This could be implemented on a wider scale to prevent plant death and fire as seen in Europe over the last few years.[^1](https://www.theguardian.com/environment/ng-interactive/2022/jul/26/how-europe-has-been-hit-by-record-fire-damage-and-temperatures) In addition, we will add a Light Sensor to activate an artificial light source for the plants in times of poor lighting, which will prove very beneficial as Sunlight is essential for the plants growth and vitality.[^2](https://royalcitynursery.com/the-importance-of-sun-exposure/)

## Initial Design
![Untitled Workspace (3)](https://github.com/shalan/CSCE4301-WiKi/assets/98087465/9a4ef11c-d943-4d43-81f8-23cc0e68c82a)




## Identified Components

|Component | Link |
----- | ----
STM32 Nucleo-32 Board| [link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html)
Advanced Light Sensor - Digital | [link](https://store.fut-electronics.com/products/advanced-light-sensor-digital)
Soil Moisture Sensor | [link](https://store.fut-electronics.com/products/soil-moisture-sensor)
Waterproof Temperature Sensor (Digital) | [link](https://store.fut-electronics.com/collections/temperature-humidity/products/waterproof-temperature-sensor-digital-1)
Light bulb | [link](https://www.amazon.eg/-/en/4pcs-Philips-Classic-Bulb-Yellow/dp/B09LSHCV3X/ref=asc_df_B09LSHCV3X/?tag=egoshpadde-21&linkCode=df0&hvadid=544932016266&hvpos=&hvnetw=g&hvrand=1049625250042749634&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9112362&hvtargid=pla-1470772828741&psc=1)
Dimmer Digital Switch | [link](https://www.elecbee.com/en-31423-100W-Dimmer-Module-Dimmer-Circuit-Board-Switch-Desk-Lamp-Dimmer-Board?network=g&campaign=18719854073&adgroup=140153146062&creative=630917925115&keyword=&target=pla-296303633664&matchtype=&devicemodel=&placement=&feeditemid=&adpostition=&gclid=CjwKCAjwxr2iBhBJEiwAdXECw9v0dY-JgPTkPA-ewhHG02-Vc0mEhSgQbPIO4NinyE1lX-DoIvGsVhoCV_AQAvD_BwE)
Water Sprayer | [link](https://www.amazon.eg/%D9%85%D8%B6%D8%AE%D8%A9-%D8%B1%D8%B4%D8%A7%D8%B4-%D8%A7%D9%84%D8%AD%D8%AF%D9%8A%D9%82%D8%A9-%D8%A3%D9%85%D8%A8%D9%8A%D8%B1-%D8%A7%D9%84%D8%AF%D9%82%D9%8A%D9%82%D8%A9/dp/B0B3VPX8YV/ref=asc_df_B0B3VPX8YV/?tag=egoshpaddear-21&linkCode=df0&hvadid=544960911262&hvpos=&hvnetw=g&hvrand=6843516680304955848&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9112362&hvtargid=pla-1934509672695&psc=1)
Electric Water Valve | [link](https://www.fruugo.eg/12v-g12-nc-%D8%A7%D9%84%D8%A8%D9%84%D8%A7%D8%B3%D8%AA%D9%8A%D9%83-%D9%85%D8%AF%D8%AE%D9%84-%D8%A7%D9%84%D9%83%D9%87%D8%B1%D8%A8%D8%A7%D9%8A%D9%94%D9%8A%D8%A9-%D8%A7%D9%84%D9%85%D9%84%D9%81-%D8%A7%D9%84%D9%84%D9%88%D9%84%D8%A8%D9%8A-%D8%B5%D9%85%D8%A7%D9%85-%D8%A7%D9%84%D9%85%D9%8A%D8%A7%D9%87-%D9%84%D8%AA%D9%88%D8%B2%D9%8A%D8%B9-%D8%A7%D9%84%D9%85%D9%8A%D8%A7%D9%87/p-76979794-155532960?language=ar&ac=google&gclid=CjwKCAjwxr2iBhBJEiwAdXECw6ytNJk_Q6RycMumHcK2LkefEXC5i2zJldZbzdwxWNDfoocGF2OoFBoCbn4QAvD_BwE)

## Progress
So far, we were able to integrate all 3 sensors and the appear to be functioning correctly for the most part. The exception that we have noticed so far is the light sensor, that only detects if there is light or not.

## First Demo
[First Demo](https://drive.google.com/file/d/1zvWaI1PCF2qrwXPCc2P7tzW1rws4Igpx/view?usp=sharing)

## Repository
[Plant Monitoring And Light Sensitivity System](https://github.com/YaraYahia17/Plant-Monitoring-And-Light-Sensitivity-System)

