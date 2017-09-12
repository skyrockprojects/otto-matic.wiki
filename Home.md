## Introduction
In this project, we will build a robot that can dance. Here's how it looks like:

![]()

Here's a glimpse of the dance moves it can do:

![]()

## Understanding how it works
Before we start talking about what we need and how we need to assemble the components, let's take a moment to notice how does it work. Specifically, notice

* __which parts of the robot move and which parts don't__
* __in how many dimensions do these parts move?__ Do they move in one dimension (along a line or along an axis in case of rotation)? Or do they move in two dimensions?
* __how does the robot maintain its balance?__ Do you need to programmatically ensure it doesn't topple or is it taken care of by how it's designed?

Once you have answers to these questions, let's think about which tasks do we need to implement and how do we implement them.

#### Moving robot legs
You must have noticed by now that each legs moves in one dimension. The dimension is radial i.e. it rotates along one axis (in stead of moving in a straight line). What can you use to rotate something? **A motor**. We will be using servo motors to control the rotation of robot legs. 
