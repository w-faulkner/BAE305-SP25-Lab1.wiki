# Lab 1: Knowing Your Instruments
***
### By: Will Faulkner and Lauren Lanham
### February 3rd 2025
***
## Summary
In this lab, we learned how to use a Digital Multimeter, an oscilloscope, function generator, and a direct current supply. Using these pieces of equipment, we learned how to measure resistance, capacitance, voltage outputs, and outputs from the function generator. First, we learned how to read resistors and capacitors. Then, we used the multimeter to compare the expected value to the real value. Next, we compared the voltage output from the D.C. Power Supply with the measured output according to the multimeter. Lastly, we connected the function generator to the oscilloscope. We used four different methods to measure the amplitude and frequency of the sine wave.  

## Materials
* Four Resistors of varying resistance
* Three Ceramic Capacitors
* One Electrolytic Capacitor
* One 10,000 Ohm Resistor

## Assembly Procedure
For the first part of this lab, Lauren and I wanted to verify the resistance of four resistors of varying unknown values. To do this we first read the color bands on the resistor. After reading the color bands, we then used a resistor band color chart and wrote down what we thought the resistance of the resistor would be. A picture of the color bands on a resistor can be found below. We then used the DMM to verify our results. For how we used the DMM refer to the the "Test Procedures" Section of this Wiki
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab1/blob/main/IMG_1981.jpg" alt="Assembling Resistors" width="300" height="200">
<p>
<em>An image showing the color bands of a resistor.</em>
<p>

The second part of this lab dealt with reading capacitance and verifying the expected capacitance Lauren and I determined with the DMM. This was very similar to testing the resistors, where each leg of the capacitor had either the positive or negative lead attached to it. In addition, the placement of the leads onto the legs of the capacitor was not important for this lab. Even though one of the capacitors was an electrolytic capacitor, the DMM adjusts for reversed polarity.

The third portion of this lab, we assembled a circuit with the 10,000 Ohm resistor to verify voltage output from a D.C. power supply using the DMM. More about this can be found in the "Test Procedures" section of this Wiki.

Lastly, Lauren and I worked with an AC circuit using a 10,000 Ohm resistor to measure amplitude and frequency of a sinusoidal function generated from a function generator. The setup for this part was crucial. In order to get accurate readings an oscilloscope was hooked in parallel with the resistor and function generator. Therefore placing the positive and negative leads was crucial. The negative leads of the function generator and oscilloscope were hooked on the same sides of the resistors as shown below.  More information about our testing can be found in the "Test Procedures" section of this Wiki.
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab1/blob/main/IMG_2535.jpg" alt="Assembling Resistors for AC " width="300" height="400">
<p>
<em>An image showing how to hook the oscilloscope in parallel with the function generator and resistor.</em>
<p>

## Test Equipment
* Fluke 87 V True RMS Multimeter
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab1/blob/main/IMG_1982.jpg" alt="Fluke 87V True RMS Multimeter " width="300" height="400">
<p>
<p align="left">
<em>Fluke 87V True RMS Multimeter</em>
<p>

* Oscilloscope
* Function Generator
* DC Power Supply
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab1/blob/main/IMG_1989.jpg" alt="D.C. Power Supply " width="300" height="400">
<p>
<em>D.C Power Supply</em>
<p>


## Test Procedures
For the first test, we looked at the color code of each resistor and recorded the expected value. Next, we measured the resistance of the resistors with a multimeter. We turned on the multimeter and set it on the ohms setting. Then, we clamped the ground to one side of the resistor and the power to the other side. We recorded the reading from the multimeter and repeated this process until we had finished taking data for all four resistors. We then compared the reading to the expected value to see how accurate we were to the DMM.

For the second portion of the lab, we started by reading the code on the capacitors. Then, we measured the capacitance of the capacitors with the multimeter. We ensured to switched the multimeter over to read capacitance in farads. The ground was attached to one end and the power was connected to the other. We recorded the output and repeated it until we had measurements for all of the capacitors. Lastly, we compared the recorded output to the expected output. 

We then set up the D.C Power Supply. We first turned the voltage to 1.5V and the current to 0.25 amps. Using the multimeter, we tested what the actual voltage was coming from the power supply. We did this for 7V and 12V as well. Once we finished that, we tested the three different voltages on the 3.5/5V and 12V output. Lastly, we compared our results. 

Lastly, we connected a 10 Kohm resistor to the function generator. We set the generator to produce a 2 kHZ sine wave. We used the oscilloscope in four different ways to find the amplitude and frequency. The first way was counting boxes. Using the dials, we set the grid up to align with the waves and counted the boxes. Next, we used the cursors. Moving the cursors allowed us to find the numerical difference between the cursors. The next way we measured was using the measurement tool that is built into the oscilloscope. Lastly, we used the multimeter to measure the amplitude and frequency of the circuit. 

