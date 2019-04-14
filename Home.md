# train-A-wear wiki page
<p align="center"> <img src="https://github.com/InaSusnoschi/train-A-wear/blob/master/trainAwear_logo.png" width="290">

**Train-A-Wear** is a wearable sensor system which connects to Android smartphones through its own application to offer instant feedback for workouts. 

## Effects on health and workouts
A study from 2016 shows that conventional wearable systems that offer information on physical activity do not result in more weight loss or influence the amount that people exercise [1]. However, people tend to give more importance to exercise when a personal trainer is involved, giving customised advice on performing workouts and following their progress.
Understanding the effects of training before beginning a workout program helps plan a routine in advance, based on the desired results.
### Workout routine 
Train-a-wear basic consists of two main exercise forms: squats and push ups. These can be modified according to instructions provided by the app to target different muscle groups or advance the workouts for better results. The exercises do not require equipment, but users can opt for addition of dumbbells, kettlebells and barbells. 

### Muscles and Posture

Working the big muscle groups in the body involves high energy expenditure and has many beneficial effects on your body - from breathing, posture and cardio resistance, all the way to a fit body. The movement patterns specific to different exercises include more than one body part, which is why practising them is important to avoid soft tissue injury. Correct mechanics are paramount in getting the most out of your workout and avoiding injuries, with coaches emphasising these elements in strength and conditioning training.

**Squats** 

"Injuries: Common technique errors include squatting with a too wide or narrow stance, weight shifted forward instead of back and bringing hips too low below knee level. These errors can lead to knee injuries. Back injuries may occur when deviating from a natural back arch. Improper bar placement may result in neck or upper back injuries. Excessive squat workouts will strain muscles, tendons and ligaments supporting the knee area. Problems include overstretched ligaments, commonly known as sprains, and overstretched muscles and tendons, commonly known as strains" [2] 

## Product

### Sensor system

#### Sensors
The sensors used for the train-A-wear wearable system are LSM9DS1 which have 9 degrees of freedom: 3-axis accelerometer, 3-axis gyroscope and 3-axis magnetometer. 
#### PCB
#### Casing
The sensor system has individually 3D printed cases with the train-A-wear and RaspberyPi logos. Each sensor box encapsulate the battery and sensor board. It comes with a velcro strap which can be adjusted. 
<p align="center"> <img src="https://github.com/InaSusnoschi/train-A-wear/blob/master/arm3_1.png" alt="train-A-wear setup sketch" /> </p>


### Accuracy


## Feedback application
Download the Android smartphone application to complement a basic workout routine with a set of customised advice to obtain the best results and avoid injuries.
<p align="left"> <img src="https://github.com/InaSusnoschi/train-A-wear/blob/master/trainAwear_sketch.jpg" height=300px  alt="train-A-wear setup sketch" /> </p>

## Technical details
### Raspberry Pi functionalities
A server on RPI obtains the data from the IMU and processes it in real time. 
The data is transmitted using [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) (User Datagram Protocol) protocol. The hardware (sensors) is surveyed once per second (F = 100Hz).


### Finite State Machine

### Useful links
[Setting up RPI hotspot]( https://thepi.io/how-to-use-your-raspberry-pi-as-a-wireless-access-point/)
### References
[1] Jakicic, JM; Davis, KK; Rogers, RJ; King, WC; Marcus, MD; Helsel, D; Rickman, AD; Wahed, AS; Belle, SH (September 20, 2016). "Effect of Wearable Technology Combined With a Lifestyle Intervention on Long-term Weight Loss: The IDEA Randomized Clinical Trial". JAMA. 316 (11): 1161–1171. doi:10.1001/jama.2016.12858. ISSN 0098-7484. PMID 27654602. Among young adults with a BMI between 25 and less than 40, the addition of a wearable technology device to a standard behavioral intervention resulted in less weight loss over 24 months. Devices that monitor and provide feedback on physical activity may not offer an advantage over standard behavioral weight loss approaches.

[2][Side effects of Squats, Live Strong](https://www.livestrong.com/article/110115-side-effects-doing-squats/)