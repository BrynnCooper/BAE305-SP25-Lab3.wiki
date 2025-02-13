# BAE305-SP25-Lab1
Elizabeth’s and Brynns Lab 3 Report
# Laboratory Report for Lab 3 of BAE305 Spring 2024
# Lab 3 - Let's Switch: Transistors as Switches
* By: Elizabeth Frericks and Brynn Cooper

# Summary
Lab goal; summary of work performed; summary of outcome
The goal of this lab is to learn ... and ... . We measured ..., ..., using ..., ..., and .... Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials
Digital Multimeter, DC Power Supply, 2.2&Omega;, 270&Omega;, and 1k&Omega; resistors, an LED, a sliding switch, an electric motor, A NTE 125 diode, a 1k&Omega; trimmer potentiometer, and a TIP31C transistor. 

# Assembly Procedures
**Part 1: LED Driving Circuits**
1. First, we built the circuit below by connecting each element in series on our breadboard. We manipulated the circuit by turning the switch on and off to measure the voltage and current at different points. 

![image](https://github.com/user-attachments/assets/7727fa4e-62b6-439c-bd68-e6e59506244d)

2. Next, we built the circuit shown below. This circuit contained 2 resistors, 1 switch, 1 transistor, and 1 LED. Both R1 and the switch were connected to the power source, so we had two wires connecting these elements to the positive terminal of our breadboard. 

![image](https://github.com/user-attachments/assets/b06bced3-692f-4a22-8dbb-cdb758c3db41)

3. Next, we assembled the circuit shown below. This circuit involved connecting 3 resistors, an LED, a transistor, and a potentiometer in series. R1 and R3 were both supposed to be supplied with 5V, so we used two wires to connect these to the positive terminal of our breadboard. Also, both R3 and the transistor were connected to ground, so we used two wires to connect both of these elements to the negative terminal of the breadboard. 

![image](https://github.com/user-attachments/assets/b569c7c2-97a4-4acb-94e8-ead93371585d)

**Part 2: Motor Drive Circuit**

1. The next part of our lab involved adding a motor to the circuit in place of the LED. We assembled the circuit below, which replaced the LED in the circuit above with a motor and diode connected in parallel. 

![image](https://github.com/user-attachments/assets/386ee8af-7f5d-44db-908f-144e00891a13)

# Test Equipment
1. Fluke 87 V DMM
2. Power Supply

# Test Procedures

**Part 1 - LED Circuits**

1. First, we measured our resistor values that we used for Circuit 1 by connecting each lead of the DMM to either terminal of the resistors. 

2. Next, we measured the voltages at each of the test points and through each element of circuit one. To measure the voltage at each test point, we connected the negative wire of the DMM to ground and the positive terminal of the DMM after the element that the test point was after in the circuit. For example, we tested T2 (shown in the circuit below) by connecting the positive wire of the DMM to the terminal of R1 furthest from the voltage source. 

![image](https://github.com/user-attachments/assets/b6118028-0fe5-4b32-bf4a-195b6898c684)




# Test Results

**Part 1: LED Driving Circuits**

**Table 1: Real Values of Resistors**
|Resistor (nominal value) (&Omega;)|Actual Value (&Omega;)|
|----------|----------|
|270|269.5|
|1k|985|
|2.2|2.3|

**Table 2: Measurements in a Circuit with an LED directly connected to a switch.**
|Test Point|Voltage (Switch On)|Voltage (Switch Off)|
|----------|----------|----------|
|T2|2.1V|5.006V|
|T3|0.012V|3.518V|
|Component|Voltage Across(Switch On)|Voltage Across(Switch Off)|
|R1|2.92V|0V|
|LED1|2.051V|0.09V|
|S1|0.002V|3.5V|
| |Current Through (Switch On)|Current Through (Switch Off)
|LED1|10.79mA|0mA|

**Table 3: Measurements in a Circuit with an LED connected through a Transistor.**
|Test Point|Voltage (Switch On)|Voltage (Switch Off)|
|----------|----------|----------|
|T1|4.99V|5.003V|
|T2|2.053V|4.996V|
|T3(VCE)|0V|3.54V|
|T5(VBE|0.69V|0v|
T6|4.992V|0.009V|
|Component|Voltage Across(Switch On)|Voltage Across(Switch Off)|
|R1|2.928V|0V|
|LED1|2.051V|0.284V|
|R2|4.308V|0V|
|S1|0V|4.544V|
||Current Through (Switch On)|Current Through (Switch Off)
|LED1|10.82mA|0mA|
|R2(Ib)|0.02mA|0mA|

**Table 4: Controlling LED Current Using a Transistor**
|Test Point|Voltage (Dim LED: 0V)|Voltage (Midpoint1: 2.02V)|Voltage(Midpoint 2: 3.02V|Voltage (Bright Led: 5V)|
|----------|----------|----------|----------|----------|
|T2|5V|2.063V|2.057V|2.055V|
|T3(VCE)|3.514V|V|
|Component|Voltage Across(Switch On)|Voltage Across(Switch Off)|
|R1|2.92V|0V|
|LED1|2.051V|0.09V|
|S1|0.002V|3.5V|
| |Current Through (Switch On)|Current Through (Switch Off)
|LED1|10.79mA|0mA|

|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|1|1.05|Yes|
|0.0002|0.032|No|



# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not whithin the tolerance as shown in table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.

