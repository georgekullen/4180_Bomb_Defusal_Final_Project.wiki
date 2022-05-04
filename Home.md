# Bomb Defusal Game
**Team Members:** George Kullen and Raymond Murphy

**Presentation Slides:** [here](https://github.com/georgekullen/4180_Bomb_Defusal_Final_Project/files/8617710/Bomb_defusal_Game.pptx)


**Demo Video:** [here](https://www.youtube.com/watch?v=Ndo4XNIw9FM)

# Table of Contents
* Project Concept
* Parts and Pinouts
* Code and Imported Mbed Libraries
* Closing

# Project Concept

![Picture1](https://user-images.githubusercontent.com/77942719/166619207-7ed4eb11-5691-43fc-9269-d01d5cdcd724.jpg)
# Parts and Pinouts
* [MBED LPC 1768](https://www.sparkfun.com/products/9564) 
* [LCD Display: uLCD-144G2](https://www.sparkfun.com/products/11377)
* [3 Pushbuttons](https://www.sparkfun.com/products/97)
* [Speaker](https://www.sparkfun.com/products/11089)
* [Resistors: 330ohm](https://www.sparkfun.com/products/14490)
* [Jumper Wires(M/M and M/F)](https://www.sparkfun.com/products/124, https://www.sparkfun.com/products/12794)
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

# Closing