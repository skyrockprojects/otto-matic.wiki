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

## 1. What's basic functions of servo motors we use?
```processing
servo.attach(pin) ```
angle: the value to write to the servo, from 0 to 180

```processing
servo.write(angle)
```
angle: the value to write to the servo, from 0 to 180

```processing
servo.setPosition(angle)
``` 
angle: the value to write to the servo, from 0 to 180


```processing
servo.setPosition(angle, time)
```
angle: the value to write to the servo, from 0 to 180
