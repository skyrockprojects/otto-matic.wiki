```processing
/*
         --------------- 
        |     O   O     |
        |---------------|
YR 3==> |               | <== YL 2
         --------------- 
            ||     ||
            ||     ||
RR 5==>   -----   ------  <== RL 4
         |-----   ------|
*/
```
# [https://www.arduino.cc/en/Reference/Servo](Reference Servo library )

## 1. What's basic functions of servo motors we use?
```processing
servo.attach(pin) 
//pin: the number of the pin that the servo is attached to
```

Attach the Servo variable to a pin. 

```processing
servo.write(angle)
//angle: the value to write to the servo, from 0 to 180
```
Writes a value to the servo, controlling the shaft accordingly.     
On a standard servo, this will set the angle of the shaft (in degrees), moving the shaft to that orientation.    
On a continuous rotation servo, this will set the speed of the servo (with 0 being full-speed in one direction, 180 being full speed in the other, and a value near 90 being no movement).

```processing
servo.read()
```
Read the current angle of the servo (the value passed to the last call to write()), from 0 to 180 degrees.


```processing
servo.setPosition(angle)
//angle: the value to write to the servo, from 0 to 180
``` 


```processing
servo.setPosition(angle, time)
//angle: the value to write to the servo, from 0 to 180
```
