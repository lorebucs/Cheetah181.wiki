**Cheetah181** is a simple example of the Von Neumann computer architecture. It’s an 8 bits instructions based mini calculator, which is able to execute programs in binary language (with a maximum length of 16 instructions) and display the status of each microinstruction through a serial monitor and some LEDs. 
The core of the system is the Intel Galileo board, used to virtualize most of the structural components, however Cheetah181 uses also some physical parts like registers and an arithmetic logic unit.

#Now we start with a short description of the hierarchical organization of the system, beginning with the top view level and then decomposing it into its subparts.

The simplest possible depiction is the following.

https://drive.google.com/open?id=0Bxnmf1owqvPCeVVJRWxqeVVlVWc