# SUBSYSTEM 1:CLEANING


![CLEANING](https://github.com/B-division-2019-2020-odd/Repo-02/blob/master/Screenshot_20191208-201812_Gallery.jpg)
## FABRICATION PLAN
### The fabrication of this subsystem involves the usage of servo motor for the movement of wiper.which works on 5v supply.which is integrated with aurdino microcontroller.

## INTERACTION ASPECT DETAILS
|- |SUBSYSTEM 1 |SUBSYSTEM 2|
|--|------------|-----------|
|energy interaction|0|0|
|data interaction|0|1|
|material interaction|0|0|
|spatial integration|0|1|

### subsystem 1 and 2 are two intependent subsystems.so ther will be no interactions.


## program

#include <Servo.h>

Servo myservo;  // create servo object to control a servo
// twelve servo objects can be created on most boards

int pos = 5;    // variable to store the servo position

void setup() {
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}

void loop() {
  for (pos = 5; pos <= 135; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 135; pos >= 5; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}