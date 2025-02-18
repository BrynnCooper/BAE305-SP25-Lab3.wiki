# BAE305-SP25-Lab3
Elizabeth’s and Brynn's Lab 3 Report
# Laboratory Report for Lab 3 of BAE305 Spring 2024
# Lab 3 - Let's Switch: Transistors as Switches
* By: Elizabeth Frericks and Brynn Cooper
* Date Submitted: 2/17/2025

# Summary

The goal of this lab is to learn how to use transistors and diodes in circuits. We measured current and voltage in 4 main ways: an LED directly connected to a switch, an LED connected through a transistor, controlling an LED using a transistor, and controlling a motor using a transistor. Finally, we created a repository in Git Hub to store the lab report. This report is stored in this repository as a wiki.

# Materials
* 3 Resistors: 2.2&Omega;, 270&Omega;, and 1k&Omega;
* 1 LED
* sliding switch
* electric motor
* NTE 125 diode
* 1k&Omega; trimmer potentiometer
* TIP31C transistor

# Assembly Procedures
**Part 1: LED Driving Circuits**
1. First, we built the circuit below by connecting each element in series on our breadboard. We manipulated the circuit by turning the switch on and off to measure the voltage and current at different points. 

![image](https://github.com/user-attachments/assets/7727fa4e-62b6-439c-bd68-e6e59506244d)

Figure 1: Circuit diagram from lab instructions


2. Next, we built the circuit shown below. This circuit contained 2 resistors, 1 switch, 1 transistor, and 1 LED. Both R1 and the switch were connected to the power source, so we had two wires connecting these elements to the positive terminal of our breadboard. 

![image](https://github.com/user-attachments/assets/b06bced3-692f-4a22-8dbb-cdb758c3db41)

Figure 2: Circuit diagram from lab instructions

3. Next, we assembled the circuit shown below. This circuit involved connecting 3 resistors, an LED, a transistor, and a potentiometer in series. R1 and R3 were both supposed to be supplied with 5V, so we used two wires to connect these to the positive terminal of our breadboard. Also, both R3 and the transistor were connected to ground, so we used two wires to connect both of these elements to the negative terminal of the breadboard. 

![image](https://github.com/user-attachments/assets/b569c7c2-97a4-4acb-94e8-ead93371585d)

Figure 3: Circuit diagram from lab instructions

**Part 2: Motor Drive Circuit**

1. The next part of our lab involved adding a motor to the circuit in place of the LED. We assembled the circuit below, which replaced the LED in the circuit above with a motor and diode connected in parallel. 

![image](https://github.com/user-attachments/assets/386ee8af-7f5d-44db-908f-144e00891a13)

Figure 4: Circuit diagram from lab instructions

# Test Equipment
1. Fluke 87 V DMM
2. Power Supply

# Test Procedures

**Part 1 - LED Circuits**

1. First, in Circuit 1 we measured the resistor values that we used by connecting each lead of the DMM to either terminal of the resistors. 

2. Next, we measured the voltages at each of the test points and through each element of circuit one. To measure the voltage at each test point, we connected the negative wire of the DMM to ground and the positive terminal of the DMM after the element that the test point was after in the circuit. For example, we tested T2 (shown in the circuit below) by connecting the positive wire of the DMM to the terminal of R1 furthest from the voltage source. 

![image](https://github.com/user-attachments/assets/b6118028-0fe5-4b32-bf4a-195b6898c684)

Figure 5: Circuit diagram from lab instructions

3. Next, to measure each component of the circuit, we put the black and red wire of the DMM on either side of the wanted component. For example, to measure the LED, we put the black wire on the left side of the LED and the red wire on the right side of the LED.

![image](https://github.com/user-attachments/assets/a6750a7e-16ad-4504-8cea-2fcd154b21ed)

Figure 6: Circuit setup


4. To measure the current of the LED we turned the DMM to the Ohm setting and pressed the yellow button in the top left corner to switch it to measuring Farads. We then disjointed the circuit in the wanted testing point to make the DMM in series with the components on either side. We made sure to test each component or test point with the voltage switch on and the voltage switch off.

5. In circuit 2, we added a transistor and measured both the voltage and current of each testing point/ component, following the rules outlined in steps 2-4.

6. In circuit 3, we removed the switch and added the potentiometer. We then measured both the voltage and current of each testing point/ component, following the rules outlined in steps 2-4. At each testing point, we measured when the LED was at 0 V, 2.02 V, 3.02 V, and 5 V.

**Part 2 - Motor Driving Circuit**

7. In circuit 4, we added a motor and changed the value of R1 from 270&Omega; to 2.2&Omega; and measured both the voltage and current of each testing point/ component, following the rules outlined in steps 2-4. At every testing point, we measured when the motor was at 0.83 V, 2.55 V, 3.35 V, and 4.977 V.

![image](https://github.com/user-attachments/assets/ab4dae14-43d1-46b2-8f30-5b2db7a7510c)

Figure 7: Circuit Setup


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
|Test Point|Voltage (V) (Dim LED: 0V)|Voltage (V) (Midpoint1: 2.02V)|Voltage (V) (Midpoint 2: 3.02V|Voltage (V) (Bright Led: 5V)|
|----------|----------|----------|----------|----------|
|T2|5V|2.063|2.057|2.055|
|T3(VCE)|3.514|0.016|0.01|0.007|
|T5(VBE)|0|0.647|0.666|0.689|
|T6|0|2.022|3.016|4.997|
|Component|Voltage Across(Dim LED)|Voltage Across(Midpoint 1)|Voltage Across(Midpoint 2)|Voltage Across(Bright LED)|
|R1|0|2.92|2.922|2.93|
|LED1|0.12|2.048|2.04|2.048|
|R2|0|1.37|2.35|4.307|
| |Current Through (Dim LED)|Current Through (Midpoint 1)|Current Through (Midpoint 2)||Current Through (Bright LED)|
|LED1 (Ic)|0A|10.62mA|10.80mA||10.82mA|
|R2(Ib)|0mA|1.39mA|2.36mA|4.36mA|
|Gain(Ic/Ib)0A|7.64mA|4.576mA|2.48mA|

![image](https://github.com/user-attachments/assets/b2c69e4d-757c-47e5-8012-6fcae64f3619)

Graph 1: Controlling LED using a transistor VOltage Vs Ib and Ic. 

![image](https://github.com/user-attachments/assets/e46a5a86-f6d2-4180-b6d4-5407ca1f64e2)

Graph 2: Controlling LED using a transistor Voltage vs. Gain. 

![image](https://github.com/user-attachments/assets/6a51b161-428e-4aff-ac40-d1880611f22b)

Graph 3: Controlling LED using a transistor Voltage vs. Vce. 

**Part 2 - Motor Driving Circuit**

**Table 5: Controlling Motor Current and Speed using a Transistor**
|Test Point|Voltage (Slow Motor: 0.83V)|Voltage (Midpoint 1: 2.55V)|Voltage (Midpoint 2: 3.35V)|Voltage (Fast Motor: 4.977V)|
| -- | -- | -- | -- | -- |
|T2 | 4.754 | 4.654 | 4.672 | 4.662|
|T3 (VCE) | 2.747 | 0.057 | 0.045 | 0.038|
|T5 (VBE) | 0.641 | 0.694 | 0.699 | 0.706|
|T6 | 0.830 | 2.554 | 3.352 | 4.985|
|Component | Voltage Across (Slow   Motor) | Voltage Across   (Midpoint 1) | Voltage Across   (Midpoint 2) | Voltage Across (Fast   Motor)|
|R1 | 0.139 | 0.176 | 0.184 | 0.181|
|M1 | 1.991 | 4.681 | 4.640 | 4.599|
|R2 | 0.191 | 1.858 | 2.663 | 4.259|
| Current Through (Slow   Motor) | Current Through   (Midpoint 1) | Current Through   (Midpoint 2) | Current Through (Fast   Motor)|
|M1 (IC) | 63.7 mA | 77.5 | 76.5 | 82.9|
|R2 (IB) | 0.19 mA | 1.90 | 2.69 | 4.34|
|Gain (IC/ IB) | 335.26 | 40.79 | 28.44 | 19.1|

![image](https://github.com/user-attachments/assets/d7074463-efa7-4841-85b2-3018fad5f84e)

Graph 4: Controlling Motor Using a Transistor Voltage Vs Ib and Ic. 

![image](https://github.com/user-attachments/assets/3dda6543-b82e-460e-870b-8982e5f4d790)

Graph 5: Controlling Motor Using a Transistor Voltage vs. Gain. 

![image](https://github.com/user-attachments/assets/9e6a4707-62cb-4ffb-a20e-e1069af4405f)

Graph 6: Controlling Motor Using a Transistor Voltage vs. Vce. 





# Discussion

**Part 1 - LED Driving Circuits**

**Discussion Question 1:** How does the current through the LED compare between circuits 1 and 2?

The current through the LED in Circuit 1 is 10.79 mA and 10.82 mA in Circuit 2. These are approximately the same and could be slightly off due to random error.

**Discussion Question 2:** The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?

We measured our VCE to be 0V when the switch was on, which is much smaller than 1.2V. We are operating this transistor in the saturated region because we got a very small value for VCE in circuit 2.


**Part 2 - Motor Driving Circuit**

**Discussion Question 1:** What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED?

The voltage drop VCE across the transistor in Table 5 is 0.038 V for the fast motor setting. The voltage drop is 0.007 V in Table 4 with the LED in the brightest setting. These values are fairly similar, with the motor voltage drop being slightly higher.

**Discussion Question 2:** How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required?

The current going through the motor in the Fast Setting of Table 5 is 82.9 mA. The current going through the LED circuit in the bright setting is 10.82 mA. If the switch could just barely meet the current requirements of the LED, it still could not support the motor directly, as the motor requires a lot more current. A transistor switch would be required to handle the higher current demands.

One design decision that had an impact on the results was the resistance amount within the circuit affecting the current of the circuit. A lower resistance value resulted in a higher base current, which makes sense due to Ohm's law. In these circuits, a high current was required to work the motor, but not needed as much for the LED so higher resistance could be used. An interesting observation that we saw was that the current through the LED was nearly the same whether controlled by a switch or the transistor. 


# Conclusion

In summary, we measured the voltage and current using the DMM in four different circuits and we found that a higher current resulted in increased motor speed when the transistor was controlling the motor. We also found that gain decreased as gain decreased as Ib, Ic, and voltage increased. One piece of feedback we have is that the resistance measurements were a bit time-consuming and using an oscilloscope could improve efficiency.

