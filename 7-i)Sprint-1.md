# Sprint 1
## X Direction Mechanism
### Fabrications
The Foam Board as a base consists of the DC Motor which is further connected to a rod covered with rubber for the required friction between it and the board.
***
### Virtual Implementation
![](https://github.com/m-division-2018-2019/Team-7/blob/master/X-VI.png?raw=true)
### Practical Implementation
![](https://github.com/m-division-2018-2019/Team-7/blob/master/sprint%201.png?raw=true)
***
### Mechanism Involved
The friction between the Rubber Bands and the Board makes the Board move in the X Direction. So the Board can move and accordingly the Braille can be generated.
***
### Code
**Arduino IDE code** :

void down() {

    delay(500);

    digitalWrite(mb1,HIGH);

    digitalWrite(mb2,LOW);

    delay(100);

    digitalWrite(mb1,HIGH);

    digitalWrite(mb2,HIGH);

    delay(500);

}

void up() {

    delay(500);

    digitalWrite(mb1,LOW);

    digitalWrite(mb2,HIGH);

    delay(100);

    digitalWrite(mb1,HIGH);

    digitalWrite(mb2,HIGH);

    delay(500);

}

The Above Code runs the DC motor in Clockwise direction for 0.1 seconds and stops for 0.5 seconds. The second half of the code runs the DC motor Anti-Clockwise direction for 0.1 seconds and stops for 0.5 seconds.
***