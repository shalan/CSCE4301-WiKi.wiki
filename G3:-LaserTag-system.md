# System Architecture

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
[![Game Master Architecture](https://drive.google.com/file/d/1AfXZU4J1IxevT9KRkcFxQTsOShM5Jeix/view?usp=sharing)]
## Bluetooth Communication
## Scoreboard

# Game Logic
The game logic follows a usual lasertag game. The game starts with two teams, each having up to X players with 100% health and 20 ammo. Whenever a player presses the trigger an IR Frame is blasted and the ammunition is reduced. The IR Frame carries the player identifier and the amount of damage it deals upon hitting another player (default damage = 25%). A player in the way of that IR blast would receive it and identify the shooter and the damage, reducing the health indicator and announcing the hit to the game master. This announcement is communicated through a Bluetooth frame that has the shot player's identifier, the shooter identifier, the damage dealt and whether this bullet was the finishing blow (ie: killed this player). The game master receives these updates, updates the Kill-Death-Ratio and game statistics and then updates the game display.

Upon death, one can go to their base camp and "revive" themselves by pushing the revive button on the base box. This box also has a "replenish ammo" button that refills the ammunition of the player. The game ends when these boxes are disabled and all the players in the game have 0% health or all 0 ammo.
# Demo and Conclusions
# References

[X-Cube IRRemote Example](https://www.st.com/en/embedded-software/x-cube-irremote.html)

[Original Arduino IRremote library](https://github.com/Arduino-IRremote/Arduino-IRremote)

[IR receive and transmit STM32F103 Example based on IRremote](https://github.com/stDstm/Example_STM32F103/tree/master/IR_rec_trans)