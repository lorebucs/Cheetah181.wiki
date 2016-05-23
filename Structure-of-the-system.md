Due to the hierarchical nature of the system, we will describe its structure with a top-down approach. Let's start with the top view level and then decomposing it into its subparts. 
The simplest possible depiction is the following.

    #include <SD.h> //Library needed for microSD communication

    //-------------------------------
    //Global variables declaration
    //-------------------------------
    
    int PI1=12; //Parallel bus LSB (phyfical registers inputs)
    int PI2=11;
    int PI3=10;
    int PI4=9; //Parallel bus MSB
    int clkOP=8; //Clock operation register (write enable)
    int clkB=7; //Clock register B (write enable)
    int clkA=6; //Clock register A (write enable)
    int compPin=5; //ALU comparator output (A=B)
    int carryPin=4; //ALU carry output
    int F3=3; //ALU function output MSB (ALU operation result)
    int F2=2;
    int F1=1;
    int F0=0; //ALU function output LSB