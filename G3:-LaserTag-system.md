# System Architecture

[![Game Architecture](https://drive.google.com/uc?export=view&id=1gGM_7xwsfAiEgWoqAxl_PPPjYYukljuX)]

# Player System
## Architecture
## Infrared Communication
### Failed Attempts
#### X-Cube-IRRemote Example
#### IR forwarder module
#### Independent Implementations
### STMStudio
STM Studio is a non-intrusive tool 
[![STM Studio Video](https://drive.google.com/uc?export=view&id=17kuWmw0WJmhBd2l13ZBmz_8FjHaWeMc2)](https://drive.google.com/file/d/11mFFB7U65oA-eivFRCFpv7TWSkVBmTVn/view?usp=sharing)
### IR Remote  (The Arduino Library)
## LCD Display
### I2C
### ASCII Art
## Bluetooth Communication

# Game Master
## Architecture

The game Master is composed of the following:

1. Bluetooth module HC-05 (ZS-040) to receive the data from the players to keep track of the Kills, Deaths and Damage. 

2. An STM32 microcontroller (L432KC) that receives the readings from the HC-05 and does the score-keeping the logic.

3. USB-to-TTL to serially receive the scores from the controller and show it on Tera Term’s terminal.

[![Game Master Architecture](https://drive.google.com/uc?export=view&id=1AfXZU4J1IxevT9KRkcFxQTsOShM5Jeix)]

## Bluetooth Communication
The communication used in this game system is done through Bluetooth. This is the exact module we are using:
[![Bluetooth Module HC-05](https://drive.google.com/uc?export=view&id=1ZqgVVOPLCNaES3LASJqmL2eCEVp7TsVz)]

Every player has an HC-05 configured as a slave by setting its role to 0, and it automatically connects to its corresponding Master HC-05 at the Master side. To configure the Bluetooth modules to enable such a communication, we did the following:
1. **Connections**: We connect the BT module in an AT command mode to a USB-to-TTL module:

* BT EN – USB-to-TTL 5V
* BT VCC— USB-to-TTL 5V
* BT GND – USB-to-TTL GND
* BT TX – USB-to-TTL TX
* BT RC – USB-to-TTL RX

2. **Slave Configuration**:
We sent through Arduino’s serial monitor the following commands (setting the baudrate to 38400, which is the baudrate the HC-05 operates with in AT mode)

AT [if the module sends “OK” back, then it is correctly communicating]

AT+ROLE=0 [sets the module in slave mode]

AT+ADDR? [returns the address of the slave]

And we save the slave’s address to make the master bind to it later.

3. **Master Configuration**:

AT [if the module sends “OK” back, then it is correctly communicating]

AT+ROLE=1 [sets the module in master mode]

AT+BIND= 98d3,71,fd7d72 [assuming the slave’s address is 98d3:71:fd7d72]

4. Now if we power both master and salve modules, they will take seconds to pair with each other automatically. Once this happens, their LEDs will blink every 2 seconds.

5. Whatever we serially write to the slave will be transmitted wirelessly to the master and the master will automartically output what it received serially as well. 

## Scoreboard
To keep track of the Deaths, Kills, Damage and KDR of every player in the game, whenever any players gets shot from another player, their BT modules transmits to the master’s BT module the following 6-byte packet:

[![Bluetooth Module HC-05](https://drive.google.com/uc?export=view&id=1TfiU5WbsC_C1jnJx48Eudii8vbPEQT-H)]

Every field of it is a single byte. The master then updates the scores based on that value and prints the scores serially through UART2 to USB-to-TTL and then to Tera Term terminal. 

# Game Logic

The game logic follows a usual lasertag game. The game starts with two teams, each having up to X players with 100% health and 20 ammo. Whenever a player presses the trigger an IR Frame is blasted and the ammunition is reduced. The IR Frame carries the player identifier and the amount of damage it deals upon hitting another player (default damage = 25%). A player in the way of that IR blast would receive it and identify the shooter and the damage, reducing the health indicator and announcing the hit to the game master. This announcement is communicated through a Bluetooth frame that has the shot player's identifier, the shooter identifier, the damage dealt and whether this bullet was the finishing blow (ie: killed this player). The game master receives these updates, updates the Kill-Death-Ratio and game statistics and then updates the game display.

Upon death, one can go to their base camp and "revive" themselves by pushing the revive button on the base box. This box also has a "replenish ammo" button that refills the ammunition of the player. The game ends when these boxes are disabled and all the players in the game have 0% health or all 0 ammo.
# Demo and Conclusions
# References

[X-Cube IRRemote Example](https://www.st.com/en/embedded-software/x-cube-irremote.html)

[Original Arduino IRremote library](https://github.com/Arduino-IRremote/Arduino-IRremote)

[IR receive and transmit STM32F103 Example based on IRremote](https://github.com/stDstm/Example_STM32F103/tree/master/IR_rec_trans)