## Test Results
### Test 1: Verifying Resistance
| Resistor Color Code| Color Code Resistance| Tolerance| Maximum Allowable Resistance | Minimum Allowable Resistance| DMM Measured Resistance|
|---|---|---|---|---|---|
|Brown, Black, Black, Gold| 10 ohms| 5% | 10.5 Ohms| 9.5 Ohms| 11.1 Ohms 
|Brown, Green, Brown, Gold| 150 Ohm| 5% | 157.5 Ohms| 142.5 Ohms| 148 Ohms
|Orange, Orange, Red Gold,| 3300 Ohm| 5% | 3465 Ohms| 3135 Ohms| 3.31 Kiloohms
|Brown. Green, Green, Gold|1.5 Megaohm|5%|1.575 Megaohms|1.425 Megaohms| 1.494 Megaohms
### Test 2: Verifying Capacitance
|Capacitance Code|Expected Capacitance|Measured Capacitance|Polar|
|---|---|---|---|
|N/A (Electrolytic Capacitor)|100 Microfarads|97.4 Microfarads| Yes|
|BC 105Z| 1 Microfarad|1.32 Microfarad| No|
|102KC(I1)| 0.001 Microfarads| 1.32 Nanofarads| No|
|22JA1|22 Picofarads| N/A, multimeter unable to measure below 0.3 Nanofarads| No|
### Test 3: Verifying Voltage From the DC Power Supply
| DC Power Supply Set| Main Output (Volts)| Auxiliary Port 1 Output (Volts)| Auxiliary Port 2 (Volts)|
|---|---|---|---|
|1.50 Volts|1.50|5.229|12|
|7 Volts|7|5.229|12|
|12 Volts|12|5.229|12|
### Test 4: Creating and Identifying Features of a Sinusoidal Function Generated By a Function Generator
| Measuring Method| Amplitude| Frequency|
|---|---|---|
|"Counting Squares" on the oscilloscope screen| 6 Volts| 450 Microseconds|
|Cursor| 6.2 Volts| 460 Microseconds|
|Measurement Features of Oscilloscope| 6.3 Volts| 2.15 Kilohertz
|DMM| 4.22 Volts| 2.14 Kilohertz|

Below is an image of our sinewave pictured on the oscilloscope
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab1/blob/main/IMG_1983.jpg" alt="Oscilloscope Screen Capture" width="500" height="400">
<p>
<em>Oscilloscope Screen Capture</em>
<p>

## Discussions
### Test 1 Results Discussion
While working with the resistors to confirm that they were all within the allowable resistance, we noticed the 10 Ohms resistor initially appeared to be out of tolerance, reading 11.1 Ohms. That is the value we recorded in the table above. However, upon further investigation, we measured the resistance of the cables and subtracted the value from the resistance measurement. This brought the resistance of the 10 Ohm resistor down from 11.1 Ohms to 10 Ohms, which qualifies the resistor to be in a tolerable value.

### Test 2 Results Discussion
For the capacitors, the DMM does agree with the expected values based on the number code on the resistors, with the exception of the last ceramic capacitor. For this capacitor, the capacitance was expected to be 22 Picofarads, however, the digital multimeter has a minimum capacitance of 0.3 Nanofarads that it is capable of measuring. We determined this by touching the leads of the multimeter together and reading a capacitance of 0.3 NanoFarads. Another observation we made during this lab was that the electrolytic capacitor, which typically is polarized, did not produce a negative capacitance value when the leads were switched on the DMM. Our conclusion here is that the DMM filters out the negative capacitance and always reports the capacitance as positive, whether you have the polarity correct or not.

### Test 3 Results Discussion
When evaluating our results from test 3, where we verified the outputs of a D.C. Power Supply with a DMM, we saw some disagreement in the voltage output from the 3.3/5.0 V Auxiliary 1 port. With the exception of that port, the output voltage listed on the screen of the D.C. Power Supply, matched the voltage we measured with the DMM. It could be argued that for the auxiliary ports the output voltage listed by the screen on the D.C. power supply did not disagree with the value measured by the DMM. However the auxiliary ports are provided a set voltage provided the D.C. power supply is turned on the circuit is complete . The expected output voltage is listed by the port. Auxiliary port 1 was listed at 3.3/5.0 Volts while auxiliary port 2 was listed at 12 Volts.

### Test 4 Results Discussion
After completing our analysis of AC voltage measurements, we concluded that ultimately the instruments do agree. However, an understanding of the DMM outputs AC voltage is needed to make this conclusion. As previously mentioned, we used a Fluke 87 V True RMS Multimeter. RMS stands for root mean squared. A true RMS resistor smooths out the impurities of a AC current sine wave or any other voltage wave, however this will cause the value reported by the DMM to me different by a factor of roughly the square root of 2 compared to our readings that we had with the oscilloscope. The square root of 2 factor is the RMS Value which we found using the oscilloscope. Besides the voltage reading, we also measured frequency of the sine wave. In this test, all methods agreed at a frequency around 2000 Hertz.

## Conclusion 
Through various tasks, we measured and verified the resistance, capacitance, and voltage output of the D.C Power Supply. Through of all of our tests we confirmed predicted values with readings from a DMM. We also analyzed alternating currents by using a function generator, an oscilloscope and a multimeter. This exercise highlighted the importance of precise measurements, cable resistance, and cross-verifying instrument readings with an expected resistance for reliable and accurate data.
