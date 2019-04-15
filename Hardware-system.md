# Sensor system

## Sensors
The sensors used for the train-A-wear wearable system are [LSM9DS1](https://www.st.com/resource/en/datasheet/DM00103319.pdf) which have 9 degrees of freedom: 3-axis accelerometer, 3-axis gyroscope and 3-axis magnetometer. This provides with the 

## PCB
The PCB has been designed for a standard double-sided fabrication. Sufficient spacing between components has been allowed for the ease of soldering components by hand. In addition, there are two possible setups for our sensors. Version 1.07A uses ESP-WROOM-02 for processing. Version 1.07B uses ESP-12 instead. You can decide which one to use depending on your available resources.

Jumper 2 allows for connecting a small LiPo cell battery. Switch 2 allows for switching between microUSB and battery power. In addition, the board features a standard LiPo charging circuits which enables battery charging whenever the sensor is not in use.

Each PCB features two LEDs. A green one, which indicates that the board is powered, and a red one, which lights up whenever the battery is being charged.

## Casing
The sensor system has individually 3D printed cases with the train-A-wear and RaspberyPi logos. Each sensor box encapsulate the battery and sensor board. It comes with a velcro strap which can be adjusted. 

![](https://github.com/InaSusnoschi/train-A-wear/blob/master/Images/CAD_video.gif)