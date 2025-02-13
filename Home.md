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




# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.

If your lab requires code then this sections should be the one that describes the code. Like this:
```c++
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    
    while (mySerial.available() > 0 && newData == false) {
        rc = mySerial.read();

        if (rc != endMarker) {
            receivedChars[ndx] = rc;
            ndx++;
            if (ndx >= numChars) {
                ndx = numChars - 1;
            }
        }
        else {
            receivedChars[ndx] = '\0'; // terminate the string
            ndx = 0;
            newData = true;
        }
    }
}
```
# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|
|100K|99.89K|Yes|
|21|45|No|
   
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|1|1.05|Yes|
|0.0002|0.032|No|

3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX

# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not whithin the tolerance as shown in table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.

