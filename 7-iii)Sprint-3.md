# Sprint 2
## Z Direction Mechanism
### Fabrications And Involved Components
The Foam Board as a base consists of the DC Motor mounted on a Aluminium C-Channel component which further consists of a Robotic Arm made of acrylic sheet. This arrangement is clamped with the Rack used in Sprint 2 to move it in Y Direction. This Arrangement pokes the paper kept on the board inside the printer.  
***
### Virtual Implementation

### Practical Implementation
![](https://github.com/m-division-2018-2019/Team-7/blob/master/sprint%203.png?raw=true)

The mounted DC Motor is of 200rpm.
***
### Mechanism Involved
The Rack and Pinion arrangement moves the Robotic Arm and sets the location for the printing of Braille codes at their respective position accordingly and the arrangement of the Robotic Arm pokes the paper and thus the final Braille Code is generated on the paper kept on the Board.
***
### Code
**Arduino IDE code** :

void poke() {

  delay(500);

  digitalWrite(d1,HIGH);

  digitalWrite(d2,LOW);

  delay(200);

  digitalWrite(d1,LOW);

  digitalWrite(d2,HIGH);

  delay(200 );

}

The Above Code runs the DC motor in Z direction and pokes the paper for the generation of Braille Codes. The DC motor funs the Clockwise direction for 0.2 seconds and in Anti-Clockwise direction for 0.2 seconds. The delay of this motor is very less as its speed(200 rpm) is very high.
***