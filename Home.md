<P ALIGN="CENTER"> <img src="http://i66.tinypic.com/swe261.png" border="0" ></a></P>


<div align="justify">

##1.1 What is that?
Cheetah181 is a simple example of the von Neumann machine: a **programmable mini calculator** able to run binary language programs from a microSD card (as a batch system), and to display the execution steps, the dynamic status of each component, and the generated control signals through a serial monitor and some LEDs. 

The core of the project is the Galileo board by Intel, combining the virtualization of some of the structural components, implemented through the board loadable software, with the integration of some DIP ICs mounted on a breadboard, like registers and an arithmetic and logic unit.

##1.2 Reading key

This article is organized as follows.

* **Structure:** it's a complete theoretical description of the entire system and its functioning which
lies outside from its implementation.

* **Blue blocks:** it explains how the physical part of the system has been realized.

* **Green blocks:** it explains how the virtual part of the system has been realized.

* **Let it run:** it's a tutorial to use the Cheetah181.

>_We hope this project might be a good way to understand the structure and the function of components making possible electronic computing, or just fun!_