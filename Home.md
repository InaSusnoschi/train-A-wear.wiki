# train-A-wear wiki page
<p align="center"> <img src="https://github.com/InaSusnoschi/train-A-wear/blob/master/Images/trainAwear_logo.png" width="290">

**Train-A-Wear** is a wearable sensor system which connects to Android smartphones through its own application to offer instant feedback for predefined workouts. 


### Workout routine 
Train-a-wear basic consists of two main exercise forms: squats and push ups. These can be modified according to instructions provided by the app to target different muscle groups or advance the workouts for better results. The exercises do not require equipment, but users can opt for addition of dumbbells, kettlebells and barbells. 



**Squats** 

"Injuries: Common technique errors include squatting with a too wide or narrow stance, weight shifted forward instead of back and bringing hips too low below knee level. These errors can lead to knee injuries. Back injuries may occur when deviating from a natural back arch. Improper bar placement may result in neck or upper back injuries. Excessive squat workouts will strain muscles, tendons and ligaments supporting the knee area. Problems include overstretched ligaments, commonly known as sprains, and overstretched muscles and tendons, commonly known as strains" [2] 

<p align="center"> <img src="https://github.com/InaSusnoschi/train-A-wear/blob/master/arm3_1.png" alt="train-A-wear setup sketch" /> </p>


### Accuracy


## Feedback application
Download the Android smartphone application to complement a basic workout routine with a set of customised advice to obtain the best results and avoid injuries.
<p align="left"> <img src="https://github.com/InaSusnoschi/train-A-wear/blob/master/trainAwear_sketch.jpg" height=300px  alt="train-A-wear setup sketch" /> </p>

### Functions
The app communicates in real time with the sensors to display information about workouts.


## Technical details
### Raspberry Pi functionalities
A server on RPI obtains the data from the IMU and processes it in real time. 
The data is transmitted using [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) (User Datagram Protocol) protocol. The sensors are surveyed 100 times per second (F = 100Hz).


### Finite State Machine

### Useful links
[Setting up RPI hotspot]( https://thepi.io/how-to-use-your-raspberry-pi-as-a-wireless-access-point/)


[2][Side effects of Squats, Live Strong](https://www.livestrong.com/article/110115-side-effects-doing-squats/)