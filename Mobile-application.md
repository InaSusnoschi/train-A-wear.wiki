# train-A-wear Android application overview
### Real time feedback on the Android app screen, as well as advice and instructions on exercises
The train-A-wear app works just like a personal trainer, taking information about your posture and displaying whether the form is correct and how to improve defects.

## User interface
The interface enables the user to input their details, start a new exercise, access a _Help_ section and monitor their progress in terms of amount of time working out. The Main Activity display contains four buttons for each of the above mentioned features: Setup, Workout, Progress and Help. Quick links to train-A-wear social media pages are located at the bottom of the screen. All the buttons are large and have descriptive titles, to make the app accessible for a wide range of users.

## Setup
By providing their age, height and weight, the users allow train-A-wear to learn more about its target market in order to develop even more custom workouts. In addition, it serves as a safety precaution, since certain movements are not recommended for the elderly or overweight/obese population.
The Edit text fields contain hints on the units accepted by the app, e.g. height in cm.

## Workouts
The three principal exercises monitored on train-A-wear are squats, bicep curls and plank/push ups. Every exercise page indicates the approximate number of calories expended. Every workout activity contains images showing the correct form, a _START/STOP_ button and a _Wear it & go_ button. The feedback is displayed in real time in a text view below the two buttons. Upon entering a workout activity, the application sends a handshake message to the local network and waits for the Raspberry Pi handshake in order to start receiving processed data. The START button gives RPI the go ahead to begin continuous data streaming, while the STOP ends data streaming.

### Real time feedback
The data received by the app has the form of an integer number between 0 and 10. This is used in a Switch statement to decide on the feedback that will be displayed, with cases including "Let's go!", "Knees caving in: Keep your knees in line with your toes" and "Ready to start". Having preset messages displayed from the switch cases decreases the burden on the smartphone, due to the efficiency of Switch statements. The speed of receiving data is limited by how many frames per second the app supports. To avoid overloading the CPU and confusing the user, data is sent at two second intervals. This was decided after testing what was the maximum feedback display speed that the user could react to, considering that a single squat takes at least three seconds.

### Squats
* _Classic_ 
* _Plié (sumo)_
* _Weight_

Squats work the biggest muscle group of the legs: the quadriceps. The three types are demonstrated using step by step photos in a Carousel view that indicate the correct form, including knee orientation and back bending. This type of exercise was chosen for its efficiency in increasing the heart rate and its versatility, but also due to the fact that beginners often display defects that greatly minimise the benefits of the exercise and overload the knee ligaments and put strain on the back muscles. The lower back has to be maintained straight throughout the exercise, for this reason, the application monitors the lower back roll. Lack of strength in outer thigh muscles lead the knees to cave in, therefore sensors on the knees let the user know when they need to control their leg position.

### Biceps curls
Elbow range of motion and rhythm while performing this simple arm exercise are two things that beginners should watch out for. These are detected by sensors on the wrist and shoulder.

### Planks and Push-ups
The core conditioning exercises rely on the weight being placed forward, while the abs are tensed. However, this is only effective if the back is in neutral position, and beginners tend to lift their hips to release core tension. Thus, sensors on the lower back look for displacement and tell the user when they need to reposition.

## Progress
This section is intended to store one week's worth of data and display the average workout time and 

## Help
### Faulty system
The user is directed to the train-A-wear logging form where they can describe what fault they experience and receive directions from the team.

### Donning and doffing
General instructions on how to fix the sensors to the body and link to the web page that contains advice and instructions.

### Stretching
A gallery offering visuals of the best stretches before and after a workout.

### Health and lifestyle
Useful links for advice on workouts, healthy eating and routines.

##
<p align="left"> <img src="https://github.com/InaSusnoschi/train-A-wear/blob/master/Images/trainAwear_sketch.jpg" height=300px alt="train-A-wear setup sketch" /> </p>

### Disclaimer
The train-A-wear system is not intended as a medical device. If you experience injury during your workout, please consult a medic. Using the train-A-wear setup complements, but does not substitute a healthy diet and an active lifestyle.
