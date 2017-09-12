## 1. Introduction
In this project, we will build a robot that can dance. Here's how it looks like:

![]()

Here's a glimpse of the dance moves it can do:

![]()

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

#### Programming dance moves
