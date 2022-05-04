# Bomb Defusal Game
**Team Members:** George Kullen and Raymond Murphy

**Presentation Slides:** [here](https://github.com/georgekullen/4180_Bomb_Defusal_Final_Project/files/8617710/Bomb_defusal_Game.pptx)


**Demo Video:** [here](https://www.youtube.com/watch?v=Ndo4XNIw9FM)

# Table of Contents
* [Project Concept](https://github.com/georgekullen/4180_Bomb_Defusal_Final_Project/wiki#Project-Concept)
* [Parts and Pinouts](https://github.com/georgekullen/4180_Bomb_Defusal_Final_Project/wiki#Parts-and-Pinouts)
* [Code and Imported Mbed Libraries](https://github.com/georgekullen/4180_Bomb_Defusal_Final_Project/wiki#Code-and-Imported-Mbed-Libraries)
* [Closing and Future Plans](https://github.com/georgekullen/4180_Bomb_Defusal_Final_Project/wiki#Closing-and-Future-Plans)

# Project Concept
Our 4180 final project (Spring 2022) was a Bomb Defusal simulation game.  The game featured 5 different minigames that utilized pushbuttons, an RPG, an accelerometer, LED array, LCD screen, and jumper wires.  Each mini-game is detailed below.  The game is won by completing 6 different games and lost by failing 2 games.  The game resets on a loss.  Each time the game is loaded the order of the minigames is randomized.  The game selection is pseudorandom and will not allow the player to play any of the two previous minigames as their next game.  This means that the player will play 3 of the 5 different games at worst in a flawless (no failures) and on average will experience 4 of the 5 different games in an average successful run.  Another unique feature of the game is an increasing difficulty as the game goes on.  When 2 games are completed the difficulty increases, and when 4 games are completed the difficulty increases again.  Each game changes with different levels of difficulty, except for trivia.  The game also features audio feedback when minigames begin, are won or lost, and when the game begins and ends.

Games:
* LED timing game: Press the pushbutton when the center LED is glowing (the LEDs cycle left to right)  Difficulty Increase: Faster movement of LEDs.
* Trivia: Use true/false pushbuttons to answer a series of questions related to embedded in a given time limit.  
* Ball game: Using the accelerometer, tilt the board to move the displayed ball into the center of the target circle in a given time limit.  Difficulty Increase: Less time to complete.
* Wire Game: Connect the required colored wires in a given time limit.  Difficulty Increase: Less time to complete.
* Circle Game: Use the RPG to change the size of the red circle until it matches the target circle in a given time limit.  Difficulty Increase: Less time to complete.

![Picture1](https://user-images.githubusercontent.com/77942719/166619207-7ed4eb11-5691-43fc-9269-d01d5cdcd724.jpg)
# Parts and Pinouts
* [MBED LPC 1768](https://www.sparkfun.com/products/9564) 
* [LCD Display: uLCD-144G2](https://www.sparkfun.com/products/11377)
* [3 Pushbuttons](https://www.sparkfun.com/products/97)
* [Speaker](https://www.sparkfun.com/products/11089)
* [Resistors: 330ohm](https://www.sparkfun.com/products/14490)
* [Jumper Wires M/M](https://www.sparkfun.com/products/124)
* [Rotary Pulse Generator](https://www.sparkfun.com/products/9117)
* [LSM9DS1 Accelerometer](https://www.sparkfun.com/products/13944)
* [Class D Amplifier](https://www.sparkfun.com/products/11044)

Here is an image of the fully wired device:
![IMG_5132](https://user-images.githubusercontent.com/77942719/166619218-7dc06cde-fcdd-46d8-a2d3-80c09f8ab2e8.jpg)

uLCD-144G2
* p28 - TX
* p27 - RX
* p29 - reset

Speaker/Class-D Amp
* p21 (PWM)

Pushbuttons
* p16 (Digital In) _LED Game/Menu_
* p17 (Digital In) _Trivia True_
* p18 (Digital In) _Trivia False_

Wire Game
* p14 (Digital Out) _Red Wire_
* p15 (Digital Out) _Green Wire_
* p12 (Digital In) _Orange Wire_
* p13 (Digital In) _Yellow Wire_

LEDs display
* p6 (Digital Out) _LED1_
* p7 (Digital Out) _LED2_
* p8 (Digital Out) _LED3_
* p20 (Digital Out) _LED4_
* p25 (Digital Out) _LED5_
* p26 (Digital Out) _LED6_
* p30 (Digital Out) _LED7_

RGB RPG
* p24 - Encoder Bit A
* p23 - Encoder Bit B
* p22 - Pushbutton SW

LSM9DS1 IMU (accelerometer)
* p9 SDA
* p10 SCL

# Code and Imported Mbed Libraries
Imported Libraries:
# [4DGL-uLCD-SE.lib](https://os.mbed.com/users/4180_1/code/4DGL-uLCD-SE/)
# [LSM9DS1_Library.lib](https://os.mbed.com/users/4180_1/code/LSM9DS1_Library/)
# [RPG.lib](https://os.mbed.com/users/canderson199/code/RPG/)
# [Speaker.h](https://os.mbed.com/users/4180_1/code/speaker_demo_PWM//file/68eee0fb2026/Speaker.h/)

Main.cpp is too large to leave here.  Here are some valuable snippets:

Imports and Initalizations:

Pushbutton Interrupts:

Game Selection Randomization:

LED Game:

Ball Game:

RPG Circle Game:

Win and Loss:

# Closing and Future Plans
The main issue with the game is the size of LCD screen which makes it difficult to read the directions and play a couple of the games.  We would like to use a Raspberry Pi in lieu of the MBed so that directions can be displayed on an attached monitor.  Another option that would solve this would be to use the usb serial to print directions to the PC monitor.  We would also like to add more minigames and increase the complexity of the current minigames to give the game more replay value.