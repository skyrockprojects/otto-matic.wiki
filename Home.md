## 1. Introduction
In this project, we will build a robot that can dance. Here's how it looks like:

![]()

Here's a glimpse of the dance moves it can do:

![]()

---

## 2. Understanding how it works
Before we start talking about what we need and how we need to assemble the components, let's take a moment to notice how does it work. Specifically, notice

* __which parts of the robot move and which parts don't__ Is it just the legs that move? Does the entire leg move in the same direction or can it bend (around a knee, for example)?
* __in how many dimensions do these parts move?__ Do they move in one dimension (along a line or along an axis in case of rotation)? Or do they move in two dimensions?
* __how does the robot maintain its balance?__ Do you need to programmatically ensure it doesn't topple or is it taken care of by how it's designed?

Once you have answers to these questions, let's think about which tasks do we need to implement and how do we implement them.

### 2.1 Movement of robot legs: degrees of freedom
Let's notice how each leg of the robot moves. Any object in space can move in the following ways:

* it can translate to another point in space. Does any leg of our robot move to another point in space while the rest of the body remains stationary? Nope!

* it can rotate around any axis in space. Does any leg of our robot rotate around an axis? Yes it does! At how many points does it move independently? Note that it can move at its hip and at its knee around two different axes.

**You can calculate the precise location of a leg if you know the angles of rotation around the two axes.** The minimum number of parameters required to find out the precise location of a system is known as degrees of freedom of that system. In our case, each robot leg has two degrees of freedom.

### 2.2 Moving robot legs
If you want to rotate an object around an axis, what can you use to do so? **A motor**. We will be using a servo motor for each rotation. Note that a motor rotates around one axis only. Since each leg of our robot can rotate around two different axes, we need two motors for each leg. Hence, for two legs, we need four motors in total.

### 2.3 Programming dance moves
Now that we have the motors in place, we need to control those motors programmatically. Note that the motors are attached to legs and control the movement of legs. By controlling how the motors run with a piece of code, we can control how a robot moves its legs. Hence, we need to write a program to make the robot dance.

**How do we allow a piece of code to control a servo motor? By using Arduino Nano.** Arduino Nano acts as an interface between hardware and software.

This is pretty much all we need to understand to build our robot.

---

## 3. List of items required to build Otto
Below is the list of items we need to build Otto.

| Item | What do we need it for     |
| :------------- | :------------- |
| Arduino Nano       | Will enable program to interact with servo motors       |
| Arduino Nano Shield       | A Shield simply provides more pins connected to Arduino Nano. We need more pins because the number of pins on Arduino Nano might not be enough to connect with four Servo motors and other sensors.       |
| HC-SR04 Ultrasound sensor   | We can use this sensor to detect anything in front of the robot. We can then move the robot away from the obstacle or make it kick the obstacle or do anything else we want with it.  |
| Mini servo SG90 9g (x4)  | Will be attached to legs of the robot  |
| 5V Buzzer  | In case we want Otto to sing |
| Female to Female breadboard connectors cable | To make connections between pins and motos |
| 4 AA Battery case | To hold the batteries  |
| 1.5V AA batteries (x4) | To power Otto |

We need to put all the above items inside the body of the robot. How do we create the body of the robot? We will 3D-print these body parts. The complete list of body parts to be printed out is:

* Head
* Torso
* Upper legs (x2)
* Left lower leg
* Right lower leg

You can find six `.stl` files under the folder `3D print` in this repo. You can use them to take a 3D printout.

---

## 4. Connecting everything together

The image below shows how the four servo motors needs to be connected to Arduino Nano:

![](https://github.com/skyrockprojects/otto-matic/blob/master/images/Otto_Motor_Connections.jpg)

Source: https://www.hackster.io/cparrapa/otto-build-your-own-robot-in-one-hour-5f2a1c

Here, each "connection" consists of three wires connected to three pins: G (ground), V (voltage) and S (signal). By convention, wire of darkest color is G and red colored wire is V. Each of the slots 2,3,4 and 5 has three pins - G, V and S respectively. Make sure the darkest wire is connected to G, red wire to V and yellow wire to S respectively.
