#What is Cheetah181?
It's a simple example of the Von Neumann machine: a programmable mini calculator able to execute binary language based programs with a maximum length of 16 instructions, and display the control signals and the status of each microinstruction through a serial monitor and some LEDs. 

The core of the system is the Intel Galileo board, used to virtualize most of the structural components; however Cheetah181 uses also some physical parts like registers and an arithmetic logic unit.

##Structure
Due to the hierarchical nature of the system, we will describe its structure with a top-down approach. Let's start with the top view level and then decomposing it into its subparts. The simplest possible depiction is the following.