# Sprint 2
## Y Direction Mechanism
### Fabrications And Involved Components
The Foam Board as a base consists of the DC Motor which is further connected to *Rack and Pinion* arrangement which holds the Robotic Arm and controls the movement of the arm in the Y Direction. This arrangement is mounted on the Foam Board base.
***
### Virtual Implementation

### Practical Implementation
![](https://github.com/m-division-2018-2019/Team-7/blob/master/sprint%202.png?raw=true)

The mounted DC Motor is of 120rpm.
***
### Mechanism Involved
The Rack and Pinion arrangement moves the Robotic Arm and sets the location for the printing of Braille codes at their respective position accordingly.
***
### Code
**Arduino IDE code** :

void left()  {

    delay(500);

    digitalWrite(ma1,LOW);

    digitalWrite(ma2,HIGH);

    delay(100);

    digitalWrite(ma1,LOW);

    digitalWrite(ma2,LOW);

    delay(500);

}

void right()  {

    delay(500);

    digitalWrite(ma1,HIGH);

    digitalWrite(ma2,LOW);

    delay(100); 

    digitalWrite(ma1,LOW);

    digitalWrite(ma2,LOW);

    delay(500);

}

The Above Code runs the DC motor in Y direction (Left) for 0.1 seconds and stops for 0.5 seconds. The second half of the code runs the DC motor Y direction (Right) for 0.1 seconds and stops for 0.5 seconds.
***