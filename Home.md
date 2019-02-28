# Lab 5 - Microcontrollers

## By: Greta Phillips and Alyssa Kelly

### Summary
The purpose of this lab is to learn the basics of microcontrollers. The open-source hardware platform used Arduino as the microcontroller. The overall goal of this lab was to design a circuit in which the voltage output is proportional to light intensity, to read the output using Arduino and detect a difference in lighting intensity using Arduino. Throughout the lab, several different sample codes were downloaded to the Arduino and accompanied by their appropriate hardware. Some sample codes were modified to perform slightly different tasks and these changes were accounted for in the hardware as well as the software.
 
### Materials
* several different sizes of resistors
* wires
* breadboard
* potentiometer
* red LED
* laptop
* Arduino board
* switch

### Assembly Procedures

#### I:
Connected the Arduino to the computer and ran the Arduino program.

#### II:
Based on the schematic(**) below:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/Screen%20Shot%202019-02-26%20at%204.05.24%20PM.png)

the following breadboard was created:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/IMG_7212.jpg)

#### III: 
Based on the schematic(**) below:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/Screen%20Shot%202019-02-26%20at%204.07.46%20PM.png)

the following breadboard was created:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/IMG_7207.jpg)

Once the breadboard was set up, the Arduino code was changed to float which showed decimals in the serial output.

#### IV:
Part III was modified to show voltage output reading instead of A/D counts

#### V:
Part III was modified again. First, the program was changed to read pin A1 instead of pin A0. Then, the program was changed again to read both A1 and A0. The breadboard was altered to read pins A1 and A0 as follows:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/IMG_7208.jpg)

#### VI:
Based on the schematic(**) below:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/Screen%20Shot%202019-02-26%20at%204.08.44%20PM.png)

the following breadboard was created:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/IMG_7210.jpg)

#### VII:
Modified part VI to control an LED.
The breadboard was altered by adding an LED as follows:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/IMG_7211.jpg)

#### VIII:
Based on the schematic(**) below:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/Screen%20Shot%202019-02-26%20at%204.09.14%20PM.png)

the following breadboard was created:
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/IMG_7213.jpg)

### Test Equipment
* Arduino
* Fluke 87V Digital MultiMeter

### Test Procedure
The general procedure to complete parts I-VIII was to first open the specified example program needed and follow the given schematic to assemble the appropriate hardware on the Arduino board. Next, edit the given program if specified in the lab manual. Once the code is complete verify and upload to the Arduino board. The result should perform the desired action or output the desired values. 

### Test Results
The following are the answers to the questions within the lab manual.

#### II: 
The Blink Arduino program causes the LED on Digital Pin 13 to blink on and off every one second. The major sections of the Blink program are setup and loop. The setup function runs once when the Arduino board is powered on, or when it is reset. This specific setup made pin 13 an output. The loop function runs forever. This program turns on the LED at pin 13, waits for one second, then turns off the LED, waits for one second, and turns back on the LED. This process repeats infinitely. 

*OG Blink*
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/Blink.png)

#### III: 
The Arduino code output integer values between 0 and 1024, dependent on the position of the potentiometer, when serial output was opened.

*OG AnalogReadSerial*
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/OG%20AnalogReadSerial.png)

#### IV: 
The Arduino code was modified to display voltage output instead of A/D counts when serial output was opened. The output values shown were 3.45V. 

#### V: 
The Arduino code was modified to read pins A1 and A0. Pin A0 output 3.45 volts and pin A1 output 4.02 volts, seen on the serial monitor.


#### VI: 
When the button on the Arduino board was pushed the serial output had readings of 1 and when the button was not pushed the readings were 0. These are digital outputs.

*OG DigitalReadSerial*
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/DigitalReadSerial.png)


#### VII: 
The LED would only stay on when the button was being held. When the button was released, the LED would turn off.


#### VIII: 
The potentiometer would dim and brighten the LED. When the potentiometer was set to 0 output value, then the LED was off and as the potentiometer output value increased, so did the brightness of the LED. 

*OG AnalogInOutSerial*
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/Part%20VIII.png)
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/Part%20VIII.png)


### Discussion
The main sections of an Arduino program are declarations, setup, and loop. Declarations are shown at the beginning of the code. This section describes the different components of the code and expected outputs. This also can include modification authors and dates. Setup runs once when the Arduino is first turned on or if it is reset. This step establishes a connection between the Arduino and the program at a specified value bits per second. This section can also be used for specifying input and output pins. Loop runs over and over forever and is also the body of the code. 


*below is the modified  code for AnalogReadSerial from part V and VI*
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/AnalogReadSerialFloat.png)

In order to display the output as a voltage rather than an A/D count, the analog input pins, A0 and A1, had to be turned into "floating values" rather than integers so as to show decimal places, and multiplied by the upper limit of the voltage supply (5V) and divided by the upper limit of the A/D count (1024). This calculation outputs the value as a voltage.


*below is the modified code for DigitalReadSerial from part VII*
![](https://github.com/glph223/Lab-5-Microcontrolers/blob/master/Part%20VII.png)

To extend on the function of the push button switch from the DigitalReadSerial program, an LED was added as an output variable. In this modification, the push button switch remains an input and the LED is added as an output. Within the loop section, the state of the button is still printed to the serial monitor. However, an if loop was added to condition the button to switch on an LED. If the button state corresponded to a digital vale of 1, the LED output corresponded to a value of "high" or digital 1. Attached to the if loop, the else statement set the state of the LED to "low" or a digial value of 0, if the button switch did not have a digital value of 1 (i.e the button switch was not pressed).



_all of the schematics(**) were collected from https://www.arduino.cc/_